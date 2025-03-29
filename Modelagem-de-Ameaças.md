## 1. Introdução
O documento de modelagem de ameaças auxilia na identificação de possíveis vulnerabilidades e riscos que podem comprometer a segurança do software. Ele permite antecipar e mitigar ameaças antes que causem impactos significativos, garantindo um desenvolvimento mais seguro e resiliente. Essa estratégia deve ser aplicada desde o início do ciclo de vida do software, integrando-se às práticas de segurança desde a fase de concepção até a manutenção, promovendo uma abordagem proativa na proteção contra ataques e falhas.

## 2. Identificação de Componentes do Sistema
A modelagem de ameaças será realizada levando em consideração os componentes:

* API do Prontuário Eletrônico: Gerencia todas as entradas e saídas de dados.
* Banco de Dados: Armazena os dados dos estudantes com necessidades especiais.
* Frontend (Interface Web): Interface que será utilizada por administradores, profissionais da área da saúde, professores, alunos e seus responsáveis.

## 3. Análise de Ameaças (STRIDE)
### 3.1 Spoofing (Falsificação de Identidade)
* **Ameaça:** Um atacante pode se passar por um usuário autorizado para acessar o sistema.
* **Cenário:** Alguém tenta acessar o sistema do prontuário eletrônico se passando por um profissional na área da saúde.
* **Mitigação:**
    1. Utilizar tokens JWT para autenticar requisições e garantir que somente usuários legítimos possam realizar ações no sistema.
    2. Monitorar atividades suspeitas, utilizando técnicas de rastreabilidade.

### 3.2 Tampering (Alteração de Dados)
* **Ameaça:** Modificação não autorizada de dados no sistema.
* **Cenário:** Um funcionário tenta modificar um laudo médico sem permissão.
* **Mitigação:**
    1. Implementar controle de acesso baseado em papéis (RBAC), garantindo que apenas usuários autorizados possam editar informações críticas.
    2. Usar logs imutáveis para registrar qualquer alteração nós laudos.

### 3.3 Repudiation (Repúdio)
* **A3meaça:** Um usuário realiza uma ação e nega sua autoria posteriormente.
* **Cenário:** Um funcionário nega ter alterado o laudo médico.
* **Mitigação:**
    1. Manter logs detalhados e protegidos que registram todas as ações dos usuários (quem fez o que e quando).
    2. Garantir que esses logs sejam imutáveis e auditáveis.

### 3.4 Information Disclosure (Divulgação de Informações)
* **Ameaça:** Acesso não autorizado a informações sensíveis.
* **Cenário:** Um usuário não autorizado acessa informações de laudos.
* **Mitigação:**
    1. Implementar controles de acesso rigorosos para garantir que apenas usuários autorizados possam visualizar dados sensíveis.
    2. Garantir que as comunicações entre cliente e servidor utilizem HTTPS (TLS) e certificados SSL.

### 3.5 Denial of Service (Negação de Serviço)
* **Ameaça:** O sistema é sobrecarregado, tornando-o indisponível.
* **Cenário:** Um atacante envia múltiplas requisições para a API sobrecarregando o sistema e impedindo que funcionários o utilizem.
* **Mitigação:**
    1. Implementar limitação de requisições de cada usuário individualmente por segundo.
    2. Usar um  Web Application Firewalls (WAF) para bloquear tráfego suspeito e detectar anomalias.

### 3.6 Elevation of Privilege (Elevação de Privilégio)
* **Ameaça:** Um usuário comum consegue elevar seus privilégios para um nível administrativo.
* **Cenário:** Um usuário normal consegue modificar um laudo médico sem a devida permissão.
* **Mitigação:**
    1. Implementar controle de acesso granular, garantindo que os usuários só tenham os privilégios estritamente necessários.
    2. Revisar frequentemente as permissões de usuários para evitar concessões desnecessárias de privilégios.

## 4. Resumo das Ameaças e Medidas de Mitigação
| **Ameaça**                | **Componente Impactado** | **Mitigação**                                                                 |
|-----------------------|----------------------|---------------------------------------------------------------------------|
| _Spoofing_              | API          | Uso de JWTs, monitoramento de acessos       |
| _Tampering_             | API e Banco de Dados  | RBAC, logs imutáveis, validação de permissões                             |
| _Repudiation_           | API e Banco de Dados  | Logs detalhados e protegidos                                              |
| _Information Disclosure_| API e Banco de Dados  | HTTPS, SSL e controle de acesso granular                                        |
| _Denial of Service_     | API    | Limitação de taxa de requisição, WAF e monitoramento de anomalias                   |
| _Elevation of Privilege_| API      | Princípio do privilégio mínimo, revisão de permissões                     |

## 5. Conclusão
O documento de modelagem de ameaças tem como objetivo aumentar a segurança do software de forma abrangente, definindo estratégias para mitigar possíveis ameaças e reduzir vulnerabilidades. Dessa forma, caso venham a ocorrer incidentes, poderão ser resolvidos de maneira eficiente e rápida, minimizando impactos e assegurando a continuidade das operações. A aplicação contínua dessa prática ao longo do ciclo de vida do software contribui para um ambiente mais seguro e resiliente frente a novos desafios e ameaças emergentes.
