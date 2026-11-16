# Architecture: SnapLoad

> arc42-lite + C4 (levels 1-2). Every claim cites the code (`path` or `path:line`). Diagrams are Mermaid, each followed by 1-3 lines of text. Checked by `harness docs-check`.

## 1. Context (C4 level 1)
Who uses the system and which external systems it talks to.

```mermaid
flowchart LR
  owner[Owner - self-hosting single user] -->|HTTP in a browser| snapload[SnapLoad]
  snapload -->|yt-dlp over HTTPS| yt[YouTube and YouTube Music]
  snapload -->|spotdl over HTTPS| spotify[Spotify]
  snapload -->|HTTPS, optional| mb[MusicBrainz]
  snapload -->|HTTPS, optional| caa[Cover Art Archive]
```
One owner runs SnapLoad on their own host and uses it from a browser. The backend fetches media with yt-dlp (`snapLoad-API/app/services/youtube_service.py`) and spotdl (`snapLoad-API/app/core/config.py:60`). Tagging through MusicBrainz and Cover Art Archive is off by default (`MUSICBRAINZ_ENABLED`, `snapLoad-API/app/core/config.py:29`; URLs at `snapLoad-API/app/services/musicbrainz.py:22-23`).

## 2. Containers (C4 level 2)
Deployable units (UI, API, worker, database, queue), their technology and how they communicate.

```mermaid
flowchart LR
  browser[Browser - Next.js client components] -->|HTTP /api/*| proxy[Next.js server - route handlers, port 9013]
  proxy -->|HTTP via backendUrl| api[FastAPI backend, port 9020]
  api -->|SQLite SQL| db[(SQLite stores)]
  api -->|file read and write| files[(Downloads directory)]
  api -->|subprocess| tools[yt-dlp, spotdl, ffmpeg]
  tools -->|HTTPS| ext[External media sources]
```
The browser only talks to the Next.js server, whose route handlers (`snapLoad-UI/app/api/**/route.ts`) forward to the backend through `backendUrl` (`snapLoad-UI/src/lib/backend.ts:40`). The backend mounts its routers in `snapLoad-API/app/api.py:79-82` and keeps state in SQLite repositories (`snapLoad-API/app/repositories.py`, db path at line 1012) and in `DOWNLOAD_DIR` (`snapLoad-API/app/core/config.py:15`). Ports come from `docker-compose.yaml` (`9020:8000` backend, `9013:3000` UI); the UI reaches the backend at `BACKEND_INTERNAL_URL=http://snapload-api:8000`.

## 3. Runtime view
The one or two request lifecycles that matter most (happy path, then the main failure path).

### 3.1 Song already in the library

```mermaid
sequenceDiagram
  participant UI as Audio form and hook
  participant BFF as Next.js route
  participant API as FastAPI
  UI->>BFF: POST /api/download-with-progress
  BFF->>API: GET /lookup?url&type=audio
  API-->>BFF: status ready, files, job_id
  BFF-->>UI: 200 status ready
  UI->>UI: hook sets reused = true
  UI->>BFF: GET /api/library?q=stem
  BFF->>API: GET /library/tracks?q=stem
  API-->>UI: tracks, total
  UI->>UI: exact file-stem match, enable Play
```
The route handler pre-checks `/lookup` and answers `ready` without queuing a download (`snapLoad-UI/app/api/download-with-progress/route.ts:20-36`; backend `snapLoad-API/app/routes/download.py:42`). The hook sets `reused` (`snapLoad-UI/src/hooks/use-download-progress.ts:141`); `AlreadyInLibrary` (`snapLoad-UI/src/components/features/audio/AlreadyInLibrary.tsx:49`) searches the library and `matchWithinPage` accepts only one exact match (`snapLoad-UI/src/lib/library-match.ts`). If `total` exceeds the page or several tracks match, there is no play button.

### 3.2 Browse the library by album

```mermaid
sequenceDiagram
  participant P as LibraryPanel
  participant BFF as Next.js route
  participant API as FastAPI
  participant G as GroupCard
  P->>BFF: GET /api/library?limit=50&offset=0&q
  BFF->>API: GET /library/tracks
  API-->>P: tracks, total, kept_bytes
  P->>BFF: next pages while shouldAutoLoad
  P->>P: groupTracks(items, album), cap 1000
  P->>G: render group cards
  G->>P: onOpen(group)
  P->>P: groupFilter set, show filtered songs
```
`LibraryPanel` pages with `PAGE_SIZE = 50` (`snapLoad-UI/src/components/features/library/LibraryPanel.tsx:25,89,112`) against `GET /library/tracks` (`limit` 1-200, `offset`, `q`; `snapLoad-API/app/routes/library.py:133-140`). In album and artist views it keeps loading until `GROUP_VIEW_CAP = 1000` (`snapLoad-UI/src/lib/library-state.ts:17,34`), groups in the browser (`snapLoad-UI/src/lib/library-view.ts:141`), renders `GroupCard` and filters the songs list on open (`LibraryPanel.tsx:175,245`).

## 4. Data model
Entities, keys and lifecycle. The `tracks` table is the library (`snapLoad-API/app/repositories.py:781-796`); `downloads` is the job/cache index (`:58-70`); `media_files` and `url_to_media` deduplicate files by hash (`:597-614`). The client sees a subset (`snapLoad-UI/src/types/api.ts:96-114`, `LibraryTrack`). Extra quality columns are added by `ALTER TABLE` from `_ADDED_COLUMNS` (`:766`, `:799-801`) and are not drawn here.

```mermaid
erDiagram
  TRACKS {
    text id PK
    text job_id
    text path
    text title
    text artist
    text album
    real duration_s
    text format
    int size_bytes
    int has_cover
    int kept
    real mtime
    text tags_source
  }
  DOWNLOADS {
    text url PK
    text type PK
    text quality PK
    text format PK
    text files_json
    text status
    text job_id
    text created_at
  }
  MEDIA_FILES {
    text hash PK
    text path
    int size_bytes
    text display_name
  }
  URL_TO_MEDIA {
    text url PK
    text hash FK
  }
  MEDIA_FILES ||--o{ URL_TO_MEDIA : "hash"
  DOWNLOADS }o--o{ TRACKS : "job_id (loose link)"
```
`TRACKS` is listed newest first (`ORDER BY mtime DESC`, `repositories.py:943`). `DOWNLOADS.status` drives `/lookup` (ready, pending, miss). The `job_id` link is a plain column, not a declared foreign key.

## 5. Design patterns
Only patterns that are really in the code. One row per pattern; write `None` in the first cell if no named pattern applies.

| Pattern | Where | Why |
|---|---|---|
| Backend-for-Frontend / proxy | `snapLoad-UI/app/api/library/route.ts`, `snapLoad-UI/app/api/download-with-progress/route.ts` | The browser never calls the backend directly; the server adds the `/lookup` pre-check and resolves the backend URL. |
| Repository | `snapLoad-API/app/repositories.py` (classes BaseRepository, TrackRepository, DownloadIndexRepository) | Keeps SQL out of routes and services. |
| Service / orchestrator layer | `snapLoad-API/app/services/download_orchestrator.py`, `snapLoad-API/app/services/library_service.py` | Routes stay thin; the download flow and library upkeep live in services. |
| Container vs presentational components | `snapLoad-UI/src/components/features/library/LibraryPanel.tsx` (container) vs `snapLoad-UI/src/components/features/library/TrackRowItem.tsx`, `snapLoad-UI/src/components/features/library/GroupCard.tsx`, `snapLoad-UI/src/components/features/library/LibraryToolbar.tsx` | State and fetching in one place; row, card and toolbar are driven by props. |
| Functional core (pure modules) | `snapLoad-UI/src/lib/library-view.ts`, `snapLoad-UI/src/lib/library-state.ts`, `snapLoad-UI/src/lib/library-match.ts` | No runtime imports, so they are unit tested with `node --test` (`snapLoad-UI/tests/`). |
| Provider / Context | `snapLoad-UI/src/components/features/player/PlayerProvider.tsx:34` | One player shared by the library and the player bar. |

## 6. Quality goals
The top 3-5 measurable goals (performance, accessibility, reliability, security) and how each is checked.

| Goal | Measure | Check |
|---|---|---|
| UI logic is regression-safe | All UI unit tests pass (count not recorded: unverified) | `npm test` in `snapLoad-UI` (`node --test`, `snapLoad-UI/package.json`) |
| API behaviour is regression-safe | All API tests pass (count not recorded: unverified) | `python -m pytest -q` in `snapLoad-API` |
| Phone layout | No horizontal overflow at 390px; layout contract holds | `node qa/library.mjs` and `node qa/existing-song.mjs` in `snapLoad-UI` (both need the dev server running) |
| Accessibility | Target WCAG 2.2 AA (`snapLoad-UI/design/library-redesign.md`, section 6); measured result unverified | Manual keyboard and axe check (unverified) |
| Type safety | Baseline of 23 pre-existing TypeScript errors in `src/components/ui`, no new ones (stated by the team: unverified) | `npx tsc --noEmit` in `snapLoad-UI` |

## 7. Risks and technical debt
Known limits, scaling bottlenecks, shortcuts taken and what would remove them.

- Grouped views only cover loaded tracks, capped at 1000; a visible note shows when `total` is larger (`snapLoad-UI/src/lib/library-state.ts:17,40`). A backend grouping endpoint would remove it ([ADR 0001](adr/0001-library-grouping-on-the-client.md)).
- Covers are served full-size with a one-day cache; a size parameter needs a backend change (`snapLoad-API/app/routes/library.py:167`, `snapLoad-UI/design/library-redesign.md` section 11, Q4).
- "Already in library" depends on file-name equality because `/lookup` returns no track id; ambiguous cases show no play button (`snapLoad-UI/src/lib/library-match.ts`, [ADR 0002](adr/0002-already-in-library-detection-without-api-change.md)).
- Three `role="status"` regions can show at once on the audio flow (finding F5, sources not fully traced; `snapLoad-UI/qa/findings.md`). Candidates: `snapLoad-UI/src/components/features/audio/AlreadyInLibrary.tsx:69`, `AudioInfoPreview.tsx:18`, `DownloadSuccess.tsx:48`.
- Write endpoints are unauthenticated: `PATCH` and `DELETE /library/tracks/{id}` have no auth dependency (`snapLoad-API/app/routes/library.py:187,196`). Acceptable only on a private network; do not expose port 9020 publicly.

## 8. Decisions
Architecture decisions live in [adr/](adr/); list the ones that shape this document.

- [0001 Group albums and artists on the client](adr/0001-library-grouping-on-the-client.md)
- [0002 Detect "already in library" without an API change](adr/0002-already-in-library-detection-without-api-change.md)
