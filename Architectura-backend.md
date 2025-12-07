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


