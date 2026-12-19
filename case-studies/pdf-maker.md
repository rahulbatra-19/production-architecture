# PDF Maker

[All case studies](../README.md) · [thepdfmaker.com](https://www.thepdfmaker.com/) · Full Stack Engineer

## Context

PDF Maker turns templates and business data into documents. A team maps CRM or spreadsheet fields into a template, then generates a PDF from the dashboard, a CRM card, a workflow action, or an API.

It sits beside BoloSign: PDF Maker produces the file, BoloSign can send it for signature. I worked on the CRM integration platform after PDF Maker joined the BoloSign product line.

## Architecture style

PDF Maker is a **multi-ingress modular monolith** with a queue-backed generation path.

The hard part is not “convert DOCX to PDF.” The hard part is that the same generator is called from a logged-in dashboard, an embedded CRM identity, and automation traffic that arrives in bursts. Those callers do not share one auth model, and generation is too slow to sit on every request thread.

```mermaid
flowchart TB
  subgraph ingress [Ingress]
    DASH[Dashboard]
    CRMUI[CRM cards and workflows]
    AUTO[Open API and automation platforms]
  end

  subgraph api [PDF Maker API]
    AUTH[Tenant resolution]
    SRC[Source adapters]
    MAP[Field mapping]
    GEN[Document generator]
    HIST[Run history]
  end

  Q[SQS]
  DLQ[Dead-letter queue]
  DB[(MongoDB)]
  OBJ[Object storage]
  EXT[CRM and data-source APIs]
  CONV[Conversion services]

  DASH --> AUTH
  CRMUI --> AUTH
  AUTO --> AUTH
  AUTH --> SRC
  SRC --> EXT
  SRC --> MAP
  MAP --> GEN
  AUTO --> Q
  Q --> GEN
  Q --> DLQ
  GEN --> CONV
  GEN --> OBJ
  AUTH --> DB
  HIST --> DB
```

## Service map

| Component | Responsibility |
| --- | --- |
| API | Templates, generation, billing, integrations |
| Tenant resolution | Dashboard session, API key, or CRM identity mapped to an owner |
| Source adapters | Fetch and normalize records from each CRM or data source |
| Mapping layer | Bind source fields to template variables |
| Generator | Merge data into the template, convert, store |
| Queue | Absorb automation bursts and retry failed jobs |
| Run history | Status, output URL, and source record for every run |
| Object storage | Generated files and template assets |

## Auth is part of the architecture

PDF Maker has three caller types:

| Caller | How tenancy is resolved |
| --- | --- |
| Dashboard user | Product session after identity login |
| CRM embed or workflow | Provider request verified, then mapped to a PDF Maker owner |
| Automation / Open API | API key scoped to the tenant |

If those paths generated documents under the wrong owner, the product would leak files and quotas. CRM embedding is therefore an identity problem first and a UI problem second.

## Generation flow

```mermaid
sequenceDiagram
  participant Caller
  participant API
  participant CRM
  participant Gen as Generator
  participant Store as Object storage
  participant Hist as Run history

  Caller->>API: Generate from template and record
  API->>API: Resolve tenant, check quota, refresh OAuth
  API->>CRM: Fetch record and related fields
  API->>API: Map fields onto template variables
  API->>Gen: Merge and convert
  Gen->>Store: Store PDF
  API->>Hist: Write status and file URL
  API-->>Caller: File URL or queued status
  API->>CRM: Optional write-back of the file
```

Preview uses the same mapping as generate. If preview and automation used different transforms, customers would approve one document and send another.

When a tenant is already generating, automation requests are queued and the run is marked in progress. The caller gets a durable status instead of a hung HTTP request. Failed jobs can be retried from the queue path; run history is what support and the customer both look at.

## What I built

- CRM source platform for GoHighLevel, HubSpot, Pipedrive, and Zoho CRM
- OAuth connect, field discovery, mapping, preview, and generate
- Shared connect / map / preview layer across those CRMs
- Dashboard and backend work for those integrations
- Write-back paths so a generated file can return to the originating CRM

## Backend design

| Concern | Design |
| --- | --- |
| Templates | Reusable document definitions with a source and field map |
| Tokens | Per-tenant OAuth credentials, refreshed on use |
| Mapping | Typed fields: text, date, image, line items, custom properties |
| Generation | Template merge, conversion, storage |
| Quotas | Plan limits checked before expensive generation |
| Async | Queue for burst automation; run history for visibility |
| Write-back | File URL returned to the CRM workflow or record |

The adapter layer is the maintainability boundary. HubSpot associations, GoHighLevel custom fields, Pipedrive deals, and Zoho modules are different shapes. The generator should see one mapped payload.

## Design choices

- **One generator, many ingress points.** Dashboard, CRM, and API should not fork document logic.
- **Mapping is a stored contract.** Templates stay reusable; source records stay outside the PDF engine.
- **Queue the slow path.** Conversion and CRM fetch should not define API latency for automation.
- **Record every run.** Generation without history cannot be supported or billed cleanly.
- **Write-back closes the loop.** A PDF that never returns to the CRM is only half an integration.
- **Keep PDF Maker and BoloSign separate.** Generation and signing change on different cadences; webhooks connect them.

At higher volume, generation workers should scale independently of the API, with per-tenant concurrency limits so one customer’s workflow cannot starve another’s preview. The queue and run-history model already points at that split.

## Deployment

The dashboard and API deploy separately. Generated files live in object storage. Production automation uses a queue. CRM apps are released through each marketplace and call back into the same API.

## Stack

Node.js, Express, MongoDB, React, AWS S3, AWS SQS, OAuth 2.0, CRM APIs.
