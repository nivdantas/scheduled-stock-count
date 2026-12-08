# Scheduled Stock Count

[![CI](https://github.com/nivdantas/scheduled-stock-count/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nivdantas/scheduled-stock-count/actions/workflows/ci.yml)

A web app for stock counts: an employee enters the quantity found for each product, and the app compares it with the system quantity and flags missing or surplus items.

**Live demo:** [scheduled-stock-count-frontend.vercel.app](https://scheduled-stock-count-frontend.vercel.app/login) (sign-in required)

![Count screen for CONT-1001 with the A conferir, Divergentes and Conferidos columns](https://i.imgur.com/CH5UN6E.png)

## Features

- Sign in with email and password. The API sets a JWT in an httpOnly cookie that lasts one day.
- After sign-in, the app opens the employee's current count.
- Items are grouped in three columns: **To check** (A conferir), **Missing & surplus** (Divergentes) and **Checked** (Conferidos).
- A quantity that matches the system moves the item to Checked. A different quantity requires a note and moves the item to Missing & surplus.
- Filter items by product name or code.
- Reset a counted item back to To check.
- Finalize a count after a confirmation. The API then rejects changes to its items.
- New counts are created through the API (`POST /contagens`). It copies every product and its system quantity into the count and assigns it to an employee.
- Responsive layout (one to three columns) with labelled fields and dialogs for screen readers.

## Tech stack

| Area | Tools |
| --- | --- |
| Front end | Next.js 16 (App Router), React 19, Tailwind CSS 4, TypeScript |
| API | Express 5 on Bun, jsonwebtoken, bcryptjs, cookie-parser, cors |
| Database | PostgreSQL, Prisma 7 with the `@prisma/adapter-pg` driver adapter |
| Tooling | Bun workspaces, `bun test`, ESLint, Docker Compose, GitHub Actions |
| Hosting | Vercel (front end), Render (API), Neon (PostgreSQL) |

## Architecture

```mermaid
flowchart LR
    browser["Browser"]
    web["Next.js front end<br/>apps/frontend<br/>Vercel"]
    api["Express API on Bun<br/>apps/backend<br/>Render"]
    prisma["Prisma Client<br/>packages/database"]
    db[("PostgreSQL<br/>Neon")]

    browser -- "pages" --> web
    browser -- "sign-in, item updates" --> api
    web -- "server-side fetch of a count" --> api
    api --> prisma --> db
```

In production the front end runs on Vercel, the API on Render and the database on Neon. The browser calls the API directly to sign in and to save items. The count page is rendered on the server, so Next.js also calls the API. Prisma Client lives in a workspace package that the API imports.

## Run locally

### With Docker Compose

```bash
git clone https://github.com/nivdantas/scheduled-stock-count
cd scheduled-stock-count
docker compose up --build
```

This starts PostgreSQL 15 on port 5432, the API on http://localhost:3000 and the front end on http://localhost:3001. On every start, the API container applies the migrations and runs the seed, which deletes existing data and adds sample data.

### Without Docker

You need Bun 1.4, Node.js 22 (the versions CI uses) and a running PostgreSQL server.

```bash
bun install

# The Prisma CLI reads DATABASE_URL from the shell, not from a .env file
export DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/stockdb?schema=public"
cd packages/database
bun run db:generate          # generate Prisma Client
bunx prisma migrate deploy   # create the tables
bun run prisma/seed.ts       # delete existing data, add sample data
cd ../..

cp apps/backend/.env.example apps/backend/.env
cp apps/frontend/.env.example apps/frontend/.env.local
# fill in both files (see the table below)
bun run dev                  # API on :3000, front end on :3001
```

| Variable | File | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | `apps/backend/.env` | PostgreSQL connection string |
| `JWT_SECRET` | `apps/backend/.env` | Signs the login JWT. The code has a built-in fallback, so set it anywhere outside local development |
| `FRONTEND_URL` | `apps/backend/.env` | Optional. Allowed CORS origins, comma-separated. Default: `http://localhost:3001` |
| `INTERNAL_API_URL` | `apps/frontend/.env.local` | API URL for requests from the Next.js server. Set it to `http://localhost:3000`. The default, `http://backend:3000`, only works inside Docker Compose |
| `NEXT_PUBLIC_API_URL` | `apps/frontend/.env.local` | Optional. API URL for the browser. On localhost it defaults to `http://localhost:3000` |

The seed creates the user `admin@teste.com` with password `123456` and a sample count, `CONT-1001`. These credentials are for local development only.

## Tests

```bash
cd apps/backend
bun test src/__tests__/contagem.test.ts   # unit test, no database needed
bun test                                  # also runs api.test.ts
```

`api.test.ts` sends a request to http://localhost:3000, so start the API with a migrated database first. CI runs type checks, the unit test, lint and the front-end build on pushes to `main` and on pull requests.

## Project structure

```text
apps/
  backend/      Express API: src/server.ts, src/routes/ (auth, contagens), src/__tests__/
  frontend/     Next.js app: app/login, app/contagem/[id], app/components
packages/
  database/     Prisma schema, migrations, seed and the shared Prisma Client
  tsconfig/     Shared TypeScript configs
docker-compose.yml
```

## License

[MIT](LICENSE)

## Em português

Sistema de contagem de estoque. O funcionário informa a quantidade encontrada de cada produto, e o sistema compara com a quantidade registrada. Os itens ficam em três colunas: A conferir, Divergentes (faltantes ou excedentes) e Conferidos. Toda divergência exige uma observação, e há filtro por nome ou código do produto.

Para rodar com Docker:

```bash
git clone https://github.com/nivdantas/scheduled-stock-count
cd scheduled-stock-count
docker compose up --build
```

O front end abre em http://localhost:3001 e a API em http://localhost:3000. Para rodar sem Docker, siga a seção "Without Docker" acima. O seed cria o usuário `admin@teste.com` com a senha `123456`, apenas para desenvolvimento local.
