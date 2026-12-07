# vercel-ai-gateway-embeddings-demo

**What it is:** a CultureReset copy of Vercel's public sample app [vercel-labs/ai-gateway-embeddings-demo](https://github.com/vercel-labs/ai-gateway-embeddings-demo). It is a copied repo, not a GitHub fork. It is a small Next.js chatbot that demonstrates RAG (retrieval-augmented generation) with embeddings through the Vercel AI Gateway, with vectors stored in Postgres/pgvector (Neon in the original).
**What it does:** you paste facts into the chat and the app splits them into sentences, embeds each one and stores them. When you ask a question, it embeds the question, finds the closest stored sentences and lets the model answer only from those.
**Status:** a reference copy of a third-party demo. The code has not changed since the initial import commit (2026-04-04); only the README was edited since. I did not diff it against upstream. Nothing in A NEXT GENT runs from it. A GB-11 note from 2026-11-28 (in the `underscore-backups` repo) lists "embeddings-demo (DATABASE_URL)" as on hold, so a Vercel deploy of it was tried but needs a database.

## Where it fits

Standalone. It is kept as a reference for embedding search. It has no imports from, or calls to, any other CultureReset repo. In the box, memory and retrieval are GBrain's job (:3131) and models go through LiteLLM (:4000), not the Vercel AI Gateway.

## How it works

1. **`app/page.tsx`** is a client chat page built on `useChat` from `@ai-sdk/react`. It shows each message's text and any tool calls (`tool-addResource`, `tool-getInformation`) with their JSON input.
2. **`app/api/chat/route.ts`** handles `POST`. It calls `streamText` with the model `openai/gpt-4o`, which resolves through the Vercel AI Gateway. Other details:
   - It allows up to 5 steps and a 30 s `maxDuration`.
   - The system prompt says "only respond using information from tool calls", otherwise "Sorry, I don't know."
   - There are two tools:
     - `addResource({content})` calls `createResource`.
     - `getInformation({question})` calls `findRelevantContent`.
3. **`lib/actions/resources.ts`** has `createResource`. It validates the input with `insertResourceSchema`, inserts a row into `resources`, then calls `generateEmbeddings` and inserts one `embeddings` row per chunk.
4. **`lib/ai/embedding.ts`** does the embedding work:
   - `generateChunks` splits the text on `.`.
   - `generateEmbeddings` and `generateEmbedding` use `embedMany` and `embed` with `openai/text-embedding-ada-002`.
   - `findRelevantContent` runs a cosine-similarity query. It keeps similarity above 0.5 and returns the top 4.
5. **Database:** Drizzle ORM over `postgres-js` (`lib/db/index.ts`), with the connection string from `DATABASE_URL` (`lib/env.mjs`). The tables are:
   - `resources`: `id`, `content`, `created_at`, `updated_at`.
   - `embeddings`: `id`, `resource_id` (foreign key, cascade delete), `content`, `embedding vector(1536)`, plus an HNSW cosine index.

## What's inside

| Path | Contents |
|---|---|
| `app/page.tsx`, `app/layout.tsx`, `app/globals.css`, `app/favicon.ico` | Chat UI and page shell |
| `app/api/chat/route.ts` | The only API route: streaming chat with the two tools |
| `lib/actions/resources.ts` | Server action that stores a resource and its embeddings |
| `lib/ai/embedding.ts` | Chunking, embedding and similarity search |
| `lib/db/index.ts`, `lib/db/migrate.ts` | Drizzle client; migration runner (`pnpm db:migrate`) |
| `lib/db/schema/resources.ts`, `lib/db/schema/embeddings.ts` | Table definitions |
| `lib/db/migrations/` | `0000_yielding_bloodaxe.sql` (enables `vector`, creates `resources` only) and Drizzle meta files |
| `lib/env.mjs` | Env validation with `@t3-oss/env-nextjs` |
| `lib/utils.ts` | `cn()` class helper and a lowercase-alphanumeric `nanoid` |
| `components/ui/` | shadcn/ui `alert`, `button`, `input`, `label` |
| `drizzle.config.ts`, `kirimase.config.json`, `components.json` | Drizzle Kit config; Kirimase scaffold settings; shadcn config |
| `next.config.mjs`, `tailwind.config.ts`, `postcss.config.mjs`, `tsconfig.json`, `.eslintrc.json` | Build and lint config |
| `package.json`, `pnpm-lock.yaml` | Next 14.2.35, `ai` 5, `@ai-sdk/react` 2, drizzle-orm. The package is named `test-application` |
| `public/` | `next.svg`, `vercel.svg` |
| `LICENSE.txt` | Apache 2.0, Copyright 2025 Vercel, Inc. |

## Run / deploy

The upstream steps:

1. Create a Vercel project with Neon storage. The upstream "Deploy with Vercel" button does this; see the upstream README.
2. `pnpm i -g vercel`
3. `vc link` (or `vc deploy`)
4. `vc env pull`. This pulls `DATABASE_URL` and the AI Gateway OIDC token. The token expires every 12 hours; `vc dev` refreshes it for you.
5. `pnpm i`
6. `pnpm db:migrate && pnpm db:push`
7. `vc dev`, then open http://localhost:3000

On an older Vercel project you may need to turn on "Secure Backend Access with OIDC Federation" in the project settings. Other scripts: `dev`, `build`, `start`, `lint`, `db:generate`, `db:drop`, `db:pull`, `db:studio`, `db:check`.

**Config:** `DATABASE_URL` (required), `NODE_ENV`. The AI Gateway auth comes from the Vercel OIDC token pulled by `vc env pull`. The code has no other key names.

There are no tests in the repo.

## Last month

- 2026-11-11: README only. A notice was added at the top saying this is a CultureReset copy of the Vercel demo and nothing runs from it.
- No code changes. The only other commit on `main` is the initial import (2026-04-04).
- An extra branch, `claude/repo-code-analysis-y4n1k7`, holds an alternative README draft (commit dated 2026-09-30) and was never merged.

## Gaps and risks

- It duplicates upstream, and updates have to be pulled from `vercel-labs/ai-gateway-embeddings-demo` by hand.
- The migration `0000_yielding_bloodaxe.sql` creates only `resources`. The `embeddings` table and its index come from `pnpm db:push`, so running only `db:migrate` leaves the app broken.
- The chunker splits on every `.`, so decimals, URLs and abbreviations are cut mid-sentence.
- The model and embedding model are hard-coded (`openai/gpt-4o`, `openai/text-embedding-ada-002`) and need Vercel AI Gateway billing.
- There is no auth. Anyone who can reach a deploy can write into the knowledge base: `addResource` runs without confirmation.
- No secrets are committed. `.env*` is ignored.
