# Wiki do EduTrace

O EduTrace é um prontuário eletrônico web para estudantes com necessidades educacionais específicas. Centraliza em um único sistema os registros pedagógicos e de saúde, com acesso restrito por perfil, para melhorar o acompanhamento do estudante e reduzir o risco de perda ou vazamento de dados sensíveis.

**Sprint Report**: [Sprints EduTrace](https://canva.link/ig3m8fzockzm8yh)

## Visão geral

- **Stack:** front-end Next.js (App Router) com Tailwind CSS, back-end NestJS com Prisma, banco PostgreSQL.
- **Perfis (6 níveis):** Administrador, Estudante/Família, Profissional da Educação, Profissional da Saúde, Profissional NAPNE e Professor do AEE. A matriz completa está em [Perfis e Permissões](Perfis-e-Permissões).
- **Funcionalidades atuais:** triagem, anamnese, estudo de caso, PAEE, PEI, anotações com histórico, histórico de versões dos formulários, geração de PDF de fichas, fila de atendimento do AEE, login com e-mail e senha ou Google, e gestão de contas pelo administrador.

## Equipe do projeto

| Nome  | Função | Responsabilidades |
| ------------- | ------------- | ------------- |
| Guilherme Lyare  | Dev Front-end e DevSecOps  | Aplicar segurança no ciclo de desenvolvimento, administrar a infraestrutura, automatizar verificações, desenvolver interfaces interativas e adaptáveis, proporcionando uma navegação fluida e acessível. |
| João Bosco  | PO (Product Owner), UX/UI e Dev Front-end  | Gerenciar as atividades e a equipe, facilitar a comunicação com os stakeholders, desenvolver protótipos e contribuir para a criação das interfaces dos usuários. |
| Luiz Carlos | Dev Back-end e DevSecOps | Desenvolver e manter a API, gerenciar a integração com o banco de dados, oferecer suporte técnico, implementar práticas de segurança no desenvolvimento, administrar a infraestrutura e automatizar processos. |
| Ruan da Silva Carvalho | Dev Full-stack e QA | Desenvolver back-end e front-end, escrever e manter os testes automatizados, revisar mudanças e garantir a cobertura dos cenários afetados por cada correção. |
| Valéria Cristina Galindo de Lima | QA e DevSecOps | Planejar e executar os testes de usuário e de performance, acompanhar a qualidade das entregas, aplicar verificações de segurança no pipeline e apoiar a operação da infraestrutura. |

## Índice

### Começando

- [Guia de Execução e Configuração com Docker e Docker Compose](Guia-de-Execução-e-Configuração-com-Docker-e-Docker-Compose): como subir o sistema localmente e em produção.
- [Variáveis de Ambiente](Variáveis-de-Ambiente): todas as variáveis do back, do front, do Compose e do k6.

### Arquitetura e dados

- [Documento de Arquitetura de Desenvolvimento](Documento-de-Arquitetura-de-Desenvolvimento): módulos, camadas, fluxos e decisões técnicas.
- [Documento de Modelagem de Dados](Documento-de-Modelagem-de-Dados): entidades, relacionamentos e migrations do banco.
- [Perfis e Permissões](Perfis-e-Permissões): o que cada perfil pode fazer, no back e no front.

### Uso

- [Manual do Usuário](Manual-do-Usuário): passo a passo das telas e fluxos por perfil.
- [Guia de Testes de Usuário](Guia-de-Testes-de-Usuario): roteiros de teste manual do ponto de vista do usuário.

### Engenharia e segurança

- [CI/CD e Deploy](CI-CD-e-Deploy): pipelines do GitHub Actions, publicação de imagens e deploy.
- [Guia DevSecOps](Guia-DevSecOps): verificações de segurança automatizadas e operação.
- [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro): controles de segurança adotados no código.
- [Modelagem de Ameaças](Modelagem-de-Ameaças): ameaças identificadas e mitigações.
- [Plano de Testes](Plano-de-Testes): plano original de testes unitários e o estado atual dos testes.

### Documentos do projeto

- [Termo de Abertura do Projeto (TAP)](Termo-de-Abertura-do-Projeto-(TAP)): justificativa, escopo, premissas e riscos iniciais.
- [Documento de Visão](Documento-de-Visão): contexto, objetivos e stakeholders.
- [Documento de Requisitos (User Stories)](Documento-de-Requisitos-(User-Stories)): requisitos funcionais em histórias de usuário.
- [Análise de Concorrência](Análise-de-Concorrência): comparação com prontuários eletrônicos do mercado.
