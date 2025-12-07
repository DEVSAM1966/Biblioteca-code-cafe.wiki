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


