# BoloSign mobile

[All case studies](../README.md) · [bolosign.com](https://www.bolosign.com/) · Full Stack Software Engineer

## Context

BoloSign Mobile is the iOS and Android client for the same e-sign platform as the web dashboard. A user signs in, uploads or receives a document, places fields, sends for signature, and works an inbox of assigned documents.

I built and launched this React Native app and owned a large part of its production lifecycle: PDF workflows, authentication, subscriptions, and store releases. The interesting architecture is not “a mobile UI.” It is a second client that must stay consistent with a multi-tenant signing backend.

## Architecture style

The app is a **native client on a shared platform API**. Document state, signing order, quotas, and finished PDFs live on the server. The phone owns interaction, local session, file cache, and store billing.

That split is deliberate. If mobile kept its own document database, web and mobile would drift on legal signing state. If mobile proxied every PDF byte through the JSON API, uploads would be slow and fragile. The client therefore talks to three backends of a sort: identity, the product API, and object storage.

```mermaid
flowchart TB
  subgraph device [Device]
    UI[App shell and navigation]
    ED[PDF editor]
    STATE[Session and query cache]
    SEC[Secure session storage]
    FILES[Local file cache]
  end

  subgraph platform [Platform]
    IDP[Identity provider]
    API[BoloSign API]
    STORE[Object storage]
    JOBS[Async document jobs]
    BILL[Billing webhooks]
  end

  subgraph native [Native services]
    PUSH[Push notifications]
    IAP[Store purchases]
  end

  UI --> STATE
  ED --> FILES
  ED --> STATE
  STATE --> SEC
  UI --> IDP
  IDP --> API
  STATE --> API
  ED --> STORE
  STORE --> API
  API --> JOBS
  UI --> PUSH
  PUSH --> API
  UI --> IAP
  IAP --> BILL
  BILL --> API
```

## Client layers

| Layer | Responsibility |
| --- | --- |
| Navigation | Auth, inbox, templates, editor, paywall, settings |
| Editor | Render PDF, place fields, send or sign |
| State | Owner, workspace, document lists, editor session |
| Storage | Session secrets separate from ordinary cached state |
| Files | Download for editing, upload through short-lived URLs |
| Platform | Push, deep links, in-app purchases, release updates |

## Flows

### Session bootstrap

```mermaid
sequenceDiagram
  participant App
  participant IdP as Identity provider
  participant API
  participant Secure as Secure storage
  participant Billing

  App->>IdP: Sign in
  IdP-->>App: Identity token
  App->>API: Create or restore owner session
  API-->>App: Session, workspace, entitlements
  App->>Secure: Persist session
  App->>Billing: Bind store identity to owner
  App->>API: Workspace-scoped document requests
```

Cold start restores the session, reloads the owner, and only then renders tenant data. A failed session fails closed: the app logs out rather than showing another workspace’s documents.

### Create, edit, send

1. User picks, scans, or shares a PDF into the app.
2. The file is uploaded to object storage with a short-lived URL.
3. The editor downloads the PDF, reads page geometry, and places fields.
4. Send goes to the API. Reminders, completion, and the finished PDF stay on the platform job path.

The editor is the hard client problem. Field positions have to survive zoom, page size, and device width, then match what the backend will stamp onto the finished PDF. The phone is a view over the same document schema the web editor writes.

### Inbox and notifications

Assigned documents are a query against the API, not a local mailbox. A push notification can open a deep link, but navigation is not authorization. The app still loads the document through a workspace-scoped request.

## What I built

- Cross-platform Signature app in React Native and Expo
- Document upload, viewing, field placement, and signing
- Authentication, push, and subscription flows
- App Store and Google Play release ownership
- Production fixes required to keep both platforms shippable

## Backend relationship

Mobile engineering on this product is backend-aware:

- Every authenticated call carries session and workspace scope
- Large files bypass the JSON API and go to object storage
- Entitlements are confirmed by server-side billing webhooks, not only by the store UI
- Completion, audit logs, and CRM export happen on the platform, not on the device
- Workspace switch invalidates cached tenant data

## Design choices

- **One API for web and mobile.** Signing state cannot fork by client.
- **Secure storage for session material.** Tokens do not belong in ordinary app persistence.
- **Presigned upload.** The API authorizes; storage carries the bytes.
- **Server-owned completion.** The phone can collect a signature; it should not be the system of record for a finished contract.
- **Release as architecture.** Native modules, store policy, and billing make mobile a deployment system, not only a UI.

## Deployment

```text
Native change  -> Expo / EAS build -> App Store and Play
JS-only fix    -> over-the-air update path
Documents      -> remain on the BoloSign API and object storage
Entitlements   -> store purchase -> billing provider -> API webhook
```

## Stack

React Native, Expo, TypeScript, Redux Toolkit, Firebase Auth, RevenueCat, push notifications, EAS.
