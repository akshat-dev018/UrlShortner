# UrlShortner

A full-stack URL shortener built with **Node.js, Express 5, MongoDB (Mongoose)** on the backend and **React 19, Vite, Tailwind CSS, Axios** on the frontend. It generates 6-character short codes, redirects visitors to the original URL, tracks click counts in real time, and lets users copy or delete shortened links.

---

## Tech Stack

- **Backend**: Node.js (ESM), Express 5, Mongoose, `dotenv`, `cors`
- **Frontend**: React 19, Vite, Tailwind CSS v4, Axios
- **Database**: MongoDB

---

## Project Structure

```text
UrlShortner/
├── backend/
│   ├── .env.example
│   ├── package.json
│   └── src/
│       ├── app/
│       │   ├── app.js           # Express setup, /api/url routes, /:code redirect handler
│       │   └── server.js        # Connects to MongoDB and starts server on port 3000
│       ├── config/
│       │   ├── config.js        # Loads MONGO_URI from .env
│       │   └── db.js            # Mongoose connection helper
│       ├── model/
│       │   └── url.model.js     # Mongoose schema (originalUrl, shortCode, clicks, timestamps)
│       ├── routes/
│       │   └── url.routes.js    # POST /, GET /, DELETE /:id
│       └── utils/
│           └── generateCode.js  # Random 6-character alphanumeric short code generator
└── Frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js           # Proxies /api requests to http://localhost:3000
    └── src/
        ├── main.jsx
        └── app/
            ├── App.jsx          # URL shortening form, live-polling list, copy & delete actions
            └── App.css
```

---

## Features

- **Shorten URLs**: Validates `http://` / `https://` protocol and enforces a 2,048-character maximum length before generating a 6-character alphanumeric `shortCode`.
- **Fast Redirects & Click Tracking**: Visiting `GET /:code` redirects (`302`) to `originalUrl` and atomically increments `clicks` using `$inc`.
- **Live Dashboard**: Frontend polls `GET /api/url` every 2 seconds so click counts stay up to date automatically, with one-click clipboard copy and delete actions.

---

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB running locally (or a MongoDB Atlas URI)

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` based on `backend/.env.example`:

```env
MONGO_URI=mongodb://localhost:27017/uri
```

Start the backend server (runs on `http://localhost:3000`):

```bash
npm run dev
```

### 2. Frontend Setup

In a separate terminal:

```bash
cd Frontend
npm install
npm run dev
```

The Vite dev server runs on `http://localhost:5173` and proxies `/api` requests to `http://localhost:3000`.

---

## API Reference

### Base URL: `http://localhost:3000`

| Method | Endpoint | Description | Request Body / Params |
| --- | --- | --- | --- |
| `POST` | `/api/url` | Create a shortened URL | `{ "url": "https://example.com" }` |
| `GET` | `/api/url` | Fetch all shortened URLs | — |
| `DELETE` | `/api/url/:id` | Delete a URL record by MongoDB `_id` | `id` route param |
| `GET` | `/:code` | Redirect (`302`) to `originalUrl` and increment `clicks` | `code` route param (6-char short code) |

#### Example: Create Short URL

```bash
curl -X POST http://localhost:3000/api/url \
  -H "Content-Type: application/json" \
  -d '{"url":"https://github.com/akshat-dev018"}'
```

Response (`201 Created`):

```json
{
  "message": "URL shortend successfully",
  "data": {
    "originalUrl": "https://github.com/akshat-dev018",
    "shortCode": "aB9xYz"
  }
}
```
