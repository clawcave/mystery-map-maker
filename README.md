# Mystery Map Maker

A playful micro-app for creating "treasure maps" with draggable landmarks, doodle-style paths, and hidden clues revealed via click-to-flip note cards. Users can place icons (caves, towers, forests), draw routes with a simple pen tool, and attach short riddle hints to each landmark, then export the map as a PNG and save/load drafts via localStorage. The UI is split into clear panels (canvas, toolbar, landmark/clue editor, and map gallery) so multiple agents can build features in parallel without overlap.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
