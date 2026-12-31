<div align="center">

<img src="docs/hero.jpg" alt="Allmaps hero banner" width="100%" />

# AllmapsBE

**API that turns a goal into a structured learning roadmap**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](#technology-stack)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)](#technology-stack)
[![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)](#technology-stack)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](#run-with-docker)

</div>

AllmapsBE is the Express service behind [Allmaps](https://github.com/BravesDevs/AllmapsFE). The UI sends a goal and a difficulty level. The API prompts Gemini, extracts the JSON roadmap, and returns it to the client.

The companion UI lives in [AllmapsFE](https://github.com/BravesDevs/AllmapsFE) and is published at [bravesdevs.github.io/AllmapsFE](https://bravesdevs.github.io/AllmapsFE/).

---

## Architecture

```mermaid
sequenceDiagram
    participant UI as AllmapsFE
    participant API as AllmapsBE
    participant G as Gemini

    UI->>API: POST /api/proc/gen { text, level }
    API->>G: prompt + goal + level
    G-->>API: JSON roadmap in a fenced block
    API-->>UI: { roadmap, references }
```

```mermaid
flowchart LR
    Client[AllmapsFE] --> Route["/api/proc/gen"]
    Route --> Ctrl[generateMapController]
    Ctrl --> Svc[generateResult]
    Svc --> Gemini[Google Gemini]
    Gemini --> Parse[extractJson]
    Parse --> Client
```

---

## API

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/proc/` | Health check. Returns `{ "message": "Test successful" }`. |
| `POST` | `/api/proc/gen` | Generate a roadmap. Body: `{ "text": "...", "level": "Beginner" }`. |

`text` and `level` are required. Missing fields return `400`.

AllmapsFE expects the parsed JSON to look like this:

```json
{
  "roadmap": [
    { "id": "1", "title": "Learn the basics", "color": "#4f46e5", "attributes": ["syntax"] }
  ],
  "references": {
    "Learn the basics": ["https://example.com"]
  }
}
```

Gemini must return that object inside a fenced code block. `extractJson` reads the text between the first and last triple backticks. If `roadmap` is not an array, the UI logs an error and leaves the canvas empty.

Example:

```bash
curl -X POST http://localhost:3000/api/proc/gen \
  -H "Content-Type: application/json" \
  -d '{"text":"learn TypeScript","level":"Beginner"}'
```

---

## Technology stack

- TypeScript
- Express 4
- `@google/generative-ai`
- dotenv
- Docker / docker-compose

---

## Run locally

### Prerequisites

- Node.js 18+
- A Gemini API key

### Setup

```bash
git clone https://github.com/BravesDevs/AllmapsBE.git
cd AllmapsBE
npm install
```

Create a `.env` file in the repo root:

```env
PORT=3000
GEMINI_API_KEY=your-gemini-key
GEMINI_MODEL=gemini-pro
MODEL_PROMPT=Return a JSON roadmap for:
GENERATION_CONFIG=
SAFETY_SETTINGS=
```

`MODEL_PROMPT`, `GENERATION_CONFIG`, and `SAFETY_SETTINGS` are read from the environment and passed through to the Gemini client. Use values that match the model you configure.

Start the server:

```bash
npm start
```

The API listens on [http://localhost:3000](http://localhost:3000) over HTTP. The HTTPS server path in `src/app.ts` is commented out.

Point AllmapsFE at this server by editing `configs/appConfig.ts` in the UI repo:

```ts
hostUrl: 'http://localhost:3000/api',
generateEndpoint: '/proc/gen',
```

---

## Run with Docker

```bash
docker compose up --build
```

`docker-compose.yml` currently references `ghcr.io/bravesdevs/allmaps:latest`. The GitHub Action publishes `bravesdevs1/allmaps:latest` to Docker Hub and runs on a self-hosted runner. To build from this repo instead:

```bash
docker build -t allmaps-be .
docker run --rm -p 3000:3000 --env-file .env allmaps-be
```

The container listens on port 3000.

---

## Project structure

```text
AllmapsBE/
├── src/
│   ├── app.ts                 # Express server
│   ├── routes/proc.ts         # /api/proc routes
│   ├── controllers/proc.ts    # request validation
│   ├── services/proc.ts       # Gemini call
│   └── helpers/functions.ts   # JSON extraction
├── assets/                    # original flow sketches
├── docs/hero.jpg
├── Dockerfile
└── docker-compose.yml
```

## License

ISC
