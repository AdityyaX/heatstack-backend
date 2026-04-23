# Heatstack Backend

Backend API for collecting website interaction events (click/view/hover), storing aggregated behavior data, indexing interaction summaries in a vector database, and powering AI-based product analytics Q&A.

## What This Project Does

`heatstack-backend` is a NestJS service that helps teams answer questions like:

- Which elements are clicked most?
- Which sections are ignored?
- What interaction path do users follow in a custom flow?
- What does user behavior data say when queried in natural language?

The system combines:

- **MongoDB** for operational/aggregated event storage
- **Pinecone** for semantic vector search
- **Cohere embeddings** for transforming event summaries to vectors
- **AI answer generation** via Cohere Command, Ollama, or rule-based fallback

## High-Level Architecture

```mermaid
flowchart LR
    A[Client SDK / Frontend] --> B[Heatstack Backend API]
    B --> C[(MongoDB)]
    B --> D[Cohere Embeddings]
    D --> E[(Pinecone Vector DB)]
    F[Chat Query] --> B
    B --> E
    E --> B
    B --> G[Cohere Command / Ollama / Rule-based Engine]
    G --> H[Answer + Sources + Confidence]
```

## Event Ingestion Flow

```mermaid
flowchart TD
    A[POST /:stackId/events] --> B[Validate stack + website]
    B --> C[Create website collection if missing]
    C --> D[Aggregate points by CSLP and event type]
    D --> E[Upsert user points in MongoDB]
    E --> F[Transform aggregated points to text]
    F --> G[Generate embeddings via Cohere]
    G --> H[Upsert vectors to Pinecone]
    H --> I[Return success]
```

## Features

- Event ingestion with per-user aggregation for `view`, `click`, and `hover`
- Dynamic stack + website handling by `stackId` and `origin`
- Flow analytics for sequence-based conversion transitions
- Lytics ID mapping and filtering support
- RAG-style chatbot endpoint for behavior insights
- Source attribution + confidence in chatbot responses
- CORS-enabled API and Vercel-compatible entrypoint

## Tech Stack

- [NestJS](https://nestjs.com/)
- [TypeScript](https://www.typescriptlang.org/)
- [MongoDB + Mongoose](https://mongoosejs.com/)
- [Pinecone](https://www.pinecone.io/)
- [Cohere API](https://cohere.com/)
- Optional local LLM via [Ollama](https://ollama.com/)

## Project Structure

```text
src/
  analytics/        # Analytics endpoints and aggregate services
  chatbot/          # RAG retrieval + answer generation
  events/           # Event ingestion, flows, and lytics APIs
  vectordb/         # Pinecone + embedding integration
  main.ts           # App bootstrap + serverless handler export
  app.module.ts     # Root module wiring
```

## API Base URL

No global prefix is set in `main.ts`.

- Local: `http://localhost:3000`
- Vercel: uses route forwarding to `src/main.ts` (`vercel.json`)

## API Endpoints

### Core

- `GET /` - Welcome message
- `GET /health` - Health check

### Events + Flows

- `POST /:stackId/events?user=<userId>&origin=<origin>`
  - Ingests an array of interaction events
- `GET /:stackId/events?origin=<origin>`
  - Returns aggregated user points for that stack+origin
- `POST /:stackId/events/lytics?origin=<origin>`
  - Returns events filtered by `lyticsIds`
- `POST /:stackId/flows?origin=<origin>`
  - Creates/updates a flow definition
- `GET /:stackId/flows/:flowId?origin=<origin>`
  - Computes sequence transition results for a saved flow
- `POST /:stackId/users/:userId/lytics?origin=<origin>`
  - Adds/updates `lyticsId` for a user

### Chatbot (RAG)

- `POST /api/chat`
  - Ask natural-language analytics questions over vectorized behavior data
- `GET /api/chat/history/:sessionId`
  - Returns in-memory chat history for the provided session

### Analytics Module

- `GET /analytics/element-popularity?stackId=<stackId>&origin=<origin>`
- `GET /analytics/user-engagement?userId=<userId>`

> Note: The analytics module exists and is wired, but event ingestion currently writes user data into per-origin collections directly through `connection.db`, not the `User` model used by `AnalyticsService`. Validate this path in your deployment before relying on these endpoints for production dashboards.

## Event Payload Format

`POST /:stackId/events` expects an **array** of events:

```json
[
  {
    "id": "5a5adfc4-3230-4ac6-ab80-4bbb53f20db4",
    "type": "click",
    "cslp": "button.cta.primary",
    "data": {
      "timestamp": 1718800000000,
      "bubbled": false
    }
  },
  {
    "id": "a5b2fb2b-5ab5-49fc-b7e0-13bfd4d32c74",
    "type": "view",
    "cslp": "section.hero",
    "data": {
      "duration": 1200
    }
  }
]
```

## Environment Variables

Create `.env` in project root:

```env
# App
PORT=3000
NODE_ENV=development

# MongoDB
MONGODB_URI=mongodb://localhost:27017/heatstack

# Required for vector storage + RAG retrieval
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=heatstack-events-cohere
COHERE_API_KEY=your_cohere_api_key

# Optional for answer generation preference
COHERE_COMMAND_API_KEY=your_cohere_command_key
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2
```

## Local Development

### 1) Install dependencies

```bash
npm install
```

### 2) Start MongoDB

Using Docker:

```bash
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

### 3) Start API

```bash
npm run start:dev
```

## Build and Run Production

```bash
npm run build
npm run start:prod
```

## Testing and Linting

```bash
npm run test
npm run test:e2e
npm run test:cov
npm run lint
```

## Deployment Notes

- `main.ts` exports a server handler to support serverless execution.
- `vercel.json` routes all request methods to `src/main.ts`.
- CORS is enabled with wildcard origin (`*`) by default; tighten this for production if needed.

## Known Considerations

- Chat history is stored in-memory (`Map`), so it resets on process restart.
- Vector indexing runs after MongoDB writes and is intentionally non-blocking on failure.
- Embedding and generation providers depend on external services/keys and can fall back depending on availability.

## License

MIT

