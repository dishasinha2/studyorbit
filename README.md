# StudyOrbit

**A student workspace for finding what to study and deciding what to do next.** Keep documents, tasks, deadlines, focus sessions, and career planning in one signed-in workspace.

[Open StudyOrbit](https://studyorbit-chi.vercel.app) · [Project notes](./PROJECT_STATUS.md)

## What you can do

- **Collect:** Organize PDFs, DOCX files, and links in a searchable document library.
- **Plan:** Keep tasks and calendar deadlines next to your study resources.
- **Focus:** Run a focus timer and review your session history.
- **Explore:** Ask questions with document context and use the career planning tools. AI responses depend on the configured providers.

## Architecture

Next.js and React serve the interface and API routes. Firebase Authentication handles sign-in; the server verifies sessions and associates records with each account. Prisma connects to PostgreSQL. See [data models and migrations](./prisma) and [integration checks](./tests).

**Stack:** Next.js · React · TypeScript · Tailwind CSS · Firebase Auth · Prisma · PostgreSQL

## Run locally

1. Clone the repo. Set up a development PostgreSQL database and a Firebase web app. Enable email/password sign-in; enable Google sign-in if needed.
2. Set `DATABASE_URL`, `NEXT_PUBLIC_FIREBASE_API_KEY`, `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`, and `NEXT_PUBLIC_FIREBASE_PROJECT_ID` in a local `.env`. Don’t commit credentials. See [current auth configuration](./src/lib/auth-config.ts) for details.
3. Run the commands below from the repository root.

```bash
npm install
npm run db:migrate
npm run dev
```

Open [localhost:3000](http://localhost:3000). The [package scripts](./package.json) also include `npm run lint`, `npm run build`, and `npm run test:integration`.

> The older `AUTH_CONFIGURATION.md` describes Supabase Auth. The current sign-in path uses Firebase.

## Roadmap

StudyOrbit v2 is planned around a daily study flow: saved course materials, videos, AI links, and explicit progress tracking. This README describes the current app.

[Previous detailed README](https://github.com/dishasinha2/studyorbit/blob/9e1266f7713510766cf46a122804140f83ca900f/README.md)
