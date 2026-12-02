<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=Imers%C3%A3o%20Back-End%20Alura&fontColor=ffffff&fontSize=42&fontAlignY=40&desc=Desenvolvimento%20Backend%20%7C%20Node.js%20%7C%20Express%20%7C%20MongoDB%20%7C%20Gemini%20AI&descAlignY=62&descSize=16" width="100%" alt="Imersão Back-End Alura"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Backend-813dd1?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-API_REST-813dd1?style=for-the-badge&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/MongoDB-Database-813dd1?style=for-the-badge&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google_Gemini-IA_Generativa-813dd1?style=for-the-badge&logo=googlegemini&logoColor=white"/>
</p>

<p align="center">
  <b>API REST desenvolvida em Node.js com Express, MongoDB e integração com a IA do Google Gemini durante a Imersão Back-End da Alura.</b>
</p>

---

## 📌 Sobre o projeto

O **Imersão Back-End Alura** é um projeto de desenvolvimento backend construído durante a Imersão Back-End promovida pela **Alura**, focado na criação de uma API REST completa para gerenciamento de postagens e imagens.

A aplicação explora desde a estruturação de rotas HTTP e persistência de dados em banco NoSQL (MongoDB Atlas) até o upload de arquivos e geração automática de descrições com inteligência artificial utilizando a API do **Google Gemini**.

---

## 🎯 Objetivos

- Construir um servidor web e uma API RESTful utilizando Node.js e Express.
- Conectar a aplicação a um banco de dados NoSQL na nuvem com MongoDB Atlas.
- Organizar o projeto aplicando separação de responsabilidades (Rotas, Controllers e Models).
- Implementar upload de imagens com Multer e geração automática de descrições via Google Gemini AI.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Node.js** | Ambiente de execução JavaScript no lado do servidor |
| **Express** | Framework para criação do servidor HTTP, rotas e middlewares |
| **MongoDB Atlas** | Banco de dados NoSQL orientado a documentos para persistência dos dados |
| **Multer** | Middleware para gerenciamento e upload de arquivos de imagem |
| **Google Gemini API** | Geração automática de descrições (alt-text) a partir das imagens enviadas |
| **CORS** | Configuração de controle de acesso para integração com aplicações front-end |

---

## 🏗️ Arquitetura e estrutura

A aplicação segue uma arquitetura modularizada separando configuração de banco, rotas, controladores e serviços externos:

- **Servidor (`server.js`):** Ponto de entrada da aplicação, responsável por inicializar o Express, configurar middlewares (JSON, arquivos estáticos e CORS) e registrar as rotas.
- **Configuração (`src/config/`):** Gerencia a conexão assíncrona com o cluster do MongoDB Atlas utilizando variáveis de ambiente.
- **Rotas (`src/routes/`):** Define os endpoints da API REST (`GET`, `POST`, `PUT`) e integra o middleware Multer para recepção de imagens.
- **Controllers (`src/controllers/`):** Recebem as requisições HTTP, coordenam as regras de negócio, acionam o serviço do Gemini e retornam as respostas ao cliente.
- **Models (`src/models/`):** Realizam as operações diretas de leitura, inserção e atualização na coleção do MongoDB.
- **Services (`src/services/`):** Encapsula a comunicação com a API do Google Gemini para análise e descrição automática de imagens.

<pre>
Imers-o-BackEnd-Alura/
├── src/
│   ├── config/
│   │   └── dbConfig.js         # Conexão com o MongoDB Atlas
│   ├── controllers/
│   │   └── postsController.js  # Lógica de controle das requisições e respostas
│   ├── models/
│   │   └── postsModel.js       # Operações de persistência no banco de dados
│   ├── routes/
│   │   └── postsRoutes.js      # Definição dos endpoints e upload com Multer
│   └── services/
│       └── geminiService.js    # Integração com a API do Google Gemini
├── uploads/                    # Diretório de armazenamento das imagens enviadas
├── server.js                   # Arquivo principal de inicialização do servidor
├── package.json                # Dependências e scripts do projeto
└── README.md                   # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para executar o projeto localmente, é necessário ter:

- **Node.js** (versão 18 ou superior) e **npm** instalados.
- Conta e cluster ativo no **MongoDB Atlas** (com a string de conexão configurada).
- Chave de API válida do **Google AI Studio (Gemini API)**.
- Ferramenta para testes de requisições HTTP, como **Postman**, **Insomnia** ou **Thunder Client**.
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/Imers-o-BackEnd-Alura.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd Imers-o-BackEnd-Alura
</pre>

### 3. Instale as dependências

<pre>
npm install
</pre>

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto e adicione suas credenciais:

<pre>
STRING_CONEXAO=sua_string_de_conexao_mongodb
GEMINI_API_KEY=sua_chave_api_google_gemini
</pre>

### 5. Execute o servidor

<pre>
npm run dev
</pre>

*(Ou inicie diretamente com `node --env-file=.env server.js`, conforme configurado no `package.json`).*

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos essenciais de desenvolvimento backend moderno:

- Criação de APIs RESTful com Node.js e Express (métodos HTTP `GET`, `POST`, `PUT` e códigos de status).
- Arquitetura em camadas (Routes, Controllers, Models e Services).
- Persistência e manipulação de documentos em banco NoSQL (MongoDB).
- Upload e gerenciamento de arquivos estáticos no servidor com Multer.
- Integração de Inteligência Artificial Generativa (Google Gemini) em fluxos backend.
- Gerenciamento de variáveis de ambiente e configuração de políticas CORS.

---

## 🔮 Possíveis evoluções

- Implementação de autenticação e autorização de usuários utilizando **JWT (JSON Web Tokens)**.
- Armazenamento de imagens em nuvem (AWS S3, Cloudinary ou Firebase Storage) em vez de armazenamento local.
- Adição de validações de esquema de dados com **Zod** ou **Joi**.
- Implementação de paginação e filtros nas listagens de postagens.
- Containerização da aplicação com **Docker** e deploy em nuvem.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido durante a Imersão Back-End da Alura para praticar desenvolvimento de APIs REST, Node.js, MongoDB e integração com IA.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>
