## 1. Introdução

Esta página descreve os perfis (níveis de acesso) do EduTrace, como a autorização é aplicada no back e no front, e quais perfis podem executar cada funcionalidade. A matriz foi derivada dos decorators `@AllowLevels` dos controllers e do mapa `front/src/utils/pageAccess.ts`.

Para as user stories de cada perfil, veja [Documento de Requisitos](Documento-de-Requisitos-(User-Stories)). Para o modelo de dados, veja [Documento de Modelagem de Dados](Documento-de-Modelagem-de-Dados).

## 2. Os seis níveis

| Id | Constante (back) | Nome no seed | Rótulo no front |
| --- | --- | --- | --- |
| 1 | `ADMIN` | Administrador | Administrador |
| 2 | `ALUNO_ESTUDANTE` | Estudante/Família | Estudante/Família |
| 3 | `PROFISSIONAL_EDUCACAO` | Profissional da Educação | Profissional da Educação |
| 4 | `PROFISSIONAL_SAUDE` | Profissional da Saúde | Profissional da Saúde |
| 5 | `PROFISSIONAL_NAPNE` | Profissional NAPNE | Profissional NAPNE |
| 6 | `PROFESSOR_AEE` | Professor do AEE | Professor(a) do AEE |

**Onde estão definidos**

- Back: constante `LEVELS` em `back/src/constants.ts`. Os registros da tabela `Level` são criados pelo seed (`back/prisma/seed.ts`, upsert por id). O código lê os níveis pelos ids de `LEVELS`, não pelo nome.
- Front: `front/src/consts.ts` (ids 1 a 6) e `front/src/utils/papeis.ts` (rótulos).
- Usuário: o campo `User.roles` é um `Int[]` com os ids dos níveis. Não há chave estrangeira para `Level`; a integridade vem de `CHECK` nas migrations e da constante `LEVELS`.

**Composição de papéis** (`back/src/users/roles.ts`)

- A lista de papéis não pode ser vazia, só aceita ids conhecidos e não repete valores.
- `ADMIN` e `ALUNO_ESTUDANTE` ficam sozinhos na conta.
- Os papéis de profissional (3, 4, 5 e 6) combinam livremente entre si. Quem acumula papéis tem a união das permissões.
- Contas com e-mail `@discente.ifpe.edu.br` só podem ser Estudante/Família.

**Duas contas por CPF**

O CPF não é único sozinho. O índice único `User_cpf_account_type_key` (migration `20261105100000_user_cpf_per_account_type`) vale por `(cpf, tipo de conta)`, onde o tipo é "e-mail do domínio de estudante" ou "demais e-mails". Uma pessoa pode ter, portanto, uma conta de estudante e uma conta institucional com o mesmo CPF. E-mail e matrícula continuam únicos.

## 3. Como a autorização funciona

### 3.1 Back (o controle real)

O `AuthGuard` é registrado como `APP_GUARD` em `back/src/app.module.ts` e roda antes do limitador de requisições por usuário. Para cada requisição:

1. Rota `@Public`: passa sem sessão.
2. Sem token: 401. O token vem do cookie HttpOnly de sessão (também aceita `Authorization: Bearer`).
3. O JWT é validado e a sessão é consultada no banco por `jti`, sem revogação e do mesmo usuário. Caso contrário, 401 "Sessão encerrada".
4. Os papéis são lidos do banco a cada requisição, não do token. Mudar os papéis de alguém revoga as sessões dessa pessoa.
5. Se a conta precisa trocar a senha (`must_change_password`) e a rota não tem `@AllowPasswordChange`: 403.
6. Se o cadastro Google está incompleto e a rota não tem `@AllowIncompleteRegistration`: 403.
7. A rota deve declarar uma allowlist. Sem `@AllowLevels` nem `@AllowAnyLevel`, a lista de níveis é vazia e a resposta é 403 "Nível de acesso insuficiente" (**negação por padrão**).

Decorators (`back/src/auth/decorators/`):

| Decorator | Efeito |
| --- | --- |
| `@Public()` | Rota sem autenticação (login, recuperação de senha, ativação, `GET /`). |
| `@AllowLevels(...níveis)` | Lista os níveis **liberados**. Quem não tem nenhum deles recebe 403. |
| `@AllowAnyLevel()` | Qualquer nível com sessão válida. Usado só em rotas da própria conta (perfil, logout, vínculo Google). |
| `@AllowPasswordChange()` | Mantém a rota acessível enquanto a troca de senha é obrigatória. |
| `@AllowIncompleteRegistration()` | Mantém a rota acessível durante o cadastro pendente de conta criada pelo Google. |

O teste `back/test/auth/decorators/allow-levels.decorator.spec.ts` varre os controllers e fixa as listas exatas de rotas `@Public` e `@AllowAnyLevel`. Uma rota nova só entra nessas listas de forma deliberada, com alteração do teste. Falha de banco na checagem vira 503, não 401, para não derrubar a sessão no front.

Além da allowlist por rota, alguns services aplicam regras de propriedade: o estudante só lê o próprio dado, o autor é o único que edita seu PEI ou sua anotação, e o professor do AEE só encerra o atendimento que ele mesmo assumiu.

### 3.2 Front (experiência de uso)

`front/src/utils/pageAccess.ts` lista os níveis de cada página autenticada. O `front/src/proxy.ts` (convenção do Next 16) consulta `GET /auth/profile` com o cookie e redireciona para `/home` quando a página está fora do mapa ou o usuário não tem nenhum nível permitido, antes de renderizar. Página fora do mapa é negada. O teste `pageAccess.test.ts` exige que cada `page.tsx` esteja no mapa ou entre as páginas públicas.

A checagem do front não é fronteira de segurança. O controle é o back, conforme OWASP ASVS 5.0, requisito 8.3.1 (a autorização é aplicada na camada de serviço confiável, não no cliente). Mudança de permissão altera os dois lados no mesmo escopo.

### 3.3 Fluxo de uma requisição

```mermaid
flowchart TD
  A[Navegador] --> B{proxy.ts: página no mapa e papel permitido?}
  B -- não --> H[Redireciona para /home]
  B -- sim --> C[Página chama a API com o cookie de sessão]
  C --> D{AuthGuard: rota é Public?}
  D -- sim --> S[Controller e service]
  D -- não --> E{Token e sessão válidos?}
  E -- não --> R401[401]
  E -- sim --> F{Troca de senha ou cadastro pendentes?}
  F -- sim, rota não liberada --> R403a[403]
  F -- não --> G{Rota tem AllowLevels ou AllowAnyLevel?}
  G -- nenhum dos dois --> R403b[403 negação por padrão]
  G -- sim --> I{Papéis do banco estão na lista?}
  I -- não --> R403c[403]
  I -- sim --> J[UserThrottlerGuard: limite por usuário]
  J --> S
  S --> K{Regra de propriedade do service: próprio dado ou autor?}
  K -- não --> R403d[403]
  K -- sim --> OK[Resposta]
```

## 4. Matriz perfil x funcionalidade

Legenda: **sim** = pode; **próprio** = só o próprio dado (ou só o que criou); **leitura** = só consulta; **não** = bloqueado (403).

Colunas: Adm = Administrador (1), Est = Estudante/Família (2), Edu = Profissional da Educação (3), Saú = Profissional da Saúde (4), NAP = Profissional NAPNE (5), AEE = Professor do AEE (6).

### 4.1 Conta e autenticação (`auth`)

| Funcionalidade | Adm | Est | Edu | Saú | NAP | AEE |
| --- | --- | --- | --- | --- | --- | --- |
| Entrar, sair, ver o próprio perfil | sim | sim | sim | sim | sim | sim |
| Alterar o próprio e-mail e senha | sim | sim | sim | sim | sim | sim |
| Vincular e desvincular Conta Google (exige senha atual) | sim | sim | sim | sim | sim | sim |
| Completar cadastro de conta criada pelo Google | sim | sim | sim | sim | sim | sim |
| Recuperar senha e ativar conta (rotas públicas) | sim | sim | sim | sim | sim | sim |

### 4.2 Usuários (`users`)

| Funcionalidade | Adm | Est | Edu | Saú | NAP | AEE |
| --- | --- | --- | --- | --- | --- | --- |
| Cadastrar usuário com qualquer papel | sim | não | não | não | não | não |
| Cadastrar usuário apenas com papel Estudante/Família | sim | não | não | não | sim | não |
| Listar usuários (com filtro de desativados e carência) | sim | não | não | não | não | não |
| Alterar papéis de um usuário | sim | não | não | não | não | não |
| Ver prévia de exclusão, excluir e restaurar na carência | sim | não | não | não | não | não |
| Excluir a própria conta | não | não | não | não | não | não |

### 4.3 Estudantes e atendimento (`students`, `aee-referrals`)

| Funcionalidade | Adm | Est | Edu | Saú | NAP | AEE |
| --- | --- | --- | --- | --- | --- | --- |
| Listar estudantes e ver a ficha | não | não | sim | sim | sim | sim |
| Ver o contato do responsável externo | não | não | não | não | sim | não |
| Definir responsável pedagógico (servidor ou externo) | não | não | não | não | sim | não |
| Ver opções de responsável pedagógico | não | não | não | não | sim | não |
| Definir matrícula e curso | não | não | não | não | sim | não |
| Ver estatísticas de atendimento | não | não | não | não | sim | não |
| Assumir atendimento (estudante em espera, teto de 15 simultâneos) | não | não | não | não | não | sim |
| Encerrar atendimento | não | não | não | não | não | próprio |
| Reabrir atendimento (de encerrado para em espera) | não | não | não | não | sim | sim |
| Encaminhar estudante a um professor do AEE | não | não | não | não | sim | não |
| Ver e marcar como vistos os avisos de encaminhamento | não | não | não | não | não | sim |

### 4.4 Formulários e registros

| Funcionalidade | Adm | Est | Edu | Saú | NAP | AEE |
| --- | --- | --- | --- | --- | --- | --- |
| Triagem: criar, editar e excluir | não | não | não | sim | sim | não |
| Triagem: listar | não | não | sim | sim | sim | sim |
| Triagem: ler | não | próprio | sim | sim | sim | sim |
| Anamnese: criar, editar, excluir e listar | não | não | não | não | sim | não |
| Anamnese: ler | não | próprio | não | sim | sim | sim |
| Estudo de caso: criar, editar e excluir | não | não | não | não | não | sim |
| Estudo de caso: ler | não | próprio | sim | sim | sim | sim |
| PAEE: criar, editar e excluir | não | não | não | não | não | sim |
| PAEE: ler | não | próprio | sim | sim | sim | sim |
| PEI: criar | não | não | sim | não | não | não |
| PEI: editar e excluir | não | não | próprio | não | não | não |
| PEI: ler | não | próprio | sim | sim | sim | sim |
| Anotações: criar | não | não | sim | sim | sim | sim |
| Anotações: editar (só o autor, até 10 edições) | não | não | próprio | próprio | próprio | próprio |
| Anotações: listar e buscar | não | próprio | sim | sim | sim | sim |
| Histórico de versões: Triagem, Estudo de caso, PAEE | não | não | leitura | leitura | leitura | leitura |
| Histórico de versões: Anamnese | não | não | não | leitura | leitura | leitura |
| Gerar PDF das fichas do estudante | não | não | sim | sim | sim | sim |

Pontos que a matriz torna explícitos:

- O **Administrador** gerencia contas e não lê nenhuma ficha de estudante.
- O **Estudante/Família** só lê o próprio dado e nunca vê o histórico de versões nem quem editou.
- A **Anamnese** é a única ficha que o Profissional da Educação não lê; só o NAPNE a cria e edita. Leem: NAPNE, Saúde, Professor do AEE e o próprio estudante.
- O **PEI** não tem histórico de versões (não faz parte de `FormType`); o controle de edição é a autoria.
- Estudo de caso e PAEE são exclusivos do Professor do AEE para escrita.

### 4.5 Grupos de níveis no back

Definidos em `back/src/constants.ts`:

| Constante | Níveis | Uso |
| --- | --- | --- |
| `PROFESSIONAL_ROLES` | 3, 4, 5, 6 | Papéis de profissional que combinam entre si |
| `STUDENT_RECORD_READERS` | 3, 4, 5, 6 | Leitura de ficha de qualquer estudante |
| `ANAMNESIS_READERS` | 4, 5, 6 | Leitura da anamnese de outros |
| `CASE_STUDY_READERS`, `AEE_PLAN_READERS`, `PEI_ENTRY_READERS` | 3, 4, 5, 6 | Leitura de estudo de caso, PAEE e PEI |
| `FORM_REVISION_READERS` | por tipo (Anamnese: 4, 5, 6; demais: 3, 4, 5, 6) | Leitura do histórico de versões |
| `PEDAGOGICAL_MANAGER_LEVELS` | 3, 5, 6 | Quem pode ser definido como responsável pedagógico servidor |
| `MANAGER_CONTACT_READERS` | 5 | Quem vê o contato do responsável externo |

## 5. Páginas do front x perfis

Fonte: `PAGE_LEVELS` em `front/src/utils/pageAccess.ts`. A busca usa a primeira rota cujo prefixo casa; por isso `/admin/usuarios/cadastro` vem antes de `/admin`.

| Página | Adm | Est | Edu | Saú | NAP | AEE |
| --- | --- | --- | --- | --- | --- | --- |
| `/home` | sim | sim | sim | sim | sim | sim |
| `/alterar-dados` | sim | sim | sim | sim | sim | sim |
| `/completar-cadastro` | sim | sim | sim | sim | sim | sim |
| `/triagem` | não | sim | sim | sim | sim | sim |
| `/anamnese` | não | sim | não | sim | sim | sim |
| `/pei` | não | sim | sim | sim | sim | sim |
| `/comentarios` | não | sim | sim | sim | sim | sim |
| `/estudo-de-caso` | não | sim | sim | sim | sim | sim |
| `/paee` | não | sim | sim | sim | sim | sim |
| `/estudantes/visualizar` | não | não | sim | sim | sim | sim |
| `/editar-triagem` | não | não | não | sim | sim | não |
| `/editar-anamnese` | não | não | não | não | sim | não |
| `/admin/usuarios/cadastro` | sim | não | não | não | sim | não |
| `/admin` | sim | não | não | não | não | não |

Páginas públicas: `/`, `/login`, `/forgot-password` e `/definir-senha`. A página `/visual-preview` só é pública em ambiente de desenvolvimento.

Comportamento da `/home` por perfil: o estudante vê a home de estudante, o administrador vê a home de administrador, e os perfis 3 a 6 veem a tabela de estudantes. Os perfis 3 a 6 acumulados somam as permissões.

As rotas `/triagem`, `/anamnese`, `/pei`, `/comentarios`, `/estudo-de-caso` e `/paee` aparecem para o estudante porque ele lê o próprio dado; a escrita continua limitada pelo back, conforme a seção 4.4.

## 6. Sessão e limites relacionados à autorização

- **Sessão única**: o login revoga as sessões anteriores da conta. Entrar em outro navegador encerra o primeiro.
- **Cookie**: `__Host-edutrace_session` em produção (Secure, sem `Domain`) e `edutrace_session` fora dela; HttpOnly e SameSite=Lax. O JWT expira em 1 hora.
- **CSRF**: métodos que alteram estado são recusados com 403 quando vêm com `Sec-Fetch-Site: cross-site` ou, havendo cookie de sessão, sem o header `X-Requested-With: XMLHttpRequest`.
- **Limite de requisições**: 300 por minuto por usuário (ou IP, sem sessão) por padrão; rotas de autenticação aceitam 8 por minuto; `POST /users` e `POST /pei-entries` aceitam 60 por hora.
- **Reconfirmação de senha**: a exclusão de usuário exige a senha do administrador, com janela de 10 minutos.
