# BoloSign platform

[All case studies](../README.md) · [bolosign.com](https://www.bolosign.com/) · Full Stack Software Engineer

## Context

BoloSign is a multi-tenant SaaS for forms, PDF templates, and electronic signatures. A workspace designs a document, sends it to one or many recipients, collects signatures, produces a finished PDF, and can deliver that result to email, cloud storage, or a CRM.

I worked on this platform for three years across backend, dashboard, PDF workflows, integrations, and mobile, while the product scaled to a large production user base. This study describes the architecture those features run on.

## Architecture style

BoloSign is a **scaled modular monolith with extracted services**.

The core product API is the system of record for identity, workspaces, documents, signing, billing, and integrations. That is the right default for a document SaaS: signing state, quotas, and audit history need one transactional home. Around that API, the platform extracts the pieces that should not share a request thread:

- a public viewer for respondents who are not workspace users
- edge functions for file-heavy submit and upload
- a queue for asynchronous document work
- a scheduler service for reminders, expiry, and delayed send
- marketplace and mobile clients that all speak to the same API

This is not a mesh of independently owned domain microservices. It is a production architecture with a strong core, explicit module boundaries, and extracted services where latency, scheduling, or file handling would otherwise take the product down.

```mermaid
flowchart TB
  subgraph clients [Clients]
    DASH[Dashboard]
    VIEW[Public fill and sign viewer]
    MOBILE[iOS and Android]
    MKT[CRM cards, add-ons, Open API]
  end

  subgraph edge [Edge]
    CDN[CDN and custom domains]
    FN[Submit and upload functions]
  end

  subgraph app [Application tier]
    API[Core product API]
    SCHED[Scheduler service]
  end

  subgraph data [Data plane]
    DB[(MongoDB)]
    CACHE[(Redis)]
    Q[SQS]
    OBJ[Object storage]
  end

  subgraph platform [Platform services]
    IDP[Identity provider]
    MAIL[Email delivery]
    PAY[Billing providers]
    CRMAPI[CRM and storage APIs]
  end

  DASH --> CDN --> API
  VIEW --> CDN
  VIEW --> FN
  MOBILE --> API
  MKT --> API
  FN --> OBJ
  FN --> Q
  Q --> API
  API --> DB
  API --> CACHE
  API --> OBJ
  API --> SCHED
  SCHED --> DB
  API --> IDP
  API --> MAIL
  API --> PAY
  API --> CRMAPI
```

## Service map

| Component | Responsibility | Why it exists |
| --- | --- | --- |
| Core API | Auth, tenancy, documents, forms, billing, integrations, webhooks | Single source of truth for signing and workspace state |
| Dashboard | Builder, templates, operations, billing, white-label | Authenticated product surface |
| Public viewer | Form fill and signing for external recipients | Separate trust boundary from workspace users |
| Edge functions | Accept uploads and submits, persist files, enqueue work | Keep large payloads and respondent latency off the API |
| Queue | Buffer submit, generation, and downstream fan-out | Absorb spikes and retry slow work |
| Scheduler service | Reminders, expirations, scheduled send, trial lifecycle | Time-based jobs should not run inside request handlers |
| Object storage | Source PDFs, uploads, finished documents | Documents are blobs; the database stores metadata and state |
| Redis | Hot reads and short-lived coordination | Protect MongoDB on list and session-adjacent paths |
| Mobile and CRM clients | Additional ingress | Same contracts, different runtime |

## Trust and tenancy

BoloSign has two caller types, and the architecture treats them differently.

**Workspace users** authenticate, receive an API session, and operate inside a workspace. Every subsequent request is tenant-scoped. Isolation is enforced on the server, not only in the UI.

**Respondents** open a public fill or sign link. They are not workspace members. Their path is capability-based and then processed asynchronously. Mixing these two models is how document systems leak data, so the viewer and the dashboard do not share the same auth assumptions.

Automation clients use API keys. CRM marketplace apps use OAuth and then map the external account onto a BoloSign tenant.

```mermaid
sequenceDiagram
  participant User
  participant IdP as Identity provider
  participant API
  participant DB as MongoDB

  User->>IdP: Sign in
  IdP-->>User: Identity token
  User->>API: Exchange identity for API session
  API->>DB: Load owner and workspaces
  API-->>User: Session and workspace scope
  User->>API: Document request with session and workspace
  API->>API: Authorize tenant access
  API->>DB: Read or write tenant data
```

## Flows that stress the system

### Signing lifecycle

A document is not a file upload. It is a state machine: draft, sent, viewed, partially signed, completed, declined, voided, expired.

1. Owner uploads or designs a PDF and places fields against page geometry.
2. Recipients are added, optionally in order.
3. The scheduler owns reminders and expiration.
4. Each signer completes fields through the public or assigned flow.
5. On completion the backend assembles the finished PDF, stores it, notifies parties, writes the audit trail, and can export to storage or a CRM.

The architectural requirement is consistency. Editor, signer, generator, email, and CRM write-back all consume the same document state. If those paths diverge, the signed artifact is wrong.

### Form submit under load

A respondent should not wait for PDF generation, Drive export, CRM updates, and webhooks.

```mermaid
sequenceDiagram
  participant Viewer
  participant Edge as Edge function
  participant Store as Object storage
  participant Queue as SQS
  participant API
  participant Fanout as Integrations and email

  Viewer->>Edge: Submit response and files
  Edge->>Store: Persist uploads
  Edge->>Queue: Enqueue normalized job
  Edge-->>Viewer: Accepted
  API->>Queue: Consume job
  API->>API: Persist response, apply quota, generate artifacts
  API->>Fanout: Storage, CRM, webhooks, email
```

The edge accepts the work. The queue decouples the user from downstream latency. The API remains the place where quota, persistence, and side effects are applied. Failed jobs need retry and visibility; a silent drop is a lost customer response.

### CRM-connected send

Integrations follow one contract even though providers differ:

```text
OAuth connect
  -> store tenant tokens
  -> refresh on use
  -> list and search with pagination
  -> map CRM fields into template variables
  -> send for signature
  -> on status change, write back file and stage
```

The reusable part is tenant tokens, mapping, and lifecycle automations. The provider-specific part stays in adapters. That is what makes nine integrations maintainable instead of nine one-off scripts.

## What I built

- PDF editor and preview workflows, including field placement and generation
- Signing, approvals, merge, logs, and assigned-document flows
- CRM and storage integrations across HubSpot, Pipedrive, GoHighLevel, Zoho CRM, Google Drive, Dropbox, OneDrive, Box, and SharePoint
- Bulk send for PDF templates
- Backend work on indexing, caching, queues, and webhook reliability
- Collaboration on AWS deployment and monitoring
- The mobile client on this same API, covered separately

## Backend design

| Concern | Design |
| --- | --- |
| API style | REST, versioned product API, Open API for automation |
| Data model | Owners, workspaces, documents, responses, schedules, webhooks |
| Files | Object storage with short-lived access URLs |
| Cache | Redis on hot read paths |
| Async | Queue for submit and generation; scheduler service for time |
| Email | Transactional delivery with bounce handling |
| Billing | Web and mobile providers reconciled to workspace entitlements |
| Integrations | Adapter layer per CRM and storage provider |
| Safety | Rate limits, tenant checks, webhook verification |

The core API is modular by domain even though it deploys as one service: documents, forms, billing, mobile, Open API, and integrations. That keeps product velocity high without pretending every module needs its own database.

## Reliability choices

These are the decisions that make the system look designed rather than assembled:

- **Separate the public viewer from the dashboard.** Different users, different auth, different failure modes.
- **Move file-heavy submit to the edge and a queue.** Respondent latency stays stable when PDF and CRM work is slow.
- **Extract the scheduler.** Reminders and expiry are product-critical and time-based; they belong in a job service with durable state.
- **Keep document bytes in object storage.** The database stores lifecycle, not PDFs.
- **Treat integrations as adapters.** OAuth, pagination, mapping, and write-back are the contract; provider APIs stay behind it.
- **Make completion fan-out explicit.** Email, storage export, CRM update, and customer webhooks are side effects of a state transition, not hidden UI calls.

At higher scale, queue consumption should sit on dedicated workers rather than inside the API process. The boundary is already there: accept, enqueue, process, fan out. Workers are the natural next extraction, and they can scale independently of interactive signing traffic.

## Deployment

```text
Dashboard and viewer  -> static / CDN hosting, custom domains for white-label
Core API              -> containerized Node service on AWS
Scheduler             -> separate Node service
Edge                  -> Lambda for submit and upload
Data                  -> MongoDB, Redis, S3, SQS
Config                -> secrets manager in deployed environments
Email and billing     -> managed providers with inbound webhooks
```

White-label is part of deployment architecture, not a theme toggle. Custom domains, branded mail, and tenant-specific identity all resolve back to the same workspace model.

## Stack

React, TypeScript, Node.js, Express, MongoDB, Redis, AWS (S3, SQS, Lambda, SES), Docker, OAuth 2.0, Stripe, Firebase Auth.
