## 1. Introdução
A modelagem de ameaças identifica o que o EduTrace precisa proteger, por onde um atacante pode agir e qual controle do código ou da infraestrutura responde a cada ameaça. O método é o STRIDE aplicado aos componentes e às fronteiras de confiança abaixo. Cada mitigação cita o arquivo onde o controle existe, e o que ainda não está coberto aparece como risco residual na seção 6. As práticas gerais estão em [Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro](Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro), a arquitetura em [Documento-de-Arquitetura-de-Desenvolvimento](Documento-de-Arquitetura-de-Desenvolvimento) e os papéis em [Perfis-e-Permissões](Perfis-e-Permissões).

## 2. Ativos

| Ativo | Onde fica | Por que importa |
|---|---|---|
| Dados de estudantes com deficiência: triagem, anamnese, estudo de caso, PAEE, PEI, encaminhamentos ao AEE | PostgreSQL (`pgdata`), acessados pela API | Dados pessoais e de saúde. Vazamento ou alteração causa dano direto ao estudante |
| Cadastro de usuários: nome, CPF, e-mail, perfil, vínculo com Conta Google | Tabela `User` | Dado pessoal e base da autorização |
| Sessões e credenciais: hash de senha, `jti` de sessão, códigos de recuperação, tokens de ativação | Tabelas `User` e `Session` | Quem as controla se passa por outro usuário |
| `SECRET_KEY` (assina o JWT), credenciais do SMTP, `GOOGLE_CLIENT_ID`, segredos do deploy (`OCI_*`) | Variáveis de ambiente do host e GitHub Secrets | Comprometimento permite forjar sessões ou controlar o deploy |
| Imagens de contêiner | GHCR (`ghcr.io/jardimdesoftware/edutrace-*`) | O que está no registro é o que roda em produção |
| Host OCI: nginx, Docker, volumes | Servidor de produção | Ponto único de entrada e de execução |
| Observabilidade: logs e métricas | Loki, Prometheus, Grafana | Os logs não devem carregar dado pessoal |

## 3. Arquitetura e fronteiras de confiança

```mermaid
flowchart LR
  subgraph Internet["Internet (não confiável)"]
    U["Usuário (navegador)"]
    ATK["Atacante"]
  end
  subgraph Ext["Serviços externos"]
    G["Google (tokeninfo, login)"]
    P["Pwned Passwords"]
    S["Servidor SMTP"]
    GH["GitHub Actions e GHCR"]
  end
  subgraph Host["Host OCI"]
    N["nginx (TLS)"]
    subgraph Docker["Docker, rede app-net"]
      F["Frontend Next.js"]
      B["API NestJS"]
      D[("PostgreSQL 15")]
    end
    subgraph Ops["Operação"]
      PT["Portainer (socket Docker)"]
      NPM["Nginx Proxy Manager"]
      OBS["Prometheus, Loki, Promtail, Grafana"]
    end
  end
  U -->|HTTPS| N
  ATK -.->|HTTPS| N
  N --> F
  N --> B
  F -->|API_URL interna| B
  B -->|Prisma| D
  B -->|validar credencial| G
  B -->|prefixo SHA-1| P
  B -->|e-mail| S
  GH -->|SSH e pull da imagem| Host
  OBS -.->|logs dos contêineres| Docker
  PT -.->|socket| Docker
```

Fronteiras: (1) Internet e nginx; (2) nginx e contêineres; (3) API e banco; (4) API e serviços externos; (5) GitHub e host; (6) ferramentas de operação e o Docker do host.

## 4. Componentes e superfície de ataque

* **Navegador do usuário:** executa o front. Superfície: XSS, sequestro de sessão, phishing.
* **nginx do host OCI:** termina o TLS e encaminha para os contêineres. O workflow de deploy remove a versão do cabeçalho `Server` (`docs/security/reverse-proxy.md`). Os cabeçalhos de segurança vêm da aplicação.
* **Frontend Next.js** (`front/`): CSP com nonce por resposta, controle de página por perfil (`front/src/proxy.ts`, `front/src/utils/pageAccess.ts`).
* **API NestJS** (`back/`): todas as rotas, o login (senha e Google), a recuperação de senha, o envio de e-mail. É a fronteira de autorização efetiva.
* **PostgreSQL:** em produção não publica porta (`docker-compose-prod.yml`). Em dev publica `PORT_MACHINE_DB` em todas as interfaces.
* **Google:** login por credencial, validada no `tokeninfo` pela API.
* **SMTP:** envia códigos de recuperação, links de ativação e avisos de bloqueio e de vínculo.
* **GitHub Actions e GHCR:** constroem, varrem (Trivy, não bloqueante) e publicam as imagens; o `deploy-oci.yml` entra no host por SSH.
* **Portainer e Nginx Proxy Manager:** ficam na rede externa `proxy-net`. Ambos usam a tag `latest`. O Portainer monta `/var/run/docker.sock` e publica as portas 9443, 9000 e 8000 sem restrição de IP; o NPM publica 80, 443 e 81.
* **Observabilidade:** Prometheus, Loki e Grafana publicam em `127.0.0.1`. O Promtail monta o socket do Docker para ler logs. A senha do Grafana é obrigatória no compose.

## 5. Análise de ameaças (STRIDE)

### 5.1 Spoofing (falsificação de identidade)
* **Ameaça:** alguém se passa por outro usuário, por força bruta, credencial vazada, token roubado ou conta Google falsa.
* **Cenário:** tentativa de entrar como profissional de saúde ou NAPNE para ler anamneses.
* **Mitigação:**
    1. Bloqueio da conta após 5 falhas (15 a 60 minutos) e limite de 8 requisições por minuto nas rotas de autenticação (`back/src/auth/auth.service.ts`, `AUTH_THROTTLE`).
    2. Mensagem única para e-mail inexistente e senha errada, com custo de CPU igualado por hash descartável. A recuperação de senha responde no mesmo tempo para conta existente e inexistente.
    3. Recusa de senha comum ou vazada (`back/src/auth/compromised-password.service.ts`).
    4. Login Google validado no `tokeninfo`, identidade pelo `sub`, domínio institucional pelo claim `hd`.
    5. JWT de 1 hora com `jti` registrado em `Session`; uma sessão ativa por conta; cookie `HttpOnly`, `SameSite=Lax` e, em produção, `__Host-` com `Secure`.
    6. `validateSecretKey()` impede subir com chave curta ou de exemplo (`back/src/common/validate-secret-key.ts`).

### 5.2 Tampering (alteração de dados)
* **Ameaça:** modificação não autorizada de dados de estudantes ou de código/imagens da cadeia de entrega.
* **Cenário:** um usuário sem o perfil adequado edita uma ficha, ou envia no corpo um campo que não deveria gravar.
* **Mitigação:**
    1. Allowlist de perfis por rota com `@AllowLevels`, negação por padrão e papéis lidos do banco a cada requisição (`back/src/auth/auth.guard.ts`).
    2. `ValidationPipe` com `whitelist` e `forbidNonWhitelisted` (`back/src/common/validation-pipe.ts`): campo fora do DTO retorna 400.
    3. CSRF: recusa de `Sec-Fetch-Site: cross-site` e exigência de `X-Requested-With` com cookie de sessão (`back/src/common/csrf-protection.ts`); CORS restrito a `FRONTEND_URL`.
    4. Histórico de versões dos formulários (máximo de 5 versões), que preserva o conteúdo anterior.
    5. Cadeia de entrega: Actions fixadas por SHA, Dependabot com carência, imagens publicadas por digest. Risco residual na seção 6.

### 5.3 Repudiation (repúdio)
* **Ameaça:** um usuário nega ter feito uma alteração.
* **Cenário:** um profissional nega ter editado uma anamnese.
* **Mitigação:**
    1. Os registros de ficha guardam o autor, e as versões dos formulários mantêm o conteúdo anterior.
    2. O `Session` registra uso (`last_used_at`) e contexto da sessão (IP e agente).
    3. Logs de eventos de segurança (bloqueio, vínculo de Conta Google, falha de sessão) identificam o usuário por `user.id`.
    4. **Limite:** não há trilha de auditoria imutável de toda leitura e escrita. Os logs do Loki têm a retenção que o operador configurar.

### 5.4 Information Disclosure (divulgação de informações)
* **Ameaça:** acesso indevido a dados pessoais e de saúde.
* **Cenário:** um perfil sem permissão lê anamneses, ou a resposta de erro revela que uma conta existe.
* **Mitigação:**
    1. Autorização por perfil no back, com espelho no front (`pageAccess.ts`) que só melhora a experiência. A anamnese é restrita (ver [Perfis-e-Permissões](Perfis-e-Permissões)).
    2. TLS no nginx, HSTS de 2 anos nas duas camadas, `Cache-Control: no-store` nas respostas da API e CPF mascarado em respostas de usuário e de relatório.
    3. CSP restritiva na API e CSP com nonce no front; `X-Frame-Options: DENY`.
    4. Swagger desligado em produção; token de ativação no fragmento da URL, fora de log de acesso.
    5. Logs com `user.id`, sem e-mail, CPF ou senha. O Promtail coleta os logs dos contêineres, então o conteúdo registrado importa.
    6. O banco não publica porta em produção.

### 5.5 Denial of Service (negação de serviço)
* **Ameaça:** sobrecarga da API ou bloqueio de contas legítimas.
* **Cenário:** rajada de requisições ao login ou a `POST /users`.
* **Mitigação:**
    1. Limite global de 300 requisições por minuto por usuário (ou IP), 8 nas rotas de autenticação e 60 por hora em `POST /users` e `POST /pei-entries` (`back/src/app.module.ts`). `trust proxy` igual a 1 para o limite por IP enxergar o cliente.
    2. A capacidade foi medida com k6 em produção (`evidencias/RELATORIO-K6-CAPACIDADE-2026-11-11.md`).
    3. Falha de banco devolve 503 sem derrubar a sessão.
    4. O bloqueio de conta é temporário e crescente, não permanente.
    5. **Limite:** não há WAF no repositório; a proteção de borda depende do nginx e do provedor.

### 5.6 Elevation of Privilege (elevação de privilégio)
* **Ameaça:** um usuário comum obtém acesso de administrador ou de outro perfil.
* **Cenário:** adulterar o token, enviar `roles` no corpo ou chamar uma rota nova sem declaração de perfil.
* **Mitigação:**
    1. Rota sem `@AllowLevels` ou `@AllowAnyLevel` responde 403; o teste `back/test/auth/decorators/allow-levels.decorator.spec.ts` fixa as listas de rotas públicas e de qualquer nível.
    2. Papéis vêm do banco, não do token; token reassinado com outro `sub` é recusado (OWASP ASVS 5.0, requisito 8.3.2).
    3. A troca de papéis revoga as sessões do usuário.
    4. Com `must_change_password` ou cadastro Google incompleto, o token só abre as rotas necessárias para concluir o fluxo.
    5. O administrador inicial nasce com troca de senha obrigatória, e o seed recusa senha comum.

## 6. Superfície de operação e cadeia de entrega

| Risco | Evidência | Situação |
|---|---|---|
| Portainer com socket do Docker | `docker-compose-portainer.yml`: `/var/run/docker.sock`, portas 9443, 9000 e 8000 sem bind de IP | Quem controla o Portainer controla o host. Mitigação existente: `read_only`, `no-new-privileges`, comentário e supressão do Semgrep explicando o uso. O acesso à interface depende da rede do host |
| Portainer e NPM com `latest` | `portainer/portainer-ce:latest`, `jc21/nginx-proxy-manager:latest` | Versão muda sem revisão. Risco aceito |
| NPM sem `read_only` | `docker-compose-proxmox.yml` | A imagem não sobe com sistema de arquivos somente leitura. Permanece `no-new-privileges` |
| Promtail com socket do Docker | `docker-compose-observability.yml` | Leitura de logs por socket; mesma classe de risco do Portainer |
| Deploy por `latest` | `deploy-oci.yml` puxa `:latest` | O que o pipeline publicou por último é o que roda. Há healthcheck e rollback para a imagem anterior |
| Trivy não bloqueante | `exit-code: 0` nos pipelines | Vulnerabilidade crítica na imagem não impede a publicação |
| Segredos do deploy | `OCI_HOST`, `OCI_USER`, `OCI_SSH_PRIVATE_KEY`, `OCI_SSH_KNOWN_HOSTS` | Chave SSH em `RUNNER_TEMP`, `known_hosts` fixo. Comprometer o repositório permite acessar o host |
| Seed a cada subida | `CMD` do `back/Dockerfile` | Idempotente; só cria o administrador se não houver nenhum |
| Configuração do Prometheus e do Loki | referenciada em `../prometheus/`, fora do repositório | Não auditável a partir do código |

## 7. Resumo das ameaças e mitigações

| **Ameaça** | **Componente impactado** | **Mitigação (controle no código)** |
|---|---|---|
| _Spoofing_ | API, Google, SMTP | Bloqueio por tentativas, limite de 8/min, senha vazada recusada, sessão com `jti`, cookie `__Host-` |
| _Tampering_ | API, banco, pipeline | `@AllowLevels`, `ValidationPipe` com whitelist, CSRF, CORS, versões de formulário, Actions por SHA |
| _Repudiation_ | API, banco | Autoria nos registros, versões de formulário, logs de segurança com `user.id`. Sem auditoria imutável |
| _Information Disclosure_ | API, front, banco, logs | Autorização por perfil, TLS e HSTS, `no-store`, CPF mascarado, CSP, Swagger off, porta do banco fechada |
| _Denial of Service_ | API, nginx | Throttler por usuário e por IP, 503 em falha de banco, teste de capacidade com k6 |
| _Elevation of Privilege_ | API, Portainer | Negação por padrão, papéis do banco, revogação na troca de papéis. Portainer com socket do Docker é risco residual |

## 8. Conclusão
O modelo é revisto quando entra um novo componente, uma nova integração externa ou um novo perfil. O risco residual de maior impacto está na camada de operação (Portainer com o socket do Docker, imagens `latest`), não na aplicação, onde a autorização, a sessão e a validação de entrada têm controle e teste próprios.
