# API Connect

## Objetivo

A API Connect é uma API back-end desenvolvida como MVP para gerenciamento de dados por meio de requisições HTTP. O projeto utiliza uma arquitetura modular, separando rotas, controladores e dados para facilitar a manutenção e evolução da aplicação.

## Tecnologias utilizadas

* Node.js
* Express.js
* JavaScript
* Git
* GitHub
* JSON

## Execução local

### 1. Clonar o repositório

```bash
git clone https://github.com/seu-usuario/api-connect-pedro-rodrigues.git
```

### 2. Acessar a pasta do projeto

```bash
cd api-connect-pedro-rodrigues
```

### 3. Instalar as dependências

```bash
npm install
```

### 4. Iniciar o servidor

```bash
npm start
```

O servidor será executado na porta 3000:

```text
http://localhost:3000
```

## Endpoints

| Método | Endpoint     | Descrição                          |
| ------ | ------------ | ---------------------------------- |
| GET    | `/`          | Verifica se a API está funcionando |
| GET    | `/users`     | Lista os usuários cadastrados      |
| POST   | `/users`     | Cadastra um novo usuário           |
| PUT    | `/users/:id` | Atualiza um usuário existente      |
| DELETE | `/users/:id` | Remove um usuário                  |

## Exemplo de requisição

### POST `/users`

```json
{
  "name": "Pedro",
  "email": "pedro@email.com"
}
```

## Estrutura do projeto

```text
api-connect/
├── server.js
├── package.json
├── .gitignore
├── README.md
├── routes/
│   └── usersRoutes.js
├── controllers/
│   └── usersController.js
└── data/
    └── usersData.js
```

## Observação

Este projeto utiliza armazenamento em memória para simular a persistência dos dados. Em uma evolução futura, a camada de dados poderá ser substituída por um banco de dados real.
