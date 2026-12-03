# User CRUD API

A simple REST API for managing users, built with Node.js, Express and MongoDB (Mongoose).

## Features

- Create, read, update and delete users
- Schema validation with Mongoose
- Get a single user by ID
- Password hidden from query results

## Tech Stack

- Node.js
- Express
- MongoDB
- Mongoose

## Getting Started

1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. Install dependencies
   ```bash
   npm install express mongoose
   ```

3. Make sure MongoDB is running locally, then start the server
   ```bash
   node index.js
   ```

The server runs on `http://localhost:3000`.

## API Endpoints

| Method | Endpoint | Description       |
|--------|----------|-------------------|
| POST   | `/`      | Create a user     |
| GET    | `/`      | Get all users     |
| GET    | `/:id`   | Get a single user |
| PUT    | `/:id`   | Update a user     |
| DELETE | `/:id`   | Delete a user     |

## Example Request Body (POST)

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "password123",
  "gender": "male"
}
```
