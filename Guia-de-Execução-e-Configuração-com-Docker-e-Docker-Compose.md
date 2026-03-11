---

# 🐳 Guia de Execução e Configuração com Docker e Docker Compose

Este documento descreve o processo completo para configurar e executar o ambiente do projeto **Edutrace (pe-estudantes)** utilizando **Docker** e **Docker Compose**. Ele inclui a construção de containers para o frontend (Next.js), backend (NestJS) e banco de dados (PostgreSQL), tambem possui uma opção de execução local sem containers, além das stacks de observabilidade, gerenciamento e proxy reverso.


## 📦 Pré-requisitos

Antes de iniciar, verifique se os seguintes requisitos estão instalados em sua máquina:

- [Docker](https://www.docker.com/products/docker-desktop)
- [Docker Compose](https://docs.docker.com/compose/)
- [Node.js](https://nodejs.org/) **para execução SEM Docker**

## 💻 Requisitos de Hardware

- **Processador** com suporte à virtualização (para Docker)
- **Memória RAM:** 8 GB ou superior
- **Espaço em disco:** 10 GB livres

## 📁 Estrutura de Pastas Esperada

```
/
├── back/
│   ├── Dockerfile
│   └── (código NestJS, Prisma ORM e arquivos relacionados)
│
├── front/
│   ├── Dockerfile
│   ├── docker-entrypoint.sh
│   └── (projeto Next.js e arquivos relacionados)
│
├── .env.example
├── docker-compose.yml                # Ambiente de desenvolvimento (build local)
├── docker-compose-prod.yml           # Ambiente de produção (imagens GHCR)
├── docker-compose-observability.yml  # Stack de observabilidade
├── docker-compose-portainer.yml      # Stack de gerenciamento (Portainer)
└── docker-compose-proxmox.yml        # Stack de proxy reverso (Nginx Proxy Manager)
```


## 🌐 Dockerfile Frontend

Configuração do Dockerfile para imagem do frontend (Next.js):

```dockerfile
# Stage 1: Build the Next.js application
FROM node:24-alpine3.22 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

RUN npm run build

# Stage 2: Production image
FROM node:24-alpine3.22 AS runner

WORKDIR /app

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package*.json ./
RUN npm ci --production

RUN sed -i 's/\r$//' /app/entrypoint.sh && chmod +x /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh

EXPOSE 3000
ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["npm", "start"]
```

O frontend utiliza um docker-entrypoint.sh que injeta a variável `API_URL` em runtime (sem necessidade de rebuild):

```bash
#!/bin/sh
set -e

cat > /app/public/runtime-config.js <<EOF
window.__ENV__ = window.__ENV__ || {};
window.__ENV__.API_URL = "${API_URL}";
EOF

exec "$@"
```

Isso significa que a `API_URL` pode ser alterada apenas recriando o container, sem precisar rebuildar a imagem.

## 🔄 Como alterar a API em RUNTIME

O frontend lê a URL da API em runtime usando a variável `API_URL`, gravada no arquivo `front/public/runtime-config.js` durante o start do container (`front/docker-entrypoint.sh`).

### Alterar API em runtime com Docker (sem rebuild)

1. Edite o `.env` na raiz e altere:

```dotenv
API_URL=http://nova-url-da-api:porta
```

2. Recrie apenas o container do frontend (use o arquivo compose correspondente ao ambiente):

```bash
# Ambiente de desenvolvimento
docker compose --env-file .env.development -f docker-compose-dev.yml up -d --force-recreate next-app

# Ambiente de produção
docker compose --env-file .env.production -f docker-compose-prod.yml up -d --force-recreate next-app
```

3. No navegador, faça um hard refresh (`Ctrl + F5`).

### Alterar API em runtime sem Docker (ambiente local)

No modo `npm run dev`, o frontend usa `NEXT_PUBLIC_API_EDU_TRACE`. Para alterar:

1. Edite `front/.env.local`:

```dotenv
NEXT_PUBLIC_API_EDU_TRACE=http://nova-url-da-api:porta
```

2. Reinicie o frontend local:

```bash
cd front
npm run dev
```

⚠ **Ordem de prioridade da URL no frontend:** `window.__ENV__.API_URL` (runtime Docker) → `NEXT_PUBLIC_API_EDU_TRACE` (fallback).


## 🔙 Dockerfile Backend

Configuração do Dockerfile para imagem do backend (NestJS + Prisma):

```dockerfile
FROM node:24-alpine3.22

WORKDIR /usr/src/api

COPY . .

RUN npm install --quiet --no-optional --no-fund --loglevel=error

RUN npm run build

EXPOSE 3000

# CMD final: gera Prisma Client, aplica migrations e roda app
CMD ["sh", "-c", "npx prisma generate && npx prisma migrate deploy && npm run seed && npm run start:prod"]
```

Ao iniciar, o container automaticamente:
1. Gera o Prisma Client
2. Aplica as migrations pendentes no banco
3. Executa o seed (cria níveis de acesso e fases iniciais)
4. Inicia a API em modo produção


## 🔑 Variáveis de Ambiente

Antes de configurar o Docker Compose, crie um arquivo .env na raiz do projeto. Use o .env.example como modelo:

```bash
# Desenvolvimento
cp .env.development.example .env.development

# Produção
cp .env.production.example .env.production
```

## ✅ Variáveis de Ambiente Necessárias

| Variável                     | Descrição                                                                           | Exemplo                                               |
|------------------------------|-------------------------------------------------------------------------------------|-------------------------------------------------------|
| `PORT_MACHINE_FRONTEND`      | Porta exposta na máquina host para o frontend                                       | `3000`                                                |
| `API_URL`                    | URL da API usada em runtime pelo front (via `runtime-config.js`). Pode ser alterada sem rebuild | `http://localhost:3001`                  |
| `NEXT_PUBLIC_API_EDU_TRACE`  | Fallback legado da URL da API. Manter igual a `API_URL`                             | `http://localhost:3001`                               |
| `PORT_MACHINE_BACKEND`       | Porta exposta na máquina host para o backend                                        | `3001`                                                |
| `DATABASE_URL`               | String de conexão com o PostgreSQL (usada pelo Prisma/NestJS)                       | `postgresql://postgres:postgres@postgres-db:5432/appdb` |
| `NODE_ENV`                   | Ambiente de execução do backend                                                     | `production`                                          |
| `SECRET_KEY`                 | Chave secreta usada para assinar tokens JWT                                         | `supersecret123`                                      |
| `PORT_MACHINE_DB`            | Porta exposta na máquina host para o PostgreSQL                                     | `5432`                                                |
| `POSTGRES_USER`              | Usuário do banco de dados PostgreSQL                                                | `postgres`                                            |
| `POSTGRES_PASSWORD`          | Senha do usuário do banco de dados                                                  | `postgres`                                            |
| `POSTGRES_DB`                | Nome do banco de dados PostgreSQL                                                   | `appdb`                                               |
| `FRONTEND_URL`               | URL do frontend (CORS/redirecionamentos) — **apenas no compose de produção**        | `https://front.edutrace.site`                         |
| `ADMIN_PASSWORD`             | Senha do admin padrão criado pela seed (se definida, cria `admin@edutrace.com`)    | `Admin@123`                                           |

> Em produção, normalmente apenas as portas do frontend e do proxy reverso ficam públicas. O banco de dados deve ficar acessível somente na rede interna.


## ⚙️ Configuração do Docker Compose para Ambiente de Desenvolvimento

No arquivo docker-compose.yml, os três serviços são definidos com **build local** via Dockerfile:

```yaml

services:
  nest-app:
    build:
      context: ./back
    container_name: nest-backend
    ports:
      - "${PORT_MACHINE_BACKEND}:3000"
    environment:
     - PORT=3000
     - DATABASE_URL=${DATABASE_URL}
     - NODE_ENV=${NODE_ENV}
     - SECRET_KEY=${SECRET_KEY}
     - FRONTEND_URL=${FRONTEND_URL}
     - ADMIN_PASSWORD=${ADMIN_PASSWORD}
    networks:
      - app-net
      - proxy-net
    depends_on:
      postgres-db:
        condition: service_healthy
    restart: unless-stopped

  postgres-db:
    image: postgres:15
    container_name: postgres-db
    ports:
      - "${PORT_MACHINE_DB}:5432"
    environment:
     - POSTGRES_USER=${POSTGRES_USER}
     - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
     - POSTGRES_DB=${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - app-net
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  next-app:
    build:
      context: ./front
    container_name: next-frontend
    ports:
      - "${PORT_MACHINE_FRONTEND}:3000"
    environment:
     - PORT=${PORT_MACHINE_FRONTEND}
     - API_URL=${API_URL}
     - NEXT_PUBLIC_API_EDU_TRACE=${NEXT_PUBLIC_API_EDU_TRACE}
    networks:
      - app-net
      - proxy-net
    depends_on:
      - nest-app
    restart: unless-stopped

networks:
  app-net:
    driver: bridge
  proxy-net:
    external: true

volumes:
  pgdata:
```


## ⚙️ Configuração do Docker Compose para Ambiente de Produção

No arquivo docker-compose-prod.yml, os serviços usam **apenas imagens pré-construídas do GHCR** (sem build local) e **sem rede `proxy-net`**:

```yaml
services:
  next-app:
    image: ghcr.io/ifpebj-ti/front-pe-estudantes:latest
    container_name: next-frontend
    ports:
     - "${PORT_MACHINE_FRONTEND}:3000"
    environment:
     - PORT=${PORT_MACHINE_FRONTEND}
     - API_URL=${API_URL}
     - NEXT_PUBLIC_API_EDU_TRACE=${NEXT_PUBLIC_API_EDU_TRACE}
    networks:
     - app-net
    depends_on:
     - nest-app
    restart: unless-stopped

  nest-app:
    image: ghcr.io/ifpebj-ti/back-pe-estudantes:latest
    container_name: nest-backend
    ports:
      - "${PORT_MACHINE_BACKEND}:3000"
    environment:
     - PORT=3000
     - DATABASE_URL=${DATABASE_URL}
     - NODE_ENV=${NODE_ENV}
     - SECRET_KEY=${SECRET_KEY}
     - FRONTEND_URL=${FRONTEND_URL}
     - ADMIN_PASSWORD=${ADMIN_PASSWORD}
    networks:
      - app-net
    depends_on:
      postgres-db:
        condition: service_healthy
    restart: unless-stopped

  postgres-db:
    image: postgres:15
    container_name: postgres-db
    ports:
      - "${PORT_MACHINE_DB}:5432"
    environment:
     - POSTGRES_USER=${POSTGRES_USER}
     - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
     - POSTGRES_DB=${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - app-net
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

networks:
  app-net:
    driver: bridge

volumes:
  pgdata:
```

> **Diferenças em relação ao compose de desenvolvimento:**
> - Usa imagens do GHCR em vez de build local
> - Não inclui a rede `proxy-net` (compatível com proxy reverso externo)
> - Backend recebe a variável `FRONTEND_URL` para configuração de CORS


## ⚙️ Configuração do Docker Compose para Stack de Observabilidade

No arquivo docker-compose-observability.yml, os serviços de monitoramento são definidos:

```yaml
version: "3.8"

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ../prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
    networks:
      - observability-net
    restart: unless-stopped

  loki:
    image: grafana/loki:latest
    container_name: loki
    command: -config.file=/etc/loki/local-config.yaml
    ports:
      - "3100:3100"
    networks:
      - observability-net
    restart: unless-stopped

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - ../prometheus/promtail-config.yml:/etc/promtail/config.yml
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock
    command: -config.file=/etc/promtail/config.yml
    depends_on:
      - loki
    networks:
      - observability-net
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
      - loki
    networks:
      - observability-net
      - management-net
    restart: unless-stopped

volumes:
  grafana_data:

networks:
  observability-net:
    external: true
  management-net:
    external: true
```


## ⚙️ Configuração do Docker Compose para Stack de Gerenciamento

No arquivo docker-compose-portainer.yml, o serviço do Portainer é definido:

```yaml
version: '3.8'

services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "9443:9443"  # Interface web HTTPS
      - "9000:9000"  # Interface web HTTP (opcional)
      - "8000:8000"  # Agente Portainer
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
    networks:
      - proxy-net

networks:
  proxy-net:
    external: true

volumes:
  portainer_data:
```


## ⚙️ Configuração do Docker Compose para Stack do Proxy Reverso (NPM)

No arquivo docker-compose-proxmox.yml, o serviço do Nginx Proxy Manager é definido:

```yaml
version: '3.8'

services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: npm
    restart: unless-stopped
    ports:
      - "80:80"    # Tráfego HTTP público
      - "443:443"  # Tráfego HTTPS público
      - "81:81"    # Interface de administração do NPM
    volumes:
      - npm_data:/data
      - npm_letsencrypt:/etc/letsencrypt
    networks:
      - proxy-net

networks:
  proxy-net:
    external: true

volumes:
  npm_data:
  npm_letsencrypt:
```


## ⚠️ Redes externas necessárias

Antes de subir algumas stacks, crie as redes externas:

```bash
docker network create observability-net
docker network create management-net
docker network create proxy-net
```


## 🚀 Executando o Projeto

### Ambiente de desenvolvimento (com build local)

Subir:
```bash
docker compose --env-file .env -f docker-compose.yml up --build -d
```

Parar:
```bash
docker compose --env-file .env -f docker-compose.yml down
```

### Ambiente de produção (imagens GHCR)

Subir:
```bash
docker compose --env-file .env -f docker-compose-prod.yml up -d
```

Parar:
```bash
docker compose --env-file .env -f docker-compose-prod.yml down
```

### Stack de observabilidade

Subir:
```bash
docker compose -f docker-compose-observability.yml up -d
```

Parar:
```bash
docker compose -f docker-compose-observability.yml down
```

### Stack de gerenciamento (Portainer)

Subir:
```bash
docker compose -f docker-compose-portainer.yml up -d
```

Parar:
```bash
docker compose -f docker-compose-portainer.yml down
```

### Stack de proxy reverso (Nginx Proxy Manager)

Subir:
```bash
docker compose -f docker-compose-proxmox.yml up -d
```

Parar:
```bash
docker compose -f docker-compose-proxmox.yml down
```

⚠️ **Obs.:** Caso deseje rodar o docker-compose-prod.yml — que, ao invés de realizar o build da imagem Docker localmente via Dockerfile, busca as imagens diretamente do GitHub Container Registry (GHCR) — é imprescindível que você realize o login no GHCR antes, pois as imagens podem ser privadas.

Para realizar o login, execute o seguinte comando no terminal:

```bash
echo <SEU_TOKEN> | docker login ghcr.io -u <SEU_USUARIO_GITHUB> --password-stdin
```

Substitua:

* `<SEU_TOKEN>` por um Personal Access Token (PAT), que você pode criar [aqui](https://github.com/settings/tokens) com os escopos `write:packages`, `read:packages` e `repo`
* `<SEU_USUARIO_GITHUB>` pelo seu nome de usuário do GitHub

Se funcionar corretamente, você verá:
```
Login Succeeded
```


### Exemplo com proxy reverso

Se estiver usando o Nginx Proxy Manager (NPM), aponte os domínios:

- `front.edutrace.site` → `localhost:${PORT_MACHINE_FRONTEND}`
- `back.edutrace.site` → `localhost:${PORT_MACHINE_BACKEND}`

## 🧪 Execução Local (sem Docker)

### 1) Backend

```bash
cd back
# PowerShell (Windows)
Copy-Item .env.local .env

# Bash/Linux/macOS
# cp .env.example .env
npm install
npx prisma migrate dev
npm run seed
npm run start:dev
```

O backend ficará em `http://localhost:3001` (ou na porta definida em `PORT`).

### 2) Frontend

Em outro terminal:

```bash
cd front
npm install
npm run dev
```

O frontend ficará em `http://localhost:3000`.

## 🔔 Usuário inicial para login no sistema

Se a variável de ambiente `ADMIN_PASSWORD` estiver definida no `.env.development` ou `.env.production`, a `seed.ts` cria automaticamente um usuário administrador na primeira execução com as seguintes credenciais:

| Campo | Valor |
|---|---|
| **E-mail** | `admin@edutrace.com` |
| **Senha** | valor definido em `ADMIN_PASSWORD` |
| **Nível** | Administrador |

Certifique-se de que o `.env` contém:

```dotenv
ADMIN_PASSWORD=SuaSenhaAqui
```

A seed é executada automaticamente ao subir o container do backend. O usuário só é criado se ainda não existir (operação idempotente).

> ⚠️ Se `ADMIN_PASSWORD` não estiver definida, nenhum usuário administrador é criado pela seed. Nesse caso, será necessário criar e promover um usuário manualmente.


## ☑ Conclusão

Após a conclusão, os serviços estarão disponíveis em:

- 🌐 **Frontend:** `http://localhost:${PORT_MACHINE_FRONTEND}`
- 🧠 **API NestJS:** `http://localhost:${PORT_MACHINE_BACKEND}`
- 🐘 **PostgreSQL:** `localhost:${PORT_MACHINE_DB}` (se porta estiver exposta)
- 📊 **Grafana:** `http://localhost:3000` (stack de observabilidade)
- 🛠 **Portainer:** `https://localhost:9443`
- 🌐 **Nginx Proxy Manager:** `http://localhost:81`

---
