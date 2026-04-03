# CLAUDE.md

## Project Overview

MCP (Model Context Protocol) server for **data.gov.au** — exposes Australia's open data portal (CKAN API) to AI assistants via the MCP protocol over HTTP/HTTPS.

Single-file TypeScript server (`src/server.ts`) with three tools: `search`, `fetch`, and `datastore_search`.

## Tech Stack

- **Runtime**: Node.js 20+ (ES modules)
- **Language**: TypeScript 5.9+ (strict mode, ES2022 target, NodeNext modules)
- **Framework**: Express 5 with `@modelcontextprotocol/sdk`
- **Validation**: Zod for input/output schemas
- **Containerization**: Docker (multi-stage, Node 20 Alpine)

## Project Structure

```
src/server.ts          # Entire server implementation (tools, Express wiring, HTTPS)
package.json           # Dependencies and scripts
tsconfig.json          # TypeScript config (strict, ES2022, NodeNext)
Dockerfile             # Multi-stage production build
docker-compose.yml     # Container orchestration
generate-certs.sh      # Self-signed SSL cert generator
```

## Commands

```bash
npm install            # Install dependencies
npm run build          # Compile TypeScript (tsc) -> dist/
npm start              # Run compiled server (dist/server.js)
npm run dev            # Run with tsx (development, no build step)
```

There are no test, lint, or format commands configured.

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATAGOVAU_API_KEY` | Yes | API key for data.gov.au |
| `PORT` | No (default: 3000) | Server port |
| `SSL_KEY_PATH` | No | Path to SSL private key (enables HTTPS) |
| `SSL_CERT_PATH` | No | Path to SSL certificate (enables HTTPS) |

Create a `.env` file in the project root for local development. Never commit `.env` files.

## MCP Tools

All tools require a valid `DATAGOVAU_API_KEY`. The MCP endpoint is `POST /mcp`.

1. **`search`** — Search datasets by keyword via `package_search`. Params: `q` (string), `rows` (1-100, default 20), `start` (offset, default 0).
2. **`fetch`** — Get full dataset metadata via `package_show`. Params: `datasetId` (id or name).
3. **`datastore_search`** — Query tabular data in a DataStore resource. Params: `resource_id`, `q` (optional text search), `limit` (1-1000, default 100), `offset`.

## Code Conventions

- **Single source file**: All server logic lives in `src/server.ts`. Keep it that way unless complexity demands splitting.
- **Zod schemas**: Every tool defines explicit input and output schemas with Zod. Follow this pattern for new tools.
- **Error handling**: Tool handlers return errors as both `content` (text) and `structuredContent` with an `error` field. Truncate external error bodies to 400 chars.
- **API key**: Always call `requireApiKey()` at the start of each tool handler.
- **ES modules**: Use `.js` extensions in imports (TypeScript with NodeNext resolution). The project uses `"type": "module"`.
- **Strict TypeScript**: `strict: true` is enabled — no implicit any, null checks required.

## Docker

```bash
docker compose up --build    # Build and run
docker compose down          # Stop
```

The Dockerfile uses a multi-stage build: builder stage compiles TS, runner stage has only production deps. Runs as non-root `node` user.
