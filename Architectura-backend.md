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


