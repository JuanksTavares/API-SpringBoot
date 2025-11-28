# Demo API - Spring Boot + JPA + H2

Esta API expõe CRUDs simples para `User` e `Product`.

## Requisitos
- Java 17+
- Maven Wrapper incluso (`./mvnw`)

## Rodando a aplicação
```bash
cd "demo"
./mvnw spring-boot:run
```

A aplicação sobe em `http://localhost:8080`.

- H2 Console: `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:demo`, user: `sa`, senha vazia)

## Endpoints principais

Users
- POST `/api/users` — cria usuário `{ name, email }`
- GET `/api/users` — lista todos
- GET `/api/users/{id}` — busca por id
- PUT `/api/users/{id}` — atualiza `{ name, email }`
- DELETE `/api/users/{id}` — remove

Products
- POST `/api/products` — cria produto `{ name, price }`
- GET `/api/products` — lista todos
- GET `/api/products/{id}` — busca por id
- PUT `/api/products/{id}` — atualiza `{ name, price }`
- DELETE `/api/products/{id}` — remove

## Postman
Importe a collection: `postman/DemoAPI.postman_collection.json`.

## Exemplos cURL
```bash
# Criar usuário
curl -s -X POST http://localhost:8080/api/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Alice","email":"alice@example.com"}'

# Listar produtos
curl -s http://localhost:8080/api/products | jq .
```
