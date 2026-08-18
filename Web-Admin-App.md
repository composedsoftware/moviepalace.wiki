Let me fetch the PR and explore the current codebase in parallel.

`gh` isn't installed — I'll read the PR in the browser alongside examining the key server files.

Now let me look at the actual files changed in the PR.

Now I have everything I need. Let me close the browser tab.

Here's a full breakdown:

---

## Why it was built this way

### Single-origin server (`webServer.ts`)
The PR adds a second Express entry point that serves the admin HTML *and* the API on the same origin (`WEB_PORT`, default 4000). This is the key architectural decision: by having `express.static` serve the frontend files on the same host/port as the API, the browser's `fetch('/v1/admin/questions')` calls never hit CORS. No preflight headers, no proxy config, no frontend build pipeline needed. It's the simplest working approach for an internal admin tool.

### Vanilla JS, no framework
The admin client is 536 lines of plain JS served as a static file with no compile step. The rest of the server is TypeScript, but the client intentionally isn't — it runs directly in the browser without being processed by `tsc`. This trades type safety for zero build-time complexity. Reasonable for an admin tool where one developer controls both ends.

### `CLAUDE.md` present in the PR
The second and third commits ("Remove launch.json", "Create CLAUDE.md") reveal what happened: Claude Code auto-generated a `.claude/launch.json` during development, and `michaelbiggs` deleted it and added a CLAUDE.md to prevent it coming back. The file explicitly forbids restoring it and documents the npm scripts as the only supported server entry points.

### `webServer.ts` vs `moviepalace-server.ts`
The production API server is left untouched. The admin server is a parallel entry point that mounts the same routes plus static file serving. Clean separation: the API binary doesn't serve HTML, and the admin tool is not wired into the production path.

---

## Inconsistencies with the existing codebase

**1. Route naming: singular vs. plural**
The original `POST /v1/admin/question` (singular) was not renamed. The new routes use `/questions` (plural). So the admin router now has:
- `POST /v1/admin/question` — create (old, singular)
- `GET /v1/admin/questions` — list (new, plural)
- `GET /v1/admin/questions/:id` — detail (new, plural)
- `PUT /v1/admin/questions/:id` — update (new, plural)

This is a broken REST naming convention within the same router.

**2. `orderBy` contradicts the JSDoc**
`GET /v1/admin/questions` documents *"newest first"* but the implementation uses `orderBy: { id: "asc" }`, which is oldest first. A minor bug but a real one.

**3. `poster_path` vs `posterUrl` — naming convention split**
The existing `MovieDetails` and `MovieSearchResult` interfaces use `snake_case` (`poster_path`, `backdrop_path`) because they follow TMDB's field names. The new `StoredMovie` interface uses `camelCase` (`posterUrl`). Both are full resolved URLs (both pass through `imageUrl()`), so the inconsistency isn't in what the value *is* — it's in naming convention. A client consuming both endpoints would encounter two different conventions for the same kind of field.

**4. `/trivia/:questionId` stub in `movies.ts` (lines 230–291)**
There's a route that returns completely hardcoded fake data. It was never implemented and not removed. It sits next to real production routes and would silently return dummy responses to any caller. This predates the PR but the PR didn't touch it — worth flagging alongside the review.

**5. `moviepalace-server.ts` startup log is stale**
The startup console output still only mentions `POST /v1/admin/question`. The new list/detail/update/movies routes are invisible to whoever reads the startup log.

---

The PR is otherwise well-structured — the helper functions (`toQuestionResponse`, `parseJsonObject`, `toStoredMovie`, `clampInt`, `isValidDifficulty`) are clean extractions, the Prisma transaction for the movie-link replacement in PUT is correct, and the defensive JSON parsing with fallback objects is a good improvement over the original `JSON.parse` cast. The main things to address before merging are the singular/plural route name (`POST /question` → `POST /questions`) and the `orderBy` direction mismatch.