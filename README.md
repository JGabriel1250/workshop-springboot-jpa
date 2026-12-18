Markdown# Workshop Spring Boot & JPA / Hibernate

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
Modelo de Domínio (UML)O modelo contempla relacionamentos um-para-um (Order ↔ Payment), um-para-muitos (User ↔ Order), muitos-para-muitos (Product ↔ Category) e associação com chave composta e atributos extras (OrderItem / OrderItemPK).MermaidDiagramaCódigoEndpoints PrincipaisUsuários (/users)MétodoRotaDescriçãoStatus de SucessoGET/usersLista todos os usuários cadastrados200 OKGET/users/{id}Busca um usuário específico por ID200 OKPOST/usersCadastra um novo usuário201 CreatedPUT/users/{id}Atualiza os dados de um usuário existente200 OKDELETE/users/{id}Remove um usuário por ID204 No ContentPedidos, Produtos e CategoriasMétodoRotaDescriçãoGET/orders e /orders/{id}Consulta pedidos com itens, cliente, pagamento e valor totalGET/products e /products/{id}Consulta o catálogo de produtos e suas categoriasGET/categories e /categories/{id}Consulta as categorias cadastradasTratamento de ExceçõesA API utiliza @ControllerAdvice (ResourceExceptionHandler) para interceptar falhas e retornar respostas JSON padronizadas (StandardError com timestamp, status, error, message e path):404 Not Found (ResourceNotFoundException): ID inexistente em consultas, atualizações ou deleções.400 Bad Request (DatabaseException): Violação de integridade referencial ao tentar excluir um usuário que possui pedidos vinculados.Como Executar o ProjetoPré-requisitosJDK 25 instaladoMaven (ou uso do wrapper ./mvnw incluído no projeto)Passo a passo (perfil test com H2)Clone o repositório:Bashgit clone [https://github.com/JGabriel1250/workshop-springboot-jpa.git](https://github.com/JGabriel1250/workshop-springboot-jpa.git)
cd workshop-springboot-jpa
Execute a aplicação com o perfil test ativo (padrão no application.properties, utilizando banco H2 em memória):Bash./mvnw spring-boot:run
Acesse os recursos:API Base: http://localhost:8080Console do Banco H2: http://localhost:8080/h2-consoleJDBC URL: jdbc:h2:mem:testdbUser Name: saPassword: (em branco)CréditosProjeto desenvolvido durante o curso Java COMPLETO: Programação Orientada a Objetos + Projetos, ministrado pelo Prof. Dr. Nelio Alves (DevSuperior).
