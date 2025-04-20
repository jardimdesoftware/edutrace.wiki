## 1. Introdução 

### 1.1 Objetivos
Esse documento tem como objetivo fornecer uma descrição dos requisitos para o Prontuário Eletrônico para Estudantes com Necessidades Educacionais Específicas. Por meio deste, facilita a comunicação entre as partes interessadas (equipes de desenvolvimento, clientes, stakeholders), garantindo que todos tenham a mesma compreensão dos requisitos. 

### 1.2 Escopo
Este projeto tem como objetivo desenvolver um sistema de prontuário eletrônico seguro, responsivo e especializado no atendimento a estudantes com necessidades educacionais específicas. A plataforma permitirá o armazenamento e gerenciamento seguro de laudos, documentos e informações acadêmicas e de saúde, além de possibilitar o acompanhamento pedagógico, a avaliação de desempenho e o registro de crises ou surtos. O sistema garantirá privacidade, acessibilidade e suporte personalizado, assegurando que profissionais autorizados possam oferecer um atendimento mais eficiente e direcionado.

## 2. Descrição Geral

### 2.1 Perfis de Usuários
O sistema contará com três níveis principais de acesso, definidos de acordo com as responsabilidades e a natureza das informações que cada grupo de usuários precisa acessar. Esses níveis garantem a segurança e a privacidade dos dados, respeitando os princípios da LGPD (Lei Geral de Proteção de Dados).

* Profissionais da Saúde
1. Acesso completo aos dados sensíveis dos estudantes, como laudos médicos, históricos de crises, avaliações psicológicas e registros clínicos.
2. Permissão para adicionar e editar informações de saúde.
3. Visualização do histórico acadêmico, PEI e observações pedagógicas.

* Profissionais da Educação
1. Acesso às informações pedagógicas dos estudantes, como plano de ensino individualizado (PEI), desempenho escolar, comentários colaborativos e registro de ocorrências em sala.
2. Não têm acesso a laudos médicos ou dados clínicos sensíveis.
3. Permissão para adicionar observações, acompanhar evolução acadêmica e colaborar com os demais profissionais.

* Professores(as)
1. Criação do PEI do estudante.
2. Acesso às informações pedagógicas dos estudantes, como plano de ensino individualizado (PEI), desempenho escolar, comentários colaborativos e registro de ocorrências em sala.
3. Não têm acesso a laudos médicos ou dados clínicos sensíveis.
4. Permissão para adicionar observações, acompanhar evolução acadêmica e colaborar com os demais profissionais.

* Famílias
1. Acesso restrito às informações gerais do aluno, como histórico escolar, plano de ensino e comunicações escolares.
2. Não têm acesso a informações clínicas ou laudos.
3. Possuem visão limitada, apenas leitura, sem permissão para edição ou inserção de dados.

### 2.2 Requisitos Funcionais 
| Código | Requisito | História do Usuário | Prioridade | Critério de Aceitação | Cenários | Observações |
| --- | --- | --- | --- | --- | --- | --- |
| RF01 | Login de usuários | Como usuário (de qualquer perfil), quero fazer login no sistema, para acessar as funcionalidades de acordo com meu perfil. | Prioridade | O sistema permite login com e-mail e senha. Profissionais da saúde tem acesso completo; outros perfis têm acessos restritos conforme sua função. | Cenário 1: Profissional da saúde faz login e acessa tudo. Cenário 2: Profissionais da educação fazem login e acessam funcionalidades educacionais. Cenário 3: Família faz login e tem acesso a algumas informações sobre o desenvolvimento do estudante Cenário 4: Algum usuário tenta fazer login com algum e-mail ou senha errado, o sistema informa o que está incorreto. | |
| RF02 | Cadastro de Anamnese | Como profissional da saúde, quero preencher um checklist de anamnese de acordo com as informações do estudante, que após salvo fique imutável e gere um relatório. | Prioridade | O checklist pode ser preenchido uma única vez por estudante. Após o envio, gera automaticamente um relatório e fica apenas disponível para leitura. | Cenário 1: Psicólogo preenche checklist de anamnese e salva. Cenário 2: Profissional tenta editar anamnese salva e não consegue. Cenário 3: Usuário tenta salvar anamnese sem preencher alguma informação, o sistema informa o erro e pede pra ele preencher. | |
| RF03 | Notificações de ocorrências | Como usuário, quero visualizar tudo que foi atualizado dentro do sistema, desde uma triagem até um comentário atribuído á algum aluno. | Prioridade | O sistema disponibiliza um campo de notificações para o usuário visualizar tudo que houver relacionado ao usuário | Cenário 1: Professor faz um comentário a um estudante, logo chega notificação a um outro usuário informando a atualização. Cenário 2: Profissional da saúde faz uma anamnese, logo chega notificação a um outro usuário informando a atualização. | |
| RF04 | Realização da triagem | Como profissional da saúde, quero registrar triagens para iniciar o fluxo. | Prioridade | Apenas profissionais da saúde têm acesso a criação da triagem e anexando o laudo nela. | Cenário 1: Terapeuta preenche triagem e anexa laudo. Cenário 2: Profissional autorizado acessa arquivos anexados. Cenário 3: Profissional tenta concluir triagem sem anexar o laudo e não consegue, o sistema informa que não é possível realizar uma triagem sem o laudo. | |
| RF05 | Cadastro de PEI (Plano de Ensino Individualizado) | Como profissional da educação, quero preencher um checklist para o PEI do estudante, para organizar seu plano individualizado. | Prioridade | O sistema apresenta um checklist com campos obrigatórios, e permite salvar o PEI como relatório. | Cenário 1: Professor preenche e envia PEI. Cenário 2: Usuário acessa PEI apenas como visualização. | |
| RF06 | Comentários no sistema | Como usuário, quero adicionar comentários no sistema, para colaborar no acompanhamento dos estudantes. | Prioridade | Todos os profissionais visualizam e podem adicionar comentários. Os comentários são classificados como intercorrência ou comentário de rotina e são registrados com data, autor e tipo de profissional. além de permitir o usuário anexar algo à recorrência. | Cenário 1: Professor envia comentário sobre desempenho de aluno. Cenário 2: Terapeuta visualiza comentário. Cenário 3: Usuário informa qual o tipo de comentário. Cenário 4: Profissional da saúde consulta o histórico de intercorrências. Cenário 5: Usuário registra intercorrência sem anexo. | |
| RF07 | Geração de Relatório Multiprofissional da Saúde | Como profissional da saúde, quero gerar um relatório final que reúna dados de anamnese, triagem e crises, com checklist de encerramento. | Prioridade | O sistema compila informações das outras abas e apresenta checklist final de conclusão do acompanhamento. | Cenário 1: Psicólogo gera relatório a partir dos dados disponíveis. Cenário 2: Profissional preenche checklist final de encerramento e baixa relatório. Cenário 3: Usuário tenta baixar relatório completo sem preencher anamnese, o sistema informa que não é possível pois está faltando algum documento ser preenchido.|  |
| RF08 | Cadastro de Laudos | Como profissional da saúde, quero cadastrar laudos no perfil do estudante, para compor seu histórico clínico. | Prioridade | Apenas profissionais autorizados podem cadastrar laudos que devem estar em formato pdf, jpeg ou png. O sistema armazena de forma segura e com registro de data e autor. | Cenário 1: Psicólogo adiciona laudo ao prontuário do estudante. Cenário 2: Profissional da saúde tenta adicionar laudo no formato incorreto e é informado que o formato está errado | |
| RF09 | Consulta de Laudos e Relatórios | Como profissional autorizado, quero consultar laudos e relatórios pedagógicos, para acompanhar a evolução dos estudantes. | Prioridade | Apenas profissionais autorizados podem acessar e visualizar laudos e relatórios pedagógicos. | Cenário 1: Psicólogo acessa laudo de um estudante. Cenário 2: Usuário que não possui acesso tenta acessar um laudo e é impedido por falta de permissão. | |
| RF10 | Exportação de Relatórios | Como profissional autorizado, quero exportar relatórios em PDF, para facilitar compartilhamento com a equipe ou responsáveis. | Prioridade | O sistema oferece botão de exportar em PDF em cada relatório. | Cenário 1: Psicólogo exporta relatório multiprofissional. Cenário 2: Coordenador pedagógico exporta PEI em PDF. Cenário 3: Usuário exporta anamnese. Cenário 4: Usuário exporta triagem. |  |

### 2.3 Requisitos Não Funcionais

2.3.1 Segurança
* O sistema deve criptografar todos os dados sensíveis armazenados, incluindo laudos e relatórios clínicos.
* Autenticação por senha forte e autenticação de dois fatores para profissionais da saúde.
* Implementação de logs de acesso para auditoria de visualizações e alterações nos prontuários.

2.3.2 Privacidade
* Os dados devem estar em conformidade com a LGPD, com acesso restrito conforme o perfil de usuário.
* Informações sensíveis devem ser visíveis apenas para os profissionais da saúde, com controle rigoroso de permissões.

2.3.3 Usabilidade
* A interface deve ser simples, responsiva e acessível para usuários com diferentes níveis de familiaridade com tecnologia.
* Navegação intuitiva, com menus claros e estrutura lógica de informações.

2.3.4 Desempenho
* O sistema deve carregar as principais páginas em até 10 segundos, mesmo com uma base de dados com centenas de usuários.
* A aplicação deve manter estabilidade com múltiplos acessos simultâneos durante horários de pico escolar.

2.3.5 Manutenibilidade
* O código-fonte deve seguir boas práticas de desenvolvimento, facilitando atualizações futuras.
* A documentação técnica e funcional deve estar sempre atualizada.