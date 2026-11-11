# Guia de Testes de Usuário

Este guia descreve os testes de aceitação do EduTrace do ponto de vista do usuário, em cenários **Gherkin** (Dado, Quando, Então) organizados por perfil. Cada cenário verifica uma ação isolada. Os nomes de telas e botões são os da interface. As regras de permissão estão em [Perfis e Permissões](Perfis-e-Permissões), e o uso das telas está no [Manual do Usuário](Manual-do-Usuário).

## Índice

1. [Objetivo e escopo](#1-objetivo-e-escopo)
2. [Preparar o ambiente e as contas de teste](#2-preparar-o-ambiente-e-as-contas-de-teste)
3. [Convenções](#3-convenções)
4. [Acesso e conta (todos os perfis)](#4-acesso-e-conta-todos-os-perfis)
5. [Administrador](#5-administrador)
6. [Profissional NAPNE](#6-profissional-napne)
7. [Profissional da Saúde](#7-profissional-da-saúde)
8. [Professor do AEE](#8-professor-do-aee)
9. [Profissional da Educação](#9-profissional-da-educação)
10. [Estudante/Família](#10-estudantefamília)
11. [Histórico de versões e limite de 5 versões](#11-histórico-de-versões-e-limite-de-5-versões)
12. [Matriz de permissões negativas](#12-matriz-de-permissões-negativas)
13. [Referências](#13-referências)

---

## 1. Objetivo e escopo

- **Corretude:** cada funcionalidade se comporta como o usuário espera.
- **Robustez:** entradas inválidas e acessos indevidos são recusados.
- **Prevenção de regressões:** o guia serve de roteiro de aceitação a cada versão.
- **Escopo:** apenas o comportamento visível ao usuário. Detalhes técnicos estão no [Plano de Testes](Plano-de-Testes) e nos documentos de arquitetura.
- **Revisão:** os cenários são revisados sempre que a interface ou uma regra de permissão mudar.

---

## 2. Preparar o ambiente e as contas de teste

### 2.1. Subir o ambiente

Siga o [Guia de execução](Guia-de-Execução-e-Configuração-com-Docker-e-Docker-Compose) para subir banco, API e front. As variáveis estão em [Variáveis de Ambiente](Variáveis-de-Ambiente).

### 2.2. Conta de Administrador

O seed (`back/prisma/seed.ts`) cria o Administrador inicial somente quando existe `ADMIN_PASSWORD` no ambiente e o banco ainda não tem nenhum Administrador. Defina:

| Variável | Conteúdo |
|---|---|
| `ADMIN_EMAIL` | E-mail do Administrador de teste. |
| `ADMIN_CPF` | CPF válido, só dígitos. Sequências repetidas como `00000000000` são recusadas. |
| `ADMIN_PASSWORD` | `<senha-forte>`, com 8 caracteres ou mais e fora da lista de senhas comuns. |

A conta nasce com o nome "Administrador Padrão" e com troca de senha obrigatória: no primeiro login o sistema abre **Meus dados** com o título "Defina uma nova senha".

### 2.3. Conta Profissional NAPNE de teste

O seed cria uma segunda conta, "Profissional NAPNE de Teste", somente quando `NAPNE_PASSWORD` está definida e o e-mail e o CPF ainda não existem. Defina `NAPNE_EMAIL`, `NAPNE_CPF` (CPF válido) e `NAPNE_PASSWORD` (`<senha-forte>`) no ambiente que executa o seed (por exemplo, `npm run seed` em `back/`). Essa conta nasce sem troca obrigatória de senha. Os arquivos `docker-compose-dev.yml` e `docker-compose-prod.yml` não repassam as variáveis `NAPNE_*` ao container, então o seed da conta NAPNE precisa rodar fora do container ou com as variáveis adicionadas ao ambiente do back.

### 2.4. Demais perfis

Os outros perfis são criados pela interface:

1. Entre como Administrador.
2. Em **Gestão de pessoas**, use **Cadastrar novas pessoas** para criar uma conta por perfil (Profissional da Educação, Profissional da Saúde, Professor do AEE e Estudante/Família).
3. O sistema envia por e-mail um link para definir a senha. Sem SMTP configurado (`SMTP_*` e `MAIL_FROM`), o aviso **Conta criada, mas o e-mail não foi enviado** aparece, e a senha só pode ser definida com um servidor de e-mail funcional ou com um coletor de e-mails de desenvolvimento apontado pelas variáveis `SMTP_*`.
4. Estudantes também podem ser cadastrados pelo NAPNE com **Cadastrar novos estudantes**.

Para cobrir todos os cenários, tenha uma conta por perfil e ao menos dois estudantes.

---

## 3. Convenções

- Os nomes entre aspas ou em negrito são os rótulos da interface.
- "Redirecionado para `/home`" significa que o front negou a página (mapa de acesso por página). "Recebe 403" significa que a API recusou a chamada. As duas camadas devem concordar, e a API é o controle definitivo.
- Cada cenário parte de um contexto isolado: refaça o contexto ao repetir.

Estrutura:

```gherkin
Dado <contexto inicial>
Quando <ação do usuário>
Então <resultado esperado>
```

---

## 4. Acesso e conta (todos os perfis)

### 4.1. Login válido

```gherkin
Dado que o usuário está na tela de login
Quando informa Email e Senha válidos e clica em Entrar
Então é autenticado e levado à página inicial (/home) do seu perfil
```

### 4.2. Login inválido

```gherkin
Dado que o usuário está na tela de login
Quando informa uma senha errada e clica em Entrar
Então aparece o aviso "Erro ao entrar"
E permanece na tela de login
```

### 4.3. Bloqueio por tentativas

```gherkin
Dado uma conta existente
Quando o usuário erra a senha 5 vezes seguidas
Então a conta fica bloqueada por 15 minutos
E o sistema envia um e-mail de aviso de bloqueio
```

### 4.4. Mostrar e ocultar a senha

```gherkin
Dado que o usuário digitou a senha na tela de login
Quando clica no ícone ao lado do campo
Então o texto da senha é exibido, e um novo clique volta a ocultá-lo
```

### 4.5. Logout

```gherkin
Dado que o usuário está autenticado
Quando clica em Sair na barra superior
Então a sessão é encerrada e o usuário volta à tela de login
```

### 4.6. Sessão única

```gherkin
Dado um usuário autenticado em um navegador
Quando entra com a mesma conta em outro navegador
Então a sessão do primeiro navegador é encerrada
```

### 4.7. Página protegida sem sessão

```gherkin
Dado que não há sessão ativa
Quando o usuário digita o endereço /home
Então é redirecionado para a tela de login
```

### 4.8. Definir senha pelo link

```gherkin
Dado uma conta recém-cadastrada e o link recebido por e-mail
Quando abre o link, preenche Nova senha e Confirmar senha com a mesma senha de 8 caracteres ou mais e clica em Definir senha
Então aparece "Senha definida"
E o usuário consegue entrar com o e-mail e a nova senha
```

### 4.9. Definir senha: regras

```gherkin
Dado a tela Definir senha
Quando a senha tem menos de 8 caracteres
Então aparece "Senha inválida" ("A senha deve ter no mínimo 8 caracteres.")

Quando as duas senhas são diferentes
Então aparece "Senhas diferentes"

Quando a senha está na lista de senhas comuns ou vazadas
Então a senha é recusada
```

### 4.10. Link de definição inválido

```gherkin
Dado um link de definição de senha vencido (mais de 24 horas) ou sem o token
Quando o usuário o abre
Então a tela mostra "Link inválido"
```

### 4.11. Recuperar senha

```gherkin
Dado a tela Esqueci minha senha
Quando informa o e-mail cadastrado e clica em Enviar código
Então o sistema envia um código de 6 dígitos válido por 15 minutos

Quando digita o código correto e clica em Verificar código
E informa Nova senha e Confirmar senha válidas e clica em Redefinir senha
Então aparece "Senha redefinida"
E o usuário entra com a nova senha
```

### 4.12. Recuperar senha: código inválido

```gherkin
Dado a etapa Verificação
Quando o código não tem exatamente 6 dígitos
Então aparece "Código inválido"

Quando o usuário erra o código 5 vezes
Então novas tentativas são recusadas até pedir outro código com Reenviar código
```

### 4.13. Login com Google

```gherkin
Dado uma conta Google @discente.ifpe.edu.br ainda sem cadastro
Quando o usuário usa Entrar com o Google
Então uma conta de Estudante/Família é criada e vinculada
E o sistema abre a tela "Complete seu cadastro", pedindo CPF, Matrícula, Curso e Senha

Quando preenche os campos e clica em Concluir cadastro
Então aparece "Cadastro concluído" e o usuário passa a poder entrar também com e-mail e senha
```

### 4.14. Vincular e desvincular a Conta Google

```gherkin
Dado um usuário autenticado na tela Meus dados
Quando escolhe a Conta Google, informa a Senha atual e clica em Vincular
Então a conta fica vinculada

Quando clica em desvincular e confirma "Desvincular a Conta Google?"
Então o botão do Google deixa de abrir a conta
```

### 4.15. Alterar e-mail e senha

```gherkin
Dado um usuário autenticado na tela Meus dados
Quando altera o E-mail, informa a Senha atual e clica em Salvar alterações
Então o e-mail é atualizado

Quando deixa a Senha atual em branco
Então o formulário não é enviado
```

### 4.16. Troca obrigatória de senha

```gherkin
Dado o Administrador criado pelo seed, no primeiro login
Quando entra com a senha do seed
Então é levado a Meus dados com o título "Defina uma nova senha"
E qualquer outra página redireciona de volta a essa tela até a senha ser trocada
```

---

## 5. Administrador

### 5.1. Ver a lista de pessoas

```gherkin
Dado o Administrador autenticado
Quando abre /home
Então vê a tabela "Gestão de pessoas" com os filtros Situação e Papel
E não vê Triagem, Anamnese, Estudo de Caso, PAEE, PEI nem Exportar relatório
```

### 5.2. Cadastrar uma pessoa

```gherkin
Dado o Administrador em "Cadastrar pessoas"
Quando preenche Nome completo, Email, CPF válido, escolhe os Papéis, marca o Termo de Consentimento e clica em Finalizar
Então aparece "Cadastro realizado com sucesso!"
E a pessoa recebe o e-mail com o link de definição de senha, válido por 24 horas
```

### 5.3. Cadastrar estudante

```gherkin
Dado o Administrador em "Cadastrar pessoas"
Quando escolhe o papel Estudante/Família
Então os campos Matrícula e Curso aparecem e são obrigatórios
```

### 5.4. Cadastro com dado duplicado

```gherkin
Dado uma pessoa já cadastrada
Quando o Administrador cadastra outra com o mesmo e-mail, CPF ou matrícula
Então aparece "Erro no cadastro" e nada é criado
```

### 5.5. Cadastro com CPF inválido

```gherkin
Dado o formulário de cadastro
Quando o CPF é inválido (por exemplo, 00000000000)
Então o cadastro é recusado
```

### 5.6. Domínio de estudante

```gherkin
Dado o formulário de cadastro
Quando o e-mail termina em @discente.ifpe.edu.br e o papel não é só Estudante/Família
Então o cadastro é recusado
```

### 5.7. Termo obrigatório

```gherkin
Dado o formulário de cadastro
Quando o Termo de Consentimento não está marcado
Então o botão Finalizar permanece desabilitado
```

### 5.8. Alterar papéis

```gherkin
Dado uma pessoa com papel Profissional da Educação
Quando o Administrador altera os papéis, clica em Salvar papéis e confirma "Alterar papéis" com Sim, alterar
Então aparece "Papéis atualizados com sucesso!"
E a pessoa precisa entrar de novo
```

### 5.9. Alterar papéis: combinações inválidas

```gherkin
Dado o editor de papéis
Quando o Administrador tenta combinar Estudante/Família ou Administrador com outro papel
Então a combinação é recusada
```

### 5.10. Desativar usuário com carência

```gherkin
Dado uma pessoa ativa
Quando o Administrador clica na lixeira (Desativar usuário), informa Sua senha e clica em Sim, desativar
Então aparece "Desativação pendente" com a data (7 dias depois)
E a linha mostra a etiqueta "Desativação em dd/mm/aaaa"
E a pessoa perde o acesso imediatamente
```

### 5.11. Restaurar durante a carência

```gherkin
Dado uma pessoa com desativação pendente
Quando o Administrador clica em Restaurar usuário e confirma Sim, restaurar
Então a conta volta a ter acesso e a etiqueta some
```

### 5.12. Fim da carência sem dados

```gherkin
Dado uma conta com desativação pendente que passou de 7 dias e não tem dados cadastrados
Quando a rotina diária (03:00) é executada
Então a conta é excluída
```

### 5.13. Fim da carência com dados

```gherkin
Dado uma conta com desativação pendente que passou de 7 dias e tem dados (por exemplo, anotações)
Quando a rotina diária é executada
Então a conta fica Desativada, sem prazo
E aparece no filtro Situação: Desativados
```

### 5.14. Reativar usuário

```gherkin
Dado uma conta Desativada
Quando o Administrador clica em Reativar usuário e confirma Sim, reativar
Então a conta volta com os mesmos papéis e dados
```

### 5.15. Restrições da desativação

```gherkin
Dado o Administrador autenticado
Quando tenta desativar a própria conta
Então o botão está bloqueado ("Você não pode excluir a própria conta.")

Quando tenta desativar o último Administrador
Então a API recusa

Quando tenta desativar um Professor do AEE com atendimento em curso
Então a API recusa
```

### 5.16. Senha do Administrador na desativação

```gherkin
Dado a caixa "Desativar usuário"
Quando a Sua senha está errada
Então a desativação é recusada
```

### 5.17. Filtros

```gherkin
Dado a lista de pessoas
Quando o Administrador escolhe Situação "Em carência" ou "Desativados", ou um Papel específico
Então a tabela mostra somente as pessoas correspondentes
```

### 5.18. Acesso negado às fichas

```gherkin
Dado o Administrador autenticado
Quando digita /triagem, /anamnese, /estudo-de-caso, /paee, /pei, /comentarios ou /estudantes/visualizar
Então é redirecionado para /home
E as chamadas diretas à API dessas fichas retornam 403
```

---

## 6. Profissional NAPNE

### 6.1. Cadastrar estudante

```gherkin
Dado o NAPNE em /home
Quando clica em "Cadastrar novos estudantes", preenche Nome completo, Email, CPF, Matrícula e Curso, aceita o Termo e clica em Finalizar
Então aparece "Cadastro realizado com sucesso!"
E o estudante entra na tabela com atendimento "Fila de espera"
```

### 6.2. Criar a Triagem

```gherkin
Dado um estudante sem Triagem
Quando o NAPNE abre o cartão Triagem, preenche os passos com Próximo e clica em Concluir
Então aparece "Triagem salva com sucesso!"
```

### 6.3. Criar a Anamnese

```gherkin
Dado um estudante sem Anamnese
Quando o NAPNE abre o cartão Anamnese, preenche os passos e clica em Concluir
Então aparece "Anamnese salva com sucesso!"
```

### 6.4. Anamnese duplicada

```gherkin
Dado um estudante que já tem Anamnese
Quando o NAPNE tenta criar outra
Então a API recusa (uma Anamnese por estudante)
```

### 6.5. Encaminhar ao AEE

```gherkin
Dado a Anamnese de um estudante, no último passo
Quando o NAPNE clica em Encaminhar ao AEE, escolhe um Professor do AEE com vaga e confirma Sim, encaminhar
Então aparece "Estudante encaminhado"
E o professor recebe o aviso no próximo acesso
```

### 6.6. Encaminhamento: professor sem vaga

```gherkin
Dado um Professor do AEE com 15 atendimentos em curso
Quando o NAPNE abre a lista de professores
Então o professor aparece como "sem vaga" e não pode ser escolhido
```

### 6.7. Encaminhamento: estudante encerrado

```gherkin
Dado um estudante com atendimento Encerrado
Quando o NAPNE tenta encaminhá-lo
Então a API recusa
```

### 6.8. Responsável pedagógico (servidor)

```gherkin
Dado um estudante
Quando o NAPNE abre o bloco Responsável pedagógico, escolhe o Tipo de responsável servidor, seleciona um Servidor responsável e salva
Então aparece "Responsável pedagógico atualizado com sucesso!"
```

### 6.9. Responsável pedagógico (externo)

```gherkin
Dado o bloco Responsável pedagógico
Quando o NAPNE informa Nome completo, Telefone com DDD e CPF de uma pessoa externa e salva
Então o responsável é gravado
E o CPF aparece mascarado nas telas seguintes
```

### 6.10. Remover o responsável

```gherkin
Dado um estudante com responsável
Quando o NAPNE confirma "Remover responsável pedagógico" com Sim, remover
Então o estudante fica sem responsável
```

### 6.11. Alterar o curso

```gherkin
Dado a tela Dados do estudante
Quando o NAPNE escolhe outro Curso e confirma "Alterar curso"
Então aparece "Curso atualizado com sucesso!"
```

### 6.12. Estatísticas de atendimento

```gherkin
Dado o NAPNE autenticado
Quando clica em "Estatísticas de atendimento" na barra superior
Então vê a tabela Professores do AEE com Ocupação, Vagas livres e Situação
```

### 6.13. Não criar outros papéis

```gherkin
Dado o NAPNE em "Cadastrar novos estudantes"
Quando tenta criar uma conta de profissional por chamada direta à API
Então a API retorna 403
```

### 6.14. Negativos do NAPNE

```gherkin
Dado o NAPNE autenticado
Quando digita /admin
Então é redirecionado para /home

Quando tenta criar Estudo de Caso, PAEE ou PEI
Então a ação não está disponível, e a API retorna 403
```

---

## 7. Profissional da Saúde

### 7.1. Criar e editar a Triagem

```gherkin
Dado um estudante sem Triagem
Quando o Profissional da Saúde preenche e conclui o formulário
Então aparece "Triagem salva com sucesso!"

Quando abre a Triagem e usa Editar e Concluir
Então a edição é salva e o botão Histórico de edições mostra mais uma versão
```

### 7.2. Excluir a Triagem

```gherkin
Dado uma Triagem existente
Quando o Profissional da Saúde clica em Excluir e confirma Sim, excluir
Então a Triagem é removida
```

### 7.3. Ler a Anamnese

```gherkin
Dado um estudante com Anamnese
Quando o Profissional da Saúde abre o cartão Anamnese
Então vê a ficha em modo de leitura e o botão Histórico de edições
E não vê os botões Editar e Excluir
```

### 7.4. Escrever Anotações

```gherkin
Dado a tela Anotações Multiprofissionais
Quando escolhe o Tipo de registro Anotação, escreve o texto e clica em Publicar
Então a anotação aparece na lista
```

### 7.5. Exportar relatório

```gherkin
Dado um estudante com fichas
Quando o Profissional da Saúde clica em Exportar relatório
Então o PDF é gerado com o nome e o CPF mascarado de quem gerou
```

### 7.6. Negativos da Saúde

```gherkin
Dado o Profissional da Saúde autenticado
Quando digita /editar-anamnese
Então é redirecionado para /home

Quando tenta criar Anamnese, Estudo de Caso, PAEE ou PEI por chamada direta à API
Então a API retorna 403

Quando digita /admin/usuarios/cadastro
Então é redirecionado para /home
```

---

## 8. Professor do AEE

### 8.1. Aviso de encaminhamento

```gherkin
Dado um encaminhamento feito pelo NAPNE
Quando o Professor do AEE entra
Então vê "Novo aviso de encaminhamento" com o texto do NAPNE
E ao clicar em Entendi o aviso some
```

### 8.2. Assumir atendimento

```gherkin
Dado um estudante na Fila de espera
Quando o Professor do AEE clica em Assumir e confirma Sim, assumir
Então aparece "Atendimento assumido com sucesso!"
E o estudante passa a Em atendimento, sob a responsabilidade do professor
```

### 8.3. Limite de atendimentos

```gherkin
Dado um Professor do AEE com 15 atendimentos em curso
Quando tenta assumir mais um
Então a API recusa
```

### 8.4. Encerrar atendimento

```gherkin
Dado um atendimento em curso do próprio professor
Quando clica em Encerrar e confirma Sim, encerrar
Então o estudante passa a Encerrado e a linha mostra "Atendido por"
```

### 8.5. Encerrar atendimento de outro professor

```gherkin
Dado um atendimento em curso de outro Professor do AEE
Quando o professor tenta encerrá-lo
Então o botão Encerrar não aparece, e a API recusa a chamada
```

### 8.6. Filtro Meus atendimentos

```gherkin
Dado a tabela Estudantes
Quando o Professor do AEE escolhe o filtro Atendimento "Meus atendimentos"
Então só aparecem os estudantes sob a sua responsabilidade
```

### 8.7. Criar o Estudo de Caso

```gherkin
Dado um estudante sem Estudo de Caso
Quando o Professor do AEE clica em Criar estudo de caso, preenche os passos e clica em Concluir
Então aparece "Estudo de caso salvo com sucesso!"
```

### 8.8. Estudo de Caso duplicado

```gherkin
Dado um estudante com Estudo de Caso
Quando o professor tenta criar outro
Então a API recusa ("Este estudante já tem um estudo de caso.")
```

### 8.9. Excluir o Estudo de Caso

```gherkin
Dado um Estudo de Caso existente
Quando o professor clica em Excluir e confirma Sim, excluir
Então o Estudo de Caso é removido definitivamente
```

### 8.10. Criar o PAEE

```gherkin
Dado a tela PAEE de um estudante
Quando o professor clica em Novo PAEE, informa o Período letivo (por exemplo, 2026.1), preenche os passos e clica em Concluir
Então aparece "PAEE salvo com sucesso!"
```

### 8.11. PAEE: período inválido ou repetido

```gherkin
Dado a criação de um PAEE
Quando o Período letivo não segue o formato AAAA.S com semestre 1 ou 2
Então o campo é recusado

Quando já existe PAEE do mesmo estudante naquele período
Então a API recusa
```

### 8.12. Excluir o PAEE

```gherkin
Dado um PAEE de um período
Quando o professor clica em Excluir e confirma "Excluir PAEE"
Então somente aquele período é removido
```

### 8.13. Negativos do AEE

```gherkin
Dado o Professor do AEE autenticado
Quando digita /editar-anamnese ou /editar-triagem
Então é redirecionado para /home

Quando tenta criar Triagem, Anamnese ou PEI por chamada direta à API
Então a API retorna 403

Quando tenta reabrir ou assumir um atendimento Encerrado pela interface
Então a ação não está disponível
```

---

## 9. Profissional da Educação

### 9.1. Criar registro do PEI

```gherkin
Dado a tela PEI de um estudante
Quando o Profissional da Educação clica em Adicionar registro, informa semestre e disciplina, preenche os passos e clica em Concluir
Então aparece "Registro do PEI salvo com sucesso!"
E o registro aparece agrupado em "Semestre ..."
```

### 9.2. PEI duplicado

```gherkin
Dado um registro do PEI de uma disciplina em um semestre
Quando o profissional cria outro para a mesma disciplina, semestre e estudante
Então a API recusa
```

### 9.3. Editar o parecer semestral

```gherkin
Dado um registro do PEI criado pelo próprio profissional
Quando clica em Editar parecer, preenche os campos e salva
Então aparece "Parecer semestral salvo com sucesso!"
```

### 9.4. Editar ou excluir registro de outro professor

```gherkin
Dado um registro do PEI criado por outro profissional
Quando o profissional o abre
Então os botões Editar, Editar parecer e Excluir não aparecem
E a chamada direta à API retorna 403
```

### 9.5. Excluir registro do PEI

```gherkin
Dado um registro do PEI do próprio autor
Quando clica em Excluir e confirma "Excluir registro do PEI" com Sim, excluir
Então o registro é removido
```

### 9.6. Ler as fichas permitidas

```gherkin
Dado um estudante com Triagem, Estudo de Caso e PAEE
Quando o profissional abre cada cartão
Então lê as fichas em modo de leitura, com Histórico de edições
```

### 9.7. Anamnese bloqueada

```gherkin
Dado o Profissional da Educação autenticado
Quando abre os Registros e planos de um estudante
Então o cartão Anamnese não aparece

Quando digita /anamnese
Então é redirecionado para /home
E a API retorna 403 na leitura da Anamnese e do histórico dela
```

### 9.8. Escrever Anotações e relatório multiprofissional

```gherkin
Dado a tela Anotações Multiprofissionais
Quando escolhe "Relatório multiprofissional", escreve até 10000 caracteres e clica em Publicar
Então o registro aparece na lista

Quando escolhe "Anotação" e passa de 1000 caracteres
Então o texto é recusado com aviso de limite
```

### 9.9. Editar uma anotação

```gherkin
Dado uma anotação do próprio profissional
Quando clica em Editar e salva uma alteração
Então o contador mostra "Restam N edições"

Quando a anotação chega a 10 edições
Então aparece "Limite de 10 edições atingido"
```

### 9.10. Editar anotação de outro autor

```gherkin
Dado uma anotação de outro profissional
Quando o profissional a abre
Então o botão Editar não aparece, e a API retorna 403
```

### 9.11. Negativos da Educação

```gherkin
Dado o Profissional da Educação autenticado
Quando digita /editar-triagem, /editar-anamnese ou /admin
Então é redirecionado para /home

Quando tenta criar Triagem, Estudo de Caso ou PAEE por chamada direta à API
Então a API retorna 403
```

---

## 10. Estudante/Família

### 10.1. Página inicial

```gherkin
Dado o Estudante/Família autenticado
Quando abre /home
Então vê os cartões Triagem, Anamnese, Estudo de Caso, PAEE, Anotações Multiprofissionais e PEI
```

### 10.2. Ler a própria ficha

```gherkin
Dado que existe uma Triagem do estudante
Quando ele clica em Acessar no cartão Triagem
Então vê a ficha em modo de leitura
E não vê os botões Editar, Excluir nem Histórico de edições
```

### 10.3. Ficha inexistente

```gherkin
Dado um estudante sem Estudo de Caso
Quando abre o cartão Estudo de Caso
Então a tela informa que ele ainda não tem estudo de caso
```

### 10.4. Ler só o próprio dado

```gherkin
Dado o Estudante/Família autenticado
Quando tenta ler a ficha de outro estudante por chamada direta à API
Então a API recusa
```

### 10.5. Ler as Anotações

```gherkin
Dado que há anotações sobre o estudante
Quando ele abre Anotações Multiprofissionais
Então lê as anotações
E não vê o campo para publicar nova anotação
```

### 10.6. Negativos do Estudante

```gherkin
Dado o Estudante/Família autenticado
Quando digita /estudantes/visualizar, /editar-triagem, /editar-anamnese ou /admin
Então é redirecionado para /home

Quando tenta criar ou editar qualquer ficha por chamada direta à API
Então a API retorna 403

Quando tenta gerar relatório em PDF
Então a API retorna 403
```

### 10.7. Alterar os próprios dados

```gherkin
Dado o Estudante/Família na tela Meus dados
Quando altera o e-mail e informa a Senha atual
Então o e-mail é atualizado
```

---

## 11. Histórico de versões e limite de 5 versões

O histórico vale para Triagem, Anamnese, Estudo de Caso e PAEE (por período letivo). O PEI não tem histórico.

### 11.1. Primeira versão

```gherkin
Dado uma ficha recém-criada
Quando um profissional abre Histórico de edições
Então vê "Histórico de edições (1 de 5)" com uma versão
```

### 11.2. Nova versão a cada edição

```gherkin
Dado uma ficha com 1 versão
Quando o profissional edita e conclui
Então o histórico passa a mostrar "(2 de 5)"
```

### 11.3. Abrir uma versão antiga

```gherkin
Dado uma ficha com 2 ou mais versões
Quando o profissional escolhe uma versão antiga no histórico
Então a ficha abre como estava naquele momento, com aviso de versão em exibição
E o botão Voltar à versão atual retorna ao texto atual
```

### 11.4. Autoria

```gherkin
Dado uma ficha em modo de leitura
Quando o profissional consulta a ficha
Então vê "Criado por ... em ..." e "Última edição por ... em ..."
```

### 11.5. Limite de 5 versões

```gherkin
Dado uma ficha com 5 versões
Quando o profissional tenta editar e concluir mais uma vez
Então a edição é recusada com "Este formulário atingiu o limite de 5 versões e não aceita novas edições."
E o histórico continua com 5 versões
```

### 11.6. Quem lê o histórico

```gherkin
Dado uma Anamnese com versões
Quando o Profissional da Educação tenta ler o histórico dela
Então a API retorna 403

Quando o Estudante/Família abre a ficha dele
Então não vê o botão Histórico de edições nem quem editou
```

---

## 12. Matriz de permissões negativas

Roteiro rápido de regressão. Em todos os casos, o front redireciona para `/home` quando se trata de uma página, e a API retorna 403 quando se trata de uma chamada direta. Os detalhes completos estão em [Perfis e Permissões](Perfis-e-Permissões).

| Perfil | Ações que devem ser negadas |
|---|---|
| Administrador | Ler ou editar qualquer ficha, Anotações, relatórios e a lista de estudantes (`/home` mostra apenas a Gestão de pessoas). |
| Estudante/Família | Qualquer escrita em fichas, ler dado de outro estudante, histórico de versões, relatório PDF, `/estudantes/visualizar`, `/editar-*`, `/admin`. |
| Profissional da Educação | Anamnese (leitura e histórico), criar ou editar Triagem, Anamnese, Estudo de Caso e PAEE, `/editar-*`, `/admin`. |
| Profissional da Saúde | Criar ou editar Anamnese, Estudo de Caso, PAEE e PEI, `/editar-anamnese`, `/admin`. |
| Profissional NAPNE | Criar Estudo de Caso, PAEE e PEI, assumir ou encerrar atendimento, criar contas que não sejam de Estudante/Família, `/admin`. |
| Professor do AEE | Criar ou editar Triagem, Anamnese e PEI, definir responsável pedagógico, encaminhar ao AEE, `/editar-*`, `/admin`. |

---

## 13. Referências

- [Manual do Usuário](Manual-do-Usuário)
- [Perfis e Permissões](Perfis-e-Permissões)
- [Guia de execução](Guia-de-Execução-e-Configuração-com-Docker-e-Docker-Compose)
- [Variáveis de Ambiente](Variáveis-de-Ambiente)
- [Plano de Testes](Plano-de-Testes)
- [Documento de Requisitos (User Stories)](Documento-de-Requisitos-(User-Stories))
