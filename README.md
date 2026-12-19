# Production Architecture

Public architecture notes for production systems I designed and shipped.

I'm **Rahul Batra**, a full-stack engineer with a backend and systems focus. I spent three years at BoloSign building production SaaS across API, web, mobile, and integrations. I also designed and launched **SheetSyncers** independently.

The production repositories are private. This repo is the public record: system shape, service boundaries, data flow, async design, and the decisions that made each product hold up in production. It does not include source code, credentials, customer data, or internal implementation detail.

## Case studies

| System | Role | Architecture |
| --- | --- | --- |
| [BoloSign platform](case-studies/bolosign-platform.md) | Full Stack Software Engineer | Scaled modular monolith with extracted async services |
| [BoloSign mobile](case-studies/bolosign-mobile.md) | Full Stack Software Engineer | Native client architecture on a shared multi-tenant API |
| [PDF Maker](case-studies/pdf-maker.md) | Full Stack Engineer | Multi-ingress document service with queue-backed generation |
| [SheetSyncers](case-studies/sheetsyncers.md) | Founder and engineer | Sync platform with a worker-based scale architecture |

Start with **BoloSign platform** if you want the largest production system. Start with **SheetSyncers** if you want the product I owned end to end.

## How to read these

Each study is written the way I would walk a senior engineer through a system:

1. What the product does
2. Architecture style and why that shape was chosen
3. Service map and data plane
4. The flows that actually stress the system
5. What I built
6. Backend, reliability, and deployment

Diagrams show real boundaries. They omit hostnames, credentials, and internal implementation.

## Links

[Portfolio](https://rahulbatra.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/rahulbatra06/) · [BoloSign](https://www.bolosign.com/) · [PDF Maker](https://www.thepdfmaker.com/) · [SheetSyncers](https://www.sheetsyncers.com/)
