# jspl-transport-management — Implementation Roadmap

**Canonical roadmap** · Baseline date: 2026-12-14 · State: **IN PROGRESS — P0 security blocker identified**

Repository: `binesheb/jspl-transport-management`. Confirm project purpose, users, supported platforms, data sensitivity, integrations, constraints and lifecycle from committed evidence; do not invent scope or mark untested work complete.

## Industry engineering baseline

Apply the relevant controls, not every control indiscriminately:
- [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — secure SDLC: prepare, protect, produce, respond.
- [OWASP ASVS 5.0.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [Cheat Sheets](https://cheatsheetseries.owasp.org/) — web/API security; select a risk-based verification level.
- [CWE](https://cwe.mitre.org/) — weakness taxonomy.
- [SLSA v1.2](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) — source/build/release supply-chain controls.
- Relevant [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) and vendor/platform hardening guidance.
- Adapt for mobile, desktop, embedded, infrastructure, data and docs-only projects. No certification or compliance claim is implied.

## Requirements and design

- [ ] Locate authoritative PRD/product brief or record PRD NOT PRESENT and decision whether needed.
- [ ] Trace each requirement to code/config, test and acceptance evidence; reconcile stale/conflicting docs.
- [ ] Document system context, interfaces, data classification, trust boundaries, threat model and failure modes.
- [ ] Maintain architecture and ADRs; cross-link existing plans and keep this file as the canonical implementation roadmap.

## Delivery phases

| Phase | Deliverable / gate | Status |
|---|---|---|
| P0 Discovery | Inventory requirements, code, tests, dependencies, workflows, deployment and docs | NOT ASSESSED |
| P1 Design | Architecture, threat model, data flows, ADRs, acceptance criteria | NOT ASSESSED |
| P2 Foundation | Reproducible build, configuration/secrets handling, CI and test harness | NOT ASSESSED |
| P3 Implementation | Traceable features and fixes; acceptance tests pass | NOT ASSESSED |
| P4 Assurance | Security, SCA, static, integration, performance and recovery tests as applicable | NOT ASSESSED |
| P5 Release | Version, release notes, SBOM, provenance/signing where feasible, deploy/rollback | NOT ASSESSED |
| P6 Operations | Monitoring, alerting, backups, restore, support and vulnerability response | NOT ASSESSED |

## Security, privacy and resilience

- [ ] Threat model assets, entry points, trust boundaries and abuse scenarios.
- [ ] Review authentication, authorization, least privilege and tenant/site isolation where applicable.
- [ ] Validate input/output, injection, file handling, rate limiting and abuse controls.
- [ ] Scan secrets and protect credentials in code, logs, images, CI and artifacts; define rotation and incident response.
- [ ] Review encryption, keys/certificates, data minimization, retention, deletion and audit trails.
- [ ] Review dependencies, provenance, licenses, patch policy, CI permissions, protected branches and workflow pinning.
- [ ] Review host/container/network exposure, service accounts, permissions and backup/recovery as relevant.
- [ ] For mobile/device/firmware: assess device identity, transport security, update signing, anti-rollback and local data protection as relevant.
- [ ] Record each issue with stable ID, severity, confidence, file/line evidence, impact, standard mapping, remediation, testable verification and residual risk.

## Verification and release gates

- [ ] Unit, integration, end-to-end and negative/authorization tests.
- [ ] Static analysis, lint/type checks, dependency/SCA, license and secret scans.
- [ ] IaC/container/device/configuration scans where applicable.
- [ ] SBOM and artifact integrity/provenance; signing where supported.
- [ ] Compatibility, performance, accessibility and resilience checks as applicable.
- [ ] Migration, backup/restore, rollback and DR rehearsal for stateful services.
- [ ] CI evidence and documented release approval; unresolved blocking findings prevent production release.

## Operational and documentation deliverables

Document install/configuration, prerequisites, ports/network flows, secret provisioning, data persistence, migrations, health checks, logs/metrics/alerts, backups, restore, upgrade, rollback, support and end-of-life. Maintain one authoritative PRD, architecture/ADR, SECURITY, test, install, operations/recovery and troubleshooting guide where needed. Cross-link and avoid conflicting copies.

## Task register

Statuses: **NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK**. VERIFIED requires implemented fix plus test/evidence, reviewer and date. Accepted risk requires rationale, approver and review date.

| ID | Work item | Priority | Status | Acceptance evidence |
|---|---|---|---|---|
| ENG-001 | Repository, PRD and requirements baseline | High | NOT ASSESSED | Inventory and traceability |
| SEC-001 | Threat model and applicable security review | High | NOT ASSESSED | Threat model and mapped test results |
| QA-001 | Automated quality/security gates | High | NOT ASSESSED | Passing CI evidence |
| OPS-001 | Deployment, rollback and recovery validation | High | NOT ASSESSED | Rehearsal or justified N/A |

For every finding add severity, confidence, path/line, evidence, impact, control mapping, remediation, verification, dependency, owner only if known and residual risk.

## Change control

Safe documentation-only changes are allowed. Production, credentials, personal data, network exposure, firmware, destructive migrations and persistent storage require explicit approval, backup, change plan and rollback. Never claim fixes without implementation and verification. Reassess each audit cycle; preserve history.

## Review log

| Date | Result |
|---|---|
| 2026-12-14 | Standard roadmap baseline created; project-specific state remains NOT ASSESSED pending evidence-based review |


## Evidence-based security findings — 2026-12-14

| ID | Severity | Finding | Evidence | Status | Tracking |
|---|---|---|---|---|---|
| TRANSPORT-SEC-001 | P0 | Unauthenticated API and anonymous MQTT | deployment/mosquitto/mosquitto.conf enables allow_anonymous true on 0.0.0.0:1883; docker-compose publishes MQTT/API/dashboard ports on host interfaces; backend/app/main.py exposes driver/location/booking operations without auth dependencies and wildcard CORS. | OPEN — no fix claimed | https://github.com/binesheb/jspl-transport-management/issues/17 |

### Required release gate
Do not use real employee/customer data, production credentials, or public network exposure until this finding is remediated and verified with negative tests, network checks, and CI evidence. See the linked issue for required remediation and acceptance criteria.


## CI verification update — 2026-12-14

- Security configuration checks passed on PR #18 head commit `0e928577694a6fcc59c602ca0082e5ae754ad431` ([run 49338368995](https://github.com/binesheb/jspl-transport-management/actions/runs/49338368995)).
- Arduino IDE build passed ([run 49338368965](https://github.com/binesheb/jspl-transport-management/actions/runs/49338368965)).
- ESP32 firmware build failed ([run 49338368964](https://github.com/binesheb/jspl-transport-management/actions/runs/49338368964)): PlatformIO resolved Espressif32 9.0.0 / Arduino framework 4.0.0, where `mbedtls/sha256.h` is missing for `src/ota.cpp`. Fix toolchain/API compatibility and rerun target-board build.
- The loopback/private-network Compose boundary is only a partial mitigation. Issue #17's API auth/RBAC and MQTT credential/ACL requirements remain P0 and open; no production deployment approval.


## Security remediation register

See the canonical [Security Remediation Roadmap](SECURITY-REMEDIATION-ROADMAP.md) for TRANSPORT-SEC-001 through TRANSPORT-SEC-003. These remain OPEN; do not deploy the POC API, anonymous MQTT broker or insecure OTA path to untrusted networks or production devices.


## Audit refresh — 2026-12-15

Targeted default-branch review inspected the PRD, README, architecture, canonical security roadmap, FastAPI backend entry point/config/MQTT publisher, tests, dependency list, Dockerfiles/Compose, Mosquitto configuration, ESP32 OTA implementation, CI workflows and bootstrap script. Findings TRANSPORT-SEC-001 through TRANSPORT-SEC-003 were re-confirmed; TRANSPORT-SEC-004 was added for shell interpolation of workflow_dispatch input in `.github/workflows/esp32-release.yml`. See [Security Remediation Roadmap](SECURITY-REMEDIATION-ROADMAP.md) for evidence and acceptance tests.

### Additional delivery observations
- Backend tests exist (`backend/tests/test_field_poc.py`, `test_health.py`) and a backend test workflow exists; this review did not execute them.
- The backend test workflow grants `contents: read`, but `actions/setup-python@v5` is tag-pinned rather than full-SHA pinned; record as supply-chain hardening work, not a confirmed compromise.
- The ESP32 release workflow uses `contents: write` at job scope and a tag reference for `arduino/setup-arduino-cli@v2`; review pinning and permission minimization before production release.
- `.env.example` intentionally contains a placeholder password. It is not proof of a live secret, but must never be used unchanged; `backend/app/config.py` also has a development fallback database URL. Production configuration must fail closed.
- Existing docs describe the first gate counter as local/offline-first, while cloud-connected fleet dispatch is a later phase. Keep those lifecycle boundaries explicit and do not treat the cloud platform as production-ready based on the pilot documentation.

### Release blockers
The API has no visible authentication/authorization dependency on the inspected driver, booking, showroom, bus, trip and event operations; MQTT allows anonymous access; and the OTA transport does not authenticate the TLS peer or publisher. Keep the release gate closed for real staff/location data and untrusted network exposure until all four security findings are remediated and their negative tests pass.

No code or deployment changes were made. No tests/scans were run. No finding is VERIFIED.


## Default-branch reassessment — 2026-12-15

### Scope and evidence inspected

The complete recursive tree contained 95 entries and was not truncated. This review retrieved and inspected the canonical implementation/security roadmaps, PRD, architecture, README, FastAPI entry point/config/database/MQTT publisher, requirements, production and POC Compose files, Mosquitto configuration, ESP32 main/settings/OTA source, and backend/firmware/release workflows. The mobile app, dashboard internals, SQL schema, field test procedures, and full firmware build output were not exhaustively inspected in this cycle.

The PRD describes a broader Jayalakshmi DRIVE booking/dispatch platform for Android/iOS/web, while the README's current milestone is a standalone Palarivattom staff-readiness counter with cloud synchronization as a later phase. The architecture document describes the intended future platform. This phased distinction must remain explicit in release scope and must not be mistaken for implemented production functionality.

### Reconfirmed security findings

The existing canonical security register contains TRANSPORT-SEC-001 through -004. All four remain **OPEN**:
- API driver/location/booking/showroom/trip/event operations have no visible authentication or authorization dependencies in `backend/app/main.py`.
- Mosquitto allows anonymous access on `0.0.0.0:1883`; Compose publishes port 1883.
- ESP32 OTA uses `WiFiClientSecure::setInsecure()` for manifest and firmware requests and trusts a checksum from the same release origin without independent publisher signature verification.
- Release workflow interpolates `inputs.version` directly into a Bash script before validating SemVer.

### New findings added to canonical security register

| ID | Severity | Status | Summary |
|---|---|---|---|
| TRANSPORT-SEC-005 | Critical | OPEN | Shared default ESP32 AP password and administrator PIN are compiled into firmware defaults. |
| TRANSPORT-SEC-006 | High | OPEN | Unauthenticated `GET /settings` embeds the stored Wi-Fi password in an HTML password input value; input masking does not protect the response source. |
| TRANSPORT-SEC-007 | High | OPEN | POC Compose uses fallback PostgreSQL password `change-me`, publishes PostgreSQL and Redis ports, and does not configure Redis authentication in the inspected file. |

Detailed evidence, impact, CWE mappings, remediation, verification criteria and residual risks are recorded in [SECURITY-REMEDIATION-ROADMAP.md](SECURITY-REMEDIATION-ROADMAP.md).

### Prioritized release tasks

1. **P0 — Containment:** keep API, anonymous MQTT, POC database/cache and device configuration interfaces off untrusted networks; prohibit real employee/location data until access control is verified.
2. **P0 — Device credential remediation:** eliminate shared AP/admin defaults and prevent unauthenticated settings-page secret disclosure; define a safe migration for pilot devices.
3. **P0 — API and broker identity:** implement device/user identity, role/site authorization, Mosquitto credentials/certificates and topic ACLs; add negative tests.
4. **P0 — OTA trust:** enforce TLS certificate validation, signed manifest verification, anti-rollback and post-boot health confirmation.
5. **P0 — Release workflow:** pass workflow input through an environment variable, validate safely, pin third-party actions and narrow write-token exposure.
6. **P1 — POC network isolation:** remove weak Compose defaults and database/cache host publication; verify rendered configuration and host reachability.
7. **P1 — Firmware/build reproducibility:** resolve the previously recorded PlatformIO/mbedTLS compatibility failure, pin the toolchain and execute Arduino/PlatformIO builds on supported targets.
8. **P1 — Operational assurance:** define synthetic-only POC data, event retention, backup/restore, device recovery, MQTT observability and incident procedures.

### Verification and limits

No code, firmware, workflow, Compose, broker, device or production configuration was changed. No tests/builds/scans were executed, no live host/device/network was accessed, and no credential rotation was performed. The source findings are confirmed; runtime reachability and deployed-device exposure remain NOT ASSESSED. No finding is VERIFIED and production remains blocked pending the P0 gates.


### Finding traceability index (canonical security register)

All current security findings are tracked in [SECURITY-REMEDIATION-ROADMAP.md](SECURITY-REMEDIATION-ROADMAP.md): TRANSPORT-SEC-001 (API identity/authorization), TRANSPORT-SEC-002 (anonymous MQTT), TRANSPORT-SEC-003 (OTA TLS and publisher authenticity), TRANSPORT-SEC-004 (release workflow shell injection), TRANSPORT-SEC-005 (shared device credentials), TRANSPORT-SEC-006 (Wi-Fi secret disclosure in settings HTML), and TRANSPORT-SEC-007 (POC database/cache exposure and weak fallback secret). Each remains OPEN. The P0/P1 tasks above are the implementation work items; acceptance tests and residual risks are specified in the canonical security register.


## Audit refresh — 2026-12-16 (default branch)

**Scope inspected:** canonical implementation roadmap, canonical security register, Compose deployment, Mosquitto configuration, FastAPI application/configuration/MQTT publisher, ESP32 gate firmware settings and OTA implementation, POC Compose file, and ESP32 release workflow. No root README.md was found at the queried path. No full recursive tree API was available in this audit; unqueried files remain NOT ASSESSED. No tests, broker, device, live host or production network were executed.

### Reassessment of existing findings

- **TRANSPORT-SEC-001 — OPEN, reconfirmed:** backend/app/main.py defines POC driver, location and booking routes and showroom/bus/trip/event routes without visible authentication dependencies; wildcard CORS is configured. docker-compose.yml publishes the API port without explicit loopback binding. The backend binds 0.0.0.0 by default in backend/app/config.py. Production reachability remains NOT ASSESSED.
- **TRANSPORT-SEC-002 — OPEN, reconfirmed:** deployment/mosquitto/mosquitto.conf contains listener 1883 0.0.0.0 and allow_anonymous true; docker-compose.yml publishes 1883:1883. backend/app/mqtt.py only configures username/password when a username is provided and has no TLS setup in the inspected publisher.
- **TRANSPORT-SEC-003 — OPEN, reconfirmed:** firmware/esp32-minimal/src/ota.cpp calls WiFiClientSecure::setInsecure() for manifest and firmware requests. SHA-256 is downloaded from the same GitHub release origin; no independent publisher signature is verified in this implementation. The stream wait loop also needs a bounded-stall device test.
- **TRANSPORT-SEC-004 — OPEN, reconfirmed:** .github/workflows/esp32-release.yml interpolates workflow_dispatch input directly into a Bash run block before the later SemVer check. The release workflow has contents: write. Pass input through a step environment variable and quoted shell expansion; validate hostile inputs in a safe harness.
- **TRANSPORT-SEC-005 — OPEN, reconfirmed:** firmware/esp32-minimal/src/config.h contains DEFAULT_AP_PASSWORD jsplgate1; firmware/esp32-minimal/src/settings.cpp sets default adminPin to binesheb@16; main.cpp starts the AP with the compile-time default.
- **TRANSPORT-SEC-006 — OPEN, reconfirmed:** firmware/esp32-minimal/src/main.cpp settingsPage() embeds settings().wifiPassword into an HTML password input. The /settings GET route is registered without authentication. Input type=password masks display only; the stored value is present in response HTML.
- **TRANSPORT-SEC-007 — OPEN, reconfirmed:** docker-compose.poc.yml uses POSTGRES_PASSWORD fallback change-me and publishes PostgreSQL 5432 and Redis 6379 without explicit loopback binding; Redis is configured without authentication in this file.

### Current release decision

All seven findings remain OPEN. Do not use real employee/customer/location data, production credentials, public broker/API exposure or deployed gate devices until applicable remediation and negative tests are complete. POC labels do not establish a safe network boundary. Existing documentation reports a firmware build failure on a prior CI run; this audit did not rerun that build.

### Verification boundary

No code or infrastructure was changed. No tests, SCA/secret/license scans, broker/device tests, live firewall inspection, OTA signature tests or backup restoration were performed. No finding is VERIFIED. Automated source review only; human reviewer not assigned.


## Deployment lifecycle review — 2026-12-25

DEPLOY-BOOTSTRAP-001: bootstrap now resolves repository directory, avoids pulling locally buildable services; PoC Windows launcher checks Docker Compose/config, waits for service readiness and reports errors. Shell syntax passed for Bash; Windows launcher and isolated Compose/firmware dependencies NOT VERIFIED. Existing security/release findings remain OPEN; no deployed device modified.

Status: FIXED—UNVERIFIED for runtime/code items until the acceptance tests pass; documentation changes and static checks only verified. Reviewer: automated maintenance. No production execution or destructive operations.

Verification evidence, 2026-12-25, code revision `4fe080d4dbc38f33d4d955cc4673380360fe52d7`: Exact-code [Arduino IDE Build Check #150](https://github.com/binesheb/jspl-transport-management/actions/runs/51782568594) PASS. [ESP32 Build Check #163](https://github.com/binesheb/jspl-transport-management/actions/runs/51782568627) FAIL at src/ota.cpp missing mbedtls/sha256.h; baseline [ESP32 workflow](https://github.com/binesheb/jspl-transport-management/actions/runs/50598074663) also failed. No firmware code modified; this pre-existing build blocker remains OPEN. Bash syntax verified; actual Windows launcher, Docker Compose, device, and production acceptance remain pending.
