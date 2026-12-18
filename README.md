# Naim Hossen — Portfolio Backend API

A modular **Express 5 + TypeScript + PostgreSQL (Prisma)** backend powering portfolio content management, analytics, real-time notifications, transactional emails, and an **AI / RAG** assistant. Built by **Naim Hossen** (Full Stack & AI Engineer).

- **Email:** `naimekattor@gmail.com`
- **GitHub:** [github.com/naimekattor](https://github.com/naimekattor)
- **LinkedIn:** [linkedin.com/in/naimekattor](https://linkedin.com/in/naimekattor)

---

## Tech Stack

- **Runtime & Framework:** Node.js, Express 5, TypeScript (`tsx`, `nodemon`)
- **Database & ORM:** PostgreSQL (`pg`), Prisma 7 (`@prisma/prisma` + `@prisma/adapter-pg`)
- **Vector Search & AI / LLM:** Qdrant (`@qdrant/js-client-rest`), Google GenAI (`@google/genai`), Anthropic (`@anthropic-ai/sdk`), Groq (`groq-sdk`), Local Embeddings (`@xenova/transformers`), Deepgram (`@deepgram/sdk`)
- **Auth & Security:** JWT (`jsonwebtoken`), `bcryptjs`, `cookie-parser`, `helmet`, `cors`, `express-rate-limit`, `zod`
- **Real-Time, Media & Email:** `socket.io`, `cloudinary`, `multer`, `sharp`, `nodemailer`
- **Observability & Docs:** `winston` + `winston-daily-rotate-file`, `swagger-jsdoc`, `swagger-ui-express`, `compression`
- **Deployment:** Docker (`Dockerfile`, `docker-compose.yml`) and Vercel serverless (`vercel.json`)

---

## How It Was Implemented

### 1. Modular Service Architecture (`src/modules/*`)
- **Authentication & RBAC:** Token-based authentication (`JWT` + `cookie-parser`) with password hashing (`bcryptjs`) and role-based access control middleware protecting admin endpoints.
- **Portfolio CMS Modules:** Dedicated routes, controllers, and services for `projects` (including dual-image support and payload normalization), `blogs`, `experiences`, `education`, `certificates`, `skills`, `site-settings`, and `media` (Cloudinary + Sharp image processing).
- **Engagement & Analytics:** `contact`, `newsletter`, `analytics` (with `useragent` parsing), `dashboard` summary endpoints, and `socket.io` real-time updates.

### 2. AI & RAG Pipeline (`src/modules/ai/*`)
- **Document Chunking & Ingestion:** Splits portfolio knowledge/documents into chunks, generates embeddings via Gemini or local `@xenova/transformers` (dynamically imported for serverless compatibility), and indexes vectors into **Qdrant**.
- **Multi-Provider LLM Routing:** Supports Groq, Google Gemini, and Anthropic providers behind clean provider interfaces.

### 3. Production Hardening & Tooling
- **Validation & Security:** Request validation with `zod`, security headers with `helmet`, rate limiting via `express-rate-limit`, and gzip compression.
- **Logging & API Docs:** Structured daily-rotated logs via `winston` and interactive OpenAPI documentation via `swagger-ui-express`.

---

## Getting Started

```bash
# 1. Install dependencies
pnpm install

# 2. Configure environment variables
cp .env.example .env
# Fill in DATABASE_URL, JWT secrets, Cloudinary, Qdrant, and AI provider keys

# 3. Generate Prisma client and push schema
pnpm prisma:generate
pnpm prisma:push

# 4. Seed initial portfolio data
pnpm seed

# 5. Run in development
pnpm dev
# or with tsx watch:
pnpm dev:tsx

# 6. Build and run in production
pnpm build
pnpm start
```

---

## Future Roadmap

- [ ] **Automated Test Suite:** Add Vitest + Supertest integration tests for auth/RBAC, project/blog CRUD, contact validation, and RAG retrieval endpoints.
- [ ] **Redis Caching & Rate-Limit Store:** Add Redis for caching hot public portfolio endpoints (`projects`, `blogs`, `site-settings`) and distributed rate limiting.
- [ ] **CI/CD Pipeline:** Set up GitHub Actions for automated TypeScript checks, Prisma migration validation, linting, and test runs on every pull request.
- [ ] **Health & Observability Enhancements:** Add `/health` readiness checks (PostgreSQL + Qdrant ping), structured request tracing IDs, and error alerting.
- [ ] **Versioned Database Migrations:** Transition from `prisma db push` to tracked `prisma migrate` workflows for safe production schema evolution.
