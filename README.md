# Workshop Spring Boot & JPA / Hibernate

API RESTful desenvolvida em Java com Spring Boot e JPA/Hibernate para gerenciamento de usuários, pedidos, produtos, categorias e pagamentos, aplicando arquitetura em camadas, mapeamento objeto-relacional complexo e tratamento global de exceções.

---

## API em Produção (Deploy)

A aplicação está em produção no **Render**, empacotada com **Docker** e conectada a um banco **PostgreSQL na nuvem (Neon)**.

- **URL Base (e Painel Web):** `https://workshop-springboot-jpa-v9ls.onrender.com`
- **Rotas públicas para teste rápido:**
  - `GET /users`
  - `GET /orders`
  - `GET /products`
  - `GET /categories`

> **Observação:** Por estar hospedada no plano gratuito do Render, a instância entra em repouso após períodos de inatividade. A primeira requisição pode levar cerca de 50 segundos para acordar o servidor.

---

## Interface Web de Testes (Vitrine API)

Ao acessar a raiz da aplicação (`/`), o próprio Spring Boot serve uma página estática (`src/main/resources/static/index.html`) que permite testar e visualizar os dados da API diretamente no navegador, sem precisar configurar CORS ou abrir o Postman:

- **Usuários (`/users`):** CRUD completo (listar, buscar por ID, criar, editar e excluir).
- **Pedidos (`/orders`), Produtos (`/products`) e Categorias (`/categories`):** visualização dos registros retornados pelos endpoints `GET`.
- **Feedback de respostas:** exibição do código HTTP e das mensagens de erro padronizadas (`StandardError`).

> **Nota sobre o front-end:** O foco deste projeto é o desenvolvimento **back-end**. A interface web em HTML, CSS e JavaScript puro foi **gerada 100% por IA sob minha supervisão**, com o único objetivo de facilitar o teste visual e a demonstração do funcionamento da API.

---

## Tecnologias Utilizadas

- **Linguagem:** Java 25
- **Framework:** Spring Boot 4.2.0 (Spring Web, Spring Data JPA)
- **ORM:** Hibernate
- **Gerenciador de Dependências:** Maven
- **Bancos de Dados:**
  - **H2 Database** (perfil `test` em memória com *database seeding* automático)
  - **PostgreSQL** (perfil `dev` local e perfil `prod` na nuvem via **Neon**)
- **Servidor Embutido:** Apache Tomcat
- **Containerização & Deploy:** Docker e Render

---

## Arquitetura em Camadas

A aplicação segue o padrão de arquitetura em camadas lógicas para desacoplar responsabilidades:

```mermaid
flowchart TD
    Client([Navegador - Vitrine API / Postman]) --> Resource[Resource Layer - REST Controllers]
    Resource --> Service[Service Layer - Regras de Negócio]
    Service --> Repository[Data Access Layer - Spring Data JPA Repositories]
    Repository --> DB[(Banco de Dados - H2 / PostgreSQL)]
    Entity[Domain Model / Entities] -.-> Resource
    Entity -.-> Service
    Entity -.-> Repository
```

---

## Modelo de Domínio (UML)

O modelo contempla relacionamentos **um-para-um** (`Order` ↔ `Payment`), **um-para-muitos** (`User` ↔ `Order`), **muitos-para-muitos** (`Product` ↔ `Category`) e **associação com chave composta e atributos extras** (`OrderItem` / `OrderItemPK`).

```mermaid
classDiagram
    class User {
        -Long id
        -String name
        -String email
        -String phone
        -String password
    }

    class Order {
        -Long id
        -Instant moment
        -OrderStatus orderStatus
        +total() Double
    }

    class OrderStatus {
        <<enumeration>>
        WAITING_PAYMENT
        PAID
        SHIPPED
        DELIVERED
        CANCELED
    }

    class Payment {
        -Long id
        -Instant moment
    }

    class OrderItem {
        -Integer quantity
        -Double price
        +subTotal() Double
    }

    class Product {
        -Long id
        -String name
        -String description
        -Double price
        -String imgUrl
    }

    class Category {
        -Long id
        -String name
    }

    User "1" -- "*" Order : client / orders
    Order "1" -- "0..1" Payment : order / payment
    Order "1" -- "*" OrderItem : orders / items
    Product "1" -- "*" OrderItem : product / items
    Product "*" -- "*" Category : products / categories
    Order --> OrderStatus
```

---

## Endpoints Principais

### Usuários (`/users`)
| Método | Rota | Descrição | Status de Sucesso |
| :--- | :--- | :--- | :--- |
| `GET` | `/users` | Lista todos os usuários cadastrados | `200 OK` |
| `GET` | `/users/{id}` | Busca um usuário específico por ID | `200 OK` |
| `POST` | `/users` | Cadastra um novo usuário | `201 Created` |
| `PUT` | `/users/{id}` | Atualiza os dados de um usuário existente | `200 OK` |
| `DELETE` | `/users/{id}` | Remove um usuário por ID | `204 No Content` |

### Pedidos, Produtos e Categorias
| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/orders` e `/orders/{id}` | Consulta pedidos com itens, cliente, pagamento e valor total |
| `GET` | `/products` e `/products/{id}` | Consulta o catálogo de produtos e suas categorias |
| `GET` | `/categories` e `/categories/{id}` | Consulta as categorias cadastradas |

---

## Tratamento de Exceções

A API utiliza `@ControllerAdvice` (`ResourceExceptionHandler`) para interceptar falhas e retornar respostas JSON padronizadas (`StandardError` com `timestamp`, `status`, `error`, `message` e `path`):

- **`404 Not Found` (`ResourceNotFoundException`):** ID inexistente em consultas, atualizações ou deleções.
- **`400 Bad Request` (`DatabaseException`):** Violação de integridade referencial ao tentar excluir um usuário que possui pedidos vinculados.

---

## Como Executar o Projeto

### Pré-requisitos
- **JDK 25** instalado
- **Maven** (ou uso do wrapper `./mvnw` incluído no projeto)

### Passo a passo (perfil `test` com H2)
1. Clone o repositório:
   ```bash
   git clone [https://github.com/JGabriel1250/workshop-springboot-jpa.git](https://github.com/JGabriel1250/workshop-springboot-jpa.git)
   cd workshop-springboot-jpa
   ```

2. Execute a aplicação com o perfil `test` ativo (padrão no `application.properties`, utilizando banco H2 em memória):
   ```bash
   ./mvnw spring-boot:run
   ```

3. Acesse os recursos:
   - **Painel Web / API Base:** `http://localhost:8080`
   - **Console do Banco H2:** `http://localhost:8080/h2-console`
     - **JDBC URL:** `jdbc:h2:mem:testdb`
     - **User Name:** `sa`
     - **Password:** *(em branco)*

---

## Créditos

Projeto desenvolvido durante o curso **Java COMPLETO: Programação Orientada a Objetos + Projetos**, ministrado pelo **Prof. Dr. Nelio Alves** ([DevSuperior](https://devsuperior.com.br)).