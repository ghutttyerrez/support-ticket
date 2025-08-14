# Support Ticket (Node.js puro)

Aplicação simples de gerenciamento de tickets de suporte técnico construída apenas com módulos nativos do Node.js (sem frameworks). Projeto de estudo para entender os conceitos do Node por baixo dos panos: servidor HTTP, roteamento com RegExp, middlewares, parse de JSON e persistência em arquivo.

## Tecnologias e conceitos

- Node.js (módulos nativos: `http`, `crypto`, `fs/promises`)
- Servidor HTTP sem frameworks
- Middlewares simples (`jsonHandler`, `routeHandler`)
- Roteamento com RegExp e parâmetros de rota/query
- Persistência em arquivo JSON (`src/database/db.json`)

## Estrutura

- `src/server.js` — cria o servidor HTTP na porta 3333
- `src/routes/` — definição das rotas
- `src/controller/` — controladores de tickets (CRUD e status)
- `src/middleware/` — parse de JSON e resolução de rotas
- `src/database/` — mini “ORM” baseado em arquivo (`db.json`)
- `src/utils/` — utilitários de rota e query

## Pré‑requisitos

- Node.js 18+ (recomendado) — projeto usa `type: module` e `node --watch`

## Como executar

1. Instale dependências (não há libs externas; este passo é opcional):

   ```bash
   npm install
   ```

2. Inicie o servidor em modo watch:

   ```bash
   npm run dev
   ```

3. A API ficará disponível em: `http://localhost:3333`

> Dica: utilizei o Insomnia para testar e organizar as requisições à API (cole os endpoints abaixo e salve as requests para reutilizar).

## API

Content-Type: use `application/json` para requisições com corpo. As respostas vêm como JSON.

### Criar ticket

- POST `/tickets`
- Body:

  ```json
  {
    "equipment": "Monitor",
    "description": "Monitor desligando sozinho",
    "user_name": "Maria"
  }
  ```

- 201 Created, corpo com o ticket criado:

  ```json
  {
    "id": "uuid",
    "equipment": "Monitor",
    "description": "...",
    "user_name": "Maria",
    "status": "open",
    "created_at": "2025-08-13T...Z",
    "updated_at": "2025-08-13T...Z"
  }
  ```

### Listar tickets

- GET `/tickets`
- Filtro opcional por status: `GET /tickets?status=open` ou `status=closed`
  - Observação: o filtro faz comparação por “includes” case-insensitive (pode retornar parciais).
- 200 OK, array de tickets.

### Atualizar ticket (texto/equipamento)

- PUT `/tickets/:id`
- Body (parcial):

  ```json
  {
    "equipment": "Teclado",
    "description": "Sem bateria"
  }
  ```

- 200 OK, sem corpo.
- Observação: na implementação atual o campo de data é salvo como `update_at` (possível typo do esperado `updated_at`).

### Fechar ticket (adicionar solução)

- PATCH `/tickets/:id/closet`
- Body:

  ```json
  {
    "solution": "Troca de pilhas"
  }
  ```

- 200 OK, sem corpo. Define `status` como `closed` e adiciona `solution`.
- Observação: a rota está escrita como `closet` (typo mantido de propósito para refletir o código).

### Remover ticket

- DELETE `/tickets/:id`
- 200 OK, sem corpo.

## Persistência

- Os dados são salvos em `src/database/db.json`.
- O arquivo é criado automaticamente na primeira execução.

## Notas de aprendizado

> “Nessa aula pude conhecer os conceitos do Node e como as coisas funcionam por debaixo dos panos.”

- Construção de um servidor HTTP com `http.createServer`
- Parsing manual de corpo JSON (streams e buffers)
- Regex para rotas e extração de parâmetros/query
- Leitura/escrita em arquivo para simular um banco simples

## Scripts

- `npm run dev` — inicia o servidor com `node --watch src/server.js`

## Licença

ISC — conforme `package.json`.
