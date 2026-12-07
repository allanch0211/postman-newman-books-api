# Books API — Testes Automatizados com Postman e Newman

[![API Tests (Newman)](https://github.com/allanch0211/postman-newman-books-api/actions/workflows/api-tests.yml/badge.svg)](https://github.com/allanch0211/postman-newman-books-api/actions/workflows/api-tests.yml)

Projeto de automação de testes de API REST sobre a [Simple Books API](https://simple-books-api.click), utilizando **Postman**, **Newman**, relatório HTML (`newman-reporter-htmlextra`) e integração contínua no **GitHub Actions**.

## Pré-requisitos

- [Node.js](https://nodejs.org/) v18 ou superior (recomendado v20)
- `npm`

## Instalação

```bash
git clone https://github.com/allanch0211/postman-newman-books-api.git
cd postman-newman-books-api
npm install
```

## Execução

### Via CLI (Newman — Headless)

Executa toda a coleção no terminal e gera o relatório HTML em `reports/newman-report.html`:

```bash
npm test
```

### Via Postman (Interativa)

1. Importe `collections/books-api.postman_collection.json` no Postman.
2. Importe `environments/books-api.postman_environment.json` e selecione o ambiente **Books API**.
3. Execute a coleção usando o **Collection Runner** (o `accessToken` e o `orderId` são preenchidos automaticamente durante a execução).

## Estrutura do Projeto

```text
postman-newman-books-api/
├── .github/
│   └── workflows/
│       └── api-tests.yml                        # Pipeline CI no GitHub Actions
├── collections/
│   └── books-api.postman_collection.json        # Coleção Postman (11 requisições, 39 asserções)
├── docs/
│   ├── images/
│   │   ├── newman-report.png                    # Evidência do relatório HTML (Newman)
│   │   └── postman-runner.png                   # Evidência da execução no Postman Runner
│   └── casos-de-teste.md                        # Casos de teste documentados (CT-001 a CT-011)
├── environments/
│   └── books-api.postman_environment.json       # Variáveis de ambiente sanitizadas (sem segredos)
├── .gitignore
├── package.json
└── README.md
```

## Cenários Cobertos

Documentação detalhada em [`docs/casos-de-teste.md`](docs/casos-de-teste.md):

| Pasta | Método | Endpoint | Status Esperado |
| --- | --- | --- | --- |
| Status | `GET` | `/status` | `200 OK` |
| Authentication | `POST` | `/api-clients/` | `201 Created` |
| Books | `GET` | `/books` | `200 OK` |
| Books | `GET` | `/books/:bookid` | `200 OK` |
| Reservations | `POST` | `/orders` | `201 Created` |
| Reservations | `GET` | `/orders` | `200 OK` |
| Reservations | `GET` | `/orders/{{orderId}}` | `200 OK` |
| Reservations | `PATCH` | `/orders/{{orderId}}` | `204 No Content` |
| Reservations | `DELETE` | `/orders/{{orderId}}` | `204 No Content` |
| Negative Scenarios | `GET` | `/books/9999` | `404 Not Found` |
| Negative Scenarios | `GET` | `/orders` (sem token) | `401 Unauthorized` |

## Evidências de Execução

### Relatório HTML (Newman + htmlextra)

![Relatório HTML do Newman](docs/images/newman-report.png)

### Collection Runner (Postman)

![Execução no Postman Runner](docs/images/postman-runner.png)
