# CI/CD e Deploy

Este documento descreve as esteiras de integração e entrega do EduTrace, definidas em `.github/workflows/`. Para os controles de segurança que rodam nelas, veja o [Guia DevSecOps](Guia-DevSecOps). Para as variáveis usadas pelos containers, veja [Variáveis de Ambiente](Variáveis-de-Ambiente).

## 1. Visão geral do fluxo

1. Um PR para `main` dispara o `pr-checks.yml`. Só o job `pr-checks-result` é exigido pela proteção da `main`.
2. Com o merge, o `backend-pipeline.yml` (mudança em `back/**`) e/ou o `frontend-pipeline.yml` (mudança em `front/**`) reservam a versão, constroem a imagem para amd64 e arm64, publicam `:<versão>` e `:latest` no GHCR, rodam o Trivy e criam a release.
3. Ao terminar com sucesso, cada pipeline dispara o `deploy-oci.yml`, que acessa o host OCI por SSH, puxa a imagem `latest`, sobe o container, valida com healthcheck e, se falhar, restaura a imagem anterior.
4. Em paralelo ao ciclo de PR, rodam semanalmente o Semgrep e o OWASP ZAP. Os testes de carga k6 contra produção são sempre manuais.

## 2. Fluxograma

```mermaid
flowchart TD
    PR["Pull request para main<br/>(opened, synchronize, reopened)"] --> CHK["pr-checks.yml"]
    CHK --> RES{"pr-checks-result<br/>(exigido pela main)"}
    RES -->|aprovado| MERGE["Merge em main"]
    MERGE -->|"muda back/**"| BP["backend-pipeline.yml"]
    MERGE -->|"muda front/**"| FP["frontend-pipeline.yml"]
    MAN1["workflow_dispatch<br/>(tipo da versão)"] --> BP
    MAN1 --> FP
    BP --> GHCR[("GHCR<br/>:versão e :latest")]
    FP --> GHCR
    BP --> REL["Tag e release no GitHub"]
    FP --> REL
    BP -->|"conclusão com sucesso"| DEP["deploy-oci.yml"]
    FP -->|"conclusão com sucesso"| DEP
    MAN2["workflow_dispatch<br/>(all, backend, frontend, nginx)"] --> DEP
    DEP --> SSH["SSH no host OCI<br/>compose pull e up"]
    SSH --> HC{"Healthcheck<br/>18 x 10 s"}
    HC -->|falhou| RB["Rollback para a imagem anterior"]
    HC -->|ok| OK["Deploy concluído"]

    PUB["publish-docker.yml<br/>(release publicada ou manual)"] --> GHCR
    PUB --> SBOM["SBOM CycloneDX"]

    CRON1["Domingo 00:30 UTC e manual"] --> SEM["semgrep.yml"]
    CRON2["Domingo 00:00 UTC e manual"] --> ZAP["owasp-zap.yml"]
    MAN3["Manual com confirmação"] --> K6["k6-production.yml<br/>k6-capacity-production.yml"]
```

## 3. Workflows

### 3.1 `pr-checks.yml` (gate de PR)

- **Gatilho:** `pull_request` em `main` (`opened`, `synchronize`, `reopened`) e `workflow_dispatch`. Não há filtro de `paths`, para que `pr-checks-result` exista em todo PR.
- **Jobs:**
  - `changes`: usa `dorny/paths-filter` para decidir quais áreas mudaram (`backend`, `frontend`, `deploy_config`, `ci_config`).
  - `backend-tests`: Postgres 15 como serviço (mesma major do `docker-compose-prod.yml`), `npm ci`, `prisma generate`, `npm run lint:check`, `npm run build`, `npm test -- --ci`, `prisma migrate deploy` e uma série de verificações de migrations e do smoke test do seed.
  - `backend-docker-build`: matriz amd64/arm64 com `docker build` local (sem push). Confere que a imagem não leva `.env`, que o container sobe sem root, os cabeçalhos de segurança e o CORS.
  - `frontend-checks`: `npm ci`, `npm run lint`, `npm test`, `npm run build`.
  - `frontend-docker-build`: matriz amd64/arm64, com as mesmas conferências de `.env` e usuário não root, mais cabeçalhos e a versão exibida na tela de login.
  - Quando há mudança em `deploy_config`: `internal-api-url-check`, `frontend-service-check` (exige as imagens `ghcr.io/jardimdesoftware/edutrace-frontend:latest` e `edutrace-backend:latest` no compose de produção), `infra-compose-hardening-check` e `database-port-check`.
  - Quando há mudança em `ci_config`: `ci-dependencies-check`, que exige SHA de 40 caracteres em todas as `uses:`, cooldown de 7 dias no Dependabot, `persist-credentials` no checkout e que `pr-checks-result` dependa de todos os jobs.
  - `native-image-build-check`: proíbe `docker/setup-qemu-action`, porque o build arm64 roda em runner arm64 nativo.
  - Quando há mudança em `deploy_config`, também roda `compose-dev-config-check`: roda `docker compose config` com `PORT_MACHINE_FRONTEND=13000` e exige que o `next-app` do `docker-compose-dev.yml` tenha `PORT=3000` e publique só o destino 3000.
  - Quando há mudança em `backend`, `back-env-example-check`: confere que `back/.env.local.example` define `PORT=3001` e termina com quebra de linha.
  - Quando há mudança em `frontend`, `front-gitignore-check`: confere que `front/AGENTS.md` é ignorado pelo git.
  - Quando há mudança em `ci_config`, `ci-consistency-check`: executa `.github/scripts/ci-consistency.sh`, que exige a mesma major de Postgres no `pr-checks.yml` e no `docker-compose-prod.yml`, reprova `NEXT_PUBLIC_API_EDU_TRACE` passado como build-arg ao `front/Dockerfile` (que não declara o `ARG`) e reprova `default` no input `version` do `publish-docker.yml`.
  - `pr-template-check` (roda em todo PR): reprova o `.github/pull_request_template.md` com texto colado da interface do GitHub ou emoji.
  - `release-version-check`: executa `bash .github/scripts/release-version.test.sh` e confere que as duas esteiras de release usam `queue: max`.
  - `pr-checks-result`: roda com `if: always()` e falha se algum job de que depende terminar em `failure` ou `cancelled`.
- **O que bloqueia o merge:** apenas `pr-checks-result`. Os demais jobs bloqueiam por meio dele.
- **Secrets:** nenhum. O workflow não declara `permissions`, então o `GITHUB_TOKEN` herda o padrão do repositório.
- **Cobertura:** o gate não impõe limite mínimo de cobertura.

### 3.2 `backend-pipeline.yml` e `frontend-pipeline.yml` (pós-merge)

- **Gatilho:** `pull_request` com `types: [closed]` em `main` (só segue se `merged == true`), filtrado por `back/**` ou `front/**` e pelo próprio arquivo; `workflow_dispatch` com o input `tipo` (`bug-fix`, `nova-feature`, `marco-no-projeto`).
- **Concurrency:** `queue: max`, o que enfileira execuções em vez de cancelá-las.
- **Jobs do back:**
  1. `prepare-tag`: define o tipo da versão (input manual, checkbox do corpo da PR, ou `bug-fix` para PRs do Dependabot) e reserva a versão criando a tag via API. Usa `.github/scripts/release-version.sh`.
  2. `run-tests`: `jest --coverage` e extração da cobertura de linhas.
  3. `update-coverage-badge`: troca o marcador `<!-- COVERAGE_BADGE -->` do README e grava o arquivo na branch padrão pela API.
  4. `docker-build`: matriz amd64 (`ubuntu-24.04`) e arm64 (`ubuntu-24.04-arm`), com `push-by-digest`, `sbom: true` e `provenance: mode=min`. Os digests seguem como artefato por 1 dia.
  5. `docker-publish`: `docker buildx imagetools create` monta o manifesto multi-arquitetura com as tags `<versão>` e `latest`, e roda o Trivy (CRITICAL e HIGH) com `exit-code: 0`: o resultado é publicado e não interrompe a esteira.
  6. `create-release`: `gh release create` com `--verify-tag --generate-notes`; o selo `Latest` só vai para a versão mais alta.
- **Jobs do front:** `prepare-tag`, `docker-build`, `docker-publish` e `create-release`. Não há job de testes nem de cobertura, porque lint, testes e build do front rodam só no `pr-checks.yml`. O build recebe só `APP_VERSION`; a URL da API chega ao navegador em runtime por `API_URL` (`docker-entrypoint.sh`), e o `front/Dockerfile` não declara `ARG NEXT_PUBLIC_API_EDU_TRACE`.
- **Imagens:** `ghcr.io/<owner>/edutrace-backend` e `ghcr.io/<owner>/edutrace-frontend`.
- **Secrets:** `GITHUB_TOKEN` (permissões escalonadas por job) apenas.
- **Fora de uso:** o deploy via webhook do Portainer e o scan SonarQube existem comentados nos arquivos e não executam.

### 3.3 `deploy-oci.yml` (deploy em produção)

- **Gatilho:** `workflow_run` de `backend-pipeline` e `frontend-pipeline` (`completed`, com execução só se a conclusão for `success`); `workflow_dispatch` com `component` (`all`, `backend`, `frontend`, `nginx`).
- **Concurrency:** `edutrace-oci-production`, sem cancelar execuções em andamento. No host, `flock` serializa o acesso (`/tmp/oci-app-deploy.lock` e `/tmp/edutrace-nginx.lock`).
- **Job `deploy`** (timeout de 20 minutos), em passos:
  1. **Configura o SSH:** valida os 4 secrets e grava a chave e o `known_hosts` em `RUNNER_TEMP`. A conexão usa `StrictHostKeyChecking=yes`.
  2. **Nginx** (em todo `workflow_run` e nos modos `nginx` e `all`): faz backup de `/etc/nginx/nginx.conf`, define `server_tokens off`, valida com `nginx -t` (restaura o backup se falhar), faz `systemctl reload nginx` e confere que o cabeçalho `Server` público é exatamente `nginx`.
  3. **Backend** (após `backend-pipeline`, ou modos `backend` e `all`): em `/opt/edutrace/app`, executa `docker compose -p app --env-file .env.production -f docker-compose-prod.yml pull nest-app` e `up -d --no-deps nest-app`.
  4. **Frontend:** mesma lógica com `next-app`.
- **Healthcheck:** 18 tentativas com intervalo de 10 s (até 3 minutos). O backend é validado em `https://edutrace.ruancarvalho.me/api/` e o frontend em `https://edutrace.ruancarvalho.me/`.
- **Rollback:** se o `up` ou o healthcheck falhar, o script retaga a imagem anterior (capturada antes do `pull`) como `:latest`, recria o serviço com `--force-recreate` e encerra com erro.
- O deploy puxa a tag `:latest`; o rollback volta para a imagem que estava em execução.
- **Secrets:** `OCI_HOST`, `OCI_USER`, `OCI_SSH_PRIVATE_KEY`, `OCI_SSH_KNOWN_HOSTS`.

### 3.4 `publish-docker.yml` (publicação manual com SBOM)

- **Gatilho:** `release` publicada ou `workflow_dispatch` com o input `version`. O input `version` é obrigatório e não tem valor padrão.
- **Jobs:** `build` (matriz de componente e arquitetura, push por digest), `publish` (manifesto com `<versão>` e `latest`) e `sbom`, que gera um SBOM CycloneDX para backend e frontend com o Trivy e o guarda como artefato `edutrace-sbom-<versão>` por 90 dias.
- **Observação sobre o gatilho `release`:** as releases dos pipelines de back e front são criadas com o `GITHUB_TOKEN`, e o GitHub não dispara novos workflows a partir de eventos criados por esse token (exceto `workflow_dispatch` e `repository_dispatch`). Todas as execuções registradas deste workflow foram por `workflow_dispatch` (a última em 2026-08-26); ele não roda sozinho após as releases.
- **Secrets:** `GITHUB_TOKEN`.

### 3.5 `semgrep.yml` (SAST)

- **Gatilho:** `pull_request`, `push` em `main`, agenda semanal (domingo 00:30 UTC) e manual.
- **O que faz:** instala `semgrep==1.177.0` e roda `semgrep scan --config auto`, excluindo `node_modules`, `.next`, `dist`, `.env*` e `docs/security/evidence/**`. Gera JSON, SARIF e texto; envia o SARIF ao GitHub (`upload-sarif`) e guarda o artefato `semgrep-evidence`.
- **Bloqueio:** não usa `--error`, então achados não reprovam o job.
- **Limitação:** `--config auto` baixa as regras do registro do Semgrep a cada execução, e não há arquivo de regras versionado. O resultado pode mudar entre execuções sem alteração no código.

### 3.6 `owasp-zap.yml` (DAST)

- **Gatilho:** agenda semanal (domingo 00:00 UTC) e manual. Não roda em PR.
- **O que faz:** `zaproxy/action-baseline` contra `vars.ZAP_TARGET_URL` (padrão `https://edutrace.ruancarvalho.me`), com as regras de `.zap/rules.tsv`, e abre uma issue chamada `OWASP ZAP Security Scan Report`.
- **O job não falha por alerta.** O `rules.tsv` não tem nenhuma regra `FAIL` (3 `WARN` e 4 `IGNORE`) e o workflow usa `-I`, então o job só falha por erro de execução. Os achados aparecem na issue, não no status do job.
- **Permissões e variáveis:** `contents: read`, `issues: write`; variável opcional `ZAP_TARGET_URL`.

### 3.7 k6 (testes de carga e capacidade)

**Cenários em `k6/tests/`:**

| Cenário | Arquivo | Perfil |
|---|---|---|
| Smoke | `tests/smoke/smoke.test.js` | 1 VU por 30 s |
| Load | `tests/load/load.test.js` | 10 a 20 VUs, cerca de 3,5 min |
| Stress | `tests/stress/stress.test.js` | até 80 VUs, cerca de 5 min |
| Endpoints | `tests/endpoints/` (`auth`, `users`, `students`, `screenings`, `anamnesis`, `reports`) | 1 VU por 30 s cada |
| Produção pública | `tests/load/production-public.test.js` | só `/` e `/login`, sem autenticação, 5 e 10 VUs em 60 s |
| Capacidade | `capacity.js` (raiz de `k6/`) | 50, 100, 150 e 200 VUs, 20 s por nível |

**Thresholds:**

| Cenário | Limites |
|---|---|
| Smoke | p99 < 200 ms; falhas < 1%; checks > 95% |
| Endpoints | p95 < 500 ms; falhas < 1% |
| Load | p95 < 500 ms; p99 < 1000 ms; falhas < 1%; checks > 95% |
| Stress | p95 < 1000 ms; p99 < 2000 ms; falhas < 5% |
| Produção pública | p95 < 750 ms; falhas < 1% (aborta); checks > 99% (aborta) |
| Capacidade | p95 < 750 ms por nível; falhas < 2% (aborta); checks > 98% (aborta) |

**Workflows:** `k6-production.yml` roda `tests/load/production-public.test.js` e `k6-capacity-production.yml` roda `capacity.js`. Ambos são só `workflow_dispatch`, exigem marcar `confirm_production`, usam o environment `production` e a imagem `grafana/k6:1.8.2`. O resumo JSON vai como artefato (`k6-edutrace-production-<run_id>` e `k6-edutrace-capacity-<run_id>`) com retenção de 90 dias. Sem `BASE_URL`, o alvo padrão é `https://edutrace.ruancarvalho.me`. O `capacity.js` leva até 200 usuários virtuais à produção.

**Como rodar localmente** (o k6 não lê `.env`; ele lê as credenciais de `__ENV`, que o k6 preenche a partir do ambiente do shell, então a senha não precisa ir na linha de comando):

```bash
read -rs ADMIN_PASSWORD && export ADMIN_PASSWORD
export ADMIN_EMAIL=<email>
k6 run -e BASE_URL=http://localhost:3000 k6/tests/smoke/smoke.test.js
```

Cenário público em container:

```bash
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" -w /work grafana/k6:1.8.2 run k6/tests/load/production-public.test.js
```

Para os testes autenticados, a conta NAPNE de teste é criada pelo seed quando `NAPNE_PASSWORD` está definido (produção não define). Veja `k6/README.md` para a lista completa de variáveis.

## 4. Secrets e variáveis necessários

| Nome | Tipo | Usado em |
|---|---|---|
| `GITHUB_TOKEN` | automático | todos os pipelines |
| `OCI_HOST` | secret | `deploy-oci.yml` |
| `OCI_USER` | secret | `deploy-oci.yml` |
| `OCI_SSH_PRIVATE_KEY` | secret | `deploy-oci.yml` |
| `OCI_SSH_KNOWN_HOSTS` | secret | `deploy-oci.yml` |
| `ZAP_TARGET_URL` | variável (opcional) | `owasp-zap.yml` |

O `pr-checks.yml`, o `semgrep.yml` e os workflows de k6 não usam secrets.

## 5. Tags, versionamento e releases

- O formato é `MAJOR.MINOR.PATCH`, calculado por `.github/scripts/release-version.sh`: `bug-fix` incrementa o patch, `nova-feature` o minor e `marco-no-projeto` o major.
- O tipo vem do checkbox "tipo de mudança" do `pull_request_template.md`, do input do `workflow_dispatch` ou, para PRs do Dependabot, é `bug-fix`.
- A versão é reservada criando a tag na API do GitHub, sob a concurrency `release-version` com `queue: max`, o que evita que back e front peguem o mesmo número.
- Cada pipeline cria uma release com notas geradas automaticamente. O selo `Latest` vai apenas para a versão mais alta.
- As imagens recebem a tag da versão e `latest`. O script é testado por `release-version.test.sh` no gate de PR.

## 6. Reproduzir o gate de PR localmente

Backend (em `back/`, com Node 24 e `DATABASE_URL` apontando para um Postgres local):

```bash
npm ci
npx prisma generate
npm run lint:check
npm run build
npm test -- --ci
npx prisma migrate deploy
npm run seed
```

Para o smoke test do seed, defina `ADMIN_EMAIL`, `ADMIN_CPF` e `ADMIN_PASSWORD` (8 caracteres ou mais, fora da lista de senhas comuns). A imagem do back:

```bash
docker build ./back
```

Frontend (em `front/`):

```bash
npm ci
npm run lint
npm test
NEXT_PUBLIC_API_EDU_TRACE=http://localhost:3001 npm run build
docker build ./front
```

O `npm run lint` do back aplica `--fix` e pode alterar arquivos; o gate usa `lint:check`, sem correção automática.
