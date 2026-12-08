# SMP ICPC

SMP ICPC is a contest operations platform for coordinating, monitoring, and
recording competitive programming contests.

The system provides separate interfaces for coordinators and participating
teams, a NestJS API, durable PostgreSQL storage, S3-compatible object storage,
and a browser extension that links team sessions to team-web.

The repository is in Gitlab: [https://gitlab.com/proyectosoftware152938/smp_icpc](https://gitlab.com/proyectosoftware152938/smp_icpc)

## System overview

- **Coordinator web** manages tournaments, teams, templates, notifications,
  monitoring, notes, recordings, and contest results.
- **Team web** manages team authentication and participation sessions,
  heartbeats, screen captures, notifications, and contest completion.
- **Browser extension** connects a team browser to team-web, records navigation,
  and participates in the browser/team communication protocol.
- **Backend** exposes the HTTP API and coordinates authentication, sessions,
  tournaments, frames, notifications, risk data, reports, and contest videos.
- **PostgreSQL** stores application data and contest activity.
- **S3-compatible storage** stores captures and generated contest artifacts.
- **OpenAPI** is the source of truth for the HTTP contract.

## Technology stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js 24, npm |
| API | NestJS 12, TypeScript, Express |
| Database | PostgreSQL, Drizzle ORM |
| Object storage | AWS SDK for S3, MinIO locally |
| Web applications | React 19, React Router, TypeScript, Vite 8 |
| Browser extension | WXT, TypeScript, Chrome MV3 / Firefox MV2 |
| API contract | OpenAPI, Redocly |
| Video and reports | ffmpeg/ffprobe, PDFKit |
| Testing | Jest, Node test runner, Supertest, jsdom, integration and e2e suites |
| Containers | Docker and Docker Compose |
