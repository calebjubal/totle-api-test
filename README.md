# [Totle Test – Topics Catalogue API](https://github.com/calebjubal/totle-api-test)

A small Node.js/Express service that simulates the Totle `/api/catalogue` endpoint. It exposes a searchable `/api/topics` endpoint backed by a local JSON dataset and documents the API with Swagger UI.

## Tech Stack
- Node.js
- Express
- Swagger UI (OpenAPI 3.0)

## Getting Started

### Prerequisites
- Node.js (LTS) installed on your machine

### Install dependencies
```powershell
cd "c:\Users\Caleb Chandrasekar\Projects\totle-test"
npm install
```

### Run the server

Development (auto‑reload with `nodemon`):
```powershell
npm run dev
```

Production:
```powershell
npm start
```

The server will start on `http://localhost:3000`.

- API docs (Swagger UI): `http://localhost:3000/api-docs`
- Simple UI: `http://localhost:3000/`

## API

### `GET /api/topics`
Retrieve topics filtered by a search term, with optional sorting.

**Query parameters**
- `search` (string, required): Text to search within topic names (case‑insensitive).
- `sort` (string, optional): Currently supports `name` to sort alphabetically by topic name.

**Responses**
- `200 OK` – JSON array of matching topics.
- `400 Bad Request` – If `search` is missing or empty.
- `500 Internal Server Error` – For unexpected server issues.

Example request:
```http
GET /api/topics?search=python&sort=name HTTP/1.1
Host: localhost:3000
```

Example response (truncated):
```json
[
  {
    "id": 102,
    "name": "Python",
    "category": "Programming"
  }
]
```

## Project Structure

- `index.js` – Express server and route definitions.
- `data/topics.json` – Source data for topics.
- `public/index.html` – Simple UI.
- `swagger/swagger.json` – OpenAPI specification used by Swagger UI.
- `package.json` – Project metadata and scripts.

## Development Notes
- Swagger UI is served at `/api-docs` using the spec in `swagger/swagger.json`.
- Topics are loaded synchronously from `data/topics.json` on each request via `loadTopics()`.

