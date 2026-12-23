# Instructions for coding agents

[UN]Quotable is a live multiplayer party game (Next.js 14, Supabase Postgres, Vercel).
`README.md` describes the layout. This file holds only what the code does not show.

## Where code runs

Run each command in the `dev-env` container, never on the Windows host:

    MSYS_NO_PATHCONV=1 docker exec -w /workspace/projects/bracketapp-web dev-env <command>

## Commands

| Purpose | Command |
|---|---|
| The gate: run it before each commit | `npm run gate` |
| Route and database tests (about 4 minutes) | `npm run test:api` |
| Browser tests (about 6 minutes) | `npm run test:e2e` |

- Start the test database before `test:api`: run `.workspace\start-services.ps1` on the host, if it exists.
  Set `SUPABASE_DB_URL='postgres://uq:uq@test-db:5432/uq_test'` for that command.
- Never run a test or a local game against the production database. `.env.local` can point at it.
- Do not run `npm run build` while `npm start` runs. The live server then serves missing files.
- There is no hot reload. Restart the dev server after each change, then check on port 3000.

## Rules for a change

- For each change of the app, increase the version in `src/app/layout.tsx` (`VERSION`) and in `package.json`.
  Add an entry at the top of `HISTORY` in `src/components/VersionButton.tsx`.
- If you rename a CI job, tell the owner. The branch rule of `main` names both jobs.

## Release

- A merge to `main` deploys the live site, also for a change of documentation only.
- Stop at an open pull request. The owner merges.

## Definition of done

1. `npm run gate` passes, and `npm run test:api` passes if a route or the database changed.
2. A change that a player can see was checked in a browser.
3. The pull request names the commands that ran and their results.
