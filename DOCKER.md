# SAVIO — Docker Desktop (WSL 2) + HTTPS na 443 para o ESP32

```
navegador
   │
   ├─ http://localhost:3000 ──► [savio-web] nginx
   │                               ├── /        → bundle React (SPA)
   │                               ├── /api/*   → [savio-api]:8443  (REST, TLS)
   │                               └── /hubs/*  → [savio-api]:8443  (SignalR/WS)
   │
   ├─ https://<IP-da-maquina>:443 ──► [savio-api]:8443   ◄── ESP32
   └─ http://localhost:8080 ───────► [savio-api]:8080    (só debug, 307 → 443)

   [savio-api] ──► Neon (PostgreSQL) pela internet
```

| Arquivo | Para que serve |
|---|---|
| `savio_api/Dockerfile` | Build multi-stage .NET 10 → runtime ASP.NET 10, usuário não-root |
| `savio_api/.dockerignore` | Tira `bin/`, `obj/`, `uploads/`, `.git` do contexto |
| `savio-frontend/Dockerfile` | Node 22 (build Vite) → nginx 1.31 |
| `savio-frontend/nginx.conf` | SPA fallback + proxy TLS de `/api` e `/hubs` |
| `savio-frontend/.dockerignore` | Tira `node_modules/`, `dist/`, `.env` do contexto |
| `docker-compose.yml` | Orquestra os serviços, portas, rede e volume |
| `.env.example` | Modelo de todas as variáveis |
| `certs/` | Certificado TLS (você gera — ver seção 3) |

---

## 1. Pré-requisitos

1. **Docker Desktop** rodando.
2. **Settings → General**: *Use the WSL 2 based engine* marcado.
3. **Settings → Resources → WSL Integration**: sua distro habilitada.

---

## 2. Acessando os arquivos pelo `\\wsl$` (ou `\\wsl.localhost`)

O projeto está no disco do Windows, em `C:\Users\Eugenio Socha\Documents\projetos\SAVIO`.
O WSL não copia esse caminho: ele o monta em `/mnt/c/`. São **o mesmo arquivo**,
visto por dois caminhos diferentes.

### Descobrir o nome da sua distro

```powershell
wsl -l -v
```

A coluna `NAME` é o que você usa no caminho (ex.: `Ubuntu-24.04`, `Ubuntu`, `Debian`).

### No Explorer (Windows)

Cole na barra de endereço:

```
\\wsl.localhost\
```

Ele lista todas as distros. O caminho direto até o projeto é:

```
\\wsl.localhost\Ubuntu-24.04\mnt\c\Users\Eugenio Socha\Documents\projetos\SAVIO
```

> `\\wsl$\Ubuntu-24.04\...` é o formato antigo e continua funcionando como
> atalho para o mesmo lugar. Se um dos dois não abrir, use o outro.

### No terminal do WSL

```bash
cd "/mnt/c/Users/Eugenio Socha/Documents/projetos/SAVIO"
```

Dois truques úteis:

```bash
explorer.exe .        # abre a pasta atual no Explorer do Windows
code .                # abre no VS Code (se estiver instalado no WSL)
```

### Por que vale a pena copiar para dentro do WSL

`/mnt/c` é montado via drvfs — cada acesso a arquivo atravessa a fronteira
Windows↔Linux. Funciona, mas é lento justamente onde mais importa: `node_modules`
(milhares de arquivos pequenos) e `obj/bin` do .NET. O build do frontend pode
levar 3–5× mais tempo.

```bash
# copia o projeto para o filesystem nativo do WSL
cp -r "/mnt/c/Users/Eugenio Socha/Documents/projetos/SAVIO" ~/savio
cd ~/savio
```

Depois disso, o caminho no Windows passa a ser:

```
\\wsl.localhost\Ubuntu-24.04\home\<seu-usuario>\savio
```

**Atenção:** a partir daí existem duas cópias. Escolha uma como oficial —
sugiro editar no `~/savio` (via `\\wsl.localhost\...`) e deixar a de `C:\` como
backup. Rodar `docker compose` de `~/savio` é o que dá o ganho de performance.

---

## 3. Subir a stack

### Passo 1 — criar o `.env`

```bash
cd "/mnt/c/Users/Eugenio Socha/Documents/projetos/SAVIO"   # ou ~/savio
cp .env.example .env
```

Preencha `SAVIO_DB_CONNECTION` e `JWT_KEY` (seção 5).

### Passo 2 — gerar o certificado TLS

A API sobe em HTTPS, então precisa de um PFX em `./certs/savio.pfx`.

**Use o mesmo certificado que o ESP32 já conhece hoje.** Se o firmware valida o
certificado (pinning), trocar por um novo quebra a conexão; reaproveitando o
atual, nada muda no ESP32.

No **PowerShell** (fora do WSL), na pasta do projeto:

```powershell
cd "C:\Users\Eugenio Socha\Documents\projetos\SAVIO"
New-Item -ItemType Directory -Force .\certs | Out-Null

dotnet dev-certs https -ep .\certs\savio.pfx -p "SENHA_DO_CERT_PASSWORD"
```

A senha tem que ser **idêntica** ao `CERT_PASSWORD` do seu `.env` (ele já vem
preenchido no `.env.example`).

Se o `dotnet dev-certs` reclamar que não existe certificado, crie antes:

```powershell
dotnet dev-certs https
```

> Já usa outro certificado (IIS Express, por exemplo)? Exporte **esse** em vez
> do dev-cert, para o ESP32 continuar confiando nele.

### Passo 3 — subir

```bash
docker compose up -d --build
docker compose logs -f api
```

No log você deve ver:

```
Now listening on: https://[::]:8443
Now listening on: http://[::]:8080
Application started.
```

Acesse **http://localhost:3000**.

---

## 4. ESP32 — API em HTTPS na porta 443

### O que mudou e por quê

O ESP32 continua usando exatamente a mesma URL de antes:

```
https://192.168.100.8/api/acidentes      ← 443 implícita
https://192.168.100.8:443/api/acidentes  ← explícita
```

Nada muda no firmware. O que muda é o caminho interno:

| Camada | Porta | Detalhe |
|---|---|---|
| ESP32 → Windows | **443** | o que o firmware já usa |
| Docker (host) | 443 → 8443 | mapeamento em `docker-compose.yml` |
| Kestrel (container) | **8443** | `ASPNETCORE_URLS=https://+:8443` |

**Por que 8443 e não 443 dentro do container?** O processo roda como usuário
não-root (`app`). No Linux, portas abaixo de 1024 exigem a capability
`CAP_NET_BIND_SERVICE`, que o Docker não concede a usuários não-root. Mapear
`443:8443` resolve isso sem abrir mão do usuário não-root — e para o ESP32 é
transparente: ele fala com a 443.

### Liberar no firewall do Windows

Sem isso o pacote do ESP32 chega na máquina e é descartado. **PowerShell como
Administrador:**

```powershell
New-NetFirewallRule -DisplayName "SAVIO API HTTPS 443" -Direction Inbound `
  -Protocol TCP -LocalPort 443 -Action Allow -Profile Private

New-NetFirewallRule -DisplayName "SAVIO Dashboard 3000" -Direction Inbound `
  -Protocol TCP -LocalPort 3000 -Action Allow -Profile Private
```

> `-Profile Private` vale para redes marcadas como "Privada". Se o seu Wi-Fi
> estiver como "Pública", o Windows bloqueia mesmo com a regra — troque em
> Configurações → Rede → Propriedades → Perfil de rede.

### Por que funciona no Docker Desktop (e não no WSL puro)

No **WSL 2 puro**, o Linux tem IP próprio (aqui, `172.26.224.1`) e a rede do
Windows não o alcança: seria preciso `netsh interface portproxy` para publicar a
porta. No **Docker Desktop**, o mapeamento de portas é feito pelo próprio
Docker no host do Windows, que escuta em `0.0.0.0`. Resultado: a LAN enxerga a
porta normalmente, sem configuração extra.

⚠️ **Nunca aponte o ESP32 para `172.26.224.1`.** Esse é o adaptador virtual do
WSL (`vEthernet (WSL)`) e só existe dentro da máquina. Use o IP da placa de
rede real — no seu caso **`192.168.100.8`** (Wi-FiX).

### Testar antes de mexer no firmware

Do próprio Windows:

```powershell
curl.exe -k -i https://192.168.100.8/api/auth/login -X POST `
  -H "Content-Type: application/json" -d "{}"
```

Esperado: **400** (validação do corpo). Se vier **502/504**, o container não
subiu ou o certificado não carregou. Se der *timeout*, é firewall.

De outro dispositivo na mesma rede (celular, notebook):

```
https://192.168.100.8/api/auth/login
```

O navegador vai avisar que o certificado não é confiável (é self-signed) —
prossiga. Isso confirma que a LAN alcança a API.

### Detalhes que evitam dor de cabeça

- **O IP pode mudar.** `192.168.100.8` veio por DHCP. Se o roteador trocar,
  o ESP32 perde a API. Resolva com reserva de IP no roteador (por MAC) ou
  configurando IP fixo no ESP32.
- **Porta 443 ocupada.** Se você rodar a API pelo Visual Studio ao mesmo tempo,
  o IIS Express toma a 443 e o container não sobe. Pare a execução do VS antes
  (`netstat -ano | findstr :443` mostra quem está usando).
- **Certificado.** Se o firmware usa `WiFiClientSecure::setInsecure()`, qualquer
  certificado serve. Se usa `setCACert()`, ele precisa do **mesmo** certificado
  que você colocou em `./certs`.
- **Autenticação.** Os endpoints de dispositivo usam o header `X-Api-Key` — não
  há validação por IP, então a troca de origem não afeta a autenticação.
- **HTTP na 8080** existe só para debug: qualquer requisição recebe **307** para
  `https://<host>/...`.

---

## 5. Variáveis de ambiente

### A regra de ouro

O ASP.NET Core sobrescreve o `appsettings.json` com variáveis de ambiente, e a
conversão troca `:` e `[ ]` por **dois underscores**:

```
Jwt:Key           →  Jwt__Key
Cors:Origins[0]   →  Cors__Origins__0
```

O `:` não é um caractere válido em nome de variável de ambiente no Linux — daí a
convenção.

### Tabela completa

| Variável no `.env` | Chave na API | Obrigatória |
|---|---|---|
| `SAVIO_DB_CONNECTION` | `ConnectionStrings:DefaultConnection` | **Sim** |
| `JWT_KEY` | `Jwt:Key` | **Sim** (mín. 32 caracteres) |
| `CERT_PASSWORD` | `Kestrel:Certificates:Default:Password` | **Sim** |
| `API_HTTPS_PORT` | `ASPNETCORE_HTTPS_PORT` | Não (padrão `443`) |
| `JWT_ISSUER` | `Jwt:Issuer` | Não (`Savio.API`) |
| `JWT_AUDIENCE` | `Jwt:Audience` | Não (`Savio.Clients`) |
| `JWT_EXPIRATION_MINUTES` | `Jwt:ExpirationMinutes` | Não (`60`) |
| `CLASSIFICADOR_PROVEDOR` | `Classificador:Provedor` | Não (`Simulado`) |
| `CLAUDE_API_KEY` | `Claude:ApiKey` | Só se provedor = `Claude` |
| `GEMINI_API_KEY` | `Gemini:ApiKey` | Só se provedor = `Gemini` |
| `DEEPSEEK_API_KEY` | `DeepSeek:ApiKey` | Só se provedor = `DeepSeek` |
| `OPENROUTER_API_KEY` | `OpenRouter:ApiKey` | Só se provedor = `OpenRouter` |
| `CORS_ORIGIN_0/1` | `Cors:Origins[0]/[1]` | Não |
| `ASPNETCORE_ENVIRONMENT` | — | Não (`Production`) |

> **Pegadinha:** o `appsettings.json` traz `"Provedor": "OpenRouter"` com
> `OpenRouter:ApiKey` vazio, e o `DependencyInjection.cs` **lança exceção** nesse
> estado. Por isso o compose fixa `Simulado` como padrão — o sistema sobe sem
> nenhuma chave de IA. Para classificação real, troque o provedor **e** preencha
> a chave correspondente.

### Neon (PostgreSQL)

O driver é o Npgsql, então o formato é `Chave=Valor;...` — **não** a URL
`postgresql://` que o painel mostra por padrão. No Neon: *Connection Details →
".NET / Npgsql"*.

```
Host=ep-xxx.sa-east-1.aws.neon.tech;Database=neondb;Username=neondb_owner;Password=SENHA;SSL Mode=Require;Trust Server Certificate=true
```

- **`SSL Mode=Require` é obrigatório** (o Neon rejeita conexão sem TLS).
- **Host com `-pooler`**: melhor para a aplicação rodando.
- **Host sem `-pooler`**: use para rodar migrations (o PgBouncer não lida bem
  com os prepared statements do EF Core).
- A API já usa `EnableRetryOnFailure()`, então o cold start do Neon não quebra.
- Senha com `$` → escreva `$$`; com `#` → coloque o valor entre aspas.

### Frontend (Vite) — muda só no build

`VITE_*` são **assadas no bundle** durante `npm run build`, não lidas em runtime.
Mudou alguma? Reconstrua: `docker compose up -d --build web`.

| Variável | Efeito |
|---|---|
| `VITE_API_URL` (vazio) | Chama `/api` na mesma origem; o nginx faz o proxy. **Recomendado.** |
| `VITE_API_URL=https://192.168.100.8/api` | Chama a API direto (exige CORS). |
| `VITE_USE_MOCKS=false` | API real (JWT obrigatório). **Obrigatório** para funcionar. |
| `VITE_USE_MOCKS=true` | Dados simulados, sem backend. |

### Como conferir o que foi injetado

```bash
docker compose config                       # YAML resolvido (CUIDADO: mostra segredos)
docker compose exec api printenv | grep -E 'Jwt__|ConnectionStrings__|Kestrel'
```

---

## 6. Comandos do dia a dia

```bash
docker compose up -d --build     # sobe/reconstrói
docker compose ps                # status
docker compose logs -f api       # logs da API
docker compose restart api       # reinicia só a API
docker compose down              # derruba (preserva o volume de uploads)
docker compose down -v           # derruba e APAGA o volume de uploads
docker compose build --no-cache  # rebuild limpo
```

---

## 7. Migrations do banco

O container **não** roda migrations. Rode do host, com o host do Neon **sem**
`-pooler`:

```powershell
cd "C:\Users\Eugenio Socha\Documents\projetos\SAVIO\savio_api"

$env:ConnectionStrings__DefaultConnection = "Host=ep-xxx.sa-east-1.aws.neon.tech;Database=neondb;Username=neondb_owner;Password=SENHA;SSL Mode=Require;Trust Server Certificate=true"

dotnet ef database update `
  --project src/Savio.Infrastructure `
  --startup-project src/Savio.API
```

---

## 8. Levando para outra máquina

O repositório raiz amarra tudo: `docker-compose.yml`, `.env.example`, `DOCKER.md`
e os dois projetos como **submodules**.

### O que vem pelo Git

```bash
git clone --recurse-submodules https://github.com/socha2004/SEU-REPO.git SAVIO
cd SAVIO
```

Isso traz os dois projetos já nas pastas certas (`savio_api` e `savio-frontend`).

Clonou sem `--recurse-submodules` e as pastas vieram vazias?

```bash
git submodule update --init --recursive
```

### O que NÃO vem (copiar à mão)

| Item | Por quê | Como levar |
|---|---|---|
| `.env` | contém segredos | copie o arquivo, ou refaça a partir do `.env.example` |
| `certs/savio.pfx` | chave privada, não vai para repositório | copie o PFX **e** o `CERT_PASSWORD` |
| volume `savio-uploads` | dados de runtime, não são arquivos do projeto | ver comando abaixo |

⚠️ **O certificado é o item mais crítico.** Se o ESP32 valida o certificado
(`setCACert`), gerar um dev-cert novo na outra máquina muda a chave e o firmware
para de conectar. Copie o `savio.pfx` junto com a senha.

Para levar as imagens já enviadas pelo ESP32:

```bash
# na máquina antiga
docker run --rm -v savio-uploads:/d -v "$PWD":/b alpine tar czf /b/uploads.tgz -C /d .

# na máquina nova (depois de subir a stack uma vez)
docker run --rm -v savio-uploads:/d -v "$PWD":/b alpine tar xzf /b/uploads.tgz -C /d
```

### Atualizando os projetos depois

Como são submodules, `git pull` na raiz **não** atualiza o código deles:

```bash
git submodule update --remote --merge   # leva os dois para o topo do main
git add savio_api savio-frontend
git commit -m "chore: bump submodules"
```

E ao alterar código dentro de um submodule, commite **primeiro dentro dele** e
só depois na raiz — senão a raiz aponta para um commit que não existe no GitHub.

---

## 9. Problemas comuns

| Sintoma | Causa / solução |
|---|---|
| `failed to connect to the docker API at npipe://...` | Docker Desktop não está rodando. |
| `bind: address already in use` na 443 | IIS Express / outra API na 443. `netstat -ano \| findstr :443`. |
| API reinicia em loop | `docker compose logs api`. Normalmente: PFX ausente, senha errada, `Jwt:Key` < 32 chars, ou string do Neon inválida. |
| `The certificate ... could not be found` | `./certs/savio.pfx` não existe. Volte ao passo 2 da seção 3. |
| ESP32 dá *timeout* | Firewall (regra da 443) ou perfil de rede "Pública". |
| ESP32 dá 502 | Container da API fora do ar, ou nginx não resolveu `api`. |
| ESP32 reclama do certificado | Certificado diferente do que o firmware espera. Reexporte o mesmo. |
| Frontend mostra "Dados simulados" | `VITE_USE_MOCKS=true`. Mude e rode `--build web`. |
| `Failed to determine the https port` | Só aparece se `ASPNETCORE_HTTPS_PORT` não for passado. |
| Imagens do ESP32-CAM somem | `docker compose down -v` apagou o volume `savio-uploads`. |
| Build muito lento | Rodando de `/mnt/c`. Copie para `~/savio` (seção 2). |
