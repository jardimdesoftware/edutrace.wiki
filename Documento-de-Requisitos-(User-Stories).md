## 1. Introdução

### 1.1 Objetivos
Esse documento tem como objetivo fornecer uma descrição dos requisitos para o Prontuário Eletrônico para Estudantes com Necessidades Educacionais Específicas. Por meio deste, facilita a comunicação entre as partes interessadas (equipes de desenvolvimento, clientes, stakeholders), garantindo que todos tenham a mesma compreensão dos requisitos.

### 1.2 Escopo
Este projeto tem como objetivo desenvolver um sistema de prontuário eletrônico seguro, responsivo e especializado no atendimento a estudantes com necessidades educacionais específicas. A plataforma permite o cadastro de estudantes e o registro de triagem, anamnese, estudo de caso, Plano de Atendimento Educacional Especializado (PAEE), Plano Educacional Individualizado (PEI) e anotações multiprofissionais, além do atendimento pelo Atendimento Educacional Especializado (AEE) e da geração de relatórios em PDF. O acesso a cada informação depende do perfil do usuário.

## 2. Descrição Geral

### 2.1 Perfis de Usuários
O sistema tem **seis níveis de acesso**, definidos conforme a responsabilidade de cada grupo e a natureza das informações que ele precisa acessar, em linha com a LGPD (Lei Geral de Proteção de Dados). A matriz completa por funcionalidade e por página está em [Perfis e Permissões](Perfis-e-Permissões).

| Id | Perfil | Resumo do que faz |
| --- | --- | --- |
| 1 | Administrador | Gerencia contas e papéis (cadastro, edição, desativação e exclusão). Não lê fichas de estudantes. |
| 2 | Estudante/Família | Lê apenas as próprias fichas e anotações; altera a própria conta. Não vê o histórico de versões nem quem editou. |
| 3 | Profissional da Educação | Cria e mantém o PEI; escreve anotações; lê as fichas, exceto a anamnese. |
| 4 | Profissional da Saúde | Registra a triagem; lê anamnese, estudo de caso, PAEE e PEI; escreve anotações. |
| 5 | Profissional NAPNE | Cadastra estudantes, define o responsável, registra triagem e anamnese, encaminha ao AEE. |
| 6 | Professor do AEE | Assume o atendimento, escreve o estudo de caso e o PAEE, recebe os encaminhamentos. |

Os papéis 3, 4, 5 e 6 podem ser acumulados na mesma conta; Administrador e Estudante/Família ficam sozinhos. Contas com e-mail do domínio de estudantes só podem ser Estudante/Família.

### 2.2 Requisitos Funcionais

Cada requisito traz uma história de usuário e critérios de aceite que correspondem ao comportamento do código. Os códigos RF01 a RF10 são mantidos da versão anterior do documento; RF11 em diante são novos.

#### 2.2.1 Requisitos originais (revisados)

| Código | Requisito | História do Usuário | Critérios de aceite |
| --- | --- | --- | --- |
| RF01 | Login de usuários | Como usuário de qualquer perfil, quero entrar no sistema para acessar as funcionalidades do meu perfil. | O login usa e-mail e senha. Credenciais inválidas recebem erro sem distinguir conta inexistente de senha incorreta. Após 5 falhas a conta é bloqueada por 15 minutos, dobrando o prazo até 60 minutos, com e-mail de aviso. Conta excluída é recusada. Cada login encerra as sessões anteriores. |
| RF02 | Anamnese | Como Profissional NAPNE, quero preencher a anamnese do estudante para registrar seu histórico de desenvolvimento. | Apenas o NAPNE cria, edita e exclui. Existe uma anamnese por estudante (e-mail único). Leem: NAPNE, Saúde, Professor do AEE e o próprio estudante; o Profissional da Educação não lê. A anamnese **não é mais imutável**: cada edição gera uma versão (ver RF18), até o limite de 5. |
| RF03 | Notificações | Como Professor do AEE, quero ser avisado quando um estudante é encaminhado a mim ou retirado de mim. | **Substitui** a notificação geral de ocorrências. O aviso existe apenas para encaminhamentos ao AEE (ver RF14). Não há notificação de comentários, triagens ou anamneses. |
| RF04 | Triagem | Como Profissional da Saúde ou NAPNE, quero registrar a triagem do estudante para iniciar o fluxo. | Apenas Saúde (4) e NAPNE (5) criam, editam e excluem. O e-mail do estudante é único na triagem. Educação, Saúde, NAPNE e AEE listam; o estudante lê a própria. **Não há anexo de laudo**: a triagem guarda o campo de texto opcional `report` (descrição ou link do laudo, sem upload de arquivo) e os campos de necessidades e deficiências. |
| RF05 | PEI | Como Profissional da Educação, quero registrar o PEI do estudante por semestre e disciplina. | Detalhado em RF16. |
| RF06 | Anotações | Como profissional, quero escrever anotações sobre o estudante para colaborar no acompanhamento. | Detalhado em RF17. |
| RF07 | Relatório multiprofissional | Como profissional, quero gerar um relatório que reúna as fichas do estudante. | Detalhado em RF22. |
| RF08 | Cadastro de laudos | Como Profissional da Saúde, quero cadastrar laudos no perfil do estudante. | **Não implementado.** Não há módulo de upload de arquivos no back; o schema não guarda anexos. |
| RF09 | Consulta de laudos | Como profissional autorizado, quero consultar laudos e relatórios. | **Não implementado** para laudos pelo mesmo motivo de RF08. A consulta de relatórios é o PDF de RF22; o acesso é restrito aos perfis 3, 4, 5 e 6. |
| RF10 | Exportação em PDF | Como profissional autorizado, quero exportar relatórios em PDF. | Detalhado em RF22. |

#### 2.2.2 Novos requisitos

| Código | Requisito | História do Usuário | Critérios de aceite |
| --- | --- | --- | --- |
| RF11 | Cadastro de estudante pelo NAPNE | Como Profissional NAPNE, quero cadastrar um estudante para iniciar o acompanhamento. | O NAPNE só cria conta com papel Estudante/Família; o Administrador cria qualquer papel. O CPF deve ser válido. CPF, e-mail e matrícula são únicos (o CPF vale por tipo de conta, ver [Perfis e Permissões](Perfis-e-Permissões)). Matrícula e curso só existem para estudante. A conta nasce sem senha conhecida e recebe um link de ativação válido por 24 horas. Ao receber o papel de estudante, a conta entra na fila de atendimento (em espera). O limite é de 60 cadastros por hora. |
| RF12 | Responsável pelo estudante | Como Profissional NAPNE, quero definir o responsável pedagógico de um estudante para identificar quem o acompanha. | Só o NAPNE define. O responsável pode ser um servidor com papel 3, 5 ou 6, ou um responsável externo (nome, telefone e CPF). O estudante não pode ser o próprio responsável. Só o NAPNE vê o contato do responsável externo. Sair dos papéis 3, 5 e 6 limpa o responsável. O NAPNE também define matrícula e curso. |
| RF13 | Atendimento pelo Professor do AEE | Como Professor do AEE, quero assumir o atendimento de um estudante em espera e encerrá-lo ao final. | Só estudante em espera pode ser assumido. O teto é de 15 atendimentos simultâneos por professor. Só o professor que assumiu encerra o atendimento. NAPNE e AEE podem reabrir um atendimento encerrado, que volta a "em espera" sem responsável. O NAPNE vê as estatísticas de atendimento. Remover o papel AEE ou excluir a conta de um professor com atendimento em curso é recusado. |
| RF14 | Encaminhamento ao AEE | Como Profissional NAPNE, quero encaminhar um estudante a um Professor do AEE para que o atendimento seja iniciado. | Só o NAPNE encaminha. É recusado se o estudante está encerrado, se o professor já o atende ou se o professor atingiu o teto de 15. Uma prévia desatualizada é recusada. O professor recebe um aviso do tipo atribuído ou removido e pode marcá-lo como visto. |
| RF15 | Estudo de caso e PAEE | Como Professor do AEE, quero registrar o estudo de caso e o PAEE do estudante. | Só o Professor do AEE cria, edita e exclui. Há um estudo de caso por estudante e um PAEE por estudante e semestre; duplicidade é recusada. Leem: Educação, Saúde, NAPNE e AEE; o estudante lê os próprios. Cada edição gera uma versão (RF18). |
| RF16 | PEI por semestre e disciplina | Como Profissional da Educação, quero registrar o PEI por semestre e disciplina. | Só a Educação (3) cria. Cada registro é único por estudante, semestre e disciplina entre os ativos. O limite é de 300 registros ativos por estudante e 60 criações por hora. Só o autor edita e exclui; excluir libera a vaga do limite. Leem: Educação, Saúde, NAPNE e AEE; o estudante lê os próprios. O PEI **não tem** histórico de versões. |
| RF17 | Anotações com edição | Como profissional, quero escrever e corrigir anotações sobre o estudante. | Educação, Saúde, NAPNE e AEE criam. O tipo é anotação (até 1000 caracteres) ou relato de conselho de classe (até 10000). Só o autor edita, até 10 edições, e o tipo não muda; as edições anteriores ficam guardadas. A listagem é paginada (20 por página, máximo 50) e aceita busca por termo. O estudante lê apenas as próprias. |
| RF18 | Histórico de versões dos formulários | Como profissional, quero consultar versões anteriores de um formulário para ver o que mudou. | Cobre Triagem, Anamnese, Estudo de caso e PAEE. A criação é a versão 1; a 6ª edição recebe 409, pois o limite é de 5 versões. Edição simultânea que disputa o mesmo número também recebe 409. Leem o histórico: Educação, Saúde, NAPNE e AEE (a anamnese exclui a Educação). O estudante não acessa o histórico e não vê quem editou. |
| RF19 | Desativação e exclusão com carência | Como Administrador, quero excluir uma conta com um prazo de recuperação. | A exclusão exige a senha do administrador (janela de reconfirmação de 10 minutos). Não é possível excluir a própria conta, o último administrador ou quem tem atendimento em curso. A conta fica marcada e as sessões são revogadas. Em 7 dias de carência o Administrador pode restaurá-la. Depois disso, uma rotina diária às 03:00 apaga a conta se ela não tem dado vinculado; se tem (anotações, estudo de caso, PAEE, PEI, triagem, anamnese, versões ou autoria), a conta é desativada e guardada sem prazo. A listagem oculta desativados por padrão e filtra por desativados ou em carência. |
| RF20 | Login com Google | Como usuário, quero entrar com minha Conta Google para não depender de senha. | Conta `@discente.ifpe.edu.br` verificada pelo Google é criada como Estudante/Família já vinculada. Conta institucional do domínio do IFPE vincula no primeiro login. Fora disso, o vínculo exige a senha atual. Uma Conta Google não vincula a duas contas. Conta criada pelo Google deve completar o cadastro (CPF válido e senha) antes de usar o sistema. Vincular e desvincular enviam aviso por e-mail. |
| RF21 | Definição e recuperação de senha | Como usuário, quero definir minha senha na ativação e recuperá-la se esquecer. | A ativação usa link de 24 horas. A recuperação envia um código de 6 dígitos com validade de 15 minutos e no máximo 5 tentativas. A senha tem no mínimo 8 caracteres e é recusada se for comum ou constar em vazamentos conhecidos. Redefinir a senha desfaz o vínculo com o Google. Contas com troca obrigatória são levadas a `/alterar-dados`. As rotas de autenticação aceitam 8 requisições por minuto. |
| RF22 | Relatórios em PDF | Como profissional, quero gerar um PDF com as fichas do estudante. | Educação, Saúde, NAPNE e AEE geram. O relatório traz o nome e o CPF mascarado de quem gera. O PDF não inclui id, e-mail, hash de senha nem datas internas. |

### 2.3 Requisitos Não Funcionais

2.3.1 Segurança
* Senhas e códigos são guardados com hash bcrypt; a sessão usa JWT de 1 hora em cookie HttpOnly, com revogação no banco.
* Autorização por allowlist no back, com negação por padrão (ver [Perfis e Permissões](Perfis-e-Permissões)).
* Proteção CSRF, cabeçalhos de segurança e limite de requisições por usuário e por rota de autenticação.
* **Não implementados**: autenticação de dois fatores e log de auditoria de visualizações. O sistema registra apenas a última utilização de cada sessão.

2.3.2 Privacidade
* Os dados seguem a LGPD, com acesso restrito conforme o perfil. O estudante lê apenas o próprio dado.
* O CPF aparece mascarado nos relatórios.

2.3.3 Usabilidade
* A interface deve ser simples, responsiva e acessível para usuários com diferentes níveis de familiaridade com tecnologia.
* Navegação intuitiva, com menus claros e estrutura lógica de informações.

2.3.4 Desempenho
* O sistema deve carregar as principais páginas em até 10 segundos, mesmo com uma base de dados com centenas de usuários.
* A aplicação deve manter estabilidade com múltiplos acessos simultâneos durante horários de pico escolar.

2.3.5 Manutenibilidade
* O código-fonte deve seguir boas práticas de desenvolvimento, facilitando atualizações futuras.
* A documentação técnica e funcional deve estar sempre atualizada.
