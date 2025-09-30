## 1. Introdução

Este guia detalha os passos necessários para configurar e executar localmente o projeto "PE Estudantes". O sistema está dividido em duas partes:

* **Back-end:** Implementado com NestJS, utilizando Prisma ORM para interação com o banco de dados PostgreSQL.
* **Front-end:** Implementado com Next.js e estilizado com Tailwind CSS.

## 2. Requisitos do Sistema
### 2.1. Requisitos de Software
* **Node.js** versão 18.x ou superior
* **Docker** versão 24.x ou superior (opcional, mas recomendado)
* **PostgreSQL** (pode ser executado via Docker)
* **npm** (gerenciador de pacotes)

### 2.2. Requisitos de Hardware
* **Processador** com suporte à virtualização (para rodar containers Docker)
* **Memória RAM:** 8 GB ou superior
* **Espaço em disco:** 10 GB disponível para containers e dados do banco

## 3. Configuração do Ambiente Local
### 3.1. Configuração do Back-end
#### 3.1.1. Clonar o Repositório e Acessar a Pasta
```bash
git clone https://github.com/ifpebj-ti/pe-estudantes.git
cd pe-estudantes/back
```

#### 3.1.2. Configuração das Variáveis de Ambiente
Crie um arquivo .env na raiz do projeto seguindo o modelo de .env.example. As variáveis incluem:
* DATABASE_URL: URL de conexão com o banco de dados PostgreSQL
* PORT: Porta em que o back-end rodará (padrão: 8080)
* JWT_SECRET: Chave secreta para tokens JWT

#### 3.1.3. Configuração do Banco de Dados
Caso opte pelo PostgreSQL local, crie o banco de dados e configure a DATABASE_URL corretamente.
Se estiver utilizando Docker, ajuste as variáveis e execute:
```bash
docker-compose up -d
```
#### 3.1.4. Instalação de Dependências
```bash
npm install
```

#### 3.1.5. Migração do Banco de Dados
```bash
npx prisma migrate dev
```
* Execute o comando de seed para popular o banco de dados com dados iniciais:
```bash
npx prisma db seed
```
#### 3.1.6. Executar o Back-end
```bash
npm run start:dev
```
O servidor estará disponível em http://localhost:8080

### 3.2. Configuração do Front-end

#### 3.2.1. Acessar a Pasta do Front-end
```bash
cd ../front
```
#### 3.2.2. Configuração das Variáveis de Ambiente

Crie um arquivo .env na raiz do projeto seguindo o modelo .env.example e defina a URL da API:

API_URL: URL do servidor back-end (ex.: http://localhost:8080)

#### 3.2.3. Instalação de Dependências
```bash
npm install
```

#### 3.2.4. Executar o Front-end
```bash
npm run dev
```
A aplicação estará disponível em http://localhost:3000

## 4. Solução de Problemas Comuns

### 4.1. Erro de Conexão com o Banco de Dados

Verifique se o banco de dados está em execução e a variável DATABASE_URL está correta.

### 4.2. Conflitos de Portas

Verifique se outras aplicações estão usando as portas 3000 (front-end) e 8080 (back-end).

## 5. Execução com Docker

Certifique-se de que as variáveis de ambiente estão configuradas corretamente. Para iniciar os containers:
```bash
docker-compose up --build
```
Após a execução, a aplicação estará disponível em:

Front-end: http://localhost:3000/

Back-end: http://localhost:8080/

## 6. Usuario inicial para login no sistema

Login: admin@hotmail.com
Password: 12345678

## 7. Conclusão

Seguindo este guia, você será capaz de configurar, instalar e executar o projeto "PE Estudantes" localmente. Certifique-se de seguir cada etapa corretamente para garantir o funcionamento adequado do sistema.