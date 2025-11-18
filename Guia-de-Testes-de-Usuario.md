# Guia de Testes de Usuário 

> Este documento descreve os testes do sistema do ponto de vista do usuário, utilizando o **método Gherkin**.  
> O foco está em cenários unitários e independentes, cobrindo cada funcionalidade principal do sistema.  
> Detalhes técnicos de implementação são abordados em documentos específicos do Wiki.

---

## Índice
1. [Introdução](#1-introdução)
2. [Objetivo](#2-objetivo)
3. [Escopo](#3-escopo)
4. [Estratégia de Testes](#4-estratégia-de-testes)
5. [Perfis de Usuário](#5-perfis-de-usuário)
6. [Estrutura do Documento](#6-estrutura-do-documento)
7. [Funcionalidades e Cenários](#7-funcionalidades-e-cenários)
    - [7.1 Login no Sistema](#71-login-no-sistema)
    - [7.2 Cadastro de Pacientes](#72-cadastro-de-pacientes)
    - [7.3 Registro Clínico](#73-registro-clínico)

8. [Referências](#8-referências)

---

## 1. Introdução

O objetivo deste guia é fornecer uma visão estruturada de testes que refletem **a experiência real do usuário**.  
Diferente dos testes unitários e de integração já documentados em outras partes do sistema, este documento se concentra em **como o usuário interage com a aplicação** e o que deve acontecer em cada ação.

---

## 2. Objetivo
Este documento tem como objetivo detalhar os **testes de usuário do sistema**, utilizando **cenários Gherkin** para garantir que todas as funcionalidades estejam funcionando conforme esperado.  
O foco está em **cenários unitários**, permitindo que cada teste verifique uma ação ou comportamento isolado do sistema. Além disso:

- ✅ **Corretude:** Garantir que cada funcionalidade atenda ao comportamento esperado pelo usuário.  
- 🛡️ **Robustez:** Verificar que o sistema responda adequadamente a erros e entradas inválidas.  
- ♻️ **Prevenção de regressões:** Garantir que novas versões não quebrem funcionalidades existentes.  
- 📚 **Documentação viva:** Servir como base para comunicação entre negócio, QA e desenvolvimento.


---

## 3. Escopo
- Cobertura: Apenas **funcionalidades do ponto de vista do usuário**.  
- Não abrange: Implementação técnica, integrações internas ou detalhes de backend.  
- Atualização: Cenários devem ser revisados sempre que houver alterações de interface ou processos.

---

## 4. Estratégia de Testes

- **Tipo de Teste:** Testes funcionais de usuário.  
- **Metodologia:** BDD (Behavior Driven Development).  
- **Padrão:** Cenários descritos em **Gherkin (Given – When – Then)**.  
- **Ferramentas:** Pode ser integrado em ferramentas de gestão de testes (ex: Qase, Cucumber, Jira/Xray).  

---

## 5. Perfis de Usuário

- **Administrador:** Acesso total ao sistema (gestão de usuários, configurações e relatórios).

- **Equipe Pedagógica (Educadores e Professores):** Gestão de registros pedagógicos, elaboração do PEI e acompanhamento escolar.

- **Profissional da Saúde:** Realização de triagens, anamneses e registro de observações clínicas.

- **Estudante/Família:** Visualização restrita de dados pessoais.


---

## 6. Estrutura do Documento
Cada funcionalidade contém:  
1. **Descrição da Funcionalidade:** Breve resumo do objetivo.  
2. **Cenários Unitários em Gherkin:** Cada cenário foca em **uma ação do usuário**.  
3. **Notas ou Observações (quando necessário):** Informações complementares, restrições ou links para manuais.

Exemplo de estrutura de cenário Gherkin:
```gherkin
Given <contexto inicial>
When <ação realizada pelo usuário>
Then <resultado esperado>
```

---
## 7. Funcionalidades e Cenários

### 7.1 Login no sistema
**Descrição da funcionalidade**

O login é o ponto de entrada do sistema. Ele garante que apenas usuários autorizados tenham acesso às funcionalidades correspondentes ao seu perfil.
O processo deve validar credenciais (EMAIL e senha), verificar o tipo de perfil e redirecionar o usuário à interface adequada.

#### Cenário 1: Login credenciais validas
```gherkin
Given o usuário está na página de login
When insere email e senha válidos e clica em Entrar
Then o usuário é autenticado e é redirecionado ao dashboard correspondente ao seu perfil
```

#### Cenário 2: Login credenciais invalidas
```gherkin
Given o usuário está na página de login
When insere email e senha inválidos e clica em Entrar
Then o sistema exibe uma mensagem de erro "Usuario não encontrado"
And permanece na tela de login sem conceder acesso
```

#### Cenário 3: Logout
```gherkin
Given o usuário está autenticado
When clica em Sair
Then a sessão é encerrada
And  o usuário volta para a tela de login
```

### 7.2 Dashboard e Navegação

Descrição: visão inicial que resume as informações relevantes ao usuário.

#### Cenário: Visualizar Dashboard
```gherkin
Given o usuário previamente registrado
When faz login
Then é exibido um dashboard  com informações relevantes ao seu papel
```

### 7.3 Estudantes

Descrição: funcionalidades relacionadas à visualização de estudantes e suas informações básicas.

#### Cenário: visualizar triagem existente
```gherkin
Given o estudante/familiar autenticado
And existe uma triagem cadastrada para o estudante
When clica no card de triagem
Then a triagem é exibida
```
#### Cenário: visualizar triagem inexistente
```gherkin
Given o estudante/familiar autenticado
And não existe triagem cadastrada para o estudante
When clica no card de triagem
Then o sistema exibe a mensagem "O estudante ainda não possui uma triagem cadastrada"
```
#### Cenário: visualizar anamnese existente
```gherkin
Given o estudante/familiar autenticado
And existe uma anamnese cadastrada para o estudante
When clica no card de anamnese
Then a anamnese é exibida
```
#### Cenário: visualizar anamnese inexistente
```gherkin
Given o estudante/familiar autenticado
And não existe anamnese cadastrada para o estudante
When clica no card de anamnese
Then o sistema exibe a mensagem "O estudante ainda não possui uma Anamnese cadastrada"
```
#### Cenário: visualizar Comentários Multiprofissionais existente
```gherkin
Given o estudante/familiar autenticado
And existe Comentários Multiprofissionais cadastrados para o estudante
When clica no card de Comentários Multiprofissionais
Then os Comentários Multiprofissionais são exibidos
```
#### Cenário: visualizar Comentários Multiprofissionais inexistente
```gherkin
Given o estudante/familiar autenticado
And não existe Comentários Multiprofissionais cadastrados para o estudante
When clica no card de Comentários Multiprofissionais
Then o sistema exibe a mensagem "Nenhum comentário encontrado para este estudante."
```
#### Cenário: visualizar PEI existente
```gherkin
Given o estudante/familiar autenticado
And existe uma PEI cadastrada para o estudante
When clica no card de PEI
Then o PEI é exibido
```
#### Cenário: visualizar PEI inexistente
```gherkin
Given o estudante/familiar autenticado
And não existe PEI cadastrada para o estudante
When clica no card de PEI
Then o sistema exibe a mensagem "O estudante ainda não possui um PEI cadastrado"
```

### 7.4 Profissionais

Descrição: funcionalidades relacionadas à visualização e gerenciamento de pessoas cadastradas no sistema por parte dos profissionais da saude, edução, professores e administradores.

#### Acesso às pessoas

##### Cenário: visualizar lista de pessoas cadastradas
```gherkin
Given o Profissionais autenticado
When clica no card de Pessoas
Then a lista de pessoas cadastradas é exibida
```

##### Cenário: selecionar uma pessoa cadastrada
```gherkin
Given o Profissionais autenticado
And a lista de pessoas cadastradas é exibida
When seleciona uma pessoa
Then os detalhes da pessoa são exibidos
```

#### Triagem

##### Cenário: criar triagem
```gherkin
Given o Profissionais autenticado
And está visualizando os detalhes de uma pessoa
When seleciona a opção de criar triagem
Then o formulário de criação de triagem é exibido
```

##### Cenário: editar triagem existente
```gherkin
Given o Profissionais autenticado
And existe uma triagem cadastrada para a pessoa selecionada
When seleciona a opção de editar triagem
Then o formulário de triagem é aberto para edição

```

##### Cenário: excluir triagem existente
```gherkin
Given o Profissionais autenticado
And existe uma triagem cadastrada para a pessoa selecionada
When seleciona a opção de excluir triagem
Then o sistema solicita confirmação de exclusão
```

#### anamnese

##### Cenário: criar anamnese
```gherkin
Given o Profissionais autenticado
And está visualizando os detalhes de uma pessoa
When seleciona a opção de criar anamnese
Then o formulário de criação de anamnese é exibido
```

##### Cenário: editar anamnese existente
```gherkin
Given o Profissionais autenticado
And existe uma anamnese cadastrada para a pessoa selecionada
When seleciona a opção de editar anamnese
Then o formulário de anamnese é aberto para edição

```

##### Cenário: excluir anamnese existente
```gherkin
Given o Profissionais autenticado
And existe uma anamnese cadastrada para a pessoa selecionada
When seleciona a opção de excluir anamnese
Then o sistema solicita confirmação de exclusão
```

#### PEI

##### Cenário: criar PEI
```gherkin
Given o Profissionais autenticado
And está visualizando os detalhes de uma pessoa
When seleciona a opção de criar PEI
Then o formulário de criação de PEI é exibido
```

##### Cenário: editar PEI existente
```gherkin
Given o Profissionais autenticado
And existe um PEI cadastrada para a pessoa selecionada
When seleciona a opção de editar PEI
Then o PEI é aberto para edição

```

##### Cenário: excluir PEI existente
```gherkin
Given o Profissionais autenticado
And existe um PEI cadastrada para a pessoa selecionada
When seleciona a opção de excluir PEI
Then o sistema solicita confirmação de exclusão
```

#### Comentarios Multiprofissionais

##### Cenário: criar comentário multiprofissional
```gherkin
Given o Profissionais autenticado
And está visualizando os detalhes de uma pessoa
When seleciona a opção de Comentários Multiprofissionais
And clica no botão "Adicionar Comentario"
Then a aba de adicionar comentarios é exibida
```

#### Exportar Relatório

##### Cenário: exportar relatório da pessoa
```gherkin
Given o Profissionais autenticado
And está visualizando os detalhes de uma pessoa
When clica no card de Exportar Relatório
Then o sistema gera e disponibiliza o relatório para download
```

##### Cenário: exportar relatório inexistente
```gherkin
Given o Profissionais autenticado
And está visualizando os detalhes de uma pessoa
And não existem dados cadastrados para gerar relatório
When clica no card de Exportar Relatório
Then o sistema exibe a mensagem "Não foram encontrados dados de relatório para este estudante."
```

### 7.5 Administradores

##### Cenário: alterar nivel de acesso
```gherkin
Given o administrador autenticado
And está visualizando os detalhes de uma pessoa
When clica no card de Configuracao
Then o sistema permite alterar o nivel de acesso da pessoa
```

## 8. Referências