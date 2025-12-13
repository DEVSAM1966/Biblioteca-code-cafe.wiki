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

### Public Routes Free of Authentication (access without authorization or roles)

- **GET** `http://localhost:9800/books/public`  
  Returns a list of all books, showing ISBN, title, author, and cover.  
  Pagination support was added (page, limit) along with optional filters (authorId, categoryId).

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (BookPublicDto[]):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **GET** `http://localhost:9800/books/public/isbn/:isbn`  
  Retrieves a specific book by its ISBN, showing all book details including the cover.  
  Does not return the file containing the book content.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }`  
  - **Output (BookPublicIsbnDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      authors?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```
### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/books/private`  
  **Roles:** ADMIN, SUPPORT, USER  
  Returns a list of all books, showing ISBN, title, author, and cover.  
  Pagination support was added (page, limit) along with optional filters (authorId, categoryId).

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (BookPublicDto[]):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **GET** `http://localhost:9800/books/private/isbn/:isbn`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieves a specific book by its ISBN, showing all book details including the cover.  
  Does not return the file containing the book content.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }`  
  - **Output (BookPublicIsbnDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      authors?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **GET** `http://localhost:9800/books/private/file/:isbn`  
  **Roles:** ADMIN, SUPPORT, USER  
  Access to the private file associated with the book content.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }`  
  - **Output:** Book file (`bookFile`) associated with the requested ISBN.

---

## Private Administrative Routes (CRUD, JWT token required)

- **GET** `http://localhost:9800/books`  
  **Roles:** ADMIN, SUPPORT  
  Returns a list of all books, showing all data including cover and book file paths (but not the content).

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (BookPublicDto[]):**
    ```typescript
    [{
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }]
    ```

- **GET** `http://localhost:9800/books/isbn/:isbn`  
  **Roles:** ADMIN, SUPPORT  
  Retrieves a book by its ISBN, showing all data including cover and book file paths (but not the content).

  **Dataset (successful case):**  
  - **Input:** Params `{ isbn: string }`  
  - **Output (BookPublicIsbnDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      authors?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **GET** `http://localhost:9800/books/title/:name`  
  **Roles:** ADMIN, SUPPORT  
  Retrieves books by title, showing all data including cover and book file paths (but not the content).

  **Dataset (successful case):**  
  - **Input:** Parameter `{ name: string }`  
  - **Output (BookPublicDto[]):**
    ```typescript
    [{
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }]
    ```

### Administrative Routes (CRUD, JWT token required)

- **POST** `http://localhost:9800/books`  
  **Roles:** ADMIN, SUPPORT  
  Creation of a new book.

  **Dataset (successful case):**  
  - **Input (CreateBookDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number
      summary?: string
      editionDate?: string
      bookCover?: string
      language?: string
      authorId: number
      categoryId: number
      publisherId: number
    }
    ```
  - **Output (BookPublicDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **PUT** `http://localhost:9800/books/isbn/:isbn`  
  **Roles:** ADMIN, SUPPORT  
  Update book data.

  **Dataset (successful case):**  
  - **Input:** Params `{ isbn: string }` + Body:
    ```typescript
    {
      isbn?: string
      title?: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      authorId?: number | null
      categoryId?: number | null
      publisherId?: number | null
    }
    ```
  - **Output (BookPublicDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **PUT** `http://localhost:9800/books/:isbn/files`  
  **Roles:** ADMIN, SUPPORT  
  Update files associated with a book.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }` + Body:
    ```typescript
    {
      bookCover?: string
      bookFile?: string
    }
    ```
  - **Output (BookPublicDto):**
    ```typescript
    {
      isbn: string
      title: string
      pages?: number | null
      summary?: string | null
      editionDate?: string | null
      bookCover?: string | null
      language?: string | null
      nameAuthor?: string | null
      nameCategory?: string | null
      subtopicCategory?: string | null
      namePublisher?: string | null
    }
    ```

- **DELETE** `http://localhost:9800/books/isbn/:isbn`  
  **Roles:** ADMIN, SUPPORT  
  Delete a book by ISBN.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ isbn: string }`  
  - **Output:** `true` (boolean)

---


## Authors Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint              | USER | SUPPORT | ADMIN | Applied Validations                          |
|-----------------------|------|---------|-------|----------------------------------------------|
| GET /authors/id/:id   | ✔️   | ✔️      | ✔️    | AuthorIdParamDto (params)                    |
| GET /authors/name/:name| ✔️  | ✔️      | ✔️    | AuthorNameDto (params)                       |
| GET /authors/         | ✔️   | ✔️      | ✔️    | —                                            |
| POST /authors/        | ✖️   | ✔️      | ✔️    | CreateAuthorDto (body)                       |
| PUT /authors/id/:id   | ✖️   | ✔️      | ✔️    | AuthorIdParamDto (params), UpdateAuthorDto (body) |
| DELETE /authors/id/:id| ✖️   | ✖️      | ✔️    | AuthorIdParamDto (params)                    |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/authors/id/:id`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve author data by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }`  
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

- **GET** `http://localhost:9800/authors/name/:name`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve author data by name (multiple results may appear depending on the supplied string).

  **Dataset (successful case):**  
  - **Input:** Parameter `{ name: string }`  
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

- **GET** `http://localhost:9800/authors/`  
  **Roles:** ADMIN, SUPPORT, USER  
  List all authors existing in the database.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

---

### Private Routes for Library Staff

- **POST** `http://localhost:9800/authors/`  
  **Roles:** ADMIN, SUPPORT  
  Create a new author.

  **Dataset (successful case):**  
  - **Input (CreateAuthorDto):**
    ```typescript
    {
      nameAuthor: string
    }
    ```
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

- **PUT** `http://localhost:9800/authors/id/:id`  
  **Roles:** ADMIN, SUPPORT  
  Update author data by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }` + Body:
    ```typescript
    {
      nameAuthor?: string
    }
    ```
  - **Output (AuthorDto):**
    ```typescript
    {
      authorId: number,
      nameAuthor: string
    }
    ```

- **DELETE** `http://localhost:9800/authors/id/:id`  
  **Roles:** ADMIN  
  Delete an author by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }`  
  - **Output:** `true` (boolean)

---


## Publishers Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                  | USER | SUPPORT | ADMIN | Applied Validations                               |
|---------------------------|------|---------|-------|---------------------------------------------------|
| GET /publishers/id/:id    | ✔️   | ✔️      | ✔️    | PublisherIdParamDto (params)                      |
| GET /publishers/name/:name| ✔️   | ✔️      | ✔️    | PublisherNameDto (params)                         |
| GET /publishers/          | ✔️   | ✔️      | ✔️    | —                                                 |
| POST /publishers/         | ✖️   | ✔️      | ✔️    | CreatePublisherDto (body)                         |
| PUT /publishers/id/:id    | ✖️   | ✔️      | ✔️    | PublisherIdParamDto (params), UpdatePublisherDto (body) |
| DELETE /publishers/id/:id | ✖️   | ✖️      | ✔️    | PublisherIdParamDto (params)                      |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/publishers/id/:id`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve publisher data by ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output (PublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```

- **GET** `http://localhost:9800/publishers/name/:name`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve publisher data by name (multiple results may appear depending on the supplied string).

  **Dataset (successful case):**  
  - **Input:** Params `{ name: string }`  
  - **Output (PublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```

- **GET** `http://localhost:9800/publishers/`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve the complete list of publishers existing in the database.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (PublisherDto[]):**
    ```typescript
    [{
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }]
    ```

---

### Private Routes for Library Staff

- **POST** `http://localhost:9800/publishers/`  
  **Roles:** ADMIN, SUPPORT  
  Create a new publisher.

  **Dataset (successful case):**  
  - **Input (CreatePublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string,
      city?: string,
      province?: string,
      postalCode?: string,
      country?: string,
      phone?: string,
      notes?: string
    }
    ```
  - **Output (PublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```

- **PUT** `http://localhost:9800/publishers/id/:id`  
  **Roles:** ADMIN, SUPPORT  
  Update publisher data by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }` + Body:
    ```typescript
    {
      namePublisher?: string,
      address?: string | null,
      city?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```
  - **Output (PublisherDto):**
    ```typescript
    {
      publisherId: number,
      namePublisher: string,
      address?: string | null,
      city?: string | null,
      province?: string | null,
      postalCode?: string | null,
      country?: string | null,
      phone?: string | null,
      notes?: string | null
    }
    ```

- **DELETE** `http://localhost:9800/publishers/id/:id`  
  **Roles:** ADMIN  
  Permanently delete a publisher by ID.

  **Dataset (successful case):**  
  - **Input:** Parameter `{ id: number }`  
  - **Output:** `true` (boolean)

---

## Categories Endpoints and Roles

### Summary of Endpoints and Permissions

| Endpoint                  | USER | SUPPORT | ADMIN | Applied Validations                               |
|---------------------------|------|---------|-------|---------------------------------------------------|
| GET /categories/id/:id    | ✔️   | ✔️      | ✔️    | CategoryIdParamDto (params)                       |
| GET /categories/          | ✔️   | ✔️      | ✔️    | —                                                 |
| GET /categories/name/:name| ✔️   | ✔️      | ✔️    | CategoryNameDto (params)                          |
| POST /categories/         | ✖️   | ✔️      | ✔️    | CreateCategoryDto (body)                          |
| PUT /categories/id/:id    | ✖️   | ✔️      | ✔️    | CategoryIdParamDto (params), UpdateCategoryDto (body) |
| DELETE /categories/id/:id | ✖️   | ✖️      | ✔️    | CategoryIdParamDto (params)                       |

---

### Private Routes for Registered Users (JWT token required)

- **GET** `http://localhost:9800/categories/id/:id`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve a specific category by its identifier.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output (CategoryDto):**
    ```typescript
    {
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }
    ```

- **GET** `http://localhost:9800/categories/`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve a list of all categories.

  **Dataset (successful case):**  
  - **Input:** —  
  - **Output (CategoryDto[]):**
    ```typescript
    [{
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }]
    ```

- **GET** `http://localhost:9800/categories/name/:name`  
  **Roles:** ADMIN, SUPPORT, USER  
  Retrieve one or more categories by name.

  **Dataset (successful case):**  
  - **Input:** Params `{ name: string }`  
  - **Output (CategoryDto):**
    ```typescript
    {
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }
    ```

---

## Private Routes for Library Staff

- **POST** `http://localhost:9800/categories/`  
  **Roles:** ADMIN, SUPPORT  
  Create a new category.

  **Dataset (successful case):**  
  - **Input (CreateCategoryDto):**
    ```typescript
    {
      nameCategory: string,
      subtopicCategory?: string
    }
    ```
  - **Output (CategoryDto):**
    ```typescript
    {
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }
    ```

- **PUT** `http://localhost:9800/categories/id/:id`  
  **Roles:** ADMIN, SUPPORT  
  Update an existing category by ID.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }` + Body:
    ```typescript
    {
      nameCategory?: string,
      subtopicCategory?: string | null
    }
    ```
  - **Output (CategoryDto):**
    ```typescript
    {
      categoryId: number,
      nameCategory: string,
      subtopicCategory?: string | null
    }
    ```

- **DELETE** `http://localhost:9800/categories/id/:id`  
  **Roles:** ADMIN  
  Permanently delete a category.

  **Dataset (successful case):**  
  - **Input:** Params `{ id: number }`  
  - **Output:** `true` (boolean)

---

