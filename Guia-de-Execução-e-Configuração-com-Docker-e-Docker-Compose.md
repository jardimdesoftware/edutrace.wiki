# Guia de Execução e Configuração com Docker e Docker Compose

Este guia leva do clone do repositório até o EduTrace funcionando, de duas formas: **Caminho A** (tudo em containers, desenvolvimento) e **Caminho B** (back e front na máquina, só o Postgres em container ou nativo). Depois descreve a execução em produção e as stacks auxiliares (observabilidade, Portainer, Nginx Proxy Manager). A lista completa de variáveis está em [Variáveis de Ambiente](Variáveis-de-Ambiente).

## Pré-requisitos

| Item | Versão | Para quê |
|---|---|---|
| Git | qualquer recente | clonar o repositório |
| Docker com Compose v2 | Docker 28 e Compose 2.39 foram testados | Caminho A, e Postgres do Caminho B. O compose usa `!reset` e `condition: service_healthy`, que exigem Compose v2 |
| Node.js 24 e npm 11 | Node 24 (as imagens usam `node:24-alpine3.22`) | só Caminho B. O projeto não declara `engines` nem `.nvmrc` |
| Hardware | 8 GB de RAM e 10 GB livres em disco | build das imagens e `node_modules` |

**Tempos esperados** (medidos em um PC com Windows 11):

- `npm ci` do back: cerca de 8 minutos. `npm ci` do front: cerca de 12 minutos.
- Primeira subida do Caminho A: o build das duas imagens e o seed fazem a API levar **2 a 3 minutos** para abrir a porta.

## Clone

```bash
git clone https://github.com/jardimdesoftware/edutrace.git edutrace
cd edutrace
```

Arquivos de interesse na raiz:

```text
docker-compose-dev.yml            # desenvolvimento, build local das imagens
docker-compose-prod.yml           # produção, imagens do GHCR
docker-compose-observability.yml  # Prometheus, Loki, Promtail, Grafana
docker-compose-portainer.yml      # Portainer
docker-compose-proxmox.yml        # Nginx Proxy Manager
.env.development.example          # modelo do ambiente de desenvolvimento
.env.production.example           # modelo do ambiente de produção
back/.env.local.example           # modelo do back sem Docker
front/.env.local                  # versionado, aponta a API para http://localhost:3001
```

## Caminho A: Docker em desenvolvimento

### 1. Criar o `.env.development`

```bash
cp .env.development.example .env.development
```

Edite o arquivo. Os valores abaixo são **obrigatórios**; sem eles a API não sobe ou o administrador não é criado.

| Variável | O que definir |
|---|---|
| `POSTGRES_PASSWORD` | senha do Postgres. A mesma senha precisa estar dentro de `DATABASE_URL` (a URL de desenvolvimento é literal e não acompanha `POSTGRES_PASSWORD`) |
| `DATABASE_URL` | `postgresql://<usuario>:<senha>@postgres-db:5432/<banco>`, com o host `postgres-db` (nome do serviço no compose) |
| `SECRET_KEY` | `<chave-32+-caracteres>`, diferente do valor de exemplo. A API recusa subir com menos de 32 caracteres ou com o valor de exemplo |
| `ADMIN_EMAIL` | e-mail do administrador inicial |
| `ADMIN_CPF` | CPF **válido** (o `00000000000` do exemplo é recusado), só dígitos |
| `ADMIN_PASSWORD` | `<senha-forte>` com 8 caracteres ou mais e fora da lista de senhas comuns |
| `PORT_MACHINE_FRONTEND` | porta livre do host para o front, por exemplo `3000` |
| `PORT_MACHINE_BACKEND` | porta livre do host para a API, por exemplo `3001` |
| `API_URL` e `NEXT_PUBLIC_API_EDU_TRACE` | `http://localhost:<PORT_MACHINE_BACKEND>` |
| `FRONTEND_URL` | `http://localhost:3000` |

O `docker-compose-dev.yml` publica o front como `${PORT_MACHINE_FRONTEND}:3000` e fixa `PORT=3000` no container, então `PORT_MACHINE_FRONTEND` pode ser qualquer porta livre do host.

SMTP e `GOOGLE_CLIENT_ID` podem ficar com placeholder: a API sobe normalmente, mas recuperação de senha por e-mail e login com Google não funcionam (detalhes em [Variáveis de Ambiente](Variáveis-de-Ambiente)).

### 2. Subir

```bash
docker compose --env-file .env.development -f docker-compose-dev.yml up --build -d
```

Serão criados três containers: `nest-backend` (API), `postgres-db` e `next-frontend`. Não é preciso criar redes externas no desenvolvimento.

A cada subida, a imagem do back executa `npx prisma migrate deploy && npm run seed && npm run start:prod`. As migrations são aplicadas, o seed (idempotente) cria níveis, fases e o administrador inicial, e só então a API abre a porta. Se o seed falhar (por exemplo, `ADMIN_CPF` inválido), a API não inicia.

### 3. Conferir

```bash
docker compose --env-file .env.development -f docker-compose-dev.yml logs -f nest-app
```

Aguarde a mensagem `Nest application successfully started`. Depois:

- Front: `http://localhost:<PORT_MACHINE_FRONTEND>` (por exemplo, `http://localhost:3000`).
- API: `http://localhost:<PORT_MACHINE_BACKEND>`, sem prefixo global. O login é `POST /auth/login` com corpo JSON `{"email": "...", "password": "..."}`; a resposta traz o cookie de sessão `edutrace_session` (HttpOnly), sem token no corpo.
- Swagger: `http://localhost:<PORT_MACHINE_BACKEND>/swagger`, disponível só quando `NODE_ENV` não é `production`.
- Login: use o `ADMIN_EMAIL` e a `ADMIN_PASSWORD` definidos. O administrador nasce com troca de senha obrigatória, então o primeiro acesso pede uma senha nova.

Para parar: `docker compose --env-file .env.development -f docker-compose-dev.yml down` (acrescente `-v` para apagar também o volume `pgdata` com o banco).

### Problemas conhecidos

| Sintoma | Causa | Solução |
|---|---|---|
| `Conflict. The container name "/postgres-db" is already in use` | o compose fixa `container_name` como `nest-backend`, `postgres-db` e `next-frontend`; containers antigos com esses nomes colidem | remova os containers antigos (`docker rm <nome>`) antes do `up` |
| `failed to execute bake` e código de saída 1, embora as imagens tenham sido construídas | falha do build via Bake no Docker Desktop | rode com `COMPOSE_BAKE=false docker compose ... up --build -d` |
| porta 5432 ocupada | `PORT_MACHINE_DB` aponta para uma porta já usada no host | use outra porta em `PORT_MACHINE_DB` |
| conexão recusada logo após o `up` | a API ainda está rodando o seed | aguarde 2 a 3 minutos e acompanhe os logs |
| a API não sobe e o log cita `SECRET_KEY` | menos de 32 caracteres ou valor de exemplo | gere uma chave nova |

## Caminho B: local sem Docker

O back e o front rodam na máquina. O Postgres pode ser nativo ou apenas o serviço do compose:

```bash
docker compose --env-file .env.development -f docker-compose-dev.yml up -d postgres-db
```

### Back

```bash
cp back/.env.local.example back/.env
```

O arquivo precisa se chamar `back/.env`: o Nest (`nest start --env-file .env`, `ConfigModule`) e o Prisma (`prisma.config.ts`) leem apenas esse nome. Edite:

- `DATABASE_URL` com `localhost`, a porta e a senha do seu Postgres.
- `SECRET_KEY` com `<chave-32+-caracteres>`.
- `ADMIN_EMAIL`, `ADMIN_CPF` (válido) e `ADMIN_PASSWORD`. Os valores `CPF_VALIDO_AQUI` e `SUA_SENHA_AQUI` do exemplo são rejeitados pelo seed.
- `PORT=3001`, que já vem no exemplo. O back usa `process.env.PORT ?? 3000` (`back/src/main.ts:19`) e o `front/.env.local`, que é versionado, aponta a API para `http://localhost:3001`. Sem `PORT`, a API sobe em 3000 e o front de desenvolvimento, ao encontrar a 3000 ocupada, cai para 3001 com a API na porta errada.
- `FRONTEND_URL=http://localhost:3000`.

Em seguida, em `back/`:

```bash
npm ci
npx prisma generate
npx prisma migrate deploy
npm run seed
npm run start:dev
```

`npx prisma generate` é obrigatório: o Prisma 7 não gera o client no `postinstall`, e sem ele o `seed` e o `start:dev` falham com `Module '"@prisma/client"' has no exported member 'PrismaClient'`. Use `migrate deploy` (o mesmo comando do Docker e do CI) em vez de `migrate dev`, que é comando de criação de migration. O build inicial do `start:dev` leva cerca de 3 minutos.

### Front

Em `front/`:

```bash
npm ci
npm run dev
```

O front sobe em `http://localhost:3000` e lê `front/.env.local` (`NEXT_PUBLIC_API_EDU_TRACE=http://localhost:3001`). Se a API usar outra porta, altere esse valor ou exporte a variável antes do `npm run dev`.

## Produção

A produção usa `docker-compose-prod.yml`, com imagens publicadas no GHCR (`ghcr.io/jardimdesoftware/edutrace-frontend:latest` e `edutrace-backend:latest`) e sem build local.

```bash
cp .env.production.example .env.production
# preencher com os valores reais do servidor
docker compose -p app --env-file .env.production -f docker-compose-prod.yml pull
docker compose -p app --env-file .env.production -f docker-compose-prod.yml up -d
```

Diferenças em relação ao desenvolvimento:

- O Postgres **não publica porta** no host; só o back e o front falam com ele pela rede `app-net`. `DATABASE_URL` interpola `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB`.
- `NODE_ENV=production`: cookie de sessão `__Host-edutrace_session` com `Secure`, CSP e HSTS ativos e Swagger desligado.
- `API_URL` é a URL HTTPS pública com sufixo `/api`, tratado pelo proxy reverso. `INTERNAL_API_URL` continua sendo `http://nest-app:3000`.
- O back recebe `NODE_OPTIONS=--dns-result-order=ipv4first --no-network-family-autoselection`.
- O HTTPS e o roteamento ficam no **nginx do host**, que encaminha para as portas `PORT_MACHINE_FRONTEND` e `PORT_MACHINE_BACKEND`; não há nginx no compose de produção. A configuração do nginx está em `docs/security/reverse-proxy.md` do repositório.
- O deploy automático (SSH no servidor, `pull` e `up -d` por serviço, healthcheck e rollback) está descrito em [CI-CD-e-Deploy](CI-CD-e-Deploy).

## Observabilidade

`docker-compose-observability.yml` define Prometheus (`127.0.0.1:9090`), Loki (`127.0.0.1:3100`), Promtail e Grafana (`127.0.0.1:3000`), todos com `read_only` e `no-new-privileges`. Pontos a conhecer antes de subir:

- Os arquivos de configuração são montados de `../prometheus/prometheus.yml` e `../prometheus/promtail-config.yml`, ou seja, de uma pasta **fora do repositório**, ao lado dele. Sem esses arquivos o Prometheus e o Promtail não iniciam.
- As redes `observability-net` e `management-net` são externas e precisam existir (`docker network create observability-net` e `docker network create management-net`).
- `GF_SECURITY_ADMIN_PASSWORD` é obrigatória: o compose recusa subir sem ela.
- O Grafana publica a porta 3000 em `127.0.0.1`, a mesma do front no Caminho A; as duas stacks não sobem ao mesmo tempo na mesma máquina.
- O Promtail monta `/var/run/docker.sock`.

```bash
GF_SECURITY_ADMIN_PASSWORD=<senha-forte> docker compose -f docker-compose-observability.yml up -d
```

Esta seção foi conferida contra os arquivos de compose, sem subir a stack.

## Portainer

`docker-compose-portainer.yml` sobe o `portainer/portainer-ce:latest` (imagem sem versão fixada) nas portas 9443, 9000 e 8000, com `/var/run/docker.sock` montado. Usa a rede externa `proxy-net`, que precisa existir (`docker network create proxy-net`).

```bash
docker compose -f docker-compose-portainer.yml up -d
```

## Nginx Proxy Manager (Proxmox)

`docker-compose-proxmox.yml` sobe o `jc21/nginx-proxy-manager:latest` (imagem sem versão fixada) nas portas 80, 443 e 81 (painel), com volumes para dados e certificados Let's Encrypt, na rede externa `proxy-net`. O container não usa `read_only`, porque a imagem não inicia com o sistema de arquivos somente leitura.

```bash
docker compose -f docker-compose-proxmox.yml up -d
```

O deploy de produção do EduTrace não passa por esta stack nem pelo Portainer: usa SSH no host e o nginx do próprio host (ver [CI-CD-e-Deploy](CI-CD-e-Deploy)).

## Testes de carga

Os testes de carga (k6) ficam em `k6/`, com instruções em `k6/README.md` e variáveis em `k6/.env` (seção correspondente de [Variáveis de Ambiente](Variáveis-de-Ambiente)). Os relatórios de execução estão em `evidencias/`. O planejamento está no [Plano de Testes](Plano-de-Testes).

## Variáveis obrigatórias, em resumo

| Variável | Onde | Observação |
|---|---|---|
| `DATABASE_URL` | back | host `postgres-db` no compose, `localhost` fora dele |
| `SECRET_KEY` | back | 32+ caracteres, diferente do exemplo |
| `ADMIN_EMAIL`, `ADMIN_CPF`, `ADMIN_PASSWORD` | back (seed) | CPF válido; sem elas o seed falha e a API não sobe |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | compose | usadas pelo container do Postgres |
| `PORT_MACHINE_BACKEND`, `PORT_MACHINE_FRONTEND` | compose | portas do host; o container do front escuta sempre na 3000 |
| `API_URL`, `INTERNAL_API_URL` | front | URL pública e URL interna da API |

Tabelas completas, com momento de leitura e arquivo que lê cada variável, em [Variáveis de Ambiente](Variáveis-de-Ambiente).
