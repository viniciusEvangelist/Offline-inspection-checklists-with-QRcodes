# Architecture

!!! warning "Draft"
    To be written in milestone M0. The overview below comes from the README and is the starting point.

## Overview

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

## Components

<!-- Frontend (manager area and field app), API, database, photo storage, PDF generation: what each one does and what it talks to. -->

## Data model

<!-- An entity-relationship diagram (Mermaid erDiagram) of organizations, users, equipment, templates, template versions, inspections and photos. -->

## API

<!-- The main endpoints. FastAPI generates the full OpenAPI spec; link it here once it exists. -->

## Offline sync

<!-- The core of the project: what the phone downloads, how the outbox works, why retries are safe, what happens to photos and to expired sessions. Link the decision record behind each choice. -->

## Security

<!-- Authentication, roles (manager, technician), what is stored on the phone and for how long. -->

## Deployment

<!-- Where each part runs and how a release reaches it. -->

## Tests

<!-- Unit, integration, and the Playwright end-to-end test that takes the browser offline. -->
