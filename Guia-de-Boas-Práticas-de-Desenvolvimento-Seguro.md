## 1. Introdução

Este guia lista as práticas de segurança que o EduTrace aplica e cobra no código e no CI. O sistema guarda dados pessoais e de saúde de estudantes com deficiência (triagem, anamnese, estudo de caso, PAEE, PEI), então cada prática aponta o arquivo onde o controle existe. O que não está no código não é afirmado aqui.

A referência é a OWASP: o **OWASP ASVS 5.0** (com o número do requisito), as **OWASP Cheat Sheets** (citadas pelo nome) e o **OWASP Web Security Testing Guide** para os testes. Papéis e rotas estão em [Perfis-e-Permissões](Perfis-e-Permissões), variáveis em [Variáveis-de-Ambiente](Variáveis-de-Ambiente) e a esteira em [CI-CD-e-Deploy](CI-CD-e-Deploy). O mapa de ameaças está em [Modelagem-de-Ameaças](Modelagem-de-Ameaças).

## 2. Princípios

* **Confidencialidade:** só o perfil autorizado acessa cada dado. A matriz de quem vê o quê está em [Perfis-e-Permissões](Perfis-e-Permissões).
* **Integridade:** o corpo de uma requisição só grava os campos declarados no DTO, e as edições dos formulários guardam versões.
* **Disponibilidade:** limite de requisições por usuário e por IP, e falha de banco que não derruba a sessão.
* **Negar por padrão:** rota, perfil ou origem que não foi liberada de forma explícita é recusada.
* **O controle é o back:** a checagem do front (`front/src/utils/pageAccess.ts`) só melhora a experiência de uso (OWASP ASVS 5.0, requisito 8.3.1).

## 3. Autorização

* **Allowlist com negação por padrão.** Toda rota não pública declara os níveis liberados com `@AllowLevels(...)` ou, para rotas da própria conta, `@AllowAnyLevel()` (`back/src/auth/decorators/allow-levels.decorator.ts`). O `AuthGuard` global (`back/src/auth/auth.guard.ts`) responde 403 a rota sem declaração, e uma lista vazia de níveis também nega (`back/src/auth/roles.ts`). Esquecer o decorator em uma rota nova a deixa fechada.
* **Teste que fixa as rotas públicas.** `back/test/auth/decorators/allow-levels.decorator.spec.ts` varre os controllers e fixa a lista exata de rotas `@Public` e `@AllowAnyLevel`. Uma rota nova só entra nessas listas de propósito.
* **Papéis lidos do banco a cada requisição.** O guard valida o JWT, busca a sessão ativa pelo `jti` e usa `session.user.roles`, não as claims do token. Um token reassinado com outro `sub` ou com papéis inventados não passa, e a troca de papéis vale na requisição seguinte (OWASP ASVS 5.0, requisito 8.3.2).
* **Espelho no front.** `front/src/utils/pageAccess.ts` lista os níveis de cada página, e o middleware (`front/src/proxy.ts`) redireciona antes de renderizar. Página fora do mapa é negada, e `pageAccess.test.ts` exige cada `page.tsx` no mapa ou entre as públicas.
* **Estados que restringem o token.** Com `must_change_password` ou `must_complete_registration` ativos, o token só abre as rotas marcadas com `@AllowPasswordChange` ou `@AllowIncompleteRegistration`. A obrigação vale na API, não só na tela.

## 4. Validação de entrada

* **`ValidationPipe` global** (`back/src/common/validation-pipe.ts`, registrado em `back/src/main.ts`) com `whitelist: true`, `forbidNonWhitelisted: true` e `transform: true`. Campo fora do DTO gera 400 com o nome do campo, e o service nunca grava colunas como `id` ou `created_at` enviadas no corpo. Os DTOs usam `class-validator` (`@MinLength`, `@Matches`, `@IsNotEmpty` e outros) em `back/src/**/dto/`.
* **Testes do contrato.** `back/test/common/dto-properties.spec.ts` e `validation-pipe.spec.ts` cobrem as propriedades dos DTOs e o comportamento do pipe.
* **Acesso ao banco pelo Prisma.** As consultas usam o Prisma Client. As poucas consultas SQL cruas usam template com parâmetros (`$queryRaw` com `Prisma.join` em `back/src/aee-referrals/aee-referrals.service.ts`), sem concatenação de texto.
* **Identificadores de rota** passam por `ParsePositiveIdPipe` (`back/src/common/parse-positive-id.pipe.ts`).
* **Saída no front.** O React escapa o conteúdo por padrão e a CSP com nonce (`front/src/proxy.ts`) limita a execução de scripts (OWASP Cross Site Scripting Prevention Cheat Sheet).

## 5. Segredos e configuração

* **Só por variável de ambiente.** Nenhum segredo fica no código. Os arquivos `.env*` são excluídos das imagens pelo `.dockerignore`, e o CI confere que a imagem não leva `.env` (`pr-checks.yml`, jobs `backend-docker-build` e `frontend-docker-build`). Ver [Variáveis-de-Ambiente](Variáveis-de-Ambiente).
* **`SECRET_KEY` validada na subida.** `validateSecretKey()` (`back/src/common/validate-secret-key.ts`, chamada em `back/src/main.ts`) exige o valor, no mínimo 32 caracteres (`MIN_SECRET_KEY_LENGTH`) e recusa o valor de exemplo publicado nos arquivos `.env*.example`. A API não sobe com chave ausente, curta ou de exemplo. Teste: `back/test/common/validate-secret-key.spec.ts` (OWASP Secrets Management Cheat Sheet).
* **Administrador inicial.** O seed (`back/prisma/seed.ts`, `back/src/users/initial-admin.ts`) só cria o administrador com `ADMIN_PASSWORD`, `ADMIN_EMAIL` e `ADMIN_CPF` válidos, recusa senha comum e marca `must_change_password`.
* **Swagger** (`back/src/common/setup-swagger.ts`) só é montado fora de produção.
* **Segredos no CI.** O `pr-checks.yml` não usa secrets. Os segredos do deploy (`OCI_*`) ficam no GitHub Secrets, e o `ci-dependencies-check` exige `persist-credentials` desligado no checkout.

## 6. Autenticação, senha e sessão

* **Hash de senha.** `bcryptjs` com custo 10 (`back/src/auth/auth.service.ts`).
* **Senha comum ou vazada.** `CompromisedPasswordService` (`back/src/auth/compromised-password.service.ts`) recusa senhas da lista local `back/src/auth/data/common-passwords.txt` e as que aparecem no Pwned Passwords, consultado por k-anonimidade (só 5 caracteres do SHA-1 saem do servidor, com `Add-Padding`). Se o serviço externo cair, vale só a lista local. A checagem é aplicada em todo fluxo que grava uma senha escolhida (OWASP ASVS 5.0, requisitos 6.2.4 e 6.2.12). O tamanho mínimo nos DTOs é de 8 caracteres.
* **Resposta única de credencial.** E-mail inexistente e senha incorreta devolvem a mesma mensagem, e o caminho de e-mail inexistente compara contra um hash descartável para igualar o tempo de resposta. A recuperação de senha responde sem esperar a busca e o envio, de modo que conta existente e inexistente respondem no mesmo tempo (OWASP Authentication Cheat Sheet).
* **Bloqueio por tentativas.** 5 falhas bloqueiam a conta por 15 minutos, crescendo até 60 minutos (`MAX_FAILED_LOGIN_ATTEMPTS`, `BASE_LOCK_MS`, `MAX_LOCK_MS` em `auth.service.ts`). O código de recuperação vale 15 minutos e aceita 5 tentativas.
* **Token de ativação.** 256 bits aleatórios, guardado só como SHA-256, válido por 24 horas e enviado no fragmento da URL (`#token=`), que não aparece em log de acesso (`back/src/auth/activation-token.ts`).
* **Login com Google.** O token é validado no `tokeninfo` do Google, a identidade é o `sub`, e o domínio institucional é confirmado pelo claim `hd` antes de vincular ou criar conta (Secure Federated Account Linking, citado no código).
* **JWT e sessão no banco.** O JWT expira em 1 hora (`back/src/auth/auth.module.ts`) e cada token tem um `jti` registrado na tabela `Session`. O guard recusa token de sessão revogada. O login revoga as sessões anteriores (uma sessão ativa por conta), e o logout, a troca de papéis e a exclusão da conta também revogam (OWASP Session Management Cheat Sheet).
* **Cookie de sessão** (`back/src/common/session-cookie.ts`): `HttpOnly`, `SameSite=Lax`, `Path=/`, sem `Domain` e sem `Max-Age`. Em produção o nome é `__Host-edutrace_session` com `Secure`, o que impede que subdomínios o sobrescrevam. Fora de produção o nome é `edutrace_session`.
* **Falha de banco não derruba a sessão.** O guard responde 503, e não 401, quando o banco não responde.

## 7. CSRF, CORS e cabeçalhos

* **CSRF** (`back/src/common/csrf-protection.ts`): métodos que alteram estado são recusados com 403 se `Sec-Fetch-Site` for `cross-site` ou se há cookie de sessão sem o cabeçalho `X-Requested-With: XMLHttpRequest`. `SameSite=Lax` fica como defesa em profundidade (OWASP Cross-Site Request Forgery Prevention Cheat Sheet). Teste: `back/test/common/csrf-protection.spec.ts`.
* **CORS restrito** (`back/src/common/cors-options.ts`): só as origens de `FRONTEND_URL` recebem `Access-Control-Allow-Origin` e `Access-Control-Allow-Credentials`. As demais não recebem nenhum cabeçalho de CORS. Teste: `cors-options.spec.ts`.
* **Cabeçalhos da API** (`back/src/common/security-headers.ts`, Helmet 8): HSTS de 2 anos com `includeSubDomains`, `X-Frame-Options: DENY`, CSP `default-src 'none'` com `frame-ancestors 'none'` em produção, e `Cache-Control: no-store` em todas as respostas, porque trazem dados pessoais (OWASP HTTP Headers Cheat Sheet e REST Security Cheat Sheet).
* **Cabeçalhos do front** (`front/next.config.ts` e `front/src/proxy.ts`): HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, COOP `same-origin-allow-popups` (necessário ao popup do Google) e CSP com nonce por resposta. O nginx do host não deve repetir esses cabeçalhos (ver `docs/security/reverse-proxy.md`).

## 8. Limite de requisições

`ThrottlerModule` global (`back/src/app.module.ts`): 300 requisições por minuto por usuário, ou por IP quando não há sessão (`back/src/common/user-throttler.guard.ts`). Rotas de autenticação: 8 por minuto (`AUTH_THROTTLE`, `back/src/auth/constants/constants.ts`). `POST /users` e `POST /pei-entries` têm 60 por hora. O `trust proxy` é 1, para que o limite por IP enxergue o cliente e não o proxy. Os valores podem ser trocados por variáveis (ver [Variáveis-de-Ambiente](Variáveis-de-Ambiente)). Teste: `back/test/auth/auth.throttler.spec.ts`.

## 9. Dados pessoais e logs

* **Logs identificam o usuário por `user.id`.** Os registros do `Logger` do Nest em `back/src/auth` e `back/src/users` usam o id, não e-mail, CPF nem senha. O registro de falha da recuperação de senha não inclui o e-mail informado. Não há `console.log` em `back/src`; o único `console.error` é a mensagem fixa de falha de subida. Os `stack` de erro são registrados, e não há varredura que garanta que nenhuma exceção de biblioteca carregue dado pessoal na mensagem.
* **CPF mascarado** nas respostas de usuário e de relatório (`back/src/common/mask-cpf.ts`, `back/src/reports/reports.service.ts`).
* **Cache.** As respostas da API saem com `Cache-Control: no-store`.
* **Container sem root.** As imagens rodam com `USER node`, e o CI confere isso.

## 10. Dependências, análise estática e varredura dinâmica

| Controle | Onde está | Efeito |
|---|---|---|
| Dependabot | `.github/dependabot.yml` | PRs semanais, com carência de 7 dias para versões novas |
| Actions fixadas por SHA | `pr-checks.yml`, job `ci-dependencies-check` | PR que usa `uses:` sem SHA falha |
| Trivy nas imagens | `backend-pipeline.yml`, `frontend-pipeline.yml` | Relata CRITICAL e HIGH, mas **não bloqueia** (`exit-code: 0`) |
| SBOM CycloneDX | `publish-docker.yml`, job `sbom` | Inventário do back e do front, retido por 90 dias |
| Semgrep | `.github/workflows/semgrep.yml` | Semanal e manual, `--config auto`, SARIF no GitHub. Não bloqueia PR |
| OWASP ZAP baseline | `.github/workflows/owasp-zap.yml` | Semanal e manual, contra produção, relatório em issue. Regras em `.zap/rules.tsv`, nenhuma em FAIL |
| Lint, build e testes | `pr-checks.yml` | Gate de PR (`pr-checks-result`) |

Não há `npm audit` no CI: a verificação de dependências vem do Dependabot e do Trivy, e este último só informa. Toda supressão do Semgrep (`nosemgrep`) leva comentário com o motivo.

## 11. Regra de teste para controle de segurança

Nenhum controle de segurança entra sem o teste que o cobre, na mesma branch e no mesmo PR da mudança. Exemplos existentes: `back/test/auth/auth.guard.spec.ts` (sessão, papéis, estados restritos), `back/test/common/*.spec.ts` (CSRF, CORS, cabeçalhos, cookie, chave, pipe), `back/test/auth/compromised-password.service.spec.ts` (senha comum e vazada) e `front/src/utils/pageAccess.test.ts`. O gate de PR também verifica o que o Jest não alcança: cabeçalhos de segurança e CORS de uma imagem em execução, container sem root e imagem sem `.env`. Ver [Plano-de-Testes](Plano-de-Testes) e [Guia-DevSecOps](Guia-DevSecOps).

Uma correção de segurança também não pode abrir outra brecha: o controle novo não pode criar vazamento de informação (por exemplo, mensagens diferentes para conta existente e inexistente), negação de serviço ou caminho alternativo de acesso.

## 12. Limitações conhecidas

* A CSP da API só é aplicada em produção, porque bloquearia a interface do Swagger.
* O Portainer e o Nginx Proxy Manager usam a tag `latest`, e o Portainer monta o socket do Docker (ver [Modelagem-de-Ameaças](Modelagem-de-Ameaças)).
* O deploy de produção usa a tag `latest` das imagens. O workflow não implanta uma versão específica.
* O ZAP roda em modo passivo (baseline) e nenhum alerta derruba o job.
