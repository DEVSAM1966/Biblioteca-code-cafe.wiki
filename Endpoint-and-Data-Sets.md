# Detail of Roles by Endpoint and Data Sets

## Books Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                     | USER | SUPPORT | ADMIN | Applied Validations                                   |
|------------------------------|------|---------|-------|-------------------------------------------------------|
| GET /books/public            | ✔️   | ✔️      | ✔️    | —                                                     |
| GET /books/public/isbn/:isbn | ✔️   | ✔️      | ✔️    | BookIsbnParamDto (params)                             |
| GET /books/private           | ✔️   | ✔️      | ✔️    | —                                                     |
| GET /books/private/isbn/:isbn| ✔️   | ✔️      | ✔️    | BookIsbnParamDto (params)                             |
| GET /books/private/file/:isbn| ✔️   | ✔️      | ✔️    | BookIsbnParamDto (params)                             |
| GET /books/isbn/:isbn        | ✔️   | ✔️      | ✔️    | BookIsbnParamDto (params)                             |
| GET /books/title/:name       | ✔️   | ✔️      | ✔️    | BookTitleParamDto (params)                            |
| GET /books/                  | ✔️   | ✔️      | ✔️    | —                                                     |
| POST /books/                 | ✖️   | ✔️      | ✔️    | CreateBookDto (body)                                  |
| PUT /books/isbn/:isbn        | ✖️   | ✔️      | ✔️    | BookIsbnParamDto (params), UpdateBookDto (body)       |
| PUT /books/:isbn/files       | ✖️   | ✔️      | ✔️    | BookIsbnParamDto (params), file upload middleware     |
| DELETE /books/isbn/:isbn     | ✖️   | ✖️      | ✔️    | BookIsbnParamDto                                      |
