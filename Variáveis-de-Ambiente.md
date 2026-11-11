# Variáveis de Ambiente

Referência das variáveis de ambiente do EduTrace, organizada por arquivo. Para o passo a passo de subida, veja o [Guia de Execução e Configuração com Docker e Docker Compose](Guia-de-Execução-e-Configuração-com-Docker-e-Docker-Compose). Os valores abaixo são **placeholders**: nunca versione segredos reais.

**Legenda.** Obrigatória: "sim" significa que a aplicação falha sem a variável; "não" significa que há default ou que apenas uma função se desliga; "condicional" depende de outra variável. Momento: **build** é gravado na imagem ou no bundle; **runtime** é lido na subida ou durante a execução; **compose** é interpolado pelo Docker Compose a partir do `--env-file`.

## Quais arquivos existem

| Arquivo | Uso | Versionado |
|---|---|---|
| `.env.development` | Docker em desenvolvimento (`docker-compose-dev.yml`). Criado a partir de `.env.development.example` | não |
| `.env.production` | produção (`docker-compose-prod.yml`). Criado a partir de `.env.production.example` e mantido no servidor | não |
| `back/.env` | back sem Docker. Criado a partir de `back/.env.local.example` | não |
| `front/.env.local` | front sem Docker (`npm run dev`) | sim, sem segredos |
| `k6/.env` | testes de carga. Criado a partir de `k6/.env.example` | não |

O Docker não lê `back/.env`: o `back/.dockerignore` exclui `.env*`, então o container do back recebe apenas as variáveis listadas em `environment:` do compose.

## `.env.development`

Lido pelo Compose (`--env-file .env.development`) e repassado aos containers pela lista `environment:` do `docker-compose-dev.yml`.

| Nome | Obrigatória | Momento | Lida por | Descrição | Exemplo |
|---|---|---|---|---|---|
| `PORT_MACHINE_BACKEND` | sim | compose | `docker-compose-dev.yml` | porta do host publicada para a API | `3001` |
| `PORT_MACHINE_FRONTEND` | sim | compose | `docker-compose-dev.yml` | porta do host publicada para o front; o container escuta na 3000 (`PORT=3000` fixo no compose) | `3000` |
| `PORT_MACHINE_DB` | sim | compose | `docker-compose-dev.yml` | porta do host publicada para o Postgres | `5432` |
| `POSTGRES_USER` | sim | compose | `docker-compose-dev.yml` | usuário do container `postgres:15` | `postgres` |
| `POSTGRES_PASSWORD` | sim | compose | `docker-compose-dev.yml` | senha do Postgres | `<senha-forte>` |
| `POSTGRES_DB` | sim | compose | `docker-compose-dev.yml` | nome do banco criado na inicialização | `appdb` |
| `DATABASE_URL` | sim | runtime | `back/src/database/prisma.service.ts`, `back/prisma/seed.ts`, `back/prisma.config.ts` | conexão do Nest, do seed e das migrations; literal, não acompanha `POSTGRES_*` | `postgresql://postgres:<senha-forte>@postgres-db:5432/appdb` |
| `NODE_ENV` | não | runtime | `back/src/main.ts`, `back/src/common/session-cookie.ts`, `back/src/common/setup-swagger.ts` | `production` liga o cookie `__Host-` com `Secure`, a CSP do back e desliga o Swagger | `development` |
| `SECRET_KEY` | sim | runtime | `back/src/main.ts`, `back/src/common/validate-secret-key.ts`, `back/src/auth/constants/constants.ts` | segredo que assina o JWT de sessão | `<chave-32+-caracteres>` |
| `FRONTEND_URL` | não na subida | runtime | `back/src/common/cors-options.ts`, `back/src/auth/activation-token.ts` | origens liberadas no CORS, separadas por vírgula; a primeira é a base do link de definição de senha | `http://localhost:3000` |
| `ADMIN_EMAIL` | condicional | runtime | `back/src/users/initial-admin.ts`, `back/prisma/seed.ts` | e-mail do administrador inicial | `<email-do-admin>` |
| `ADMIN_CPF` | condicional | runtime | `back/src/users/initial-admin.ts` | CPF válido do administrador inicial, só dígitos | `<cpf-valido>` |
| `ADMIN_PASSWORD` | não | runtime | `back/prisma/seed.ts` | senha do administrador inicial; sem ela o seed não cria o administrador | `<senha-forte>` |
| `SMTP_HOST` | não | runtime | `back/src/mail/mail.service.ts` | servidor SMTP | `smtp.exemplo.com` |
| `SMTP_PORT` | não | runtime | `back/src/mail/mail.service.ts` | porta do SMTP; 465 ativa TLS implícito | `587` |
| `SMTP_USER` | não | runtime | `back/src/mail/mail.service.ts` | usuário do SMTP | `<usuario-smtp>` |
| `SMTP_PASS` | não | runtime | `back/src/mail/mail.service.ts` | senha do SMTP | `<senha-smtp>` |
| `MAIL_FROM` | não | runtime | `back/src/mail/mail.service.ts` | remetente dos e-mails | `EduTrace <no-reply@exemplo.com>` |
| `GOOGLE_CLIENT_ID` | não | runtime | `back/src/auth/auth.service.ts` | Client ID OAuth 2.0 do login com Google; vazio desliga o login | `<id>.apps.googleusercontent.com` |
| `API_URL` | não | runtime | `front/src/proxy.ts`, `front/src/utils/runtimeApiUrl.ts`, `front/docker-entrypoint.sh` | URL pública da API usada pelo navegador e pela CSP | `http://localhost:3001` |
| `INTERNAL_API_URL` | não | runtime | `front/src/proxy.ts` | URL da API na rede do compose, usada pelo middleware do Next | `http://nest-app:3000` |
| `NEXT_PUBLIC_API_EDU_TRACE` | não | build e runtime | `front/src/utils/runtimeApiUrl.ts`, `front/src/proxy.ts` | fallback legado de `API_URL` | `http://localhost:3001` |
| `CLARITY_PROJECT_ID` | não | runtime | `front/src/components/MicrosoftClarity.tsx`, `front/docker-entrypoint.sh` | ID do Microsoft Clarity; `off` desliga | `off` |

## `.env.production`

Mesmo conjunto de nomes, lido por `docker-compose-prod.yml`. Diferenças em relação ao desenvolvimento:

| Assunto | Desenvolvimento | Produção |
|---|---|---|
| `NODE_ENV` | `development` | `production` |
| `PORT_MACHINE_DB` | presente, o banco fica publicado no host | ausente, o Postgres não publica porta |
| `DATABASE_URL` | literal | interpola `${POSTGRES_USER}`, `${POSTGRES_PASSWORD}` e `${POSTGRES_DB}` do próprio arquivo |
| `FRONTEND_URL` | `http://localhost:3000` (lista por vírgula aceita) | origem pública única em HTTPS |
| `API_URL` e `NEXT_PUBLIC_API_EDU_TRACE` | `http://localhost:3001`, sem `/api` | URL HTTPS pública com sufixo `/api`, tratado pelo proxy reverso |
| `CLARITY_PROJECT_ID` | `off` | vazio (usa o ID padrão do código) |
| `GOOGLE_CLIENT_ID` | valor de exemplo | Client ID Web de produção |
| Container do back | `PORT=3000` | `PORT=3000` e `NODE_OPTIONS=--dns-result-order=ipv4first --no-network-family-autoselection` |

O workflow de deploy usa `--env-file .env.production` no servidor, mas **não cria** esse arquivo: ele precisa existir em `/opt/edutrace/app` (ver [CI-CD-e-Deploy](CI-CD-e-Deploy)).

## `back/.env`

Lido pelo Nest (`nest start --env-file .env`, `ConfigModule.forRoot` sem `envFilePath`) e pelo Prisma (`prisma.config.ts` usa `dotenv/config`). Nenhum código lê `back/.env.local.example`: o modelo precisa ser copiado para `back/.env`.

| Nome | Obrigatória | Momento | Lida por | Descrição | Exemplo |
|---|---|---|---|---|---|
| `DATABASE_URL` | sim | runtime | `prisma.service.ts`, `seed.ts`, `prisma.config.ts` | conexão com o Postgres da máquina | `postgresql://postgres:<senha-forte>@localhost:5432/appdb` |
| `SECRET_KEY` | sim | runtime | `main.ts`, `validate-secret-key.ts` | segredo do JWT | `<chave-32+-caracteres>` |
| `PORT` | não, default `3000` | runtime | `back/src/main.ts:19` | porta da API; o `back/.env.local.example` já traz `3001`, que casa com `front/.env.local` | `3001` |
| `FRONTEND_URL` | não na subida | runtime | `cors-options.ts`, `activation-token.ts` | origem do front local | `http://localhost:3000` |
| `ADMIN_EMAIL`, `ADMIN_CPF`, `ADMIN_PASSWORD` | condicional | runtime | `initial-admin.ts`, `seed.ts` | administrador inicial (ver regras abaixo) | `<email-do-admin>`, `<cpf-valido>`, `<senha-forte>` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` | não | runtime | `mail.service.ts` | envio de e-mail | ver tabela acima |
| `NAPNE_EMAIL`, `NAPNE_CPF`, `NAPNE_PASSWORD` | não | runtime | `seed.ts`, `initial-admin.ts` | conta NAPNE de teste (usada pelo k6); só criada se `NAPNE_PASSWORD` existir | `<email-napne>`, `<cpf-valido>`, `<senha-forte>` |
| `API_RATE_LIMIT` | não, default `300` | runtime | `back/src/app.module.ts` | requisições por usuário na janela global | `300` |
| `API_RATE_LIMIT_TTL_MS` | não, default `60000` | runtime | `back/src/app.module.ts` | janela do limite global, em ms | `60000` |
| `AUTH_RATE_LIMIT` | não, default `8` | runtime | `back/src/auth/constants/constants.ts` | limite por minuto das rotas de autenticação | `8` |
| `AUTH_RATE_LIMIT_TTL_MS` | não, default `60000` | runtime | `back/src/auth/constants/constants.ts` | janela do limite de autenticação, em ms | `60000` |
| `USER_CREATE_RATE_LIMIT` | não, default `60` | runtime | `back/src/users/users.throttle.ts` | cadastros de usuário por sessão na janela | `60` |
| `USER_CREATE_RATE_LIMIT_TTL_MS` | não, default `3600000` | runtime | `back/src/users/users.throttle.ts` | janela do limite de cadastro, em ms | `3600000` |

`NODE_ENV` não faz parte do modelo do back; ausente, equivale a não produção.

## `front/.env.local`

Versionado e sem segredos. O Next o carrega sozinho em `npm run dev`.

| Nome | Obrigatória | Momento | Lida por | Descrição | Exemplo |
|---|---|---|---|---|---|
| `NEXT_PUBLIC_API_EDU_TRACE` | não, default vazio | build (incorporada ao bundle `NEXT_PUBLIC_*`) e servidor | `front/src/utils/runtimeApiUrl.ts`, `front/src/proxy.ts` | URL da API no desenvolvimento local; o valor versionado é `http://localhost:3001` | `http://localhost:3001` |

Variáveis de build da imagem do front: `APP_VERSION` (build-arg, gravada como `NEXT_PUBLIC_APP_VERSION`) é a versão exibida na tela de login e vira `local` quando ausente. O `front/Dockerfile` não declara `ARG` para `NEXT_PUBLIC_API_EDU_TRACE`; em Docker, a URL da API chega ao navegador por `API_URL`, escrita em `runtime-config.js` pelo entrypoint no start do container.

## `k6/.env`

O k6 não carrega o arquivo sozinho: exporte as variáveis no shell antes de executar; o k6 as lê de `__ENV` sem precisar de `-e`. Para a senha, use `read -rs ADMIN_PASSWORD && export ADMIN_PASSWORD`, que não deixa a senha no comando nem no histórico.

| Nome | Obrigatória | Momento | Lida por | Descrição | Exemplo |
|---|---|---|---|---|---|
| `BASE_URL` | sim | runtime | `k6/tests/**` | URL base da API | `http://localhost:3001` |
| `ADMIN_EMAIL` | sim | runtime | `k6/tests/**` | e-mail do administrador de teste | `<email-do-admin>` |
| `ADMIN_PASSWORD` | sim | runtime | `k6/tests/**` | senha do administrador de teste | `<senha-forte>` |
| `NAPNE_EMAIL` | sim | runtime | `k6/tests/**` | e-mail da conta NAPNE de teste | `<email-napne>` |
| `NAPNE_PASSWORD` | sim | runtime | `k6/tests/**` | senha da conta NAPNE de teste | `<senha-forte>` |
| `TEST_STUDENT_EMAIL` | sim | runtime | `k6/tests/**` | e-mail de um estudante existente, para os GETs | `<email-estudante>` |
| `UNKNOWN_EMAIL` | não | runtime | `k6/tests/endpoints/auth.test.js` | e-mail inexistente para testar login | `<email-inexistente>` |
| `SUMMARY_PATH` | não | runtime | `k6/tests/load/production-public.test.js` | caminho do resumo JSON | `k6-edutrace-summary.json` |

`USER_EMAIL` e `USER_PASSWORD` aparecem em `k6/.env.example`, mas nenhum script k6 as lê.

## `DATABASE_URL`

- **Dentro do compose**, o host é `postgres-db`, nome do serviço na rede `app-net`. `localhost` dentro do container do back aponta para o próprio back e não funciona.
- **Fora do Docker**, o host é `localhost` e a porta é a do Postgres da máquina (ou a `PORT_MACHINE_DB` do compose, se só o banco estiver em container).
- **Desenvolvimento:** a URL é literal. Trocar `POSTGRES_PASSWORD` sem trocar a senha em `DATABASE_URL` impede o back de conectar.
- **Produção:** a URL interpola `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB`, o que depende de o Compose resolver a interpolação dentro do `--env-file`.

## `API_URL`, `INTERNAL_API_URL` e `NEXT_PUBLIC_API_EDU_TRACE`

| Variável | Quem usa | Lado | Momento | Função |
|---|---|---|---|---|
| `INTERNAL_API_URL` | `front/src/proxy.ts` | servidor Next (middleware), dentro do container do front | runtime | valida a sessão chamando `${INTERNAL_API_URL}/auth/profile` pela rede do compose (`http://nest-app:3000`). `localhost` aqui seria o próprio front |
| `API_URL` | `proxy.ts` (CSP `connect-src`), `runtimeApiUrl.ts` via `window.__ENV__`, escrita por `docker-entrypoint.sh` | servidor e navegador | runtime | URL pública que o navegador usa para chamar a API |
| `NEXT_PUBLIC_API_EDU_TRACE` | `runtimeApiUrl.ts`, `proxy.ts` | navegador (se `window.__ENV__` faltar) e servidor | build | fallback legado |

Precedência no servidor: `INTERNAL_API_URL`, depois `API_URL`, depois `NEXT_PUBLIC_API_EDU_TRACE`. No navegador: `window.__ENV__.API_URL`, depois `NEXT_PUBLIC_API_EDU_TRACE`, depois string vazia. Se as três estiverem vazias, a checagem de sessão do middleware fica `unavailable`.

## `CLARITY_PROJECT_ID`

ID do projeto Microsoft Clarity, gravado em `runtime-config.js` pelo entrypoint do front. Vazio usa o ID padrão do código; `off` desliga o script. Use `off` em desenvolvimento para que sessões locais não poluam os dados de produção.

## Regras da `SECRET_KEY`

A API valida a chave na subida (`back/src/common/validate-secret-key.ts`) e **não inicia** se:

- a variável estiver ausente;
- tiver menos de 32 caracteres;
- for um dos valores de exemplo bloqueados.

Gere uma chave aleatória, por exemplo com `openssl rand -hex 32` (64 caracteres), e nunca reutilize a de outro ambiente.

## Administrador inicial

O seed só cria o administrador se `ADMIN_PASSWORD` estiver definida e o banco não tiver nenhum administrador. Nesse caso, `ADMIN_EMAIL` (válido), `ADMIN_CPF` (válido; sequências repetidas como `00000000000` são recusadas) e `ADMIN_PASSWORD` (8 caracteres ou mais, fora da lista de senhas comuns) passam a ser obrigatórias. Se alguma falhar, o seed aborta e, no Docker, a API não inicia (o `CMD` encadeia `migrate deploy && seed && start:prod`). O administrador é criado com troca de senha obrigatória no primeiro acesso.

## Sem SMTP e sem `GOOGLE_CLIENT_ID`

- **SMTP** (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`): a API sobe normalmente; o erro aparece somente ao enviar e-mail (recuperação de senha, links de definição de senha e avisos).
- **`GOOGLE_CLIENT_ID`**: vazio desliga o login com Google; o front recebe esse estado pela API.

## Limites de requisição (rate limit)

Todos são lidos pelo back, têm default e **não** constam na lista `environment:` dos composes.

| Variável | Default | Escopo |
|---|---|---|
| `API_RATE_LIMIT` e `API_RATE_LIMIT_TTL_MS` | 300 por 60000 ms | global, por usuário autenticado (ou por IP sem sessão) |
| `AUTH_RATE_LIMIT` e `AUTH_RATE_LIMIT_TTL_MS` | 8 por 60000 ms | rotas de autenticação |
| `USER_CREATE_RATE_LIMIT` e `USER_CREATE_RATE_LIMIT_TTL_MS` | 60 por 3600000 ms | cadastro de usuários, por sessão |

**Efeito no Docker:** o compose só repassa ao container do back as variáveis da sua lista `environment:` (`PORT`, `DATABASE_URL`, `NODE_ENV`, `SECRET_KEY`, `FRONTEND_URL`, `ADMIN_*`, `SMTP_*`, `MAIL_FROM`, `GOOGLE_CLIENT_ID`, e `NODE_OPTIONS` em produção). Definir `API_RATE_LIMIT*`, `AUTH_RATE_LIMIT*`, `USER_CREATE_RATE_LIMIT*` ou `NAPNE_*` no `.env.development` ou `.env.production` **não tem efeito** no container, porque o `.env` não é lido pelo container e esses nomes não estão na lista. O mesmo vale para `NAPNE_*`: no Docker o seed nunca cria a conta NAPNE de teste. Para usá-las, acrescente-as à seção `environment:` do serviço `nest-app` no compose, ou defina-as em `back/.env` no Caminho B.

## `GF_SECURITY_ADMIN_PASSWORD` (observabilidade)

Lida por `docker-compose-observability.yml` (`${GF_SECURITY_ADMIN_PASSWORD:?defina ...}`) e usada como senha do administrador do Grafana. É obrigatória: o compose recusa subir sem ela. Não consta em nenhum arquivo `.example`; informe em um arquivo de env não versionado, passado com `--env-file`:

```bash
# arquivo grafana.env (fora do repositório, não versionado) com a linha:
#   GF_SECURITY_ADMIN_PASSWORD=<senha-forte>
docker compose --env-file grafana.env -f docker-compose-observability.yml up -d
```
