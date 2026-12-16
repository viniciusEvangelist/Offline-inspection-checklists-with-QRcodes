# Offline Inspection Checklists with QR Codes

An offline-first app for equipment inspections. Stick a QR code on each machine, fill in its checklist on your phone with no signal, and let it sync when the connection comes back.

> **Status:** documentation phase, milestone M0. There is no code yet. This README describes what is being built.
>
> **Documentation:** <https://viniciusevangelist.github.io/Offline-inspection-checklists-with-QRcodes/>, published from the [`docs`](https://github.com/viniciusEvangelist/Offline-inspection-checklists-with-QRcodes/tree/docs) branch.

## The problem

Maintenance and audit inspections often happen where the connection is poor: factory floors, basements, pump rooms, remote sites. Paper checklists get lost, have to be retyped later and are hard to audit. Most web forms simply stop working without a connection.

## What it does

**Managers (web)**

- Register equipment and print QR code labels.
- Build checklist templates and publish versions of them.
- Review inspections, spot non-conformities and download PDF reports.

**Technicians (phone, installable PWA)**

- Scan the QR code on a machine to open its checklists.
- Answer items: yes/no/N/A, a number with an acceptable range, text, single choice or photo.
- Keep working with no connection. Everything is queued on the device and synced automatically.

## How it works

```mermaid
flowchart LR
    subgraph phone["Technician's phone (PWA)"]
        ui["Checklist screens"] <--> idb[("IndexedDB<br/>cache + outbox")]
    end
    subgraph server["Server"]
        api["FastAPI"] --> db[("PostgreSQL")]
        api --> files[("Photo storage")]
        api --> pdf["PDF reports<br/>(WeasyPrint)"]
    end
    admin["Manager web app"] --> api
    idb <-->|"sync when online"| api
```

The phone downloads the equipment list and the published templates, and sends back inspections and photos.

### Offline-first design

- **Submitted inspections never change.** A correction is a new inspection that points to the previous one, so there are no edit conflicts to merge.
- **IDs are generated on the device and uploads are idempotent.** Each inspection gets a UUID on the phone and is sent with `PUT /inspections/{id}`. Retrying after a dropped connection never creates duplicates.
- **Templates are versioned.** Each inspection points to the exact template version it was filled in with, so editing a template never breaks old records.
- **An outbox lives in IndexedDB.** Photos are compressed on the device and uploaded separately. An inspection counts as complete only when all its photos have arrived. An expired session never discards the queue.
- **The QR code holds a URL** (`https://<host>/e/<public-id>`). The phone's regular camera opens the right page, and the in-app scanner reads the ID without a connection.

```mermaid
sequenceDiagram
    actor T as Technician
    participant P as PWA
    participant Q as IndexedDB outbox
    participant A as API
    T->>P: Scans the QR code on a machine
    P->>Q: Loads the equipment and its template from the cache
    T->>P: Fills in the checklist and takes photos
    P->>Q: Saves the inspection with a device-generated UUID
    Note over P,A: Later, when the connection is back
    Q->>A: PUT /inspections/{id}
    A-->>Q: 201 Created, or 200 if it was already received
    Q->>A: PUT /inspections/{id}/photos/{photo_id}
    A-->>Q: 201 Created
    Q->>Q: Marks the inspection as synced
```

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | React, TypeScript, Vite, vite-plugin-pwa (Workbox), Dexie (IndexedDB) |
| QR scanning | `BarcodeDetector` API where available, `@zxing/browser` as a fallback |
| Backend | FastAPI, SQLAlchemy 2, Alembic, Pydantic |
| Database | PostgreSQL |
| Photos | Local disk behind a storage interface, S3-compatible later |
| PDF reports | WeasyPrint |
| Tests | pytest, Vitest, Playwright (including offline end-to-end tests) |
| Dev and CI | Docker Compose, GitHub Actions |

## Planned structure

```text
.
├── backend/            # FastAPI app, migrations and tests
├── frontend/           # React PWA: /admin for managers, /field for technicians
├── docker-compose.yml
└── .github/workflows/  # CI
```

The documentation, including the architecture decision records, lives on the `docs` branch.

## Roadmap

### MVP

- [ ] **M0 – Documentation:** product vision, requirements with acceptance criteria, architecture, Figma prototype, first ADRs, documentation site published
- [ ] **M1 – Foundations:** repository structure, Docker Compose, CI
- [ ] **M2 – Equipment and QR labels:** authentication, equipment registry, printable QR labels (PDF)
- [ ] **M3 – Checklist templates:** template editor, versioning, server-side validation of answers
- [ ] **M4 – Offline field app:** installable PWA, offline data package, QR scanner, outbox, sync, photos
- [ ] **M5 – Results:** inspection list with filters, PDF report, highlighted non-conformities
- [ ] **M6 – Release:** deployment, demo company with sample data, offline end-to-end test, screenshots

### After the MVP

- Inspection schedules and overdue alerts
- Work orders opened from non-conformities
- Conditional items (show an item only when another one fails)
- Signatures
- Dashboard with indicators
- Native app with Capacitor
- Sign-up for multiple companies

## Getting started

Not runnable yet. Milestone M1 adds a Docker Compose setup, and its instructions will live here.

## Workflow

### Branches

| Branch | Purpose |
|---|---|
| `main` | Stable code. Receives `develop` at the end of each milestone, tagged `v0.N`. |
| `develop` | Code integration. Every code pull request targets it. |
| `docs` | Documentation site (MkDocs). Every documentation pull request targets it. It never merges into the code branches. |
| `gh-pages` | The published site, generated from `docs` by CI. Never edit it by hand. |
| `<type>/issue-<N>-<slug>` | Short-lived work branch, for example `feat/issue-12-qr-labels` off `develop` or `doc/issue-3-product-vision` off `docs`. |

Types: `feat`, `fix`, `test`, `refactor`, `chore` for code, and `doc` for documentation. Git cannot have a branch named `docs` and branches under `docs/` at the same time, so documentation branches use `doc/`.

### Day to day

1. Every task is an issue.
2. Branch off `develop` for code or `docs` for documentation:

   ```bash
   git fetch
   git switch --no-track -c feat/issue-12-qr-labels origin/develop
   git switch --no-track -c doc/issue-3-product-vision origin/docs
   ```

3. Write commits with [Conventional Commits](https://www.conventionalcommits.org/), for example `feat(field): queue inspections in IndexedDB`.
4. Open a pull request into `develop` (code) or `docs` (documentation) with `Closes #12` in the description.
5. The other team member reviews it, and CI must pass before merging.

## Team

| Name | GitHub |
|---|---|
| Vinicius Evangelista Borges Pinto | [viniciusEvangelist](https://github.com/viniciusEvangelist) |
| Geovanna De Paula Medeiros | [gimedeiross](https://github.com/gimedeiross) |

## Background

The idea comes from earlier work on an inspection system for an industrial client at a junior enterprise. This repository is an independent implementation, written from scratch, with no code, design or data from that project.
