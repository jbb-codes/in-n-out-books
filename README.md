# In-N-Out Books
A RESTful API built with Express.js for managing a personal book collection, with user authentication and security question verification.
## Description
In-N-Out Books allows users to browse and manage a book collection through a REST API. It supports full CRUD operations on books, user login with bcrypt password verification, and security question verification for account recovery. Data is managed via an in-memory `Collection` class that mimics MongoDB-style CRUD operations.
## Prerequisites
- Node.js v22.21.0+
- npm v10.9.4+
## Installation
```bash
npm install
```
## Usage
**Start (production)**
```bash
npm start
```
**Start (development with auto-reload)**
```bash
npm run dev
```
The server runs on `http://localhost:3000` by default.
## API Endpoints
### Landing Page
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Returns an HTML landing page |
### Books
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/books` | Retrieve all books |
| GET | `/api/books/:id` | Retrieve a book by ID |
| POST | `/api/books` | Add a new book |
| PUT | `/api/books/:id` | Update an existing book |
| DELETE | `/api/books/:id` | Delete a book |
**Book object shape:**
```json
{
  "id": 1,
  "title": "The Fellowship of the Ring",
  "author": "J.R.R. Tolkien"
}
```
### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/login` | Authenticate a user |
| POST | `/api/users/:email/verify-security-questions` | Verify a user's security questions |
**Login request body:**
```json
{
  "email": "harry@hogwarts.edu",
  "password": "potter"
}
```
**Verify security questions request body:**
```json
{
  "securityQuestions": [
    { "answer": "Hedwig" },
    { "answer": "Quidditch Through the Ages" },
    { "answer": "Evans" }
  ]
}
```
## Testing
```bash
npm test
```
Tests are written with [Jest](https://jestjs.io/) and [Supertest](https://github.com/ladjs/supertest).
## Dependencies
- [express](https://expressjs.com/) - Web framework
- [bcryptjs](https://github.com/dcodeIO/bcrypt.js) - Password hashing and verification
- [ajv](https://ajv.js.org/) - JSON schema validation
- [http-errors](https://github.com/jshttp/http-errors) - HTTP error creation
## License
MIT
