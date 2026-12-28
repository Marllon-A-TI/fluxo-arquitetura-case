# Fluxo Ecosystem: architecture case study

[Versão em português](README.md)

> This repository is **documentation only**. It contains no product code, keys, internal endpoints or secrets. Fluxo's source code is proprietary and private.

**Live product:** [erpfluxo.com.br](https://erpfluxo.com.br)
**Demos:** [Pet Shop](https://erpfluxo.com.br/demo/petshop/) · [Grooming](https://erpfluxo.com.br/demo/banho-tosa/) · [Cosmetics](https://erpfluxo.com.br/demo/perfumaria/)
**Author:** Marllon Araújo de Oliveira, creator and sole engineer of the product

## The problem

Neighborhood retailers (pet shops, grooming, produce markets, cosmetics stores) need an affordable management system that keeps working when the internet drops and that the owner can follow remotely. Typical options are either web-only (they stop offline) or isolated desktop apps (no remote view).

## The solution in one sentence

An **offline-first** ERP that runs on the store's computer and syncs with **serverless** services on Google Cloud, built on a core shared across business verticals.

## High-level view

```mermaid
flowchart LR
    subgraph Store["Store (Windows 10/11)"]
        APP["Local app<br/>Python 3.12 embeddable · Django · Waitress"]
        DB[("SQLite WAL")]
        LAN["Phones and other PCs<br/>Local Network Mode (QR Code)"]
        APP --- DB
        LAN -- store network --> APP
    end
    subgraph Cloud["Google Cloud"]
        RUN["Microservices on Cloud Run"]
        FS[("Firestore")]
        GCS[("Cloud Storage<br/>encrypted backups")]
        RUN --- FS
        RUN --- GCS
    end
    PWA["PWAs: Owner App · Catalog · Accountant · Partners · Grooming"]
    APP -- "syncs when online" --> RUN
    PWA --> RUN
```

## Product scope

- **12 verticals with published installers** on a shared, modular core (including Pet Shop, Grooming, Produce and Perfumery)
- **PWAs:** multi-store Owner App, Online Catalog, Accountant Portal and others
- **Distribution:** Windows installer (Inno Setup) with integrity verification

## Architecture decisions (public ADRs)

| ADR | Decision |
|---|---|
| [ADR-001](docs/adr/ADR-001-offline-first.md) | Offline-first point of sale with serverless sync |
| [ADR-002](docs/adr/ADR-002-pki-ed25519.md) | Licenses and updates signed with an Ed25519 PKI |
| [ADR-003](docs/adr/ADR-003-engenharia-financeira-decimal.md) | Money as `Decimal`/cents and race-condition protection |
| [ADR-004](docs/adr/ADR-004-laboratorio-appsec.md) | In-house AppSec (OWASP) and point-of-sale chaos lab: 322 scenarios, 0 open failures |
| [ADR-005](docs/adr/ADR-005-motor-midia-ffmpeg.md) | Media automation engine in Python + FFmpeg |

## Postmortems

| Case | Summary |
|---|---|
| [PM-001](docs/postmortem/PM-001-backup-reenvio-em-loop.md) | A silent error on the second backup copy caused a re-upload loop every 20 min; brought to zero with backoff and deduplication |

(ADRs are written in Portuguese.)

## Shared core

A versioned core (`fluxo-core`, Python/Django) holds what every vertical shares (sales, inventory, finance, cash register). Each vertical adds only its own domain rules, with no copied code. Verticals pin an exact core version, and core migrations are always additive.

## Application security

- Strict CSP (no inline JS/CSS) and locked-down CORS
- Defenses against XSS, CSRF, SSRF (including DNS rebinding and redirects), XXE, Formula/DDE injection, zip bombs, path traversal and cross-store IDOR
- Credential vault via Windows DPAPI and encrypted backups, with LGPD (Brazilian data protection law) in mind
- Supply chain: compiled bytecode, SHA-256 verification, Docker images pinned by `@sha256` digest and `--require-hashes` dependencies
- Security audit in an isolated lab and CVE remediation with `pip-audit`

## Quality

More than **3,500 automated tests**, covering the core, cloud, verticals, Central Panel, service contracts and visual E2E on desktop and mobile.

## Stack

Python · Django · SQLite (WAL) · Waitress · Google Cloud Run · Firestore · Cloud Storage · Docker · PWA · Inno Setup

## Contact

marllon.araujo.ti@gmail.com · [github.com/Marllon-A-TI](https://github.com/Marllon-A-TI)
