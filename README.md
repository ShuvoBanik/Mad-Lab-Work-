# StudentDirectory — Week 8 (REST API, complete incl. Lab Task)

Your Week 7 project upgraded to Lab 8 (Expo SDK 54 as in your project).

## Run
**Terminal 1 — server**
```bash
cd server
npm install
node index.js        # Server running at http://localhost:3000
```
**Terminal 2 — app (project root)**
```bash
npm install
npx expo start       # w = browser
```
Phone: edit `BASE_URL` in `services/api.ts` to `http://<your-computer-IP>:3000` (same Wi-Fi).
Android emulator: `http://10.0.2.2:3000`.

## What was added to your Week 7 project
- `server/` — Express + cors: GET /students (with `?q=`), GET /students/:id, POST, PATCH, DELETE
- `services/api.ts`, `services/alert.ts`
- `context/students-context.tsx` — loads from the server, `isLoading` + `error`
- `context/students-reducer.ts` — new `UPDATE_STUDENT` action
- `components/add-student-form.tsx` — POST, dispatch the server's response
- `components/student-detail.tsx` — DELETE, refetch via GET /:id on open, Edit Bio via PATCH
- `app/(tabs)/index.tsx` — loading / error screens, server-side search

## Lab Task (Section 9)
1. **GET /students/:id** — server route (404 if missing); `StudentDetail` refetches on open.
2. **PATCH /students/:id** — merges only sent fields; "Edit Bio" mode sends `{ bio }`, then `UPDATE_STUDENT`.
3. **Server-side search** — `api.get("/students", { params: { q } })` with the debounced query.

### Server-side vs client-side search — trade-offs
Server-side: scales to large lists (only matches are sent), one source of search rules, no need to hold the full dataset; but each search is a network round trip, fails offline, and needs debouncing and stale-response handling.
Client-side: instant and works offline; but the whole list must be downloaded and the rule is duplicated in every client.

Do not commit `node_modules`; include `server/` when pushing to GitHub.
