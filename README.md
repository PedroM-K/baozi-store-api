# Baozi Store

API REST simples para controle básico de clientes, produtos e pedidos da Baozi Store, desenvolvida como atividade prática da disciplina Desenvolvimento Web Back-End (UNINTER).

## Tecnologias

- Java 21
- Spring Boot 4.2.0 (Spring Web MVC e Spring Data JPA)
- H2 Database (banco relacional em memória)
- Maven

## Estrutura do Projeto

- `com.baozistore.model`: entidades JPA (`Cliente`, `Produto`, `Pedido`)
- `com.baozistore.repository`: interfaces `JpaRepository`
- `com.baozistore.controller`: controladores REST (`@RestController`)

## Endpoints

Para cada recurso (`/clientes`, `/produtos` e `/pedidos`):

- `POST`: cadastrar registro
- `GET`: listar todos os registros
- `GET /{id}`: consultar por ID
- `PUT /{id}`: atualizar por ID
- `DELETE /{id}`: remover por ID

## Como Executar

Para iniciar a aplicação na porta `8080`:

```bash
./mvnw spring-boot:run
```

Para executar os testes automatizados:

```bash
./mvnw test
```

O console do banco H2 pode ser acessado em `http://localhost:8080/h2-console` (`jdbc:h2:mem:baozistore`, usuário `sa` e senha em branco).

A coleção de testes do Postman está disponível no arquivo `baozi-store.postman_collection.json`.
