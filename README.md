# Workshop Spring Boot & JPA / Hibernate

API RESTful desenvolvida em Java com Spring Boot e JPA/Hibernate para gerenciamento de usuários, pedidos, produtos, categorias e pagamentos, aplicando arquitetura em camadas, mapeamento objeto-relacional complexo e tratamento global de exceções.

---

## API em Produção (Deploy)

A aplicação está em produção no **Render**, empacotada com **Docker** e conectada a um banco **PostgreSQL na nuvem (Neon)**.

- **URL Base:** `https://workshop-springboot-jpa-v9ls.onrender.com`
- **Rotas públicas para teste rápido:**
  - `GET /users`
  - `GET /orders`
  - `GET /products`
  - `GET /categories`

> **Observação:** Por estar hospedada no plano gratuito do Render, a instância entra em repouso após períodos de inatividade. A primeira requisição pode levar cerca de 50 segundos para acordar o servidor.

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
    Client([Cliente HTTP / Postman]) --> Resource[Resource Layer - REST Controllers]
    Resource --> Service[Service Layer - Regras de Negócio]
    Service --> Repository[Data Access Layer - Spring Data JPA Repositories]
    Repository --> DB[(Banco de Dados - H2 / PostgreSQL)]
    Entity[Domain Model / Entities] -.-> Resource
    Entity -.-> Service
    Entity -.-> Repository
