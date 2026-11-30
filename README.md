# همکار / HRFOSS

Persian-first team and freelancer management platform foundation. The current application is an **interactive sample**, not a production HR system: it has no authentication, database, server-side authorization, or real payments. Do not enter personal or financial data.

## Run locally

Requires Node.js 20.9+ and npm.

```sh
npm ci
npm run dev
```

Open http://localhost:3000. `npm run typecheck`, `npm run lint`, and `npm run build` verify the project.

## Run with Docker

Requires Docker with the Compose plugin. From the repository root:

```sh
docker compose up --build -d
```

Open http://localhost:3000. To use a different host port, run `PORT=8080 docker compose up --build -d` and open http://localhost:8080. Stop and remove the container with `docker compose down`.

Alternatively, build and run the image directly:

```sh
docker build -t hrfoss .
docker run --rm -p 3000:3000 hrfoss
```

The image runs the Next.js standalone server as a non-root user. It does not provision a database or authentication. Sample task changes remain in each browser's localStorage, not in the container.

## Current scope

- Responsive Persian RTL dashboard, local Vazirmatn font, sample project summaries and activity chart.
- Create, search, filter, change status and delete sample tasks. Changes are stored in this browser's localStorage; resetting is available in settings. Clearing browser storage also deletes them.
- Light/dark appearance for the current session. Other navigation sections honestly indicate that they are not implemented.
- The architecture, planned entities, permissions, security risks, open questions and phased roadmap are in [docs/architecture.md](docs/architecture.md).

The displayed people, projects, totals and charts are illustrative, not connected to an organization or to the task list. Nothing in this application is suitable for managing real employee, contract or payment data yet.
