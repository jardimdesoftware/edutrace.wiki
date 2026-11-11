# Manual do Usuário: EduTrace

**Prontuário Eletrônico para Estudantes com Necessidades Educacionais Específicas**

Este manual descreve, passo a passo, o que cada perfil faz no EduTrace. Os nomes de telas, botões e menus são os que aparecem na interface. A tabela completa de permissões está em [Perfis e Permissões](Perfis-e-Permissões). Para subir o ambiente e testar, veja o [Guia de execução](Guia-de-Execução-e-Configuração-com-Docker-e-Docker-Compose) e o [Guia de Testes de Usuário](Guia-de-Testes-de-Usuario).

## Índice

1. [Introdução](#1-introdução)
2. [Acesso ao sistema](#2-acesso-ao-sistema)
3. [Navegação geral](#3-navegação-geral)
4. [Administrador](#4-administrador)
5. [Estudante/Família](#5-estudantefamília)
6. [Profissional da Educação](#6-profissional-da-educação)
7. [Profissional da Saúde](#7-profissional-da-saúde)
8. [Profissional NAPNE](#8-profissional-napne)
9. [Professor do AEE](#9-professor-do-aee)
10. [Recursos comuns aos formulários](#10-recursos-comuns-aos-formulários)
11. [Solução de problemas](#11-solução-de-problemas)
12. [Contato e suporte](#12-contato-e-suporte)

---

## 1. Introdução

O EduTrace centraliza as informações de estudantes com necessidades educacionais específicas e organiza o acompanhamento entre escola, saúde, NAPNE, Atendimento Educacional Especializado (AEE) e família. O acesso a cada informação depende do perfil da conta.

### 1.1. Perfis

| Perfil | O que faz no sistema |
|---|---|
| Administrador | Cadastra contas, altera papéis, desativa e reativa contas. Não lê as fichas dos estudantes. |
| Estudante/Família | Consulta as próprias fichas e altera os dados da própria conta. Não cria nem edita registros. |
| Profissional da Educação | Consulta as fichas (exceto a Anamnese), cria o PEI e escreve Anotações Multiprofissionais. |
| Profissional da Saúde | Cria e edita a Triagem, consulta a Anamnese e as demais fichas e escreve Anotações. |
| Profissional NAPNE | Cadastra estudantes, cria e edita Triagem e Anamnese, define o responsável pedagógico, encaminha ao AEE e acompanha as estatísticas de atendimento. |
| Professor do AEE | Assume e encerra atendimentos, cria Estudo de Caso e PAEE, consulta as demais fichas e escreve Anotações. |

Uma conta de profissional pode acumular os papéis de Profissional da Educação, Saúde, NAPNE e Professor do AEE. Nesse caso, ela tem a soma das permissões. Administrador e Estudante/Família não combinam com outros papéis.

### 1.2. Sessão única

Cada conta tem uma sessão ativa por vez. Entrar em outro navegador ou aparelho encerra a sessão anterior. A sessão dura 1 hora.

---

## 2. Acesso ao sistema

### 2.1. Primeiro acesso: definir a senha pelo link

Contas cadastradas pelo Administrador ou pelo NAPNE não têm senha conhecida. A pessoa recebe um e-mail com um link para definir a senha.

1. Abra o link do e-mail. Ele abre a tela **Definir senha** e vale por 24 horas.
2. Preencha **Nova senha** e **Confirmar senha**.
3. Clique em **Definir senha**.
4. Quando aparecer o aviso **Senha definida**, entre na tela de login com o e-mail e a senha novos.

Se o link estiver vencido ou incompleto, a tela mostra **Link inválido**. Use **Esqueci minha senha** (seção 2.4) com o e-mail cadastrado.

### 2.2. Login com e-mail e senha

1. Acesse a página inicial do sistema (tela **Login**: "Acesse sua conta para continuar.").
2. Preencha **Email** e **Senha**. O ícone ao lado do campo de senha mostra ou oculta o texto.
3. Clique em **Entrar**.
4. Você é levado à página inicial (`/home`), que muda conforme o perfil.

Após 5 tentativas com senha errada, a conta é bloqueada por 15 minutos. Novos bloqueios dobram o tempo, até 60 minutos, e o sistema envia um e-mail de aviso. Contas excluídas ou desativadas não entram.

### 2.3. Login com Google

1. Na tela de login, use o botão do Google (**Entrar com o Google**) e escolha a Conta Google.
2. Contas `@discente.ifpe.edu.br` criam automaticamente uma conta de Estudante/Família no primeiro acesso. Essas contas só podem ter esse perfil.
3. Contas institucionais do domínio `ifpe.edu.br` com cadastro prévio são vinculadas no primeiro login.
4. Em qualquer outro caso, entre primeiro com e-mail e senha e vincule a Conta Google em **Meus dados** (seção 2.6).
5. Se a conta nasceu pelo Google e ainda não tem CPF e senha, o sistema abre a tela **Complete seu cadastro**: informe **CPF**, **Matrícula**, **Curso** (**Selecione o seu curso**), **Senha** e **Confirmar senha** e clique em **Concluir cadastro**. O aviso **Cadastro concluído** informa que a partir daí também é possível entrar com e-mail e senha. O botão **Sair** nessa tela encerra a sessão.

### 2.4. Esqueci minha senha

1. Na tela de login, clique em **Esqueci minha senha**.
2. Informe o e-mail cadastrado e clique em **Enviar código**. O sistema envia um código de 6 dígitos válido por 15 minutos.
3. Na etapa **Verificação**, digite o código e clique em **Verificar código**. São permitidas 5 tentativas. **Reenviar código** pede um código novo.
4. Na etapa **Nova senha**, preencha **Nova senha** e **Confirmar senha** e clique em **Redefinir senha**.
5. O aviso **Senha redefinida** confirma. **Voltar para o login** leva à tela de entrada.

Redefinir a senha desfaz o vínculo com a Conta Google, que pode ser refeito em **Meus dados**.

### 2.5. Regras de senha

- Mínimo de 8 caracteres.
- São recusadas senhas muito comuns (lista interna) e senhas que já apareceram em vazamentos conhecidos (consulta ao serviço Pwned Passwords por k-anonimato: a senha completa não sai do servidor).
- A conta de Administrador criada pelo seed nasce com troca de senha obrigatória: no primeiro login o sistema leva à tela **Meus dados** com o título "Defina uma nova senha" e só libera o resto do sistema depois da troca.

### 2.6. Meus dados e vínculo com o Google

O botão **Meus dados** (barra superior) abre a tela de dados da conta, com **Nome** e **E-mail**.

1. Para alterar o e-mail, edite **E-mail**.
2. Para alterar a senha, preencha **Nova senha** (placeholder "Mínimo 8 caracteres") e **Confirmar nova senha**. Deixe esses dois campos em branco para alterar só o e-mail.
3. Preencha **Senha atual** (obrigatório, "Confirme sua identidade").
4. Clique em **Salvar alterações**.

Mais abaixo, a área **Entrar com o Google** permite vincular a Conta Google: escolha a conta, informe a **Senha atual** e clique em **Vincular**. Para desfazer, confirme "Desvincular a Conta Google?" com **Desvincular**. Durante a troca obrigatória de senha do primeiro acesso, essa área não aparece.

---

## 3. Navegação geral

### 3.1. Barra superior

Em todas as telas autenticadas aparecem:

- O logotipo **Edutrace**, que leva à página inicial.
- Seu nome e a etiqueta com seus papéis.
- **Meus dados**, para alterar e-mail e senha.
- **Estatísticas de atendimento** (somente Profissional NAPNE).
- **Sair**, que encerra a sessão.

### 3.2. Página inicial

O conteúdo de `/home` depende do perfil:

| Perfil | O que aparece |
|---|---|
| Estudante/Família | **Página inicial** com cartões **Triagem**, **Anamnese**, **Estudo de Caso**, **PAEE**, **Anotações Multiprofissionais** e **PEI**, cada um com o link **Acessar**. |
| Profissionais (Educação, Saúde, NAPNE, AEE) | Tabela **Estudantes**. |
| Administrador | Tabela **Gestão de pessoas**. |
| Conta sem papel de atendimento | Mensagem informando que o perfil de acesso ainda não tem telas disponíveis. |

### 3.3. Tabela de estudantes (profissionais)

- Colunas **Nome**, **CPF**, **E-mail**, **Responsável Pedagógico**, **Papéis** e **Atendimento**.
- Campo de busca **Por quem você busca?** (busca pelo nome).
- Filtro **Atendimento**: **Todos**, **Fila de espera**, **Em atendimento**, **Encerrado**. O Professor do AEE tem também **Meus atendimentos**.
- Faixa de totais **Fila de espera**, **Em atendimento** e **Encerrados**.
- Por linha, o botão de olho (dica "Mais informações"; **Visualizar** no celular) abre os dados do estudante, e o botão de arquivo (dica "Exportar relatório"; **Exportar** no celular) gera o PDF.
- Paginação no rodapé, com o seletor **Página**.

### 3.4. Dados do estudante

Ao clicar em **Visualizar**, a tela **Dados do estudante** mostra **Nome**, **CPF**, **E-mail**, **Matrícula**, **Curso** e **Responsável pedagógico**, seguidos da seção **Registros e planos** com os cartões das fichas que o perfil pode abrir: **Triagem**, **Anamnese**, **Estudo de Caso**, **PAEE**, **Anotações Multiprofissionais** e **PEI**. Cartões de fichas sem permissão para o perfil não aparecem.

### 3.5. Acesso negado

Se você digitar o endereço de uma página que o seu perfil não pode abrir, o sistema redireciona para `/home` antes de exibir a página. A checagem do navegador é uma conveniência: a API também recusa a chamada com o erro 403 (acesso proibido).

---

## 4. Administrador

O Administrador gerencia contas e papéis. Não acessa Triagem, Anamnese, Estudo de Caso, PAEE, PEI nem Anotações, e não gera relatórios.

### 4.1. Cadastrar pessoas

1. Em **Gestão de pessoas**, clique em **Cadastrar novas pessoas**.
2. Na tela **Cadastrar pessoas**, preencha **Nome completo**, **Email** e **CPF** (11 dígitos, sem pontuação).
3. Em **Papéis**, marque um ou mais papéis. Estudante/Família e Administrador não combinam com outros.
4. Se o papel for Estudante/Família, preencha também **Matrícula** e **Curso** (**Selecione o curso**).
5. Marque **Li e concordo com o Termo de Consentimento Livre e Esclarecido**. O link do texto abre o termo, com os botões **Fechar** e **Li e concordo**.
6. Clique em **Finalizar**.
7. O aviso **Cadastro realizado com sucesso!** informa que um link para definir a senha foi enviado por e-mail e vale por 24 horas. Se o envio falhar, aparece **Conta criada, mas o e-mail não foi enviado**: oriente a pessoa a usar **Esqueci minha senha** na tela de login.

CPF, e-mail e matrícula não podem repetir. Contas `@discente.ifpe.edu.br` só podem ser Estudante/Família. O cadastro aceita no máximo 60 criações por hora por usuário.

### 4.2. Alterar papéis

1. Em **Gestão de pessoas**, localize a pessoa na coluna **Papéis**.
2. Ajuste os papéis e clique em **Salvar papéis** (ou **Cancelar**).
3. Confirme em **Alterar papéis** com **Sim, alterar**. O aviso **Papéis atualizados com sucesso!** confirma.

Efeitos: a pessoa perde as sessões abertas e precisa entrar de novo. Um Professor do AEE com atendimento em curso não pode perder o papel. Quem deixa os papéis de Educação, NAPNE ou AEE deixa de ser responsável pedagógico. Quem passa a ser estudante entra na fila de atendimento.

### 4.3. Filtrar e buscar

- **Situação:** **Ativos e em carência** (padrão), **Em carência**, **Desativados**.
- **Papel:** **Todos** ou um dos papéis do sistema.
- Busca **Por quem você busca?**.

### 4.4. Desativar usuário (carência de 7 dias)

1. Na linha da pessoa, clique no ícone de lixeira (dica **Desativar usuário**). O botão fica bloqueado na sua própria conta ("Você não pode excluir a própria conta.").
2. A caixa **Desativar usuário** mostra o que acontece com a conta e os papéis dela.
3. Informe **Sua senha**. A confirmação vale por 10 minutos, e a caixa **Lembrar minha senha por 10 minutos** evita pedir de novo.
4. Clique em **Sim, desativar**. O aviso **Desativação pendente** informa a data.

O que acontece:

- A conta perde o acesso na hora e fica com a etiqueta "Desativação em dd/mm/aaaa" (7 dias depois).
- Durante a carência, o ícone de desfazer (dica **Restaurar usuário**) devolve o acesso. Confirme com **Sim, restaurar**.
- No fim da carência, uma rotina diária (03:00) decide: se a conta não tem dados (anotações, Estudo de Caso, PAEE, PEI, Triagem, Anamnese, formulários revisados ou autoria), ela é **excluída**. Se tem dados, ela é **desativada** e fica guardada sem prazo, com a etiqueta **Desativado**.
- Contas desativadas aparecem no filtro **Situação: Desativados**. O ícone de desfazer (dica **Reativar usuário**, confirmação **Sim, reativar**) devolve a conta com os mesmos papéis e dados.

Restrições: o sistema não permite desativar a própria conta, o último Administrador ou um Professor do AEE com atendimento em curso.

---

## 5. Estudante/Família

O Estudante/Família lê somente os próprios registros. Não vê o histórico de versões nem quem editou.

### 5.1. Consultar as fichas

1. Entre no sistema. A **Página inicial** mostra os cartões das fichas.
2. Clique em **Acessar** no cartão desejado: **Triagem**, **Anamnese**, **Estudo de Caso**, **PAEE**, **Anotações Multiprofissionais** ou **PEI**.
3. Se a ficha ainda não existe, a tela informa que você ainda não tem aquele registro.
4. Nas fichas em passos, use **Próximo** e **Voltar** para percorrer as seções. O botão **Sair** volta para a tela anterior.

### 5.2. Alterar dados da conta

Use **Meus dados** (seção 2.6). Estudantes não editam fichas.

---

## 6. Profissional da Educação

### 6.1. Consultar estudantes e fichas

1. Na tabela **Estudantes**, abra o estudante com o botão de olho (**Mais informações**).
2. Em **Registros e planos**, abra **Triagem**, **Estudo de Caso**, **PAEE**, **Anotações Multiprofissionais** ou **PEI**. A **Anamnese** não está disponível para este perfil.
3. Triagem, Estudo de Caso e PAEE abrem em modo de leitura, com o botão **Histórico de edições** (seção 10.3).

### 6.2. Registrar o PEI

Cada registro do PEI tem **Identificação**, **Objetivos adaptados**, **Conteúdos priorizados no semestre**, **Conteúdo previsto na ementa e adequação**, **Metodologias adaptadas**, **Atividades avaliativas adaptadas**, **Recursos adaptados**, **Observações gerais** e o **Parecer semestral**.

1. Abra **PEI** nos registros do estudante. Os registros aparecem agrupados por **Semestre**.
2. Clique em **Adicionar registro**.
3. Informe semestre e disciplina e preencha os passos com **Próximo**.
4. Clique em **Concluir**. O aviso **Registro do PEI salvo com sucesso!** confirma.
5. Para o parecer do semestre, abra o registro e clique em **Editar parecer** (**Avanços no semestre**, **Dificuldades no semestre**, **Apontamentos para o próximo semestre** e **Atendimentos individualizados prestados**). O aviso é **Parecer semestral salvo com sucesso!**.
6. Para alterar o registro, use **Editar**. Para remover, use **Excluir** e confirme em **Excluir registro do PEI** com **Sim, excluir**.

Regras: cada disciplina aceita um registro ativo por semestre e estudante. O limite é de 300 registros ativos por estudante, e a criação aceita no máximo 60 registros por hora. Somente o autor edita e exclui o próprio registro. O PEI não tem histórico de versões.

### 6.3. Anotações Multiprofissionais

Veja a seção 10.1.

### 6.4. Exportar relatório

Veja a seção 10.2.

---

## 7. Profissional da Saúde

### 7.1. Cadastrar a Triagem

1. Em **Estudantes**, abra o estudante e o cartão **Triagem**.
2. Se o estudante não tem Triagem, a tela abre o formulário em passos: **Necessidade específica**, as deficiências (**Deficiência física**, **Deficiência visual**, **Deficiência auditiva**) e **Transtornos globais / altas habilidades** junto com **Outros casos de deficiência**.
3. Avance com **Próximo** e volte com **Voltar**. O indicador de passos mostra a posição.
4. Clique em **Concluir**. O aviso **Triagem salva com sucesso!** confirma.
5. **Cancelar** descarta o preenchimento.

### 7.2. Editar ou excluir a Triagem

1. Abra a Triagem existente e clique em **Editar**.
2. Altere e clique em **Concluir**. Cada edição cria uma versão no histórico (limite de 5, seção 10.3).
3. **Excluir** remove a Triagem após a confirmação **Excluir triagem** com **Sim, excluir**. A exclusão não pode ser desfeita.

### 7.3. Anamnese

O Profissional da Saúde lê a Anamnese e o histórico de versões dela, mas só o NAPNE cria, edita e exclui. Veja a seção 8.3 para os passos do formulário.

### 7.4. Demais fichas

Lê Estudo de Caso, PAEE e PEI, escreve Anotações Multiprofissionais (seção 10.1) e exporta relatórios (seção 10.2).

---

## 8. Profissional NAPNE

### 8.1. Cadastrar estudantes

1. Em **Estudantes**, clique em **Cadastrar novos estudantes**.
2. Preencha **Nome completo**, **Email**, **CPF**, **Matrícula** e **Curso**.
3. Marque o aceite do Termo de Consentimento e clique em **Finalizar**.

O NAPNE só cria contas com o papel Estudante/Família. O estudante recebe o link para definir a senha por e-mail e entra na fila com a situação **Fila de espera**.

### 8.2. Triagem

O NAPNE cria, edita, exclui e lê a Triagem, com os mesmos passos da seção 7.

### 8.3. Anamnese

1. Em **Registros e planos**, abra o cartão **Anamnese**.
2. Se não existir, o formulário abre em passos: **Identificação**, **Dados familiares**, **Condições familiares do estudante**, **Medidas disciplinares e ambiente familiar**, **Gestação**, **Nascimento e primeiras reações**, **Linguagem verbal (3 anos)**, **Desenvolvimento** (com grupos como **Saúde** e **Alimentação**), **Informações escolares**, **Sexualidade**, **Avaliação do estudante**, **Função cognitiva** e **Motora e pessoal-social**.
3. Use **Próximo** e **Voltar**. Clique em **Concluir** no último passo. O aviso **Anamnese salva com sucesso!** confirma.
4. Para alterar, use **Editar** e **Concluir**. Para remover, **Excluir** e **Sim, excluir**.

### 8.4. Encaminhar o estudante ao AEE

1. Abra a Anamnese do estudante e vá ao último passo, onde aparece o bloco **Encaminhamento** ("Encaminhe o estudante a um Professor do AEE...").
2. Clique em **Encaminhar ao AEE**.
3. Na lista "Escolha o professor", veja a disponibilidade de cada Professor do AEE (por exemplo, "3 de 15 em atendimento, 12 vagas"). Professores sem vaga ficam bloqueados.
4. Escolha o professor e confirme com **Sim, encaminhar**. O aviso **Estudante encaminhado** confirma.

O professor escolhido recebe um aviso no próximo acesso. Um estudante com atendimento **Encerrado** não pode ser encaminhado. O limite é de 15 atendimentos simultâneos por professor.

### 8.5. Responsável pedagógico

1. Na coluna **Responsável Pedagógico** da tabela, ou na tela **Dados do estudante**, abra o bloco **Responsável pedagógico**.
2. Em **Tipo de responsável**, escolha servidor ou pessoa externa.
3. Para servidor, use **Servidor responsável** (**Selecione um servidor**). Os servidores elegíveis têm papel de Educação, NAPNE ou AEE.
4. Para pessoa externa, preencha **Nome completo**, **Telefone com DDD** e **CPF**. O CPF cadastrado não é exibido por inteiro: informe-o sempre que salvar os dados.
5. Salve. O aviso **Responsável pedagógico atualizado com sucesso!** confirma. Para remover, confirme **Remover responsável pedagógico** com **Sim, remover**.

Somente o NAPNE vê o telefone e o CPF do responsável externo. O estudante não pode ser o próprio responsável.

### 8.6. Curso do estudante

Na tela **Dados do estudante**, o NAPNE altera o **Curso** (**Selecione o curso**, confirmação **Alterar curso**, aviso **Curso atualizado com sucesso!**).

### 8.7. Estatísticas de atendimento

O botão **Estatísticas de atendimento** da barra superior abre a visão geral da fila e da disponibilidade, com a tabela **Professores do AEE** (**Professor(a)**, **Ocupação**, **Vagas livres**, **Situação**). **Fechar** volta à tela.

### 8.8. Demais fichas

O NAPNE também lê Estudo de Caso, PAEE e PEI, escreve Anotações (seção 10.1) e exporta relatórios (seção 10.2).

---

## 9. Professor do AEE

### 9.1. Avisos de encaminhamento

Ao entrar, o Professor do AEE vê o aviso **Novo aviso de encaminhamento** (ou "N novos avisos de encaminhamento"). O texto informa quem encaminhou o aluno ("..., do NAPNE, encaminhou o aluno ... para você.") ou que um aluno foi encaminhado a outro professor e saiu da lista. Clique em **Entendi** para marcar como visto.

### 9.2. Assumir e encerrar atendimentos

1. Em **Estudantes**, use o filtro **Atendimento** e escolha **Fila de espera**.
2. Na linha do estudante, clique em **Assumir** e confirme em **Assumir atendimento** com **Sim, assumir**. O aviso **Atendimento assumido com sucesso!** confirma.
3. Para finalizar, clique em **Encerrar** na linha do estudante e confirme com **Sim, encerrar**. Só é possível encerrar o próprio atendimento.
4. O filtro **Meus atendimentos** lista só os estudantes sob sua responsabilidade.

Limite: 15 atendimentos simultâneos por professor. Depois de **Encerrado**, a linha mostra "Atendido por" e o nome do professor. A reabertura do atendimento existe na API (NAPNE e Professor do AEE), sem botão na interface atual.

### 9.3. Estudo de Caso

1. Em **Registros e planos**, abra o cartão **Estudo de Caso**.
2. Se não existir, clique em **Criar estudo de caso**.
3. Preencha os passos: **Identificação** e **Informações gerais** (passo **Dados**), **Histórico escolar**, **Aspectos pedagógicos**, **Aspectos comportamentais e sociais**, **Potencialidades e interesses** e **Barreiras para aprendizagem e participação** (passo **Potencialidades e barreiras**), **Recursos e estratégias**, **Recomendações para o PEI** e **Parecer do professor do AEE**.
4. Clique em **Concluir**. O aviso **Estudo de caso salvo com sucesso!** confirma.

Existe um Estudo de Caso por estudante. Para alterar, use **Editar**. Para remover, use **Excluir** e **Sim, excluir** (exclusão definitiva). Cada edição cria uma versão do histórico.

### 9.4. PAEE (Plano de Atendimento Educacional Especializado)

1. Abra o cartão **PAEE**.
2. Clique em **Novo PAEE** e informe o **Período letivo** no formato AAAA.S, com semestre 1 ou 2 (por exemplo, 2026.1), na **Identificação**.
3. Preencha os passos: **Embasamento para o atendimento do AEE** e **Laudo/diagnóstico** (passo **Embasamento e laudo**), **Outros apoios e serviços, internos e externos**, **Finalidade do AEE**, **Objetivos** e os procedimentos e metodologias de avaliação (passo **Objetivos e avaliação**).
4. Clique em **Concluir**. O aviso **PAEE salvo com sucesso!** confirma.

Existe um PAEE por estudante e período letivo. Cada período é um bloco com **Editar** e **Excluir** próprios (confirmação **Excluir PAEE**). O histórico de edições é por período.

### 9.5. Demais fichas

O Professor do AEE lê Triagem, Anamnese e PEI, escreve Anotações (seção 10.1) e exporta relatórios (seção 10.2).

---

## 10. Recursos comuns aos formulários

### 10.1. Anotações Multiprofissionais

Profissionais da Educação, Saúde, NAPNE e Professor do AEE escrevem e leem. O Estudante/Família só lê as anotações dele.

1. Em **Registros e planos**, abra o cartão **Anotações Multiprofissionais**.
2. Em **Tipo de registro**, escolha **Anotação** (até 1000 caracteres) ou **Relatório multiprofissional** (até 10000 caracteres).
3. Escreva o texto. Marque **Enviar aviso por e-mail** se desejar notificar.
4. Clique em **Publicar**.
5. Para filtrar a lista, use **Buscar texto ou autor**, **Filtros** (**Autor**, **Área**, **Tipo**, **Só editadas**) e **Limpar filtros**.
6. Para corrigir uma anotação sua, clique em **Editar**. O contador mostra "Restam N edições" e, ao esgotar, "Limite de 10 edições atingido". O link "ver histórico (N versões anteriores)" abre as versões anteriores, e **Original** marca o texto inicial.

Somente o autor edita a anotação. O tipo não muda depois de publicado.

### 10.2. Exportar relatório em PDF

1. Na tabela **Estudantes**, clique no botão de arquivo (dica **Exportar relatório**) na linha do estudante.
2. O PDF reúne as fichas do estudante, com o nome e o CPF mascarado de quem gerou o relatório. Ele não traz identificadores internos.
3. Se não houver nenhuma ficha, o aviso **Nenhum relatório encontrado** aparece. Em caso de erro, **Falha ao exportar**.

Disponível para Profissionais da Educação, Saúde, NAPNE e Professor do AEE. O Administrador e o Estudante/Família não geram relatórios.

### 10.3. Histórico de edições e limite de versões

Triagem, Anamnese, Estudo de Caso e PAEE guardam versões.

1. Abra a ficha em modo de leitura. Acima do formulário aparecem "Criado por ... em ..." e "Última edição por ... em ...".
2. Clique em **Histórico de edições** para ver a lista "Histórico de edições (N de 5)".
3. Escolha uma versão para abrir o formulário como ele estava naquele momento. Um aviso indica a versão em exibição, e **Voltar à versão atual** retorna.
4. A criação é a versão 1, e cada edição cria a seguinte. Com 5 versões, a edição seguinte é recusada com a mensagem "Este formulário atingiu o limite de 5 versões e não aceita novas edições."

Quem lê o histórico: Triagem, Estudo de Caso e PAEE por Educação, Saúde, NAPNE e AEE; Anamnese por Saúde, NAPNE e AEE. O PEI não tem histórico de versões.

### 10.4. Formulários em passos

Triagem, Anamnese, Estudo de Caso e PAEE seguem o mesmo padrão:

- **Próximo** e **Voltar** navegam entre os passos, e o indicador de passos mostra a posição.
- **Concluir** salva. Com campos pendentes, o botão aparece bloqueado (cadeado) e uma mensagem indica a pendência.
- **Cancelar** descarta a edição. No modo de leitura, o botão se chama **Sair**.
- **Excluir** pede confirmação e é definitivo.

---

## 11. Solução de problemas

- **Não consigo entrar.** Confira o e-mail e a senha. Após 5 erros a conta fica bloqueada por 15 minutos. Se a conta foi desativada ou está em carência de desativação, procure o Administrador.
- **O link para definir a senha deu Link inválido.** O link vale 24 horas. Use **Esqueci minha senha** com o e-mail cadastrado.
- **Não recebi o código de recuperação.** Verifique o spam e use **Reenviar código**. O código vale 15 minutos e aceita 5 tentativas.
- **Fui redirecionado para a página inicial.** O seu perfil não tem acesso à página digitada. Consulte [Perfis e Permissões](Perfis-e-Permissões).
- **A sessão caiu ao entrar em outro aparelho.** Cada conta tem uma sessão por vez.
- **O botão Editar não aparece.** Só os perfis responsáveis pela ficha editam: Triagem (Saúde e NAPNE), Anamnese (NAPNE), Estudo de Caso e PAEE (Professor do AEE), PEI (Profissional da Educação, só o autor).
- **A edição foi recusada por limite de versões.** Triagem, Anamnese, Estudo de Caso e PAEE aceitam até 5 versões. O limite é uma regra do sistema.
- **O professor não pode ser escolhido no encaminhamento.** Professores sem vaga (15 atendimentos) ficam bloqueados, e estudante com atendimento **Encerrado** não é encaminhado.

---

## 12. Contato e suporte

Para problemas técnicos ou dúvidas sobre o processo, entre em contato com a Coordenação do Curso de Engenharia de Software.

- **E-mail:** `coordenacao.engsoft@ifpe.edu.br`
