## 1. Introdução

Este documento descreve como o EduTrace aplica DevSecOps: quais verificações de segurança rodam, em que momento do ciclo de vida e o que cada uma bloqueia. Os detalhes de cada workflow estão em [CI/CD e Deploy](CI-CD-e-Deploy).

## 2. Princípios DevSecOps

- Segurança como responsabilidade compartilhada
- Automação das verificações
- Correção rápida de vulnerabilidades
- Monitoramento contínuo

## 3. Controles por etapa

| Etapa | Controle real |
|---|---|
| Planejamento | Issues no GitHub com template; segurança segue OWASP ASVS, Cheat Sheets e WSTG |
| Desenvolvimento | ESLint (`lint:check` no back, `lint` no front), Semgrep, branch por escopo e PR para `main` |
| Build | `npm ci`, `nest build` e `next build` no gate de PR; Dependabot para dependências e actions |
| Teste | Jest no back, `node --test` no front, smoke test do seed, verificações de imagem Docker; k6 para carga |
| Publicação | Imagens no GHCR com SBOM e proveniência mínima, scan Trivy |
| Deploy | SSH no host OCI com chave e `known_hosts` fixos, healthcheck e rollback automático |
| Operação | OWASP ZAP semanal contra produção; Semgrep semanal |

## 4. Ferramentas em uso

| Categoria | Ferramenta | Como está configurada | Bloqueia? |
|---|---|---|---|
| SAST | Semgrep 1.177.0 | `semgrep scan --config auto`, em PR, push em `main` e agenda semanal (domingo 00:30 UTC); SARIF enviado ao GitHub | Não (sem `--error`) |
| DAST | OWASP ZAP baseline | `zaproxy/action-baseline` com `.zap/rules.tsv`, agenda semanal (domingo 00:00 UTC) contra produção; abre issue com o relatório | Não (nenhuma regra `FAIL`; `-I`) |
| Imagem | Trivy | Severidades CRITICAL e HIGH na imagem publicada, com `exit-code: 0` | Não |
| SBOM | Trivy (CycloneDX) e BuildKit | `sbom: true` e `provenance: mode=min` em todo build; SBOM CycloneDX gerado pelo `publish-docker.yml`, retido por 90 dias | Não se aplica |
| Dependências | Dependabot | Back, front e GitHub Actions, semanal (segunda, 06:00 em São Paulo), cooldown de 7 dias, até 10 PRs abertos | Não |
| Testes | Jest, `node --test`, k6 | Jest e `node --test` no gate de PR; k6 manual | Jest e `node --test` bloqueiam via `pr-checks-result` |

Ferramentas que o projeto não usa: SonarQube (o bloco existe comentado no `backend-pipeline.yml`), Snyk, Burp Suite, Docker Hub, Checkov, tfsec, Falco e ELK.

### 4.1 Regras do ZAP

O arquivo `.zap/rules.tsv` define a ação por alerta:

- **WARN:** 10202 (CSRF), 10038 (CSP) e 10010 (cookie sem `HttpOnly`).
- **IGNORE:** 10055 (CSP com `unsafe-inline`, necessário pelo SweetAlert2), 90004, 10109 e 10049 (informativos).
- **FAIL:** nenhuma.

Por isso o workflow não falha por alertas: o resultado é a issue `OWASP ZAP Security Scan Report`, que precisa ser lida e tratada.

### 4.2 Limitações do Semgrep

`--config auto` baixa as regras do registro a cada execução, e não há arquivo de regras versionado. O conjunto de regras, e portanto os achados, pode mudar sem alteração no código. As evidências da varredura de 30/09/2026 estão em `docs/security/evidence/`.

## 5. Controles do pipeline

- **Actions pinadas por SHA:** toda `uses:` precisa de SHA de 40 caracteres, e o job `ci-dependencies-check` do `pr-checks.yml` reprova o PR que violar isso. O Dependabot atualiza os pins.
- **Cooldown de 7 dias** em cada entrada do `dependabot.yml`, também validado pelo `ci-dependencies-check`.
- **Checkout com `persist-credentials: false`** e jobs com permissão de escrita sem `npm`, conferidos pelo mesmo job.
- **Permissões mínimas:** os pipelines de release declaram `contents: read` no topo e elevam por job (`contents: write`, `packages: write`).
- **Imagens verificadas no PR:** ausência de `.env`, execução sem root, cabeçalhos de segurança e CORS.
- **Builds nativos:** amd64 e arm64 em runners nativos; o uso de QEMU é proibido pelo gate.
- **Proteção da `main`:** o único check exigido é `pr-checks-result`. O gate não impõe limite de cobertura; a cobertura do back só alimenta o badge do README. Regras adicionais da branch (revisão obrigatória, por exemplo) são configuradas no GitHub e não ficam registradas no repositório.
- **Não existe `CODEOWNERS`.**

## 6. Pipeline de CI/CD

O fluxo completo está em [CI/CD e Deploy](CI-CD-e-Deploy). Em resumo:

1. O desenvolvedor abre um PR para `main` a partir de uma branch por escopo.
2. O `pr-checks.yml` roda lint, testes, build, migrations, seed, verificações de imagem e de consistência da configuração (compose de desenvolvimento, exemplo de ambiente do back, `.gitignore` do front, Postgres do CI igual ao da produção, template de PR). `pr-checks-result` libera o merge.
3. O merge dispara `backend-pipeline` e/ou `frontend-pipeline`, que publicam as imagens no GHCR (com SBOM, proveniência mínima e Trivy) e criam a release.
4. O `deploy-oci.yml` implanta a imagem `latest` no host OCI por SSH, valida com healthcheck e faz rollback se falhar. A configuração do nginx (`server_tokens off`) é reaplicada a cada deploy.
5. Semgrep e ZAP rodam semanalmente; testes de carga k6 são manuais, com confirmação.

## 7. Monitoramento

O repositório inclui `docker-compose-observability.yml` com Prometheus, Loki, Promtail e Grafana (portas ligadas a `127.0.0.1`). Os arquivos de configuração referenciados por ele (`../prometheus/...`) ficam fora do repositório.

## 8. Boas práticas adotadas

- Usar PR para `main` com o gate `pr-checks-result` obrigatório
- Manter dependências e actions atualizadas pelo Dependabot, com cooldown
- Não mostrar versão de servidor (`server_tokens off`) e manter os cabeçalhos de segurança no Next.js e no Helmet; veja `docs/security/reverse-proxy.md`
- Aplicar o princípio do menor privilégio nas permissões dos workflows e nos containers (usuário `node`, `no-new-privileges`)
- Tratar os achados do ZAP e do Semgrep, que não bloqueiam o merge, como pendências a corrigir
