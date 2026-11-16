# 2. Detect "already in library" without an API change

Status: accepted
Date: 2026-11-16

## Context
When the owner requests a song that exists, the proxy gets `status: "ready"` from `GET /lookup` and answers 200 with `files` and `job_id` (`snapLoad-UI/app/api/download-with-progress/route.ts:26-36`). The backend returns no track id (`snapLoad-API/app/routes/download.py:42`), and the API is frozen for this iteration.

## Decision
Treat the `ready` branch as the "already exists" signal, exposed as `reused` by the hook (`snapLoad-UI/src/hooks/use-download-progress.ts:141`). Map the file to a track by exact match of the file-name stem against `artist - title` or `title` (`snapLoad-UI/src/lib/library-match.ts`), accepting exactly one match.

## Alternatives considered
- Return the track id from `/lookup`: precise, but it is an API change.
- Fuzzy title matching: finds more matches, but can play the wrong song.

## Consequences
Easier: no backend change; behaviour is deterministic and unit tested (`snapLoad-UI/tests/library-match.test.mjs`).
Harder: zero or several matches, or a library larger than one page, give no play button; "Ver en la biblioteca" and download stay available. Renamed files may not match.
