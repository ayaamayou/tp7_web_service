# Bank Service Multi-Connector (TP7)

## Project Overview
This project is an implementation of **TP 7 - Web Service Multi Connecteur**.  
The goal is to evolve an existing Spring Boot application (originally based on GraphQL) to support multiple web service protocols simultaneously.

The application allows managing:
- **Customers**: Create, Read, Update, Delete.
- **Bank Accounts**: Create, Consult.
- **Transactions**: Wire transfers between accounts, Transaction history.

## Architecture
The project follows a layered architecture:
1.  **DAO Layer** (Spring Data JPA)
2.  **Service Layer** (Business Logic)
3.  **Presentation Layer** (Connectors)

### Connectors Implemented
The application exposes the *same business logic* through **four different interfaces**:

1.  **GraphQL API** (Original)
    - Query and mutate data using GraphQL queries.
    - Endpoint: `/graphql`
    - UI: [http://localhost:8080/graphiql?path=/graphql](http://localhost:8080/graphiql?path=/graphql)

2.  **REST API** (New)
    - Standard HTTP methods (GET, POST, PUT, DELETE).
    - Includes proper Exception Handling and Input Validation.
    - Documentation (Swagger/OpenAPI):
        - UI: [http://localhost:8080/api/rest/docs-ui](http://localhost:8080/api/rest/docs-ui)
        - JSON Spec: `http://localhost:8080/api/rest/docs`

3.  **SOAP API** (New)
    - JAX-WS implementation using Apache CXF.
    - WSDL-based contract.
    - WSDL URL: [http://localhost:8080/api/soap/BankService?wsdl](http://localhost:8080/api/soap/BankService?wsdl)

4.  **gRPC API** (New)
    - High-performance binary protocol using Protocol Buffers (`.proto`).
    - Stubs generated from `src/main/resources/bank.proto`.
    - Server Port: `4444`.

## Technologies Used
- **Java 17**
- **Spring Boot 3.x**
- **Spring Data JPA / H2 Database**
- **Spring GraphQL**
- **Spring Web (REST)** / **SpringDoc OpenAPI**
- **Apache CXF (SOAP)**
- **gRPC Spring Boot Starter**
- **ModelMapper**
- **Lombok**

## How to Build and Run

### 1. Build
To compile the project and generate the gRPC stubs:
```bash
mvn clean install
```

### 2. Run
```bash
mvn spring-boot:run
```

### 3. Verify
Access the H2 Console to view the database:
- URL: [http://localhost:8080/h2](http://localhost:8080/h2)
- JDBC URL: `jdbc:h2:mem:testdb`
- User: `sa`
- Password: (empty)
