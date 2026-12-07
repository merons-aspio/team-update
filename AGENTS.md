# AGENTS.md

Vanilla JS single-page app plus one Vercel Node function. No build step, bundler, tests, linter, or typecheck.

## Commands
- `npx vercel dev` — run the app and `/api/mcp` locally. (`npm run dev` calls `vercel dev`, but the CLI is not a dependency.)
- `npm run check` — syntax-check `api/mcp.mjs`; the only scripted verification.
- `node --check app.js` — syntax-check the front end; verify UI behavior manually in a browser.
- MCP local testing requires `.env.local` with `SUPABASE_SERVICE_ROLE_KEY` (see `.env.example`), then open `http://localhost:3000?edit=1`.

## Layout
- `index.html` / `app.js` / `style.css` — the entire front end: one classic (non-module) script, no framework. marked, DOMPurify, and supabase-js come from CDNs pinned in `index.html`; npm deps are server-only.
- `api/mcp.mjs` — remote MCP server (Streamable HTTP) exposing list/get/create/update. Delete is intentionally not exposed.
- `supabase/mcp.sql` — creates the single-row `mcp_config` token table and RLS. Run manually in the Supabase SQL Editor.
- `vercel.json` rewrites every non-API path to `index.html`.
- `README.md` is the authoritative setup guide for Supabase schema/RLS, Vercel env vars, and MCP clients.

## Constraints and invariants
- The service-role key is server-only: never reference `SUPABASE_SERVICE_ROLE_KEY` in browser files. The Supabase URL and publishable key hardcoded in `app.js` are intentionally public.
- `updates.id` is a client-generated `u-...` text id; `raw` holds Markdown or a full HTML page; `type` is only `Weekly` or `Daily`; `custom` is a user title; `title` is derived; `at` and `updatedAt` are epoch **milliseconds** stored in bigint columns.
- `publish()` upserts the whole in-memory `items` array, not one row. Editing preserves `at`; `updatedAt` is bumped. There is no realtime subscription — other viewers see changes only after reload.
- UI mode is driven by body classes `editor`/`viewer`/`present`/`hasid` plus `isEditor` (true for any `?edit` param), `user`, and `canEdit`. Editor-only elements use `.ed`.
- Markdown is auto-formatted by custom `normalize()` before marked/DOMPurify. Fenced `html` blocks and whole HTML documents render immediately as always-open, sandboxed iframes with `postMessage` auto-sizing; there is no expand/collapse state. Embedded iframes use `allow-scripts allow-forms allow-popups` and never `allow-same-origin`; resize messages are validated against the iframe's `contentWindow` and embed key. Retired `<!-- tu-html-open -->` markers may exist in older rows; `stripEmbedOpen()` removes them before render and title derivation. Checklist source-line mapping (`taskLineIndexes`) must stay in sync with `normalize()`/marked.
- Title derivation is duplicated in `app.js` (`titleOf`/`displayTitle`) and `api/mcp.mjs` (`deriveTitle`/`cleanTitle`); update both together.
- The MCP secret is a UUID sent as `?key=` (or Bearer), compared in constant time against `mcp_config.id = 1`. Rotating it in the UI invalidates existing connectors immediately.

## Deploy
Vercel deploys from pushes (no build command). Changes to `api/mcp.mjs` or server env vars require a redeploy.
