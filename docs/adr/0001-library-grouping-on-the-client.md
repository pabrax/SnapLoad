# 1. Group albums and artists on the client

Status: accepted
Date: 2026-11-16

## Context
The library redesign adds Albums and Artists views. The API is frozen for this iteration (`snapLoad-UI/design/library-redesign.md`, section 11). `GET /library/tracks` only offers `limit` (1-200), `offset` and `q` (`snapLoad-API/app/routes/library.py:133-140`) and has no grouping endpoint.

## Decision
Load tracks in pages of 50 and group them in the browser with the pure `groupTracks` function (`snapLoad-UI/src/lib/library-view.ts:141`), loading at most `GROUP_VIEW_CAP = 1000` tracks (`snapLoad-UI/src/lib/library-state.ts:17`).

## Alternatives considered
- Backend `GROUP BY` endpoint: exact for any size, but it changes the API, which is frozen for this iteration.
- Virtualized full list without grouping: no cap needed, but it does not deliver album and artist views.

## Consequences
Easier: no backend change; grouping is a pure function with unit tests (`snapLoad-UI/tests/library-view.test.mjs`).
Harder: libraries above 1000 tracks show incomplete groups, with a visible note (`snapLoad-UI/src/lib/library-state.ts:40`). Revisit with a backend endpoint if libraries grow.
