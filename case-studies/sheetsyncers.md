# SheetSyncers

[All case studies](../README.md) · [sheetsyncers.com](https://www.sheetsyncers.com/) · Founder and engineer

## Context

SheetSyncers syncs CRM data into Google Sheets. A user connects a source, maps fields, filters records, and runs a manual or scheduled import. A Google add-on exposes the same product inside the spreadsheet.

I designed, built, and deployed this product end to end: API, dashboard, add-on, scheduler, billing, and an AI copilot. This is the system where I owned backend architecture and production operations myself.

## Architecture style

SheetSyncers is a **modular monolith with two clients and a planned worker extraction**.

One API owns auth, OAuth, templates, import, schedules, billing, and copilot tools. The dashboard and the Google add-on are separate clients. Import logic stays on the server so both clients share one pipeline.

That is the right shape for the current product. Import is still a long, provider-bound job: paginated CRM reads, transformation, and sheet writes. As volume grows, those jobs should leave the API process and run on **SQS workers**. The API then becomes the control plane; workers become the data plane.

### Control plane and clients

```mermaid
flowchart TB
  subgraph clients [Clients]
    WEB[Dashboard]
    ADDON[Google Sheets add-on]
  end

  subgraph api [SheetSyncers API]
    AUTH[Auth and sessions]
    OAUTH[CRM and Google OAuth]
    TMPL[Templates and mapping]
    SCHED[Scheduler]
    BILL[Billing and quotas]
    AI[Copilot tools]
  end

  DB[(MongoDB)]
  CRM[HubSpot, Pipedrive, Lead Connector]
  SHEETS[Google Sheets]

  WEB --> AUTH
  ADDON --> AUTH
  AUTH --> TMPL
  TMPL --> OAUTH
  OAUTH --> CRM
  TMPL --> SHEETS
  SCHED --> TMPL
  BILL --> TMPL
  AI --> TMPL
  AUTH --> DB
  SCHED --> DB
```

| Component | Responsibility |
| --- | --- |
| API | Control plane for auth, connections, templates, jobs, billing |
| Dashboard | Mapping, manual import, schedules, billing, copilot |
| Add-on | In-sheet client; server prepares rows, add-on writes the active sheet |
| Scheduler | Finds due syncs and starts the same import path as a manual run |
| MongoDB | Owners, tokens, templates, schedules, usage, activity |
| CRM adapters | Pagination, filters, field discovery, token refresh |

The add-on split is intentional. Google’s permission model inside a spreadsheet is different from a browser dashboard. The server still owns fetch and transform. Only the last write can happen in the add-on runtime, because that client already has sheet context.

## Import flow

```mermaid
sequenceDiagram
  participant User
  participant Client as Dashboard or add-on
  participant API
  participant CRM
  participant Sheets

  User->>Client: Configure template and import
  Client->>API: Save mapping, filters, limit
  Client->>API: Run import or wait for schedule
  API->>API: Check quota and refresh tokens
  API->>CRM: Paginated fetch
  API->>API: Shape rows
  alt Dashboard
    API->>Sheets: Write or append rows
  else Add-on
    API-->>Client: Row matrix
    Client->>Sheets: Write active sheet
    Client->>API: Report result
  end
  API->>API: Record usage and activity
```

A template is the sync contract: source object, field mapping, filters, import limit, replace or append, and optional schedule. Manual import, scheduled import, and copilot-driven import all execute that same contract. A second hidden pipeline would drift.

## Scale architecture

The current API can run imports in-process. That is acceptable at early volume and becomes the bottleneck when scheduled syncs, large CRM pulls, and interactive dashboard traffic share one Node process.

The architecture I designed for scale extracts execution:

```mermaid
flowchart TB
  subgraph control [Control plane]
    API[API]
    SCHED[Scheduler]
    DB[(MongoDB)]
  end

  Q[SQS import queue]
  DLQ[Dead-letter queue]

  subgraph workers [Worker tier]
    W1[Import worker]
    W2[Import worker]
  end

  CRM[CRM APIs]
  SHEETS[Google Sheets]

  API --> DB
  SCHED --> DB
  API --> Q
  SCHED --> Q
  Q --> W1
  Q --> W2
  Q --> DLQ
  W1 --> CRM
  W2 --> CRM
  W1 --> SHEETS
  W2 --> SHEETS
  W1 --> DB
  W2 --> DB
```

How a job moves:

1. API or scheduler creates a job record: tenant, template, trigger type.
2. A message is placed on SQS. The user-facing request returns queued status.
3. A worker claims the job, refreshes OAuth tokens, fetches CRM data, writes the sheet, and updates job state.
4. Retryable provider failures go back to the queue. Poison messages land on the dead-letter queue.
5. Per-tenant concurrency is capped so one large sync cannot occupy every worker.
6. The dashboard reads job status from the database, not from worker memory.

Why this is the right extraction:

- API deploys no longer kill in-flight imports
- Workers scale with queue depth, independently of dashboard traffic
- Scheduler stays thin: enqueue due work, do not perform the sync
- Idempotent job ids make retries safe
- Dead-letter handling gives operators a place to inspect failed syncs

This is the same pattern as a scaled document platform: accept, enqueue, process, record. SheetSyncers does not need a microservice per CRM. It needs a durable job boundary.

## What I built

- Node.js API and MongoDB data model
- HubSpot, Pipedrive, and Lead Connector integrations
- Google Sheets dashboard sync and Workspace add-on
- Scheduled imports with server-side usage limits
- Subscription billing
- Gemini copilot that configures imports through the production pipeline
- AWS deployment for API and frontend

## Backend design

| Concern | Design |
| --- | --- |
| Auth | Identity login, API session, per-provider OAuth tokens |
| Sync | Pagination, mapping, filters, replace or append |
| Scheduling | Durable schedule records, timezone-aware next run, lock against double execution |
| Quotas | Plan limits enforced on the server before import |
| Add-on | Shared transform, client-side sheet write |
| Safety | User-supplied API imports treated as an outbound fetch boundary |
| AI | Model selects tools; writes and imports still go through validated application operations |
| Scale path | SQS, workers, retries, dead-letter queue, per-tenant concurrency |

## Copilot

The copilot is an application client, not a second backend. The model can inspect sheet structure and propose mapping or cell changes. Mutations are staged for user approval. CRM import still writes the template and runs the same import path as the dashboard.

That keeps AI inside the architecture instead of beside it.

## Deployment

```text
Dashboard   -> static build on S3 and CloudFront
API         -> EC2, PM2, GitHub Actions deploy
Add-on      -> Google add-on publish path
Data        -> MongoDB
Scale path  -> SQS and a worker service beside the API
```

Frontend hosting is static. The API is the stateful control plane. Workers are the next compute tier when import volume requires it.

## Stack

TypeScript, React, Node.js, Express, MongoDB, Google Sheets API, Apps Script, AWS (EC2, S3, CloudFront, SQS), GitHub Actions, OAuth 2.0, Gemini.
