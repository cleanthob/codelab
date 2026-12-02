# CodeLab

Plataforma web de aprendizado de programação, desenvolvida para organizar conteúdos educacionais e proporcionar uma experiência de aprendizagem interativa.

## 💻 Sobre o projeto

O **CodeLab** é uma aplicação Full Stack voltada ao ensino e aprendizado de programação.

A plataforma utiliza uma arquitetura moderna baseada em Next.js, com autenticação de usuários, gerenciamento de dados e componentes interativos para construção de uma experiência educacional.

O projeto busca centralizar conteúdos de programação em um ambiente organizado, facilitando o acesso e o acompanhamento das atividades de aprendizagem.

## ✨ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Next.js 16 | Framework para desenvolvimento Full Stack |
| React 19 | Construção da interface |
| TypeScript | Tipagem estática |
| Tailwind CSS 4 | Estilização |
| Prisma ORM 7 | Gerenciamento e acesso ao banco de dados |
| PostgreSQL | Banco de dados relacional |
| Clerk | Autenticação e gerenciamento de usuários |
| TanStack Query | Gerenciamento de dados e requisições |
| TanStack Table | Construção de tabelas interativas |
| Tiptap | Editor de conteúdo rico |
| React Hook Form | Gerenciamento de formulários |
| Zod | Validação de dados |
| Zustand | Gerenciamento de estado |
| Recharts | Visualização de dados e gráficos |
| Cloudinary | Gerenciamento de imagens e arquivos |
| Axios | Requisições HTTP |
| Shadcn/UI | Componentes de interface |
| Lucide React | Ícones |

## 🏗️ Arquitetura

A aplicação utiliza o Next.js App Router e uma arquitetura organizada em componentes, serviços e camada de persistência.

### Principais integrações

- **Autenticação:** gerenciamento de usuários e sessões utilizando Clerk.
- **Banco de dados:** persistência de informações utilizando PostgreSQL e Prisma ORM.
- **Editor de conteúdo:** criação e edição de conteúdo utilizando Tiptap.
- **Gerenciamento de estado:** utilização de Zustand.
- **Consultas e dados:** gerenciamento de requisições com TanStack Query.
- **Arquivos e imagens:** integração com Cloudinary.

## 📂 Estrutura do projeto

```text
codelab/
├── prisma/
├── public/
├── src/
├── .env.example
├── components.json
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── prisma.config.ts
└── tsconfig.json
```

## ⚙️ Instalação e execução

### Pré-requisitos

- Node.js
- npm
- PostgreSQL
- Conta no Clerk
- Conta no Cloudinary, caso utilize os recursos de armazenamento de arquivos

### 1. Clone o repositório

```bash
git clone https://github.com/cleanthob/codelab.git
```

### 2. Entre na pasta do projeto

```bash
cd codelab
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure as variáveis de ambiente

Utilize o arquivo `.env.example` como referência e crie um arquivo `.env` na raiz do projeto.

Configure as credenciais necessárias para:

- Conexão com PostgreSQL.
- Autenticação Clerk.
- Serviços externos utilizados pela aplicação.

### 5. Configure o banco de dados

Execute as migrações:

```bash
npm run db:migrate
```

Gere o Prisma Client:

```bash
npm run db:generate
```

Caso o projeto utilize dados iniciais, execute:

```bash
npm run db:seed
```

### 6. Execute a aplicação

```bash
npm run dev
```

A aplicação estará disponível em:

```text
http://localhost:3000
```

## 📦 Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o ambiente de desenvolvimento |
| `npm run build` | Gera a versão de produção |
| `npm run start` | Inicia a aplicação em produção |
| `npm run lint` | Executa a análise estática do código |
| `npm run db:seed` | Executa a população inicial do banco |
| `npm run db:migrate` | Executa as migrações do banco |
| `npm run db:generate` | Gera o Prisma Client |

## 🌐 Demonstração

[Acessar CodeLab](https://codelab-chi-woad.vercel.app/)

## 🎯 Objetivo

O projeto foi desenvolvido para aplicar conhecimentos de desenvolvimento Full Stack, arquitetura de aplicações web, autenticação, modelagem de dados, gerenciamento de estado e integração com serviços externos.

Também demonstra a utilização de tecnologias modernas para construir uma plataforma educacional escalável e organizada.

---

**Desenvolvido por Cleantho Beltrão**

[GitHub](https://github.com/cleanthob) · [LinkedIn](https://www.linkedin.com/in/cleantho-beltrao/)
