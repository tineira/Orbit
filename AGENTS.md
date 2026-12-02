# AGENTS.md — Orbit

Shared agent rules live in [agentic-os](https://github.com/tineira/agentic-os); this file keeps Orbit's profile and repo rules.

## Profile (agentic-os)

Agent rules: https://github.com/tineira/agentic-os (read `README.md` first). This profile overrides its defaults.

| Key | Value |
|---|---|
| Product copy language | en (UI strings, `<html lang="en">`). Visor line copy is not locked: closed in Notion first, never published to GitHub before |
| Working language (docs, code, commits) | `docs/` prose in Spanish (tuteo); code, comments, commits and PRs in English |
| Adversarial review | on for multi-file or risky changes; off for small fixes — Tomas can override |
| Threat model | A public game with no sign-in and no user data (Tomas, 2026-12-02; severity per agentic-os `rules/review.md` § Threat model and severity). Nothing to protect beyond production staying up and dependencies free of known high vulnerabilities (`npm audit` in the gate). A finding is a P3 unless it breaks orbit.tineira.com or the build. If the opt-in auth with a database is ever turned on in production, revisit this row |
| Backlog / status | Linear project "Orbit" (team Tineira) |
| Specs | In the Linear issue (build plans, acceptance, decisions for the issue). Older specs on Notion Orbit → Specs move into their issue when it is defined for a wave |
| Game definition and durable decisions | Notion page [Orbit](https://app.notion.com/p/3d9a554c3c4081739622ed800df2f0f5) (definition, gameplay, story) |
| Deploy | Vercel, production on push to `main` (alias `https://orbit.tineira.com`); project `orbit`, team `tineira1` |
| Database | Postgres via `DATABASE_URL` (opt-in auth schema), Neon when `DATABASE_URL` is set (`src/lib/db.ts`). As of 2026-10-26 the Vercel project has no env vars, so production also runs on the PGLite fallback; not shared by localhost and prod |
| Migration commands | `npm run db:migrate` (runs inside `npm run build`; skips without `DATABASE_URL`) |
| Verify (run the change) | agentic-os `rules/review.md` § Run the change. **Start:** `npm run dev` → Vite on port 8080; no sign-in, no database needed (PGLite fallback). **Drive:** the built-in browser with the keyboard (Up/W burn, Down/S retro, Enter, N for a new system); the game is a canvas, so read screenshots, not the DOM; speech only behind `?dev`. **After a deploy:** the same flow once on `https://orbit.tineira.com`. `npm run preview:restart` works only in the Linux sandbox |
| Local gate before push | `npm run typecheck` + `npm run lint` + `npm test` + `npm audit --omit=dev --audit-level=high` + `npm run build` |
| Freezes | none |
| Run scope (if a run is active) | none |

**Short** session contract. Coding agents auto-load this file. Keep it under ~60 lines.

## What it is

A small 2D space flight: TanStack Start, React 19, Vite, Canvas 2D. Every load charts a new system. Human play notes: [`README.md`](README.md).

## Docs

- Notion [Orbit](https://app.notion.com/p/3d9a554c3c4081739622ed800df2f0f5) holds definition, gameplay and story. Build plans (PR splits, file lists, phases) live in the Linear issue. `docs/` only describes how the game works today. Index: [`docs/README.md`](docs/README.md). `npm run lint` fails if `docs/plans`, `docs/specs`, `docs/worlds` or similar plan folders come back (`scripts/check-docs-layout.mjs`).
- Docs prose in **tuteo** (tú), never voseo. Code identifiers, comments, commits and PRs in English.
- Each doc's **Decisiones cerradas** are final. Do not reopen them in a PR.
- If a doc disagrees with the code, `src/game/` wins. Fix the doc in the same session.
- New tests go on the explicit list in `package.json` `test`, or they never run.
- Visor line copy is not locked and is not published to GitHub until closed in Notion. Speech lives only behind `?dev`.

## Git (human owns)

- `git commit` / `git push` only on explicit request in that moment.
- Mode rules: see agentic-os rules/mode-interactive.md and rules/mode-run.md.
- Local gate before a push: `npm run typecheck`, `npm run lint` (zero errors), `npm test`, `npm audit --omit=dev --audit-level=high`, and `npm run build`, plus a **Reviewer from another harness** on the diff (Grok unattended; never Codex unattended). Fix what the Reviewer finds before pushing.
- No GitHub Actions here. The local gate is the gate. After a `git push` to `main`, the turn is done when the Vercel **production** deploy for that SHA is Ready (alias `https://orbit.tineira.com`). On a Vercel failure, diagnose, fix, and push again (in scope of the original push).
- If GitHub Actions exists later, it is a backstop: before your **next** push, check the latest `main` run. Red → fix first. Network flake → rerun failed and move on.
- Commits that touch no app code (docs, agent skills, CI config) may add `[skip ci] [skip deploy]` to the message: Actions (when present) and the Vercel build both skip (`vercel.json` `ignoreCommand`), and there is nothing to wait for.
- `npm run build` runs `db:migrate`, which skips without `DATABASE_URL`. That is fine locally.
- Throwaway verification shots go in `.playwright-mcp/` (gitignored) or `tmp/`, never the repo root.

## Video and speech (Grok only)

Images, sound effects, and music are not part of this rule. Each agent chooses how to make those.

Video and text-to-speech go through Grok. If you are Grok, make the file yourself. Any other harness hands it to Grok and waits. Do not call the xAI video API.

- **Video** (a Halley clip, any short clip): Grok uses Imagine in that session, on the session quota. Do not spend `XAI_API_KEY` on it.
- **Text to speech** (spoken words, no picture): Grok reads `XAI_API_KEY` from gitignored `.env.local` and saves an mp3 from `POST https://api.x.ai/v1/tts`. Never print the key. Never rename it to `VITE_XAI_API_KEY`.
- **Handoff:** a visible window, `grok --model grok-4.7 --always-approve "<prompt>"`, a report file, and a DONE marker. The prompt names the asset and the output path, and says "never print the key". Do not generate the file yourself while you wait.
- Leave new video and speech in `tmp/` unless Tomás asked to commit it in that turn.

## Do not

- Commit `.env*` or any key.
- Put PR plans, file lists or TypeScript sketches in Notion or `docs/` (they go in the Linear issue), or lore and line copy in `docs/`.
- Reopen a closed decision inside an implementation PR.

## Conflict

- **This file** wins over agentic-os defaults for how to work in this repo, except agentic-os `rules/base.md`, which always applies.
- Notion Orbit wins for what the game is. If they disagree, update the loser in the same session.
