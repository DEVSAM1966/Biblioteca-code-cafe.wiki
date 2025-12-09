# ARCHITECTURAL DESIGN OF THE BACKEND

## INTRODUCTION
The Virtual Library project is conceived as a technological solution aimed at the comprehensive management of bibliographic resources in a digital environment. Its purpose is to provide a robust, secure, and scalable backend platform that enables efficient administration of authors, publishers, categories, books, users, loans, and histories.

The choice of technologies such as **Node.js** and **TypeScript** responds to the need for a modern, strongly typed, and widely supported environment, while the **MySQL** database, deployed within a **Docker** container, ensures portability and reproducibility across different execution environments.

The architecture has been designed under principles of **modularity**, **maintainability**, and **security**, with the objective of guaranteeing that the system can evolve over time without compromising data integrity or user experience.

This document presents in detail the architectural decisions, their technical justifications, and the benefits they provide, with an academic approach that seeks to demonstrate methodological rigor and conceptual solidity.


## SIMPLE ARCHITECTURE DETAIL

Our backend application is based on the following software:

- **Node.js** (JavaScript on the server side) with **TypeScript** (to provide code robustness).
- **MySQL** as the database engine (running inside a Docker container).
- **Docker containers** (to containerize the database and later the application itself).
- **Design pattern:** MVC (we are not yet going into detail about this pattern).
- **Biome** to ensure a uniform and standard format for the generated code.


# INSTALLED LIBRARIES

## Core / Infrastructure
- **express** → Main framework for the HTTP server and routes.
- **typescript / ts-node / ts-node-dev** → Strongly typed language and runtime for development.
- **reflect-metadata** → Support for decorators in TypeScript.
- **dotenv** → Environment variable management.
- **mysql2** → Driver for connecting to MySQL.
- **@prisma/client / prisma** → ORM and CLI for database management.
- **@biomejs/biome** → Modern linter and formatter.

## Security
- **bcrypt** → Password hashing.
- **jsonwebtoken** → Generation and validation of JWT tokens.  
  *(associated types: @types/bcrypt, @types/jsonwebtoken)*

## Validation and Transformation
- **class-validator** → Declarative validation using decorators.
- **class-transformer** → Object transformation (DTOs).
- **class-validator-jsonschema** → JSON schema generation from validations.
- **joi** → Alternative, more flexible validation library.

## File Management
- **multer** → Middleware for file uploads (e.g., images).  
  *(associated types: @types/multer)*

## Documentation / API
- **swagger-jsdoc** → Generates OpenAPI specifications from JSDoc.
- **swagger-ui-express** → Interactive UI for API documentation.
- **@apidevtools/swagger-parser** → Validation and parsing of OpenAPI specifications.  
  *(associated types: @types/swagger-jsdoc, @types/swagger-ui-express)*

## Types and Development Utilities
- **@types/express, @types/bcryptjs, @types/jsonwebtoken, @types/multer, @types/swagger-jsdoc, @types/swagger-ui-express** → Type definitions for working with libraries in TypeScript.

## Testing (optional)
- **Testing framework:** jest, ts-jest  
- **Endpoint testing:** supertest


## CRITICAL OBSERVATIONS
- **Duplicate validation:** Both class-validator and Joi are being used. It is advisable to unify them to avoid inconsistencies.
- **Express 5:** Currently in beta, which implies the risk of future changes. For stable production, Express 4.x remains safer.
- **Upload security:** Multer should be complemented with type/size validations and secure storage.
- **Swagger stack:** Very comprehensive, but using swagger-jsdoc + swagger-parser may be redundant if validation is not automated.

---

## NOTE
The stack is well oriented towards a professional backend with Prisma, Express, and TypeScript, but an audit is still pending on the following points:

- Avoid redundancies in validations.
- Review the stability of Express 5.
- Strengthen security in uploads and implement rate limiting.


# DIRECTORY STRUCTURE INCLUDING ENTITIES

It will have the following layout. The directory names and their inclusion in the list are a proposal that may change:

# Directory Structure (Mermaid Diagram)

```mermaid
graph TD
    src --> controllers["controllers/ <br/> Request/Response translation, superficial orchestration"]
    src --> services["services/ <br/> Business logic, rules, integrity validations"]
    src --> repositories["repositories/ <br/> Data access with Prisma, typed queries"]
    src --> dtos["dtos/"]
    dtos --> in["in/ <br/> Input DTOs, validation with class-validator"]
    dtos --> out["out/ <br/> Output DTOs, exposure control and mappings"]
    src --> models["models/ <br/> Domain models (non-ORM), contracts and aggregates"]
    src --> middlewares["middlewares/ <br/> Validation, auth, error handling, CORS, helmet"]
    src --> errors["errors/ <br/> Typed errors, codes, semantic interpretation"]
    src --> auth["auth/ <br/> JWT services, strategies, revocation, hashing"]
    src --> config["config/ <br/> Environment loading, constants and parameters"]
    src --> documentation["documentation/ <br/> OpenAPI schemas (paths and schemas)"]
    src --> prisma["prisma/ <br/> Schema, migrations and seed (outside dist)"]
    src --> routes["routes/ <br/> Endpoints and middleware composition"]
 ```

##Naming Convention
At the file level, the camelCase naming convention with suffixes is used. Key points:

- Files will have responsibility suffixes (`.controller.ts`, `.service.ts`, `.repository.ts`, etc.).
- DTO files are differentiated with the suffixes `.in.dto.ts` and `.out.dto.ts`.
- Paths and schemas are documented with the suffixes `.path.ts` and `schema.ts`.
 


# DESIGN PATTERN

To implement the backend, we will employ the **MVC pattern** adapted to REST services (Model-View-Controller), separating each layer according to the functions defined in this pattern.

This decision is not merely formal; it responds to the need to minimize coupling, facilitate unit testing, and allow component substitution without impacting the rest of the system.

The flow of a request reflects this philosophy: a client invokes a route, the controller translates the request and delegates to a service, which applies business rules and queries the repository, which finally interacts with Prisma and the MySQL database. Each layer adds specific value: early validation, application of business rules, secure data access, and uniform response.

This design ensures that the system is predictable, reliable, and extensible—essential qualities in an academic environment where evaluation considers not only functionality but also the quality of the engineering applied.

Since we have separated the application into two parts, the MVC pattern is structured as follows:

- **Backend:** Responsible for the Model and Controller layers.  
- **Frontend:** Implements the View layer.

We also adopt the philosophy of **clean code** alongside MVC, limiting each part to a very specific function, detailed below:

- **controllers/**: Receive HTTP requests, delegate to services. They do not contain business logic.  
- **services/**: Implement business logic and rules. Orchestrate repositories and validations.  
- **repositories/**: Encapsulate data access through Prisma. Isolate persistence from the rest of the system and never contain business logic.  
- **dtos/in-out/**: Separate inputs (`in.dto`) and outputs (`out.dto`).  
  - **in/**: Validate and transform input data.  
  - **out/**: Format the response sent to the client.  
- **routes/**: Define REST endpoints, apply validation middlewares, and link to controllers.  
- **middlewares/**: Authentication, DTO validation, error handling, file uploads.  
- **configuration/**: Configuration for Prisma, JWT, and environment variables.  
- **models/**: Auxiliary types and interfaces (non-ORM).  
- **utilities/**: Support functions (logs, file handling).  
- **uploads/**: Folder to store images.  
- **prisma/**: Define entities (authors, books, users, loans, histories, etc.), seed scripts. Manage relationships and integrity constraints.  
- **app.ts / server.ts**: Express configuration and startup.  
- **documentation/**: Contains request/response documentation for each endpoint, implemented with Swagger/OpenAPI.

Each entity (books, authors, publishers, categories, users, loans, histories) has its own complete set across these layers. Complex validations for inputs coming from the frontend have also been implemented within **dtos/in/**.


# LAYER DETAILS

# Data Modeling
The relational model in **MySQL** has been designed to reflect the core entities of a library: authors, publishers, categories, and books, along with users, loans, and histories.  

The inclusion of entities such as **Loans** and **Histories** responds to the need for traceability: it is not enough to know which book was borrowed, but also to record the user’s feedback.

Migrations managed with **Prisma** ensure that any change in the schema can be reproduced across different environments, reducing the risk of inconsistencies. This practice is fundamental in academic projects, where reproducibility and transparency are key evaluation criteria.

### Applied Best Practices
1. Auto-increment primary keys (authorId, bookId, etc.).  
2. Foreign keys to maintain referential integrity.  
3. **NOT NULL** constraints on mandatory fields (title, username, etc.).  
4. Indexes on frequently searched fields (isbn, email).  
5. Versioned migrations with Prisma to ensure reproducibility in Docker environments.

---

# DATA ACCESS LAYER (Repositories)

Repositories encapsulate database queries. This architectural decision prevents services from depending directly on Prisma, which facilitates the future replacement of the ORM or even the database itself.  

In addition, it ensures that all access operations are centralized, simplifying auditing and security control.  

From an academic perspective, this layer demonstrates the application of the **principle of separation of concerns**, a fundamental concept in software engineering that guarantees maintainability and scalability.

## Applied Best Practices
- **Explicit typing:** Prisma.BatchPayload is used for delete operations, ensuring clarity in the result (count).  
- **Use of deleteMany:** Prevents exceptions if the record does not exist and allows verification of how many were deleted.  
- **Specific methods:** Each operation has its own method (deleteById, deleteByLoanId), avoiding ambiguity.  
- **Naming consistency:** Methods follow the convention `actionByField` (getByLoanId, deleteById).  
- **Strict separation:** The repository never throws custom errors; this responsibility is delegated to the service.  

## Interaction Flow
**Service → Repository → Prisma → MySQL**

1. The service requests an operation (e.g., `deleteByLoanId`).  
2. The repository executes the query using Prisma.  
3. Prisma translates the operation into SQL and executes it in MySQL.  
4. The result (count, entity, etc.) is returned to the service.  

---

# BUSINESS LAYER (Services)

Services constitute the core of business logic. This is where validations, integrity rules, and defensive error handling are applied. For example, before deleting a history record, the existence of the associated loan is verified.  

This approach prevents inconsistencies and ensures that operations reflect the actual rules of the library. The service layer best exemplifies the application of **defensive design patterns**, anticipating errors and guaranteeing that the system behaves consistently even when faced with unexpected inputs or adverse conditions.

## Applied Best Practices
- **Defensive checks:** `deleteResult.count` is always verified to avoid false positives.  
- **Typed errors:** Differentiation between `NotFoundError` and `InternalServerError`.  
- **Consistency:** Both methods (`deleteById`, `deleteByLoanId`) return a boolean, maintaining a uniform interface.  
- **Separation of responsibilities:**  
  - The service handles validations and errors.  
  - The repository only executes queries.  
- **Clear messages:** Errors explicitly indicate which entity was not found.  

## Interaction Flow
**Controller → Service → Repository → Prisma → MySQL**

1. The controller invokes the service method.  
2. The service validates parameters and applies business rules.  
3. The service calls the repository to execute the operation.  
4. The service interprets the result and returns a uniform value (true/false).  
5. If an error occurs, a typed exception is thrown for the controller to handle.  

---

# PRESENTATION LAYER (Controllers and Routes)

Controllers act as bridges between the external world and the internal logic. They do not contain business rules, but they handle parameter translation, exception capturing, and the return of uniform responses.  

Routes, on the other hand, define the public interface of the API, ensuring consistency and applying validation middlewares.  

This design ensures that the API is intuitive and predictable—qualities that facilitate adoption by external clients and are highly valued in academic environments where the clarity of the interface is evaluated.

## Applied Best Practices
- **Strict separation:**  
  - Routes define endpoints.  
  - Controllers manage the request and response.  
  - Services contain the business logic.  
- **Uniform responses:** Always in JSON format with `{ data: ... }` or `{ error: ... }`.  
- **Centralized error handling:** Controllers capture typed exceptions and return appropriate HTTP codes (404, 500).  
- **Defensive typing:** Explicit conversion of parameters (`Number(req.params.id)`).  
- **Route consistency:** Clear differentiation between `DELETE /histories/id/:id` and `DELETE /histories/loan/:id`.  

---

# DTOs and Validation

The use of DTOs is not a minor detail: it is a defensive strategy against invalid or malicious data. Separating input and output DTOs ensures that the system never directly exposes its internal entities, reducing the risk of information leakage and maintaining a clear contract with clients.

Early validation with **class-validator** guarantees that errors are detected at the system boundary, preventing corrupted or inconsistent data from reaching deeper layers. This practice reflects a commitment to quality and security—essential values in a professional project.

## Applied Best Practices
- **Clear separation:** Input and output DTOs are never mixed.  
- **Early validation:** Invalid data is rejected before reaching the services.  
- **Precise error messages:** Returned to the client with appropriate HTTP codes (400 Bad Request).  
- **Consistency:** All endpoints use DTOs, avoiding loose parameters or inconsistent responses.  
- **Strict typing:** TypeScript is leveraged to ensure integrity at compile time.  

---

# Error Handling and Responses

Error handling has been designed to be uniform and transparent. All responses follow a standard JSON format, with `data` or `error` fields, accompanied by clear HTTP codes (200, 201, 400, 404, 500).

The use of **typed errors** (`NotFoundError`, `InternalServerError`) allows differentiation between expected failures and unexpected errors, facilitating both debugging and client experience.  

This strategy demonstrates the application of **quality engineering principles**, where clarity and predictability are fundamental.

# RESPONSE STRUCTURE

### Successful Response
```json
{
  "data": true,
  "timestamp": "2025-12-05T22:10:00.000Z"
}
```
### Error Response
```json
{
  "error": "History with id 99 not found",
  "timestamp": "2025-12-05T22:10:00.000Z"
}
```

## HTTP Codes Used
- **200 OK** → Successful operation (e.g., GET, DELETE).  
- **201 Created** → Resource successfully created (POST).  
- **400 Bad Request** → Invalid request data (DTO validation failure).  
- **404 Not Found** → Resource not found (e.g., non-existent loanId).  
- **500 Internal Server Error** → Unexpected server error.  

## Applied Best Practices
- **Uniformity:** All responses follow the same format (`data` or `error`).  
- **Typed errors:** Specific classes are used (`NotFoundError`, `InternalServerError`).  
- **Clear messages:** Errors explicitly indicate which entity failed.  
- **Security:** Internal system details or stack traces are never exposed.  
- **Traceability:** Each response includes a timestamp for auditing.  

---

# API Documentation

The documentation is generated using **Swagger/OpenAPI**, which allows endpoints, parameters, responses, and errors to be described in a standardized way.  

This practice not only facilitates integration with external clients but also provides transparency and reproducibility—essential criteria in an academic environment.

The documentation exposed at **/api-docs** enables any evaluator to interact with the API intuitively, verifying its functionality without needing to review the source code.

## Documentation Organization
- **src/documentation/paths/**  
  - Defines each REST endpoint (`get-all-histories.path.ts`, `post-history.path.ts`, etc.).  
  - Includes HTTP method, parameters, request body, and possible responses.  
- **src/documentation/schemas/**  
  - Defines data models and DTOs (`history-dto.schema.ts`, `create-history-dto.schema.ts`).  
  - Ensures consistency between the API and business objects.  
- **src/documentation/index.ts**  
  - Centralizes all paths and schemas.  
  - Generates the final OpenAPI object to be exposed at `/api-docs`.  

## Applied Best Practices
- **Consistency:** All endpoints documented with summary, parameters, and responses.  
- **Clear examples:** Each endpoint includes request and response examples.  
- **Error documentation:** Codes 400, 404, and 500 are explicitly specified.  
- **Reusable schemas:** DTOs defined in `schemas/` are referenced across multiple endpoints.  
- **Automation:** Documentation is automatically exposed at `/api-docs` for interactive consultation.  

---

# JWT AUTHENTICATION.

Security in the backend is a fundamental pillar to protect sensitive user data and ensure system integrity. In this project, preventive measures are applied both at the application layer and at the infrastructure level.

The implementation follows the classic **JWT (JSON Web Token) authentication pattern**. Below we explain how security, traceability, and defensive logic will be applied.

## 1. Registration (register)
- The user sends their data through **RegisterInDto**.  
- It is validated that the email, national ID (DNI), and phone number do not already exist.  
- The password is hashed using **bcrypt**.  
- The user is created in the database.  
- A JWT token is generated with `getAuthorization(user)`.  
```javascript
const payload = { sub: user.userId, role: user.role };
const token = jwt.sign(payload, JWT_SECRET, { expiresIn: "1h" });
```
- This token is returned to the client and stored (normally in localStorage, sessionStorage, or cookies).

## 2. Login
- The user sends email and password.  
- The user is searched in the database.  
- It is validated that the user is active (`userDrop === false`).  
- The password is compared using `bcrypt.compare`.  
- If everything is correct, a JWT token is generated and returned.  

## 3. Protected Access (authMiddleware)
- For each protected request, the client must send the token in the header.  
```javascript
Authorization: Bearer <token>
```
- The middleware extracts the token with `getTokenFrom(request)` and verifies:  
  - That the scheme is **Bearer**.  
  - That the token exists.  
- Then the token is validated with `jwt.verify(token, JWT_SECRET)`:  
  - If the token is expired → **TokenExpiredError**.  
  - If the token is malformed → **JsonWebTokenError**.  
  - If the payload does not contain `sub` or `role` → **UnauthorizedError**.  
- If everything is correct, it is assigned.  

## Where is the token stored?

That depends on the client. In a typical **SPA (Single Page Application)**:
# Token Storage Methods

| Method              | Pros                          | Cons                                         |
|---------------------|-------------------------------|----------------------------------------------|
| **localStorage**    | Easy to use                   | Vulnerable to XSS                            |
| **sessionStorage**  | Cleared when the tab is closed | Also vulnerable to XSS                       |
| **Cookies (HTTP-only)** | More secure against XSS       | Requires defensive CORS and CSRF configuration |

# Additional Suggested Security
- Validate the token in the backend on every request (already implemented).  
- Always use **HTTPS**.  
- Add traceability (`console.warn`) for authentication errors.  
- Implement **refresh tokens** if the system requires long sessions.  

---

# Other Validations
In addition to authenticating users with JWT, the application also implements other security measures detailed below:

- Use of **DTOs with class-validator** to validate parameters and payloads.  
- Immediate rejection of invalid data with **400 Bad Request** responses.  
- Explicit type conversion (`Number(req.params.id)`) to prevent injections.  

There is typed error handling (`NotFoundError`, `InternalServerError`, etc.), ensuring that internal traces or sensitive details are never exposed in responses. Errors are clear and specific.

---

# Role and Permission Management
Specific roles are implemented to control access to each endpoint according to business logic.  

The following specifications have been applied:

- Add a **role system** (`ADMIN`, `USER`, `SUPPORT`) within the `users` entity.  
- Define a `UserRole` entity as an **enum** (not at the database level) with values `admin`, `support`, `user`.  
- Implement `role.middleware.ts` to protect routes according to permissions.  
- Restrict access to endpoints based on role type.  

---

# TESTING
Testing ensures the quality, reliability, and maintainability of the backend. It is applied at different levels to validate both the business logic and the integration with the database and exposed endpoints.

In this project, **black-box testing** has been applied, evaluating input data for each endpoint and reviewing the output returned.

- Validation per endpoint.  
- Applying diverse sets of input data to provoke errors.  
- Evaluating the output and checking if it matches expectations.  
- Verifying results at the database level.  

Additionally, to guarantee the internal logic of the application, **white-box testing** has been performed:

- Validation at the endpoint and method level.  
- Evaluating the source code, especially in the most critical parts.  
- Assessing the internal structure (integration between layers), software design.  
- Source code validation through concrete unit tests in the most problematic methods.  

All these tests have been carried out manually using **Visual Studio Code** and **Postman**.  

No testing libraries such as **Jest, Mocha, or Supertest** have been used.  

---

# DESIGN IMPROVEMENTS
As a future proposal, several improvements are specified to strengthen the design of this architecture:

## Logging and Auditing
Enhance the current logging and monitoring system, allowing real-time observation of backend behavior, error detection, and performance metrics analysis. This is essential to ensure traceability and stability in production.

- Integrate **winston** or **pino** in `utils/logger.ts` for structured logs in JSON format. At the log level, the following should be recorded:  
  - **info:** successful operations (e.g., loan creation).  
  - **warn:** anomalous but non-critical situations.  
  - **error:** failures in services or repositories.  
  - **debug:** detailed information for development.  
- Record key events: login, loans, data modifications.  
- Possible integration into a new entity for auditing.  

## Global Error Handling
- Implement `error.middleware.ts` with custom typing using `AppError`, `ValidationError`.  

It is certain that some of these proposals will be implemented at some point in the backend software design. These proposals may be partially or fully modified.  

---

# PRODUCTION MONITORING
Recommended tools for monitoring management include:

- **Prometheus + Grafana:** performance metrics and dashboards.  
- **ELK Stack (Elasticsearch, Logstash, Kibana):** advanced log analysis.  
- **Docker healthchecks:** automatic verification of container status.  

Metrics recommended for monitoring:  
- Endpoint latency.  
- Number of requests per minute.  
- Collect errors by type (400, 404, 500).  
- CPU and memory usage in containers.  
- Status and other metrics of the MySQL database.  

---

# PRODUCTION DEPLOYMENT
After evaluating backend deployment in free environments such as **Render** and **Railway**, and considering the complexity and size of our project, we believe it is better to contract a shared VPS as powerful as possible at a very affordable price.

The chosen VPS provider is **Hostinger**, with the following prices as of 20/10/2025 (see [www.hostinger.com](https://www.hostinger.com)):

### KVM 2
- Price: €6.99/month × 24 months / €8.49/month × 12 months / €9.99/month × 1 month.  
- 2 vCPU cores  
- 8 GB RAM  
- 100 GB NVMe Disk  
- 8 TB bandwidth  
- OS: Ubuntu  
- Installed: n8n, Docker, OpenLiteSpeed, and Node.js  

### KVM 4
- Price: €9.99/month × 24 months / €12.99/month × 12 months / €19.99/month × 1 month.  
- 4 vCPU cores  
- 16 GB RAM  
- 200 GB NVMe Disk  
- 16 TB bandwidth  
- OS: Ubuntu  

Additionally, the domain **codigojava.com** has been purchased from **DonDominio** to host personal projects.  
