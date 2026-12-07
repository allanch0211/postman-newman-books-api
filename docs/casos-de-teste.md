# Casos de Teste — Books API

Documentação dos casos de teste de API REST para a [Simple Books API](https://simple-books-api.click), cobrindo disponibilidade, autenticação Bearer, consulta de livros, CRUD de reservas e cenários negativos básicos.

---

## 🟢 Módulo: Status

### CT-001 — Validar disponibilidade da API

- **Módulo:** Status
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `GET`
- Endpoint: `{{base_url}}/status`
- Autenticação: Nenhuma

**Passos:**

1. Configurar uma requisição `GET` para `{{base_url}}/status` sem autenticação.
2. Enviar a requisição.
3. Verificar o status code, o tempo de resposta e o corpo JSON retornado.

**Resultado Esperado:**

- Status code `200 OK`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo JSON contendo o campo `status` com valor `"OK"`.

---

## 🔐 Módulo: Autenticação

### CT-002 — Gerar token de acesso Bearer

- **Módulo:** Autenticação
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `POST`
- Endpoint: `{{base_url}}/api-clients/`
- Autenticação: Nenhuma
- Body (JSON): `{"clientName": "QA Automation", "clientEmail": "{{clientEmail}}"}`

**Passos:**

1. Configurar uma requisição `POST` para `{{base_url}}/api-clients/`.
2. Informar o payload JSON com `clientName` e um `clientEmail` único.
3. Enviar a requisição.
4. Verificar o status code, o tempo de resposta e o token retornado.

**Resultado Esperado:**

- Status code `201 Created`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo JSON contendo o campo obrigatório `accessToken`.

---

## 📚 Módulo: Livros

### CT-003 — Listar todos os livros disponíveis

- **Módulo:** Livros
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `GET`
- Endpoint: `{{base_url}}/books`
- Autenticação: Nenhuma

**Passos:**

1. Configurar uma requisição `GET` para `{{base_url}}/books`.
2. Enviar a requisição.
3. Verificar o status code, o tempo de resposta e os campos de cada item da lista.

**Resultado Esperado:**

- Status code `200 OK`.
- Tempo de resposta inferior a `3000 ms`.
- Lista de livros onde cada item contém `id` (`number`), `name` (`string`), `type` (`string`) e `available` (`boolean`).

---

### CT-004 — Consultar detalhes de um livro único

- **Módulo:** Livros
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `GET`
- Endpoint: `{{base_url}}/books/:bookid`
- Path Param: `bookid = 4`
- Autenticação: Nenhuma

**Passos:**

1. Configurar uma requisição `GET` para `{{base_url}}/books/4`.
2. Enviar a requisição.
3. Verificar o status code, o tempo de resposta, os campos obrigatórios e os tipos de dados.

**Resultado Esperado:**

- Status code `200 OK`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo JSON contendo `id` (`number`), `name` (`string`), `author` (`string`), `type` (`string`) e `price` (`number`).

---

## 📦 Módulo: Reservas

### CT-005 — Criar reserva de livro autenticado

- **Módulo:** Reservas
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `POST`
- Endpoint: `{{base_url}}/orders`
- Autenticação: `Bearer {{accessToken}}`
- Body (JSON): `{"bookId": 1, "customerName": "Christian"}`

**Passos:**

1. Configurar uma requisição `POST` para `{{base_url}}/orders` com Bearer Token válido.
2. Informar o payload JSON com `bookId` e `customerName`.
3. Enviar a requisição.
4. Verificar o status code, o tempo de resposta e o `orderId` gerado.

**Resultado Esperado:**

- Status code `201 Created`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo JSON contendo `created` (`boolean`) e `orderId` (`string`).

---

### CT-006 — Listar reservas do usuário autenticado

- **Módulo:** Reservas
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `GET`
- Endpoint: `{{base_url}}/orders`
- Autenticação: `Bearer {{accessToken}}`

**Passos:**

1. Configurar uma requisição `GET` para `{{base_url}}/orders` com Bearer Token válido.
2. Enviar a requisição.
3. Verificar o status code, o tempo de resposta e a estrutura das reservas listadas.

**Resultado Esperado:**

- Status code `200 OK`.
- Tempo de resposta inferior a `3000 ms`.
- Lista de reservas onde cada item contém `id` (`string`), `bookId` (`number`), `customerName` (`string`), `quantity` (`number`) e `timestamp` (`number`).

---

### CT-007 — Consultar uma reserva específica

- **Módulo:** Reservas
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `GET`
- Endpoint: `{{base_url}}/orders/{{orderId}}`
- Autenticação: `Bearer {{accessToken}}`

**Passos:**

1. Configurar uma requisição `GET` para `{{base_url}}/orders/{{orderId}}` com Bearer Token válido.
2. Enviar a requisição.
3. Verificar o status code, o tempo de resposta e os dados da reserva retornada.

**Resultado Esperado:**

- Status code `200 OK`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo JSON contendo `id` (`string`), `bookId` (`number`), `customerName` (`string`), `quantity` (`number`) e `timestamp` (`number`).

---

### CT-008 — Atualizar nome do cliente na reserva

- **Módulo:** Reservas
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `PATCH`
- Endpoint: `{{base_url}}/orders/{{orderId}}`
- Autenticação: `Bearer {{accessToken}}`
- Body (JSON): `{"customerName": "Gustavo"}`

**Passos:**

1. Configurar uma requisição `PATCH` para `{{base_url}}/orders/{{orderId}}` com Bearer Token válido.
2. Informar o payload JSON com o novo `customerName`.
3. Enviar a requisição.
4. Verificar o status code, o tempo de resposta e se o corpo veio vazio.

**Resultado Esperado:**

- Status code `204 No Content`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo da resposta vazio.

---

### CT-009 — Remover uma reserva existente

- **Módulo:** Reservas
- **Tipo:** Positivo

**Dados de Teste:**

- Método: `DELETE`
- Endpoint: `{{base_url}}/orders/{{orderId}}`
- Autenticação: `Bearer {{accessToken}}`

**Passos:**

1. Configurar uma requisição `DELETE` para `{{base_url}}/orders/{{orderId}}` com Bearer Token válido.
2. Enviar a requisição.
3. Verificar o status code, o tempo de resposta e se o corpo veio vazio.

**Resultado Esperado:**

- Status code `204 No Content`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo da resposta vazio.

---

## 🚫 Módulo: Cenários Negativos

### CT-010 — Buscar livro com ID inexistente

- **Módulo:** Cenários Negativos
- **Tipo:** Negativo

**Dados de Teste:**

- Método: `GET`
- Endpoint: `{{base_url}}/books/9999`
- Autenticação: Nenhuma

**Passos:**

1. Configurar uma requisição `GET` para `{{base_url}}/books/9999`.
2. Enviar a requisição.
3. Verificar o status code de erro, o tempo de resposta e o corpo JSON retornado.

**Resultado Esperado:**

- Status code `404 Not Found`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo JSON contendo a propriedade `error`.

---

### CT-011 — Listar reservas sem autenticação

- **Módulo:** Cenários Negativos
- **Tipo:** Negativo

**Dados de Teste:**

- Método: `GET`
- Endpoint: `{{base_url}}/orders`
- Autenticação: Nenhuma

**Passos:**

1. Configurar uma requisição `GET` para `{{base_url}}/orders` sem header `Authorization`.
2. Enviar a requisição.
3. Verificar o status code de acesso negado, o tempo de resposta e o corpo JSON retornado.

**Resultado Esperado:**

- Status code `401 Unauthorized`.
- Tempo de resposta inferior a `3000 ms`.
- Corpo JSON contendo a propriedade `error`.
