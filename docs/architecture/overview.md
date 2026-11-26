# System Architecture Overview

> Replace the placeholders below as repositories are added to `repos.json`. Both teammates and AI agents read this document to understand system boundaries and data flow.

## Domain & Repository Map

| Repository | Group | Responsibility | Tech Stack | Upstream / Downstream Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| _example-api_ | `backend` | Core REST/gRPC API | _e.g., Go / Python / Node_ | Depends on _example-core_ |
| _example-web_ | `frontend` | Customer web dashboard | _e.g., TypeScript / React_ | Calls _example-api_ |

## High-Level Data Flow

```mermaid
flowchart LR
  Client["Frontend / Clients"] --> API["Backend APIs"]
  API --> DB[("Primary Datastore")]
  API --> Events["Async Workers / Queue"]
```

## Shared Cross-Repo Conventions

- **Authentication & Identity**: _Document how tokens/identities pass across services._
- **API & Schema Contracts**: _Document OpenAPI / Protobuf / GraphQL conventions._
- **Environments**: _Document local dev, staging, and production topology._
