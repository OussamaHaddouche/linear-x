# linearX

## Personnal capstone project

Architecture target (might change) :
- Front end: Next.js App Router with own component library.
- API: a modular monolith in Node.js + TypeScript (Fastify or NestJS), with REST + OpenAPI and WebSockets.
- Data: PostgreSQL (with pgvector) and Redis.
- Async: BullMQ jobs, plus a Go notification worker.
- AI: semantic search, project Q&A (RAG), a triage agent and an MCP server.
- Infrastructure: Docker and GitHub Actions, deployed on a VPS with Nginx.
- Quality: Vitest, Testcontainers, Playwright, OpenTelemetry + Grafana, and Sentry.

Plan: 
- I should keep the core small, and experiments separate.
- Start as a modular monolith with REST only, and add each piece when the product needs it.
- Familiar-level tools (GraphQL, Kafka, Elasticsearch, MongoDB, AWS, Terraform, Kubernetes, Vue) are tried once in a branch or a scratch setup, not kept in the main architecture.