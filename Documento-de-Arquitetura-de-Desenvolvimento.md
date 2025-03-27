## 1. Introdução
### 1.1 Objetivo
O objetivo deste documento é detalhar a arquitetura do sistema, proporcionando um entendimento claro para futuras manutenções e aprimoramentos da aplicação.

### 1.2 Visão Geral
O sistema de prontuário eletrônico para estudantes com necessidades educacionais específicas tem o objetivo de centralizar as informações dos estudantes em uma só plataforma, reduzir o risco de vazamento de dados sensíveis e melhorar a educação dos estudantes.

## 2. Back-end 
### 2.1 Visão Geral
O back-end foi desenvolvido com NestJS, um framework que, por padrão, segue os princípios da Clean Architecture, um modelo de design de software baseado em camadas. Essa abordagem organiza a estrutura do sistema de forma clara e compreensível. Seus principais benefícios incluem a independência entre as camadas e o desacoplamento da lógica de negócios de elementos externos, como a interface do usuário, tornando a manutenção e a evolução do sistema mais eficientes.

![](https://www.luiztools.com.br/wp-content/uploads/2023/09/arquitetura-nestjs.jpg)

As camadas principais do Back-end são:

* **Controller:** Responsável por receber as requisições, chamar os serviços apropriados e retornar as respostas. Atua como intermediário entre a interface externa e a lógica de negócios.

* **Service:** Contém as regras de negócio da aplicação e gerencia o fluxo de dados entre as entidades e as interfaces externas. Sua principal função é manter a lógica de negócios isolada e reutilizável.
* **Module:** Organiza e agrupa funcionalidades relacionadas, gerenciando a injeção de dependências e a estrutura do código dentro do framework.
* **Dto (Data Transfer Object):**  Define os formatos de entrada e saída de dados, garantindo a validação e padronização das informações trocadas entre camadas e serviços externos.

## 3. Front-end
### 3.1 Visão Geral
O front-end foi desenvolvido utilizando Next.js, um framework baseado em React, que oferece uma experiência otimizada para o desenvolvimento de aplicações web. O Next.js proporciona recursos como renderização do lado do servidor (SSR), geração estática (SSG) e rotas dinâmicas, garantindo alta performance e melhor SEO.

![](https://www.alura.com.br/artigos/assets/next-js/server-side-rendering.png)

## 4. Componentes Principais
### 4.1 Front-end (Node.js/Next.js)
A interface de usuário foi projetada para proporcionar uma visualização centralizada e eficiente de todos os dados necessários, permitindo que o usuário acesse e interaja com as informações de forma clara e intuitiva.

### 4.2 Back-end (Node.js/NestJS)
O back-end foi desenvolvido com uma estrutura organizada, desacoplada e robusta, utilizando NestJS. Essa abordagem facilita a adição de novas funcionalidades, além de garantir a manutenção contínua da aplicação de forma eficiente e escalável.

### 4.3 Banco de Dados (PostgreSQL)
O sistema utiliza um banco de dados relacional PostgreSQL para armazenar com segurança todas as informações sobre os estudantes.

### 4.4 Docker
O projeto utiliza Docker para garantir que os ambientes de desenvolvimento, teste e produção sejam consistentes, proporcionando uma configuração uniforme e facilitando a implantação em diferentes ambientes.

## 6. Conclusão
Este documento apresentou a arquitetura do sistema de prontuário eletrônico para estudantes com necessidades educacionais específicas, detalhando as principais tecnologias e componentes utilizados. O uso de NestJS no back-end, aliado à Clean Architecture, proporciona uma estrutura robusta, escalável e de fácil manutenção. A integração com Next.js no front-end garante uma experiência fluida e otimizada para os usuários, enquanto o PostgreSQL assegura a integridade e segurança dos dados. Além disso, a adoção de Docker o que facilita a consistência entre os ambientes.
