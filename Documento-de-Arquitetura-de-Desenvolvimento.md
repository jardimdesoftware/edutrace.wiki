## 1. Introdução

### 1.1 Objetivo

Descrever a arquitetura atual do EduTrace, com as tecnologias, os módulos e os fluxos que estão implementados no repositório, para servir de base a manutenções e novas funcionalidades.

### 1.2 Visão Geral

O sistema centraliza as informações de estudantes com necessidades educacionais específicas em uma única plataforma, reduz o risco de vazamento de dados sensíveis e apoia o acompanhamento pedagógico e de saúde.

A solução tem três processos: a aplicação web (Next.js), a API (NestJS) e o banco de dados (PostgreSQL). O navegador nunca fala com o banco; toda leitura e escrita passa pela API, que aplica autenticação, autorização por nível e validação de entrada.

## 2. Estrutura do Repositório

```
/
├── back/                 API NestJS + Prisma
│   ├── prisma/           schema.prisma, migrations e seed
│   ├── src/<módulo>/     controller, service, module e dto de cada módulo
│   └── test/<módulo>/    testes Jest espelhando a estrutura de src
├── front/                Aplicação Next.js (App Router em src/app)
├── k6/                   Testes de performance e carga da API
├── .github/workflows/    Pipelines de CI/CD
├── images/ e pdfs/       Diagramas e formulários de referência
└── docker-compose-*.yml  Stacks de desenvolvimento, produção, observabilidade,
                          gerenciamento e proxy reverso
```

## 3. Back-end

### 3.1 Visão Geral

O back-end usa NestJS 11, organizado em módulos. Cada módulo agrupa controller, service e DTOs, e o framework resolve as dependências por injeção. A separação mantém a regra de negócio no service, isolada do transporte HTTP.

Camadas de cada módulo:

- **Controller:** recebe a requisição, aplica os decorators de autorização e delega ao service.
- **Service:** concentra a regra de negócio e o acesso ao banco pelo `PrismaService`.
- **Module:** declara controllers e providers e organiza as dependências.
- **DTO:** define o formato de entrada e a validação, com `class-validator` e `class-transformer`.

O `ValidationPipe` global é registrado em `back/src/main.ts` com `transform: true`, de modo que o controller recebe a instância do DTO já transformada, e não o corpo cru.

### 3.2 Módulos

| Módulo | Rota base | Responsabilidade |
| --- | --- | --- |
| `auth` | `/auth` | Login, logout, recuperação de senha e alteração dos próprios dados. |
| `users` | `/users` | Cadastro e manutenção de usuários pelo administrador. |
| `students` | `/students` | Listagem dos usuários com nível Estudante/Família. |
| `screenings` | `/screenings` | Triagem do estudante, com anexo do laudo. |
| `anamnesis` | `/anamnesis` | Anamnese preenchida pelo profissional da saúde. |
| `plans-education` | `/plans-education` | Plano de Ensino Individualizado (PEI). |
| `comments` | `/comments` | Comentários multiprofissionais vinculados a um usuário. |
| `reports` | `/reports` | Relatório consolidado de anamnese, PEI e triagem por e-mail. |
| `levels` | `/levels` | Níveis de acesso. |
| `phases` | `/phases` | Fases do acompanhamento (Triagem e Anamnese). |
| `sessions` | interno | Registro, uso e revogação das sessões associadas ao JWT. |
| `mail` | interno | Envio de e-mails de recuperação de senha e aviso de bloqueio de conta. |
| `database` | interno | `PrismaService`, conexão com o PostgreSQL. |
| `common` | interno | Máscara de CPF, validador de CPF e validação da chave secreta. |

A documentação da API é gerada pelo Swagger e fica em `/swagger`.

### 3.3 Autenticação e Autorização

O `AuthGuard` é registrado como guard global (`APP_GUARD` em `back/src/app.module.ts`), então toda rota é autenticada por padrão; as exceções são marcadas com o decorator `@Public()`.

O fluxo é:

1. `POST /auth/login` valida as credenciais com bcrypt e emite um JWT com validade de 1 hora, contendo `sub`, `email`, `name`, `id_level`, `must_change_password` e `jti`.
2. O `jti` corresponde a uma linha da tabela `Session`. A cada requisição o guard confirma que a sessão continua ativa, porque a assinatura sozinha não revela que o token foi revogado por logout ou por um login novo.
3. O decorator `@Levels(...)` recebe os níveis **bloqueados** na rota. Uma rota sem `@Levels` fica aberta a qualquer usuário autenticado.
4. Enquanto `must_change_password` for verdadeiro, apenas as rotas marcadas com `@AllowPasswordChange()` respondem, o que impede contornar a troca obrigatória chamando a API diretamente.

Os níveis são fixos em `back/src/constants.ts`: `ADMIN` (1), `ALUNO_ESTUDANTE` (2), `PROFISSIONAL_EDUCACAO` (3) e `PROFISSIONAL_SAUDE` (4).

### 3.4 Persistência

O acesso ao PostgreSQL é feito pelo Prisma ORM 7, com o adaptador `@prisma/adapter-pg`. O schema fica em `back/prisma/schema.prisma` e o histórico de mudanças em `back/prisma/migrations/`, aplicado com `prisma migrate deploy`. O `back/prisma/seed.ts` cria os níveis, as fases e, quando `ADMIN_PASSWORD` está definida, o administrador inicial `admin@edutrace.com` com troca de senha obrigatória.

## 4. Front-end

### 4.1 Visão Geral

O front-end usa Next.js 16 com App Router, React 19, Tailwind CSS 4 e os componentes do design system GovBR-DS. As rotas ficam em `front/src/app`: `login`, `home`, `estudantes`, `triagem`, `anamnese`, `pei`, `comentarios`, `editar-triagem`, `editar-anamnese`, `editar-pei`, `alterar-dados`, `forgot-password` e `admin/usuarios`.

### 4.2 Sessão e Proteção de Rotas

O token fica em cookie e o `front/src/middleware.ts` protege as rotas. O middleware não decodifica o JWT localmente: ele chama `GET /auth/profile` na API, que é quem guarda o segredo de assinatura. Com isso:

- Token recusado pela API descarta o cookie e devolve o usuário ao login.
- API indisponível não libera rota protegida.
- `must_change_password` redireciona para `/alterar-dados`.
- Estudante/Família não acessa as telas de visualização e edição de prontuário, e apenas o administrador acessa `/admin`.

### 4.3 URL da API em Runtime

A URL da API é lida em runtime a partir de `window.__ENV__.API_URL`, gravado em `public/runtime-config.js` pelo `front/docker-entrypoint.sh` durante o start do container. Trocar a API exige apenas recriar o container, sem rebuild da imagem. `NEXT_PUBLIC_API_EDU_TRACE` permanece como fallback.

## 5. Componentes de Infraestrutura

### 5.1 Banco de Dados

PostgreSQL, executado em container no ambiente de desenvolvimento e em serviço dedicado em produção, acessível apenas pela rede interna.

### 5.2 Docker

O back-end tem imagem única, que gera o Prisma Client antes do build. Ao iniciar, o container gera o client, aplica as migrations, roda a seed e sobe a API. O front-end usa build em dois estágios com a saída `standalone` do Next.js. As stacks estão nos arquivos `docker-compose-dev.yml`, `docker-compose-prod.yml`, `docker-compose-observability.yml`, `docker-compose-portainer.yml` e `docker-compose-proxmox.yml`.

### 5.3 CI/CD

`pr-checks.yml` é o gate de pull request e roda lint sem correção automática, build, testes Jest com PostgreSQL de serviço, `prisma migrate deploy`, smoke test da seed, build da imagem Docker do back e lint e build do front. `backend-pipeline.yml` e `frontend-pipeline.yml` rodam após o merge: calculam a nova tag, executam os testes com cobertura, atualizam o badge no README, publicam a imagem no GHCR, varrem a imagem com Trivy e criam a release.

### 5.4 Observabilidade e Testes de Carga

A stack de observabilidade sobe Prometheus (métricas), Loki e Promtail (logs) e Grafana (visualização). Os testes de performance ficam em `k6/`, separados em smoke, load, stress e testes por endpoint.

## 6. Conclusão

A arquitetura combina NestJS modular no back-end, Next.js com App Router no front-end e PostgreSQL com Prisma na persistência. A autenticação por JWT com sessão em banco, a autorização por nível aplicada em guard global e a validação por DTO concentram os controles no back-end, e não na interface. Docker e GitHub Actions mantêm os ambientes consistentes e barram no pull request as regressões de tipo, build, teste e seed.
