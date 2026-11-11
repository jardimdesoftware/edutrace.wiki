## 1. Introdução

### 1.1 Objetivo

Descrever a arquitetura atual do EduTrace: tecnologias, módulos, fluxos de autenticação e autorização, implantação e testes, como estão implementados no repositório. O documento serve de base para manutenção e novas funcionalidades.

Documentos relacionados: [Documento de Modelagem de Dados](Documento-de-Modelagem-de-Dados), [Perfis e Permissões](Perfis-e-Permissões), [CI/CD e Deploy](CI-CD-e-Deploy) e [Variáveis de Ambiente](Variáveis-de-Ambiente).

### 1.2 Visão Geral

O sistema centraliza as informações de estudantes com necessidades educacionais específicas em uma única plataforma, reduz o risco de vazamento de dados sensíveis e apoia o acompanhamento pedagógico e de saúde.

A solução tem três processos: a aplicação web (Next.js), a API (NestJS) e o banco de dados (PostgreSQL). O navegador nunca fala com o banco: toda leitura e escrita passa pela API, que aplica autenticação, autorização por nível e validação de entrada.

### 1.3 Diagrama de componentes

```mermaid
flowchart LR
  Nav["Navegador"]
  subgraph App["Aplicação EduTrace"]
    Next["Next.js 16<br/>páginas e proxy.ts"]
    Nest["NestJS 11<br/>API REST"]
    PG[("PostgreSQL 15")]
  end
  SMTP["Servidor SMTP"]
  Google["Google<br/>login e tokeninfo"]
  HIBP["Pwned Passwords<br/>senhas vazadas"]
  Clarity["Microsoft Clarity"]

  Nav -->|"páginas HTML e JS"| Next
  Nav -->|"JSON com cookie de sessão"| Nest
  Next -->|"GET /auth/profile<br/>valida a sessão"| Nest
  Nest -->|"Prisma 7"| PG
  Nest -->|"e-mails"| SMTP
  Nest -->|"valida a credencial"| Google
  Nest -->|"k-anonimato"| HIBP
  Nav -->|"botão de login"| Google
  Nav -->|"telemetria de uso"| Clarity
```

O `proxy.ts` do Next.js decide, antes de renderizar uma página, se o usuário tem sessão e perfil para acessá-la. A API é quem guarda o segredo do JWT e quem aplica a autorização efetiva.

## 2. Estrutura do Repositório

```
/
├── back/                    API NestJS + Prisma
│   ├── prisma/              schema.prisma, migrations e seed.ts
│   ├── src/<módulo>/        controller, service, module e dto de cada módulo
│   └── test/<módulo>/       testes Jest espelhando a estrutura de src
├── front/                   Aplicação Next.js (App Router em src/app)
│   ├── src/utils/           lógica pura testável (pageAccess.ts, papeis.ts)
│   └── test/                resolvedor do alias @/ para o node --test
├── k6/                      Testes de performance e capacidade da API
├── .zap/                    Regras do OWASP ZAP baseline (rules.tsv)
├── docs/security/           Notas de proxy reverso e evidências de varredura
├── .github/                 Workflows, scripts de release, dependabot e templates
├── evidencias/              Saídas das execuções de k6 em produção
├── images/ e pdfs/          Diagramas e formulários de referência
└── docker-compose-*.yml     dev, prod, observability, portainer e proxmox
```

## 3. Stack e Versões

| Camada | Tecnologia | Versão |
| --- | --- | --- |
| Runtime | Node.js em imagem Alpine | 24 (`node:24-alpine3.22`), npm 12.2.0 |
| Back-end | NestJS | 11.2.8 |
| ORM | Prisma (`prisma`, `@prisma/client`, `@prisma/adapter-pg`) | 7.10.1 |
| Linguagem do back | TypeScript | 6.0.3 |
| Banco de dados | PostgreSQL | 15 (compose de dev e prod) |
| Front-end | Next.js (App Router) | 16.4.3 |
| UI | React | 19.3.1 |
| Linguagem do front | TypeScript | 5.9.3 |
| Estilo | Tailwind CSS e GovBR-DS | Tailwind 4 |
| Testes do back | Jest | 30 |
| Testes do front | `node --test` | nativo do Node |
| Carga | k6 (`grafana/k6`) | 1.8.2 |
| Cabeçalhos HTTP | Helmet | 8.3.0 |

Nem `back/package.json` nem `front/package.json` declaram `engines`: a versão do Node vem da imagem Docker (e do `NODE_VERSION` do CI, também 24). Pacotes relevantes do back: `@nestjs/throttler` 6.7.1, `@nestjs/swagger` 11.4.7 e `@nestjs/schedule` 6.1.x (a série 12 é ESM e não roda no Jest do projeto). No front: `jspdf` e `jspdf-autotable` para PDF, `sweetalert2` para alertas e os pacotes `@govbr-ds/*`.

## 4. Back-end

### 4.1 Organização

O back-end usa NestJS organizado em módulos. Cada módulo agrupa controller, service, module e DTOs, e o framework resolve as dependências por injeção. Camadas:

- **Controller:** recebe a requisição, declara o acesso (`@AllowLevels`, `@AllowAnyLevel` ou `@Public`) e delega ao service.
- **Service:** concentra a regra de negócio e o acesso ao banco pelo `PrismaService`.
- **DTO:** define o formato de entrada com `class-validator` e `class-transformer`.

O `ValidationPipe` global (`back/src/common/validation-pipe.ts`) usa `transform: true`, `whitelist: true` e `forbidNonWhitelisted: true`: campos fora do DTO geram 400. A API não usa prefixo global; as rotas ficam na raiz (em produção o proxy reverso as expõe em `/api`).

A ordem do bootstrap em `back/src/main.ts` é: `trust proxy` = 1, cabeçalhos de segurança (Helmet, `Cache-Control: no-store`), CORS restrito às origens de `FRONTEND_URL`, `cookie-parser`, proteção CSRF, `ValidationPipe` e Swagger. O Swagger fica em `/swagger` e **só é registrado fora de produção**. A API recusa subir se `SECRET_KEY` for ausente, tiver menos de 32 caracteres ou for o valor de exemplo.

### 4.2 Módulos de `back/src`

| Módulo | Rota base | Propósito |
| --- | --- | --- |
| `auth` | `/auth` | Login com senha e com Google, vínculo da Conta Google, recuperação e ativação de conta, perfil, alteração dos próprios dados, conclusão de cadastro e logout. Contém o `AuthGuard`, os decorators de acesso e a verificação de senhas comuns ou vazadas. |
| `users` | `/users` | Cadastro, edição de papéis, exclusão com carência e restauração de contas. Contém a tarefa diária de purga. |
| `students` | `/students` | Listagem e ficha do estudante, responsável pedagógico, matrícula e curso, estatísticas e fila de atendimento do AEE (assumir, encerrar, reabrir). |
| `screenings` | `/screenings` | Triagem do estudante. |
| `anamnesis` | `/anamnesis` | Anamnese do estudante. |
| `case-studies` | `/case-studies` | Estudo de caso, um por estudante. |
| `aee-plans` | `/aee-plans` | Plano de Atendimento Educacional Especializado (PAEE), um por estudante e semestre. |
| `pei-entries` | `/pei-entries` | PEI, uma linha por estudante, semestre e disciplina. |
| `comments` | `/comments` | Anotações multiprofissionais e relatos de conselho de classe, com histórico de edições. |
| `form-revisions` | `/form-revisions` | Consulta ao histórico de versões dos formulários. |
| `aee-referrals` | `/aee-referrals` | Encaminhamento do estudante a um Professor do AEE e avisos de encaminhamento. |
| `reports` | `/reports` | Dados consolidados das fichas do estudante e do profissional que gera o relatório; o PDF é montado no front. |
| `sessions` | interno | Serviço da tabela `Session`: criar, buscar sessão ativa, revogar, conceder reautenticação e registrar uso. |
| `mail` | interno | Envio de e-mails: link de ativação, código de recuperação, aviso de bloqueio de conta e aviso de vínculo Google. |
| `database` | interno | `PrismaService`, conexão com o PostgreSQL pelo adaptador `pg`. |
| `common` | interno | CORS, CSRF, cabeçalhos de segurança, cookie de sessão, máscara e validador de CPF, validação de id e de texto, validação da chave secreta, `UserThrottlerGuard` e Swagger. |

Fora dos módulos, `back/src/constants.ts` concentra os níveis (`LEVELS`), os grupos de leitores de cada ficha, os limites de negócio e as constantes de paginação. Os módulos `plans-education`, `levels` e `phases` que existiam em versões anteriores foram removidos.

### 4.3 Autenticação e sessão

- **Login por senha** (`POST /auth/login`): confere a senha com bcrypt. Cinco falhas seguidas bloqueiam a conta por 15 minutos, dobrando a cada novo bloqueio até 60 minutos, com e-mail de aviso.
- **JWT de 1 hora** assinado com `SECRET_KEY`. As claims são `sub`, `email`, `name`, `must_change_password`, `must_complete_registration` e `jti`. **Os papéis não vão no token:** o `AuthGuard` os lê do banco a cada requisição, então uma troca de papel vale na hora.
- **Cookie HttpOnly.** O token viaja em cookie `HttpOnly`, `SameSite=Lax`, `Path=/` e sem `Max-Age` (a validade real é o `exp` do JWT). Em produção o nome é `__Host-edutrace_session` (com `Secure` e sem `Domain`); fora dela, `edutrace_session`. O guard aceita também `Authorization: Bearer`.
- **Tabela `Session`.** O `jti` do token corresponde a uma linha. A cada requisição o guard exige a sessão com `revoked_at` nulo e pertencente ao usuário do token. O login revoga as sessões anteriores (**uma sessão ativa por conta**). O logout, a redefinição de senha, a ativação de conta, a troca de papéis e a exclusão marcada também revogam. `last_used_at` é atualizado no máximo uma vez por minuto. Exclusões de conta exigem reautenticação por senha, que abre uma janela de 10 minutos em `reauth_until`.
- **CSRF** (`back/src/common/csrf-protection.ts`): métodos que alteram estado respondem 403 se o cabeçalho `Sec-Fetch-Site` for `cross-site`, ou se há cookie de sessão sem o cabeçalho `X-Requested-With: XMLHttpRequest`.
- **Login com Google.** `GET /auth/google/config` informa o `clientId` configurado em `GOOGLE_CLIENT_ID` (vazio desliga o login Google). `POST /auth/google` valida a credencial no endpoint `tokeninfo` do Google. A conta Google institucional (`hd` e e-mail em `ifpe.edu.br`) vincula no primeiro login; contas `@discente.ifpe.edu.br` criam o estudante automaticamente, já vinculado. Sem domínio institucional, o vínculo exige a senha atual. Conta criada pelo Google fica com `must_complete_registration` até informar CPF e senha.
- **Duas contas por CPF.** O mesmo CPF pode ter uma conta de discente (e-mail `@discente.ifpe.edu.br`, só papel Estudante/Família) e uma profissional. A unicidade é do par CPF e tipo de conta (índice `User_cpf_account_type_key`).
- **Senhas.** Mínimo de 8 caracteres. São recusadas senhas da lista de senhas comuns (sem diferenciar maiúsculas) e senhas que constam em vazamentos, consultadas no Pwned Passwords por k-anonimato (OWASP ASVS 5.0, requisitos de senha).
- **Ativação e recuperação.** Contas criadas por administrador ou NAPNE nascem sem senha conhecida e recebem link de ativação (token de 32 bytes, 24 horas). A recuperação usa código de 6 dígitos com hash, validade de 15 minutos e no máximo 5 tentativas.
- **Limite de requisições** (`@nestjs/throttler`): **300 por minuto** por usuário (por IP quando não há sessão) e **8 por minuto** nas rotas de autenticação. `POST /users` e `POST /pei-entries` têm limite próprio de 60 por hora. Os valores podem ser substituídos por variáveis de ambiente (ver [Variáveis de Ambiente](Variáveis-de-Ambiente)).

### 4.4 Sequência do login

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuário
  participant N as Navegador
  participant X as Next.js proxy.ts
  participant A as API NestJS
  participant D as PostgreSQL

  U->>N: informa e-mail e senha
  N->>A: POST /auth/login com X-Requested-With
  A->>D: busca o usuário e confere bloqueio
  A->>A: confere a senha com bcrypt
  A->>D: revoga as sessões anteriores
  A->>D: cria a linha de Session com novo jti
  A->>A: assina o JWT de 1 hora com o jti
  A-->>N: 200 e Set-Cookie HttpOnly
  N->>X: GET /home com o cookie
  X->>A: GET /auth/profile com o cookie
  A->>D: busca a Session por jti sem revogação
  D-->>A: sessão e usuário com roles
  A-->>X: perfil com roles
  X->>X: pageAccess confere o perfil na página
  X-->>N: página renderizada ou redirecionamento para /home
```

### 4.5 Autorização por allowlist

A autorização é **negada por padrão** e declarada rota a rota:

- `AuthGuard` e `UserThrottlerGuard` são guards globais (`APP_GUARD`), nessa ordem.
- `@Public()` libera a rota sem sessão.
- `@AllowLevels(...níveis)` lista os níveis **liberados**.
- `@AllowAnyLevel()` libera qualquer nível com sessão válida e é reservado a rotas da própria conta (perfil, logout, alteração de dados).
- Rota sem nenhuma das declarações responde **403** "Nível de acesso insuficiente". O teste `back/test/auth/decorators/allow-levels.decorator.spec.ts` varre os controllers e fixa as listas exatas de rotas `@Public` e `@AllowAnyLevel`, então uma rota nova só entra nessas listas de propósito.
- `@AllowPasswordChange()` e `@AllowIncompleteRegistration()` liberam as poucas rotas permitidas enquanto a troca inicial de senha ou o cadastro pendente do Google não terminam; as demais respondem 403.
- Falha de banco vira 503 (não 401), para não derrubar a sessão no front.

No front, `front/src/utils/pageAccess.ts` mapeia cada página autenticada aos níveis permitidos, com as mesmas regras das rotas do back que a página chama. O `front/src/proxy.ts` (convenção do Next 16, antes `middleware.ts`) consulta `GET /auth/profile` com o cookie e redireciona para `/home` quando a página está fora do mapa ou o usuário não tem papel para ela. Página fora do mapa é negada, e `pageAccess.test.ts` exige que toda `page.tsx` esteja no mapa ou entre as páginas públicas.

**A checagem do front é experiência de uso. O controle é o back** (OWASP ASVS 5.0, requisito 8.3.1: a autorização é aplicada na camada de serviço confiável). A matriz completa de perfis está em [Perfis e Permissões](Perfis-e-Permissões).

### 4.6 Tarefa agendada: purga de usuários

`ScheduleModule.forRoot()` registra o agendador. O único `@Cron` do back está em `users-purge.service.ts` e roda **todos os dias às 03:00** (`EVERY_DAY_AT_3AM`). Contas marcadas com `deleted_at` ficam em carência de 7 dias (podem ser restauradas). Ao fim da carência: sem dado vinculado, a conta é apagada; com dado (anotação escrita ou recebida, estudo de caso, PAEE, PEI, triagem ou anamnese com o e-mail, formulário revisado ou autoria), recebe `deactivated_at` e é guardada sem prazo. A tarefa é idempotente, então duas réplicas não apagam o mesmo usuário duas vezes.

### 4.7 Histórico de versões dos formulários

Triagem, anamnese, estudo de caso e PAEE guardam cada versão em `FormRevision` (cópia `snapshot` do formulário, autor e número da versão). A criação é a versão 1 e cada edição grava a seguinte. O teto é de **5 versões** por formulário: a 6ª edição responde 409, e edições simultâneas que disputam o mesmo número também recebem 409 (a restrição única do banco decide). O PEI não tem histórico. O estudante não consulta o histórico nem vê quem editou. Detalhes em [Documento de Modelagem de Dados](Documento-de-Modelagem-de-Dados).

### 4.8 Persistência

O Prisma ORM 7 acessa o PostgreSQL pelo adaptador `@prisma/adapter-pg`. O schema fica em `back/prisma/schema.prisma` e as migrations em `back/prisma/migrations/`. A configuração do Prisma está em `back/prisma.config.ts`. O `back/prisma/seed.ts` é idempotente: cria os seis níveis e as duas fases por `upsert` e, se `ADMIN_PASSWORD` existir e não houver administrador, cria o administrador inicial com troca de senha obrigatória.

## 5. Front-end

### 5.1 Organização

O front usa Next.js 16 com App Router, React 19, Tailwind CSS 4 e o design system GovBR-DS. As páginas ficam em `front/src/app`, em dois route groups com **root layouts próprios**:

- `(govbr)`: a página `/home`.
- `(tailwind)`: login, recuperação e definição de senha, alteração de dados, conclusão de cadastro, triagem, anamnese, estudo de caso, PAEE, PEI, anotações, visualização de estudantes, edição de triagem e anamnese e `admin/usuarios/cadastro`.

Navegar de um grupo para o outro **recarrega a página inteira**: alertas do SweetAlert2 e estado em memória se perdem. Por isso a navegação entre grupos acontece só depois de o alerta fechar.

Lógica testável fica em funções puras em `front/src/utils/`, e hooks e componentes só as consomem. Os PDFs das fichas são gerados no navegador com `jspdf` (`front/src/lib/exportStudentReport.ts`) a partir dos dados de `GET /reports/:email`, que a API devolve sem ids, hash de senha ou datas, e com o CPF de quem gera mascarado.

### 5.2 Sessão e proteção de rotas

O `front/src/proxy.ts` não decodifica o JWT: ele chama `GET /auth/profile` na API com o cookie, usando `INTERNAL_API_URL` (rede do compose). Resultados:

- Resposta 401 descarta o cookie e envia o usuário ao login.
- API indisponível mantém o cookie e nega a rota protegida.
- `must_change_password` redireciona para `/alterar-dados`; cadastro pendente do Google vai para `/completar-cadastro`.
- Quem já tem sessão e abre o login vai para `/home`.
- São públicas `/`, `/login`, `/forgot-password` e `/definir-senha` (e `/visual-preview` apenas em desenvolvimento).

O mesmo proxy gera a Content-Security-Policy com nonce para cada requisição.

### 5.3 URL da API em runtime

A URL pública da API é lida em runtime de `window.__ENV__.API_URL`, gravado em `public/runtime-config.js` pelo `front/docker-entrypoint.sh` quando o container inicia (junto com `CLARITY_PROJECT_ID`). Trocar a API exige apenas recriar o container, sem rebuild da imagem. `NEXT_PUBLIC_API_EDU_TRACE` permanece como fallback, e `INTERNAL_API_URL` é usada só no servidor. Detalhes em [Variáveis de Ambiente](Variáveis-de-Ambiente).

## 6. Implantação

### 6.1 Docker

- **Back-end:** imagem `node:24-alpine3.22` em uma etapa. Executa como usuário `node` (não root). O `CMD` roda `prisma migrate deploy`, depois `npm run seed` e então `npm run start:prod`; se o seed falhar, a API não sobe.
- **Front-end:** build em duas etapas (`builder` e `runner`) com a saída `standalone` do Next.js. O entrypoint grava o `runtime-config.js` e executa `node server.js` como usuário `node`.
- **Composes:** `docker-compose-dev.yml` (build local, Postgres exposto), `docker-compose-prod.yml` (imagens do GHCR, Postgres sem porta publicada), `docker-compose-observability.yml`, `docker-compose-portainer.yml` e `docker-compose-proxmox.yml`. Guia de uso em [Guia de Execução e Configuração com Docker e Docker Compose](Guia-de-Execução-e-Configuração-com-Docker-e-Docker-Compose).

### 6.2 Produção

```mermaid
flowchart TB
  Dev["Desenvolvedor<br/>merge em main"]
  subgraph GH["GitHub"]
    PR["pr-checks.yml<br/>gate de PR"]
    Pipe["backend-pipeline e<br/>frontend-pipeline"]
    GHCR[("GHCR<br/>edutrace-backend e<br/>edutrace-frontend")]
    Deploy["deploy-oci.yml"]
  end
  subgraph OCI["Host OCI"]
    Nginx["nginx<br/>TLS e proxy reverso"]
    subgraph Compose["docker compose prod"]
      FE["next-app"]
      BE["nest-app"]
      DB[("postgres-db")]
    end
    subgraph Obs["compose de observabilidade"]
      Prom["Prometheus"]
      Loki["Loki"]
      Promtail["Promtail"]
      Graf["Grafana"]
    end
  end
  Usuario["Usuário"]

  Dev --> PR
  PR --> Pipe
  Pipe -->|"push da imagem por digest,<br/>tag e latest"| GHCR
  Pipe -->|"workflow_run concluído"| Deploy
  Deploy -->|"SSH, compose pull e up"| Compose
  GHCR -->|"pull"| Compose
  Usuario -->|"HTTPS"| Nginx
  Nginx -->|"/"| FE
  Nginx -->|"/api"| BE
  FE --> BE
  BE --> DB
  Promtail -->|"logs dos containers"| Loki
  Prom -->|"métricas"| Graf
  Loki --> Graf
```

O fluxo é: o PR passa pelo gate `pr-checks.yml`; o merge em `main` dispara o pipeline do back ou do front, que gera a tag, publica a imagem multi-arquitetura no GHCR e cria a release; ao concluir com sucesso, `deploy-oci.yml` conecta por SSH ao host OCI, ajusta o nginx, faz `pull` e `up` da imagem `latest` do serviço alterado, confere a saúde e faz rollback se falhar. O nginx fica no host, fora do compose da aplicação, e as portas de host (`PORT_MACHINE_FRONTEND` e `PORT_MACHINE_BACKEND`) são o que ele acessa. Detalhes em [CI/CD e Deploy](CI-CD-e-Deploy).

### 6.3 Observabilidade

`docker-compose-observability.yml` sobe Prometheus 3.15.0 (métricas), Loki 3.7.8 (logs), Promtail 3.6.11 (coleta dos logs dos containers) e Grafana 13.2.3 (visualização), todos com `read_only` e `no-new-privileges`, e portas publicadas apenas em `127.0.0.1`. O Grafana exige `GF_SECURITY_ADMIN_PASSWORD`. **Os arquivos de configuração do Prometheus e do Promtail ficam fora do repositório** (o compose os referencia em `../prometheus/`), e as redes externas `observability-net` e `management-net` precisam existir antes da subida.

## 7. Testes

| Camada | Ferramenta | Comando | Observação |
| --- | --- | --- | --- |
| Back | Jest 30 com `ts-jest` | `npm test` em `back/` | Testes em `back/test/<módulo>/`; mockam o Prisma, por isso o `npm run build` faz o type-check completo. Testes de integração rodam com `INTEGRATION_DATABASE_URL`. |
| Front | `node --test` | `npm test` em `front/` | Testes unitários de funções puras em `front/src/**/*.test.ts`, sem renderer de React. |
| Carga | k6 | ver `k6/README.md` | `smoke`, `load`, `stress`, testes por endpoint e `capacity.js` (50 a 200 usuários virtuais contra as páginas públicas de produção). |
| Segurança | OWASP ZAP baseline e Semgrep | workflows `owasp-zap.yml` e `semgrep.yml` | Execução semanal e manual. |

O gate de PR (`pr-checks.yml`) executa lint sem correção automática, build, testes, `prisma migrate deploy`, smoke test do seed e builds Docker. Ver [Plano de Testes](Plano-de-Testes) e [CI/CD e Deploy](CI-CD-e-Deploy).

## 8. Conclusão

A arquitetura combina NestJS modular no back-end, Next.js com App Router no front-end e PostgreSQL com Prisma na persistência. A sessão por JWT de curta duração amarrada a uma linha revogável em banco, a autorização por allowlist com negação por padrão no `AuthGuard` global e a validação estrita por DTO concentram os controles no back-end, e não na interface. Docker, GitHub Actions e a observabilidade em compose próprio mantêm os ambientes consistentes e barram no pull request as regressões de tipo, build, teste e seed.
