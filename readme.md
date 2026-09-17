# Remove Apache Thrift and Migrate to Direct Spring Service Calls

**Google Summer of Code 2026 · Eclipse SW360**

**Contributor:** Shivamrut ([@Shivamrut](https://github.com/Shivamrut))  
**Proposal:** [GSoC 2026 Proposal (Public)](https://github.com/Shivamrut/GSoC-26/blob/master/Shivamrut%20GSOC%202026%20Proposal%20Public.pdf)  
**Repository:** [eclipse-sw360/sw360](https://github.com/eclipse-sw360/sw360)  
**Report:** [Shivamrut/GSoC-26](https://github.com/Shivamrut/GSoC-26)

---

## 1. Overview

SW360's backend was built on Apache Thrift: generated RPC stubs, Thrift POJOs, and Tomcat-hosted Thrift services across more than twenty modules. The goal of this project is to replace that stack with Spring Boot REST services, plain Java types in a shared `service-api` library, and typed HTTP clients for inter-service communication.

The work was deliberately split into three phases:

| Phase | Scope | Status |
|-------|--------|--------|
| **1 — Transport layer** | Replace Thrift RPC with Spring Boot REST endpoints per service | Complete |
| **2 — REST client layer** | Centralize backend HTTP calls through shared pooled clients | Complete |
| **3 — Core Thrift migration** | Remove Thrift types from handlers, repositories, and call sites | ~80% complete |

The project was originally scoped for 12 weeks. After the transport layer was finished, it became clear that removing Thrift from the data and handler layers was a much larger effort than initially estimated. The timeline was extended to 16 weeks (submission deadline: 21 September 2026), with agreement that remaining work would continue beyond GSoC with maintainer support.

---

## 2. Background and Motivation

Each SW360 backend service — users, licenses, components, projects, and others — ran as a separate WAR exposing a Thrift servlet. Callers (resource-server, scheduler, datahandler utilities) used Thrift HTTP clients. Types were generated from `.thrift` IDL files at build time.

This created several problems:

- **Build complexity:** The Thrift compiler and generated code were required for every build.
- **Inconsistent architecture:** The resource-server already used Spring Boot REST, but backend services did not.
- **Harder maintenance:** Debugging, testing, and onboarding required understanding both Thrift RPC semantics and Spring patterns.

The migration target is a backend where every service is a standard Spring Boot application speaking JSON, sharing POJOs from `service-api`, and communicating through typed REST clients — with no Thrift runtime dependency.

---

## 3. Phase 1 — Transport Layer Migration

### 3.1 Approach

Each service was migrated independently, following a repeatable pattern:

1. Replace the Thrift servlet with Spring Boot REST controllers.
2. Keep handler and repository logic largely unchanged.
3. Add a REST client in the datahandler library for callers.
4. Merge one service (or a tightly coupled pair) per pull request.

Services were migrated in order of increasing complexity: health and configurations first, then search, changelogs, schedule, cvesearch, and other smaller modules, followed by users, licenses, components/projects, vulnerabilities, moderation, and licenseinfo.

### 3.2 Key technical decisions

**Connection pooling from the start.** The first migration PR established Apache HttpClient 5 with a `PoolingHttpClientConnectionManager` instead of the default JDK `RestClient`. Timeout and pool-size properties were aligned with the existing Thrift client configuration in `sw360.properties`. Every subsequent service inherited this pattern.

**`service-api` as the shared type system.** A new library (`libraries/service-api`) was introduced with plain Java POJOs replacing Thrift-generated structs, enums, and unions across all 29 IDL files — 155+ types in total. These POJOs use Lombok and Jackson annotations and serve as the target type system for the entire migration.

**Bridge pattern at service boundaries.** While services were migrated one at a time, handlers in an already-migrated service still needed to call services that had not yet been migrated. The solution was intentional Thrift↔POJO conversion at the call boundary only. This allowed incremental merges without blocking on a single large change. These bridges are being removed in Phase 3.

**`UserUtils` for request identity.** Early migrations exposed a cross-cutting issue: Thrift passed `User` objects as RPC parameters, but REST passes identity via HTTP headers (`X-User-*`). Different controllers built `User` objects inconsistently — some passed `null`, others omitted required fields like department. A shared `UserUtils` was introduced in the schedule migration PR to standardize user construction from headers across all migrated controllers.

### 3.3 Notable challenges

**Tightly coupled services migrated together.** Components and projects share release graphs, linking, export paths, and moderation triggers. Migrating one without the other would leave the system in a fragile half-state. Both were migrated in a single PR ([#4338](https://github.com/eclipse-sw360/sw360/pull/4338)).

**Legacy IDL inconsistencies.** The `wsimports` service uses types from `projectimport.thrift`, but some methods in that IDL belong to a separate `bdpimports` service that `wsimports` does not implement. Clarifying this required mentor input before the migration could proceed cleanly.

**ECA and rebase overhead.** Several PRs were delayed by Eclipse Contributor Agreement signing issues and frequent rebases as the main branch moved forward with other contributors' work.

### 3.4 Outcome

By end of July 2026, all 22 backend services were running as Spring Boot REST WARs. Twenty migration PRs were merged. Thrift stubs were no longer used at the transport layer, but Thrift types remained throughout handler, repository, and utility code.

---

## 4. Phase 2 — REST Client Consolidation

### 4.1 Problem

After Phase 1, every service had its own REST client module or ad-hoc `RestClient` usage. Resource-server, `SW360Utils`, the scheduler, and moderation code each created or injected clients independently. There was no shared connection pool, no consistent timeout configuration, and no factory pattern for non-Spring callers.

### 4.2 Solution

PR [#4398](https://github.com/eclipse-sw360/sw360/pull/4398) introduced a centralized client infrastructure in `libraries/datahandler`:

**`BackendRestClients`** — a single JVM-wide `RestClient` backed by HttpClient 5 with connection pooling. Pool size, timeouts, idle eviction, and proxy settings are read from `sw360.properties`, with fallback to the existing Thrift property names for backward compatibility.

**`*Clients` factories** — one factory per service (`ComponentClients.get()`, `LicenseClients.get()`, etc.). Each factory provides a lazy singleton with a Thrift-free interface (`*Client`) and HTTP implementation (`*ServiceRestClient`). Non-Spring code (`SW360Utils`, schedule jobs, mail handlers) can call backends without Spring dependency injection.

**Caller rewire** — resource-server, `SW360Utils`, schedule, fossology, and moderation were updated to use the shared factories. The resource-server's local `RestClient` bean was removed. The standalone `users-rest-client` module was consolidated into datahandler.

This was the largest single PR of the project: 108 files changed, +8,453 / −3,180 lines. It was approved with the note that it was a major refactor requiring trust built from six weeks of smaller, reviewed PRs.

### 4.3 Outcome

All inter-service HTTP traffic now flows through one pooled client with consistent configuration. Thrift stubs are fully removed from call sites. The backend communicates entirely over REST at the transport level.

---

## 5. Phase 3 — Core Thrift Migration

Phase 3 is where the project currently stands. Transport and clients are done; the remaining work is removing Thrift types from the application layer itself — handlers, repositories, converters, importers, exporters, and search/moderation paths.

### 5.1 The CouchDB compatibility problem

Once transport migration was complete, a fundamental blocker emerged: **CouchDB documents are stored in Thrift's JSON serialization shape**, which does not map 1:1 to plain POJO serialization. Differences are especially pronounced in Thrift unions (e.g. `Source`, `UsageData`) and metadata fields like `issetBitfield` / `__isset_bitfield`.

Four approaches were evaluated:

| Option | Description | Trade-off |
|--------|-------------|-----------|
| Bulk DB migration | Rewrite all existing documents to POJO JSON | Clean long-term, but risky and operationally heavy |
| Dual-read / dual-write | Support both formats simultaneously | Works, but two formats coexist indefinitely |
| Storage codecs at repository boundary | POJOs in Java; convert to/from Thrift JSON only at CouchDB read/write | No data migration; custom codec logic required |
| Thrift-shaped POJO fields (`setField_`, `value_`) | Make POJOs mirror Thrift JSON structure | Storage quirks leak into the domain model |

The agreed approach combines options 1 and 3 into **lazy migration**:

1. Read Thrift-shaped CouchDB JSON into clean POJOs (Gson drops unknown meta fields like `issetBitfield`).
2. Work with clean POJOs in handlers and services.
3. On save, write POJO JSON back to CouchDB — the document cleans up over time.
4. The next read is already clean.

Conversion is limited to the repository/Cloudant boundary. `DatabaseConnectorCloudant` maps `id`/`revision` POJO fields to CouchDB `_id`/`_rev` on write and back on read.

This was piloted end-to-end on the configurations service. Live read/write against CouchDB confirmed that stored document shape stays compatible and no bulk migration script is needed.

### 5.2 Validation and testing

**Direct Gson deserialization.** A key validation step was reading real CouchDB documents that still contained `issetBitfield` metadata and deserializing them directly into `service-api` POJOs — without a Thrift `TBase` round-trip. This worked. As a result, defensive stripping of `issetBitfield` on save and the `sw360Storage: "pojo"` classification stamp were removed.

**End-to-end Playwright suite.** The frontend E2E test suite was run against the migrated backend on a 12-core machine:

| Mode | Workers | Runtime | Passed | Failed | Flaky |
|------|---------|---------|--------|--------|-------|
| Parallel | 11 (cores − 1) | ~9.9 min | 621 | 21 | 9 |
| Serial | 1 | ~23.7 min | 646 | 10 | 0 |

Parallel execution was faster but noisy under load (license/vulnerability create timeouts, list UI flakes). Serial execution was stable. The remaining serial failures were frontend test configuration issues (role-based access tests running as admin, UI selector mismatches) — not backend mapping problems.

### 5.3 Migration progress tracking

To measure Phase 3 progress objectively, a build-time report script (`scripts/thrift-migration-report.py`) was added. It counts remaining Thrift reference calls across the codebase and writes a summary to the GitHub Actions job summary.

The initial number was lower than expected because the scope of internal Thrift usage — handlers, converters, importers, exporters, search, moderation — was broader than the transport-layer count suggested. Progress accelerated once the foundation (lazy migration, `service-api` types, `FieldAccessor` for `_Fields` replacement) was in place.

### 5.4 Current work

The open PR ([#4454](https://github.com/eclipse-sw360/sw360/pull/4454), `thrift/core`) covers the core handler migration:

- Users, components, projects, licenses, packages, vendors, and changelogs handlers now operate on `service-api` POJOs.
- `FieldAccessor` / `PojoFields` replace Thrift `_Fields` enum usage for dynamic field access.
- Enum labels and status types (`RequestStatus`, `AddDocumentRequestSummary`, etc.) moved into `service-api`.
- Thrift converter bridges at service edges are being removed.
- Component and release migration is complete, including downstream call sites.

A separate open PR ([#4410](https://github.com/eclipse-sw360/sw360/pull/4410)) addresses backend service authentication. The initial approach (shared-secret header with constant-time comparison) was revised after review toward RFC 8693 token exchange using SW360's existing authorization-server — short-lived internal JWTs with audience and scope validation.

---

## 6. Architecture Summary

```
  Phase 1 (complete)          Phase 2 (complete)           Phase 3 (in progress)
  ─────────────────           ──────────────────           ─────────────────────

  Thrift servlet    ──▶  Spring Boot REST controller
  per service WAR          per service WAR

  Thrift HTTP stub  ──▶  *Clients factory       ──▶  Handler uses service-api POJO
  per caller               + BackendRestClients          (not Thrift type)
                           (shared pool)

  Thrift POJO in    ──▶  Bridge conversion      ──▶  Lazy CouchDB migration
  handler/repository       at call boundary            (Thrift JSON → POJO JSON
                                                         on read/write)
```

---

## 7. Deliverables

| Deliverable | Planned | Status |
|-------------|:-------:|:------:|
| Migrate all backend services to Spring Boot REST (Phase 1) | Yes | Done |
| Shared REST client pool and factories (Phase 2) | Yes | Merged |
| `service-api` POJO library (155+ types) | Yes | Done |
| `UserUtils` for consistent REST user identity | Yes | Done |
| CouchDB lazy-migrate for POJO storage | Yes | Done |
| Core handler Thrift-to-POJO migration (Phase 3) | Yes | In review (~80%) |
| Migration progress report script | No (added) | Done |
| Backend service authentication | Yes | Designed, open PR |
| Remove Thrift from Maven build / Docker | Yes | Remaining |
| Full E2E validation on migrated stack | Yes | Ongoing |

---

## 8. What Remains

The following work continues beyond the GSoC submission deadline, with maintainer agreement:

- Merge and stabilize the `thrift/core` PR (core handler POJO migration).
- Complete Thrift reference removal in converters, importers, exporters, search, and moderation paths (targeting full removal, currently at ~80% by reference count).
- Implement backend service authentication via RFC 8693 token exchange.
- Remove Thrift compiler, generated code, and runtime from the Maven build and Docker images.
- Run the full Playwright E2E suite as a final validation gate before each major merge.

---

## 9. Key Takeaways

**Incremental migration beats big-bang.** Migrating 22 services one PR at a time, with bridge conversions at boundaries, kept the main branch deployable throughout. A single large PR would have been unreviewable.

**Transport migration is the easy part.** Replacing Thrift RPC with REST endpoints was straightforward once the pattern was established. Removing Thrift from the data layer — where CouchDB documents, union types, and `_Fields` enums are deeply embedded — is where most of the remaining effort lives.

**Lazy CouchDB migration avoids operational risk.** Rewriting every document in every database would be risky for production deployments. Converting on read and writing clean POJO JSON on save achieves the same end state without a maintenance window.

**Measure progress objectively.** The migration report script provided a concrete metric when subjective "how far along are we?" questions arose. It also revealed that internal Thrift usage was roughly twice as widespread as the service count suggested.

---

## 10. Acknowledgements

Thanks to the SW360 mentor team for their availability, guidance and support throughout the journey. It is not just another project for me because of so many interesting and challenging problems I got to solve along with the mentors. Thanks to the Eclipse SW360 community for maintaining a codebase that, despite its size, has consistent enough patterns to migrate service by service.

---

*This report covers work from May 2026 through September 2026. The project is approximately 80% complete; remaining Thrift removal will continue with maintainer support after the GSoC submission deadline.*

---
