## 1. Introdução

Este documento descreve o modelo de dados do EduTrace, o prontuário eletrônico de estudantes com necessidades educacionais específicas. A fonte é `back/prisma/schema.prisma`: 14 models e 4 enums em PostgreSQL, acessados pelo Prisma ORM 7. O histórico de mudanças está em `back/prisma/migrations/` (40 migrations, da primeira, `20250324185132_init`, à mais recente, `20261106200000_aee_referrals`).

Contexto de arquitetura em [Documento de Arquitetura de Desenvolvimento](Documento-de-Arquitetura-de-Desenvolvimento). Perfis de acesso em [Perfis e Permissões](Perfis-e-Permissões).

## 2. Diagrama Entidade-Relacionamento

Os campos principais aparecem no diagrama; a lista completa está na seção de cada entidade. `PK` é chave primária, `FK` chave estrangeira e `UK` restrição de unicidade. Campos `Json` guardam o conteúdo estruturado de cada formulário. `Int_array` representa `Int[]`. Em `CaseStudy`, `id_student` é ao mesmo tempo FK e único.

```mermaid
erDiagram
  User {
    Int id PK
    String full_name
    String cpf
    String email UK
    String password
    String activation_token UK
    Boolean must_change_password
    Int failed_login_attempts
    DateTime locked_until
    String google_sub UK
    String enrollment_number UK
    String course
    DateTime deleted_at
    DateTime deactivated_at
    ServiceStatus service_status
    DateTime queued_at
    Int aee_responsible_id FK
    Int pedagogical_manager_id FK
    String external_manager_name
    Int_array roles
    Int id_current_phase FK
  }
  Session {
    Int id PK
    String jti UK
    String ip
    String user_agent
    DateTime last_used_at
    DateTime revoked_at
    DateTime reauth_until
    Int id_user FK
  }
  Level {
    Int id PK
    String name UK
    DateTime deleted_at
  }
  CurrentPhases {
    Int id PK
    String name UK
    DateTime deleted_at
  }
  Screening {
    Int id PK
    String full_name
    String email UK
    String report
    Json specific_need
    Boolean special_service
    DateTime deleted_at
  }
  Anamnesis {
    Int id PK
    String email UK
    Json identification
    Json family_data
    Json student_development
    DateTime deleted_at
  }
  Comments {
    Int id PK
    String comment
    CommentType type
    Int id_author
    String author_name
    DateTime deleted_at
    Int id_user FK
  }
  CommentEdits {
    Int id PK
    String comment
    DateTime created_at
    Int id_comment FK
  }
  CaseStudy {
    Int id PK
    Json identification
    String potentialities_interests
    String barriers
    Json aee_opinion
    Int id_student FK
    Int id_author FK
  }
  AeePlan {
    Int id PK
    String semester
    Boolean has_diagnosis
    String evaluation_procedures
    Int id_student FK
    Int id_author FK
  }
  PeiEntry {
    Int id PK
    String semester
    String subject
    String adapted_objectives
    String general_notes
    DateTime deleted_at
    Int id_student FK
    Int id_author FK
  }
  FormRevision {
    Int id PK
    FormType form_type
    String record_key
    Int version
    Json snapshot
    String author_name
    Int id_student FK
    Int id_author
  }
  AeeReferral {
    Int id PK
    ReferralKind kind
    String student_name
    String from_name
    Int id_from
    DateTime seen_at
    Int id_student FK
    Int id_to FK
  }
  PlansEducationLegacy {
    Int id PK
    String student_email UK
    String professor_email
    String student_name
    DateTime deleted_at
  }

  User ||--o{ Session : "sessions"
  User ||--o{ Comments : "comments"
  Comments ||--o{ CommentEdits : "edits"
  CurrentPhases ||--o{ User : "current_phase"
  User |o--o{ User : "aee_responsible"
  User |o--o{ User : "pedagogical_manager"
  User ||--o| CaseStudy : "estudante"
  User |o--o{ CaseStudy : "autor"
  User ||--o{ AeePlan : "estudante"
  User |o--o{ AeePlan : "autor"
  User ||--o{ PeiEntry : "estudante"
  User |o--o{ PeiEntry : "autor"
  User ||--o{ FormRevision : "estudante"
  User ||--o{ AeeReferral : "estudante encaminhado"
  User ||--o{ AeeReferral : "professor AEE destinatario"
```

### 2.1 Leitura do diagrama

- **`User.roles` não tem relação com `Level`.** `roles` é `Int[]` com os ids dos níveis do usuário (1 Administrador, 2 Estudante/Família, 3 Profissional da Educação, 4 Profissional da Saúde, 5 Profissional NAPNE, 6 Professor do AEE). Não existe chave estrangeira: a integridade vem de `CHECK` nas migrations (por exemplo `20261026100000_add_user_roles`) e da constante `LEVELS` em `back/src/constants.ts`. `Level` é o catálogo de nomes, populado pelo seed com `upsert` por id.
- **`Screening`, `Anamnesis` e `PlansEducationLegacy` não têm chave estrangeira.** O vínculo com o estudante é pelo e-mail (campo único em cada uma).
- **Sem chave estrangeira por escolha:** `Comments.id_author`, `FormRevision.id_author` e `AeeReferral.id_from` guardam o id de quem escreveu ou encaminhou, mas sem FK, de modo que a autoria sobrevive à exclusão da conta. `Comments` e `FormRevision` guardam também o nome (`author_name`), e `AeeReferral` guarda `from_name`, no momento do evento.
- **Autoria opcional com `SetNull`:** em `CaseStudy`, `AeePlan` e `PeiEntry`, `id_author` é opcional e vira nulo se a conta do autor for apagada.
- **Estudante com `Restrict`:** `CaseStudy`, `AeePlan`, `PeiEntry` e `Comments` impedem apagar fisicamente um estudante que tenha esses registros. Por isso a exclusão de contas com dados vira desativação (ver [User](#31-user)).

## 3. Entidades

### 3.1 User

**Propósito:** identidade de todas as pessoas que usam o sistema, estudantes e profissionais, mais o estado da fila de atendimento do estudante.

| Grupo | Campos |
| --- | --- |
| Identificação | `id` (PK), `full_name`, `cpf`, `email` (UK), `affliation` (opcional), `enrollment_number` (UK, opcional, matrícula) e `course` (opcional) |
| Credenciais | `password` (hash bcrypt), `must_change_password`, `google_sub` (UK, opcional, vínculo com a Conta Google) |
| Ativação de conta | `activation_token` (UK, hash do token), `activation_expires` |
| Recuperação de senha | `password_reset_token` (hash do código de 6 dígitos), `password_reset_expires`, `password_reset_attempts` |
| Bloqueio de login | `failed_login_attempts`, `locked_until`, `login_lock_count` |
| Ciclo de vida | `created_at`, `updated_at`, `deleted_at` (exclusão marcada, em carência), `deactivated_at` (desativado, guardado sem prazo) |
| Fila de atendimento | `service_status`, `queued_at`, `service_started_at`, `service_closed_at`, `aee_responsible_id` (FK para `User`, professor do AEE) |
| Responsável pedagógico | `pedagogical_manager_id` (FK para `User`, servidor), `external_manager_name`, `external_manager_phone`, `external_manager_cpf` (responsável externo) |
| Níveis e fase | `roles` (`Int[]`), `id_current_phase` (FK para `CurrentPhases`) |

Regras:

- **CPF por tipo de conta.** O schema declara `cpf` sem `@unique`. A unicidade vem do índice `User_cpf_account_type_key`, criado na migration `20261105100000_user_cpf_per_account_type`, sobre `(cpf, lower(email) LIKE '%@discente.ifpe.edu.br')`. Uma mesma pessoa pode ter duas contas, uma de discente e uma profissional, mas não duas do mesmo tipo. O Prisma não declara índice de expressão, por isso ele só existe na migration.
- **Combinação de papéis** (`back/src/users/roles.ts`): `roles` não pode ser vazio, repetir valores nem conter ids desconhecidos. Administrador e Estudante/Família não combinam com outros papéis; os profissionais (3, 4, 5 e 6) combinam entre si.
- **Exclusão em dois tempos.** `deleted_at` marca a conta e inicia a carência de 7 dias (`USER_DELETION_GRACE_DAYS`). Ao fim, a tarefa diária das 03:00 apaga a conta se ela não tem dado vinculado, ou preenche `deactivated_at` e a guarda sem prazo se tem. `deactivated_at` só existe com `deleted_at` preenchido, garantido por `CHECK` na migration `20261106100000_user_deactivated_at`.
- **Fila de atendimento** só se aplica a estudantes: o `CHECK` `User_service_status_level_chk` exige `service_status` preenchido se e somente se `roles` contém o nível 2. O teto de atendimentos simultâneos por professor do AEE é 15.
- **Coluna legada.** `pedagogical_manager_legacy` está marcada com `@ignore`: existe no banco, mas o Prisma Client não a expõe.
- **Índices:** `(aee_responsible_id, service_status)`, `(service_status, queued_at)` e `(pedagogical_manager_id)`.
- **Autorrelações:** `aee_responsible` ("AeeStudents") e `pedagogical_manager` ("PedagogicalManager"), ambas opcionais com `onDelete: SetNull`.

### 3.2 Session

**Propósito:** uma linha por sessão de login. O JWT carrega o `jti`, e o `AuthGuard` consulta esta tabela a cada requisição.

| Campo | Observação |
| --- | --- |
| `id` (PK), `jti` (UK) | `jti` é o identificador da sessão que viaja no token |
| `ip`, `user_agent` | opcionais, contexto do login |
| `created_at`, `last_used_at` | `last_used_at` é atualizado no máximo uma vez por minuto |
| `revoked_at` | preenchido por logout, novo login, redefinição de senha, ativação de conta, troca de papéis e exclusão da conta |
| `reauth_until` | janela de 10 minutos após reconfirmar a senha, usada nas exclusões de conta |
| `id_user` (FK) | `onDelete: Cascade` |

Regras: o login revoga as sessões anteriores do usuário, então há uma sessão ativa por conta. Índice em `id_user`.

### 3.3 Level

**Propósito:** catálogo dos seis níveis de acesso. Campos: `id` (PK), `name` (UK), `created_at`, `updated_at`, `deleted_at`. Nenhuma tabela a referencia por FK; `User.roles` guarda os ids por convenção (ver [Leitura do diagrama](#21-leitura-do-diagrama)). O código lê os níveis pelos ids de `LEVELS`, e o seed os recria com `upsert`.

### 3.4 CurrentPhases

**Propósito:** fase do acompanhamento do estudante. Campos: `id` (PK), `name` (UK), `created_at`, `updated_at`, `deleted_at`. O seed cria `Triagem` (id 1) e `Anamnese` (id 2), e `User.id_current_phase` é obrigatório.

### 3.5 Screening (Triagem)

**Propósito:** registro de triagem do estudante.

Campos: `id` (PK), `full_name`, `email` (UK), `report` (opcional, laudo), `specific_need`, `physical_disability`, `visual_impairment`, `hearing_impairment` e `global_disorder` (todos `Json`), `special_service` (`Boolean`), `other_disabilities` (opcional), `created_at`, `updated_at`, `deleted_at`.

Regras: um registro por e-mail. Sem FK para `User`. Edições geram versões em `FormRevision` (tipo `SCREENING`).

### 3.6 Anamnesis (Anamnese)

**Propósito:** anamnese do estudante, escrita pelo Profissional NAPNE e lida pelos profissionais da Saúde, NAPNE e AEE (e pelo próprio estudante).

Campos: `id` (PK), `email` (UK), `identification`, `family_data`, `family_conditions`, `mother_background`, `verbal_language_three_years`, `development`, `school_information`, `sexuality`, `student_assessment` e `student_development` (todos `Json` obrigatórios), `created_at`, `updated_at`, `deleted_at`.

Regras: um registro por e-mail, sem FK para `User`. Edições geram versões em `FormRevision` (tipo `ANAMNESIS`).

### 3.7 Comments e CommentEdits (Anotações multiprofissionais)

**Comments** guarda anotações vinculadas a um estudante. Campos: `id` (PK), `comment`, `type` (`CommentType`, padrão `NOTE`), `id_author` (sem FK), `author_name`, `created_at`, `updated_at`, `deleted_at`, `id_user` (FK para `User`, o estudante, sem `onDelete` explícito, logo `Restrict`). Índice `(id_user, id)`.

**CommentEdits** guarda cada texto anterior de uma anotação editada. Campos: `id` (PK), `comment`, `created_at`, `id_comment` (FK para `Comments`, `onDelete: Cascade`). Índice em `id_comment`.

Regras: o tipo `NOTE` aceita até 1000 caracteres e `CLASS_COUNCIL_REPORT` até 10000. Só o autor edita, no máximo 10 vezes, e o tipo não muda. A listagem é paginada (padrão 20, máximo 50).

### 3.8 CaseStudy (Estudo de caso)

**Propósito:** estudo de caso do estudante, escrito pelo Professor do AEE.

Campos: `id` (PK), `identification`, `general_info`, `school_history`, `pedagogical_aspects`, `behavioral_social`, `resources_strategies`, `pei_recommendations` e `aee_opinion` (`Json`), `potentialities_interests` e `barriers` (`String`), `created_at`, `updated_at`, `id_student` (FK, UK, `Restrict`), `id_author` (FK opcional, `SetNull`). Índice em `id_author`.

Regras: `id_student` é único, então há no máximo um estudo de caso por estudante (a relação com `User` é 1:1 do lado do estudante). Não tem `deleted_at`: a exclusão é física. Edições geram versões em `FormRevision` (tipo `CASE_STUDY`).

### 3.9 AeePlan (PAEE)

**Propósito:** Plano de Atendimento Educacional Especializado, por semestre.

Campos: `id` (PK), `semester`, `identification`, `basis`, `has_diagnosis`, `supports`, `purpose`, `objectives`, `evaluation_procedures`, `created_at`, `updated_at`, `id_student` (FK, `Restrict`), `id_author` (FK opcional, `SetNull`).

Regras: `@@unique([id_student, semester])` permite um PAEE por estudante e período letivo. Sem `deleted_at`. Edições geram versões em `FormRevision` (tipo `AEE_PLAN`, com o período em `record_key`).

### 3.10 PeiEntry (PEI)

**Propósito:** Plano Educacional Individualizado, uma linha por estudante, semestre e disciplina, escrita pelo Profissional da Educação.

Campos: `id` (PK), `semester`, `subject`, `adapted_objectives`, `prioritized_contents`, `syllabus_adaptations` (`Json`), `adapted_methodologies`, `adapted_assessments`, `adapted_resources`, `general_notes`, `semester_progress`, `semester_difficulties`, `next_semester_notes` e `individual_sessions` (os quatro últimos com padrão `""`), `created_at`, `updated_at`, `deleted_at`, `id_student` (FK, `Restrict`), `id_author` (FK opcional, `SetNull`).

Regras:

- `@@unique([id_student, semester, subject], where: { deleted_at: null })` é um índice único **parcial** (recurso `partialIndexes` do Prisma): vale só para registros ativos, e excluir libera o par semestre e disciplina.
- Máximo de 300 registros ativos por estudante (`PEI_ENTRIES_MAX_ACTIVE_PER_STUDENT`), com resposta 409 ao exceder.
- Só o autor edita e exclui.
- O PEI **não tem histórico de versões**: `FormType` não inclui PEI.
- Índices em `id_student` e `id_author`.

### 3.11 FormRevision (Histórico de versões)

**Propósito:** uma linha por versão salva de um formulário do estudante (triagem, anamnese, estudo de caso e PAEE).

Campos: `id` (PK), `form_type` (`FormType`), `record_key`, `version`, `snapshot` (`Json`, cópia do formulário naquela versão), `author_name`, `created_at`, `id_student` (FK, `onDelete: Cascade`), `id_author` (opcional, sem FK).

Regras:

- `record_key` é vazia nos formulários únicos por estudante e traz o período letivo no PAEE.
- `@@unique([form_type, id_student, record_key, version])` identifica a versão e também sustenta o teto: duas edições simultâneas disputam o mesmo número e só uma grava.
- **Limite de 5 versões** (`FORM_MAX_VERSIONS`). A criação do formulário é a versão 1; a **6ª edição retorna 409** com a mensagem "Este formulário atingiu o limite de 5 versões e não aceita novas edições.". Uma edição simultânea que disputa o mesmo número também recebe 409. O limite tem também `CHECK` no banco (migration `20261105231200_form_revisions`).
- Quem lê: triagem, estudo de caso e PAEE para os níveis 3, 4, 5 e 6; anamnese para 4, 5 e 6. O estudante não acessa o histórico nem vê quem editou.
- Índice em `id_student`.

### 3.12 AeeReferral (Encaminhamento ao AEE)

**Propósito:** aviso ao Professor do AEE de que um estudante foi encaminhado a ele (`ASSIGNED`) ou passou a outro professor (`REMOVED`).

Campos: `id` (PK), `kind` (`ReferralKind`), `student_name`, `from_name`, `id_from` (sem FK), `created_at`, `seen_at` (nulo é aviso ainda não visto), `id_student` (FK, `Cascade`, relação "ReferralStudent"), `id_to` (FK, `Cascade`, relação "ReferralTo"). Índices `(id_to, seen_at)` e `(id_student)`.

Regras: os nomes são os do momento do envio. `id_from` não tem FK para o aviso sobreviver à exclusão de quem encaminhou. O encaminhamento é feito pelo Profissional NAPNE e os avisos são lidos pelo Professor do AEE.

### 3.13 PlansEducationLegacy (legado)

**Propósito:** tabela legada do antigo PEI (`@@map("PlansEducation_legacy")`). Fica fora da API: nenhuma rota lê ou grava seus registros. O único código que a toca é `back/src/users/users.service.ts`, que atualiza as linhas quando o e-mail de um estudante ou profissional muda.

Campos: `id` (PK), `professor_email`, `professor_name`, `student_email` (UK), `student_name`, `academic_semester`, `service_modality`, `support_service`, `skills`, `resource_equipment_used`, `resource_equipment_needs`, `curriculum_accessibility`, `activities_to_be_developed`, `work_methodology`, `materials_used` e `evaluation_criteria` (`Json`), `school_content` e `objectives` (`String`), `created_at`, `updated_at`, `deleted_at`. Sem relações.

## 4. Enums

| Enum | Valores | Uso |
| --- | --- | --- |
| `ServiceStatus` | `WAITING`, `IN_SERVICE`, `CLOSED` | Estado do estudante na fila de atendimento do AEE (`User.service_status`) |
| `ReferralKind` | `ASSIGNED`, `REMOVED` | Tipo do aviso de encaminhamento (`AeeReferral.kind`) |
| `FormType` | `SCREENING`, `ANAMNESIS`, `CASE_STUDY`, `AEE_PLAN` | Formulário de cada versão (`FormRevision.form_type`); PEI não consta |
| `CommentType` | `NOTE`, `CLASS_COUNCIL_REPORT` | Tipo da anotação (`Comments.type`): anotação comum ou relato do conselho de classe |

## 5. Comportamento de exclusão

| Relação | `onDelete` | Efeito |
| --- | --- | --- |
| `Session.user` | `Cascade` | Apagar a conta apaga as sessões |
| `CommentEdits.parent` | `Cascade` | Apagar a anotação apaga seu histórico de edições |
| `FormRevision.student` | `Cascade` | Apagar o estudante apaga as versões |
| `AeeReferral.student` e `AeeReferral.to` | `Cascade` | Apagar o estudante ou o professor apaga os avisos |
| `CaseStudy.student`, `AeePlan.student`, `PeiEntry.student` | `Restrict` | Estudante com esses registros não é apagado fisicamente |
| `Comments.user` | padrão (`Restrict`) | Estudante com anotações não é apagado fisicamente |
| `CaseStudy.author`, `AeePlan.author`, `PeiEntry.author` | `SetNull` | O registro permanece sem autor |
| `User.aee_responsible`, `User.pedagogical_manager` | `SetNull` | O estudante permanece sem responsável |
| `User.current_phase` | padrão (`Restrict`) | A fase não pode ser apagada com usuários |

## 6. Administração do schema

- **Migrations** são aplicadas com `prisma migrate deploy` a cada subida do container do back-end, seguidas do seed (`prisma db seed`).
- **Seed** idempotente: níveis e fases por `upsert`; administrador inicial só se `ADMIN_PASSWORD` existir e não houver administrador. Variáveis em [Variáveis de Ambiente](Variáveis-de-Ambiente).
- **Cliente:** `prisma-client-js` com o adaptador `@prisma/adapter-pg`. Após clonar o repositório ou alterar o schema, rode `npx prisma generate` em `back/`.
