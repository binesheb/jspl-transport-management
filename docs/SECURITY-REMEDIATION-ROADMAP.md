# JSPL Transport Management — Security Remediation Roadmap

**Review date:** 2026-12-14  
**Scope:** Default-branch backend, Compose/MQTT deployment, ESP32 OTA source and release workflow. No live deployment, broker, device or network was tested. This is not a certification or penetration-test report.

## TRANSPORT-SEC-001 — High — POC API exposes driver location and booking operations without authentication
- **Status:** OPEN
- **Confidence:** High.
- **Evidence:** `backend/app/main.py` lines 83–234 exposes driver listing, online/offline state, location updates, booking creation/listing, offers, acceptance, decline and status updates without authentication dependencies. Lines 234–314 additionally expose showroom, bus, trip and event create/read/state-transition endpoints with database access but no identity or role dependency. The API includes driver latitude/longitude, staff trip/event and booking data. Compose publishes the backend port at line 44.
- **Impact / affected assets:** A network-reachable caller can enumerate driver/location data, impersonate driver state, create or manipulate bookings, and corrupt transport dispatch state. Even if this is a field POC, it must not be reachable from untrusted networks or hold real staff/location data without identity controls.
- **Mapping:** CWE-306, CWE-862; OWASP ASVS 5.0 V2 Authentication, V4 Access Control and V13 API.
- **Remediation:** Keep POC endpoints on a trusted isolated network until implementation; add authenticated driver/device identity and operator/admin roles; enforce per-driver ownership and booking-state authorization; add rate limits, audit and data minimization.
- **Verification:** unauthenticated requests return 401/403; one driver cannot update another driver's location or booking; operator-only reads are role checked; replay and invalid state transitions are rejected; no real location data is used before approval.

## TRANSPORT-SEC-002 — High — MQTT broker permits anonymous access on all interfaces
- **Status:** OPEN
- **Confidence:** High.
- **Evidence:** `deployment/mosquitto/mosquitto.conf` contains `listener 1883 0.0.0.0` and `allow_anonymous true`; `docker-compose.yml` publishes `1883:1883` at line 21.
- **Impact / affected assets:** Any network client that can reach the published broker may subscribe to or publish transport/device messages, depending on topic permissions. This can disclose device telemetry or inject false state/events.
- **Mapping:** CWE-306, CWE-284; applicable CIS Docker/network and Eclipse Mosquitto hardening guidance.
- **Remediation:** Disable anonymous access; provision unique credentials or client certificates; define topic ACLs by device/site/role; use TLS or a trusted private overlay; bind and firewall to approved networks only.
- **Verification:** anonymous connect and publish/subscribe fail; a device can access only its assigned topics; revoked credentials stop working; packet capture confirms encrypted traffic outside isolated development.

## TRANSPORT-SEC-003 — High — ESP32 OTA disables TLS certificate verification and trusts a same-origin checksum
- **Status:** OPEN
- **Confidence:** High.
- **Evidence:** `firmware/esp32-minimal/src/ota.cpp` lines 50 and 88 call `WiFiClientSecure::setInsecure()` for manifest/checksum and firmware requests. Lines 157–162 fetch a SHA-256 checksum from the same GitHub release origin as the firmware and use it for integrity comparison; no independent publisher signature is verified in this path.
- **Impact / affected assets:** A network attacker able to intercept traffic can impersonate the release source or alter firmware and checksum together. Successful compromise could execute attacker-controlled firmware on deployed gate/transport devices.
- **Mapping:** CWE-295, CWE-494; NIST SSDF PW.4; SLSA artifact integrity/provenance and ESP32 vendor OTA security guidance.
- **Remediation:** Replace insecure TLS with CA validation or a carefully managed pinning strategy; authenticate a signed manifest using an embedded public key; verify firmware digest only after signature verification; define signing-key rotation, anti-rollback, boot health confirmation and recovery.
- **Verification:** invalid TLS chain, modified manifest, altered firmware, unknown signature, replay/downgrade and interrupted update tests all fail closed; valid signed firmware installs and health confirmation succeeds.

## Review limitations
No source tests were executed, no broker or device was connected, and no live host firewall was inspected. POC/development status does not make public exposure safe. Keep all three findings OPEN until evidence-backed remediation is tested.


## TRANSPORT-SEC-004 — High — Workflow-dispatch input is interpolated into a shell script
- **Status:** OPEN
- **Confidence:** High.
- **Evidence:** `.github/workflows/esp32-release.yml`, step “Resolve release version”, assigns `VERSION="${{ inputs.version }}"` directly inside a Bash `run:` block. The expression is expanded into the generated shell script before execution. The subsequent SemVer regular-expression check occurs after shell parsing and therefore does not prevent shell metacharacters in the supplied value from being interpreted.
- **Impact / affected assets:** A user able to dispatch this workflow may be able to execute unintended commands in the release runner. The workflow later has `contents: write` permission and publishes firmware releases, increasing the impact to repository release integrity.
- **Mapping:** CWE-78 (OS Command Injection), CWE-1167 (improper execution of commands), OWASP Top 10 A03:2021 Injection; NIST SSDF PW.7/PW.8; GitHub Actions secure-use guidance.
- **Remediation:** Pass the input through a step-level environment variable (for example `VERSION_INPUT: ${{ inputs.version }}`) and read it via quoted environment access in Bash; validate strictly before use. Keep the release job's write token unavailable to unrelated steps where practical, and pin third-party actions to reviewed full commit SHAs.
- **Verification:** Add workflow validation/static checks; exercise valid and hostile version strings (quotes, command substitutions, semicolons, newlines) in a safe test harness; demonstrate no extra command executes; verify the resulting tag/version is strictly SemVer and release permissions are scoped to the publishing step/job.
- **Residual risk:** Release workflow remains a privileged software-supply-chain boundary until corrected and tested.

## Review update — 2026-12-15
The default-branch review reconfirmed TRANSPORT-SEC-001 and -002 in `backend/app/main.py`, `docker-compose.yml` and `deployment/mosquitto/mosquitto.conf`. It also reconfirmed TRANSPORT-SEC-003 in `firmware/esp32-minimal/src/ota.cpp`: `WiFiClientSecure::setInsecure()` is used for manifest and firmware downloads, and the checksum is fetched from the same release origin without a publisher signature. The firmware release workflow exposes the additional TRANSPORT-SEC-004 finding above. No tests, broker, live host, or device were executed during this review. All four findings remain OPEN.


## Reassessment — 2026-12-15 (default branch)

The following existing findings were rechecked against current source and remain **OPEN**: TRANSPORT-SEC-001 (unauthenticated API), TRANSPORT-SEC-002 (anonymous MQTT), TRANSPORT-SEC-003 (OTA TLS/signature trust), and TRANSPORT-SEC-004 (workflow_dispatch shell interpolation). No remediation or closure is claimed.

### TRANSPORT-SEC-005 — Critical — Firmware ships shared default AP password and administrator PIN

- **Status:** OPEN
- **Confidence:** High
- **Evidence:** `firmware/esp32-minimal/src/config.h` defines `DEFAULT_AP_PASSWORD[] = "jsplgate1"`; `firmware/esp32-minimal/src/settings.cpp` initializes `gConfig.adminPin = "binesheb@16"`. `firmware/esp32-minimal/src/main.cpp` starts the AP with the shared compile-time password and uses `adminPinOK()` to gate settings save and counter reset. The OTA network-save and manual OTA-check handlers in `firmware/esp32-minimal/src/ota.cpp` use the same configured PIN.
- **Impact / affected assets:** Devices using the shipped defaults have predictable shared local-network credentials. A person within AP range who knows the repository defaults may access protected configuration/reset and OTA-trigger endpoints. The AP password is also not unique per device. This is especially material for devices holding showroom, Wi-Fi and operational configuration.
- **Mapping:** CWE-798 (Use of Hard-coded Credentials), CWE-521 (Weak Password Requirements), NIST SSDF PW.5; applicable ESP32 device provisioning guidance.
- **Remediation:** Remove usable fleet-wide defaults. Require a per-device, high-entropy bootstrap secret or physical/on-device enrollment; force unique administrator credential setup before enabling configuration/OTA routes; rate-limit and delay failed authentication; avoid logging credentials; provide a safe recovery/reset process that requires physical presence or authenticated owner workflow. Rotate defaults on any already deployed pilot devices through an approved device maintenance plan.
- **Verification:** Fresh devices do not share a known AP password or admin PIN; unauthenticated/default-credential attempts cannot read or modify protected settings; per-device credential isolation and brute-force throttling are tested; recovery requires the documented physical/owner-controlled process.
- **Residual risk:** Existing deployed devices may still retain shared defaults until individually inventoried and securely re-provisioned. Do not claim remediation from source changes alone.

### TRANSPORT-SEC-006 — High — Unauthenticated settings page discloses stored Wi-Fi password

- **Status:** OPEN
- **Confidence:** High
- **Evidence:** `firmware/esp32-minimal/src/main.cpp`: `settingsPage()` includes `<input name='pass' type='password' value='...'>` populated from `settings().wifiPassword`; `/settings` is registered as an unrestricted HTTP GET in `setupWebServer()`. The page therefore embeds the stored Wi-Fi passphrase in its HTML response without first checking the administrator PIN. The password input type only masks visual rendering; it does not conceal the value in the response.
- **Impact / affected assets:** Any client able to reach the device's web server can request `/settings` and retrieve the configured JSPL IoT Wi-Fi password, potentially exposing the wider IoT network and other connected devices.
- **Mapping:** CWE-200 (Exposure of Sensitive Information to Unauthorized Actor), CWE-522, OWASP ASVS V4/V8 and OWASP sensitive-data guidance.
- **Remediation:** Never repopulate secret fields in HTML. Render an empty password input and preserve the current secret unless an authorized user explicitly supplies a replacement. Require authentication for sensitive settings views and mutations; use a per-device authorization mechanism, rate limiting and non-cacheable responses. Review all generated pages and logs for secret disclosure.
- **Verification:** Unauthenticated `GET /settings` is denied or reveals no secret; authorized page HTML contains no stored passphrase; submitting an empty password leaves the existing secret unchanged; response caching and logs do not retain secrets.
- **Residual risk:** Wi-Fi credentials already disclosed to anyone who could access the settings page should be considered potentially exposed; rotation requires an owner-approved device/network change plan.

### TRANSPORT-SEC-007 — High — POC Compose publishes database/cache ports and uses a weak fallback database password

- **Status:** OPEN
- **Confidence:** High
- **Evidence:** `docker-compose.poc.yml` sets `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-change-me}` and publishes PostgreSQL `5432` and Redis `6379` using host port mappings. It also publishes API and dashboard ports. No Redis authentication is configured in the inspected file.
- **Impact / affected assets:** An operator who starts the POC Compose file without overriding defaults may run PostgreSQL with a known password and expose database/cache services on host interfaces. This can expose transport, employee and location data or permit state manipulation if the host is reachable from an untrusted network.
- **Mapping:** CWE-798, CWE-284, CWE-668; CIS Docker/network hardening and PostgreSQL/Redis vendor hardening guidance.
- **Remediation:** Remove weak fallback credentials and fail startup when required secrets are absent; do not publish database/Redis ports by default; use an internal-only network and authenticated service access; bind any deliberate developer access to loopback; separate POC fixtures from real employee/location data; document firewall and reverse-proxy assumptions.
- **Verification:** Compose configuration fails closed when secrets are missing; effective rendered configuration has no public database/cache bindings; unauthenticated Redis access is unavailable; external network tests cannot reach data services; POC uses synthetic data only.
- **Residual risk:** Existing operator-created deployments may still use the fallback or published ports. Runtime exposure is NOT ASSESSED until hosts and effective Compose configurations are inspected.

### Reassessment boundary

The default-branch files were fetched and reviewed, but no firmware or backend tests were run, no ESP32 device or broker was connected, and no live firewall/host was inspected. All seven findings remain OPEN. This register is evidence-based source review, not a penetration test or compliance certification.


## Reassessment — 2026-12-16 (default branch)

Directly re-fetched current default-branch evidence for TRANSPORT-SEC-001 through TRANSPORT-SEC-007. All seven remain OPEN; no remediation or closure is claimed. Current evidence and limitations are recorded in the canonical Implementation Roadmap, section “Audit refresh — 2026-12-16”.

Reconfirmed: anonymous Mosquitto listener on 0.0.0.0:1883; unauthenticated FastAPI routes and 0.0.0.0 backend default; OTA certificate verification disabled and same-origin checksum trust; workflow_dispatch shell interpolation in a write-capable release workflow; shared ESP32 AP/admin defaults; unauthenticated /settings response embedding the stored Wi-Fi password; and POC Compose fallback database password plus host-published PostgreSQL/Redis ports.

No tests, live network, broker, physical device, production host, secret scan or backup restore were executed. No code or infrastructure was changed. All findings remain OPEN.


## Fresh source recheck — 2026-12-18

The following default-branch source files were retrieved again during this audit. Existing finding IDs and statuses are preserved; no remediation or runtime verification is claimed.

### TRANSPORT-SEC-001 — High — unauthenticated transport POC API
- **Status:** OPEN; re-confirmed.
- **Evidence:** `backend/app/main.py`, blob `e47171dcb5c9c91f0934b87db1ed3a0463493e54`. The retrieved source defines driver online/offline/location, booking create/list/get/offer/accept/decline/status operations without FastAPI authentication dependencies. CORS permits all origins. The file continues with showroom/bus/trip/event operations; full endpoint-by-endpoint authorization verification remains required.
- **Impact:** Untrusted network clients may read or alter driver/location and dispatch POC state if the service is reachable.
- **Verification required:** unauthenticated requests denied; driver-to-driver object access denied; operator roles enforced; no real staff/location data until approval; network boundary tested.

### TRANSPORT-SEC-002 — High — anonymous MQTT broker
- **Status:** OPEN; re-confirmed.
- **Evidence:** `deployment/mosquitto/mosquitto.conf`, blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`, contains `listener 1883 0.0.0.0` and `allow_anonymous true`.
- **Impact:** Reachable clients may connect and publish/subscribe to transport topics, subject to broker topic behavior.
- **Verification required:** anonymous access fails; per-device credentials and topic ACLs work; revoked identities fail; encrypted transport and approved bind/firewall rules are demonstrated.

### TRANSPORT-SEC-003 — High — OTA TLS verification disabled and checksum shares firmware origin
- **Status:** OPEN; re-confirmed.
- **Evidence:** `firmware/esp32-minimal/src/ota.cpp`, blob `8096f43b5379569460b7ba93e41f5700cf5b6ddb`, calls `WiFiClientSecure::setInsecure()` in both manifest/checksum retrieval and firmware download paths. The expected SHA-256 is fetched from the same GitHub release origin as the firmware; no independent publisher signature verification is present in this inspected path.
- **Impact:** An attacker able to intercept or substitute the release origin response may replace both firmware and checksum. Device compromise can affect gate/transport operations.
- **Verification required:** invalid TLS chain, modified manifest/image, unknown signing key, downgrade/replay and interrupted update all fail closed; valid signed firmware passes on each supported board.

No broker, device, live host, firewall, firmware build or OTA test was executed. No production configuration or device was changed. Findings remain OPEN.


## Evidence recheck — 2026-12-18

Fresh default-branch retrieval reconfirmed the following source-level conditions. No live API, broker, deployment, network or ESP32 device was tested.

### TRANSPORT-SEC-001 — API authorization

- **Status:** OPEN.
- **Evidence:** `backend/app/main.py`, blob `e47171dcb5c9c91f0934b87db1ed3a0463493e54`, contains database-backed driver, booking, showroom, bus, trip and event handlers (including lines 235–315) with `Depends(get_db)`; the inspected handler signatures do not include an identity/role dependency.
- **Verification:** Anonymous requests to every data and state-changing route fail closed; role and object-scope tests cover driver, booking, trip and event resources.

### TRANSPORT-SEC-002 — Anonymous MQTT

- **Status:** OPEN.
- **Evidence:** `deployment/mosquitto/mosquitto.conf`, blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`, line 2 sets `allow_anonymous true`.
- **Verification:** Anonymous publish/subscribe is rejected; unique identities and topic ACLs are tested for each device/service role.

### TRANSPORT-SEC-003 — Firmware OTA authenticity

- **Status:** OPEN.
- **Evidence:** `firmware/esp32-minimal/src/ota.cpp`, blob `8096f43b5379569460b7ba93e41f5700cf5b6ddb`, downloads firmware metadata/checksum from the release origin and checks a SHA-256 digest. A digest fetched from the same origin does not authenticate the publisher or prevent a compromised origin from replacing both artifacts.
- **Verification:** Verify a signed manifest/image against a public key anchored in firmware; reject invalid signatures, altered images, wrong device/product, expired or downgraded versions; test interrupted update and recovery.
- **Residual risk:** Physical-device bootloader/secure-boot capability and recovery behavior remain NOT ASSESSED.

## Evidence refresh — 2026-12-18 13:24 IST

- **TRANSPORT-SEC-002 remains OPEN — High.** Fresh retrieval of `deployment/mosquitto/mosquitto.conf`, blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`, confirms `allow_anonymous true` at line 2. Require broker authentication, per-device identities/ACLs, TLS where supported, and tests proving anonymous and cross-device publish/subscribe attempts are denied.
- **TRANSPORT-SEC-003 remains OPEN — High.** Fresh retrieval of `firmware/esp32-minimal/src/ota.cpp`, blob `8096f43b5379569460b7ba93e41f5700cf5b6ddb`, confirms `client.setInsecure()` at lines 50 and 88. TLS peer verification is disabled in these client paths. A checksum from the same untrusted origin does not authenticate firmware. Require trusted TLS and a signed firmware manifest/image verified against an embedded trust anchor, plus anti-rollback and recovery tests.
- **TRANSPORT-SEC-006 requires direct follow-up.** The OTA source renders a Wi-Fi password field at line 169; effective authorization and whether stored credentials are returned to an unauthenticated caller were not established. Runtime disclosure remains NOT ASSESSED until route guards and rendered response are inspected.
- No broker, network, device or production configuration was changed. No firmware was built or flashed; no tests were run. No finding is VERIFIED.

## Audit evidence refresh — 2026-12-19

- Current default-branch `deployment/mosquitto/mosquitto.conf` blob: `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`.
- The retrieved configuration binds listener 1883 to `0.0.0.0`, sets `allow_anonymous true`, and disables persistence. This is a configuration finding; actual routing/firewall reachability was not tested.
- Keep authentication, topic ACL, TLS, persistence/retention and network-boundary tasks OPEN until configuration and negative connection tests are evidenced. No broker configuration was changed.


## Default-branch evidence recheck — 2026-12-19

- **TRANSPORT-SEC-002 remains OPEN.** Fresh retrieval of `deployment/mosquitto/mosquitto.conf` returned blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`; it still specifies listener `1883 0.0.0.0` and `allow_anonymous true`. The associated network publication and broker ACL/runtime state require separate deployment verification.
- **Required remediation:** disable anonymous access, provision per-device identity, restrict topic ACLs, enable authenticated TLS, and bind/firewall listeners to approved networks. Keep development exceptions isolated and explicit.
- **Verification:** anonymous connect/publish/subscribe fail; device A cannot access device B topics; revoked credentials fail; TLS identity validation succeeds; externally reachable port inventory matches approved design. No broker/device/live firewall was tested this run; keep OPEN.

## Evidence refresh — 2026-12-19 07:24 IST

- **Status:** Existing finding remains OPEN; this is source-evidence refresh, not remediation or verification.
- **Source:** `deployment/mosquitto/mosquitto.conf`; blob SHA `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`.
- Fresh default-branch retrieval reconfirms MQTT listener 1883 bound to 0.0.0.0, anonymous access enabled, and persistence disabled. Treat unauthenticated broker access as OPEN; require device identity, topic ACLs, TLS peer verification and an explicit persistence/retention decision. No network or firmware configuration was changed.
- **Review scope:** Source/configuration retrieval only. No build, automated test, runtime test, deployment inspection or production access was performed in this update.


## Fresh audit evidence — 2026-12-19 08:24 IST

### TRANSPORT-SEC-002 — anonymous MQTT listener remains configured

- **Status:** OPEN.
- **Confidence:** High for the committed broker configuration; live broker reachability NOT ASSESSED.
- **Evidence:** deployment/mosquitto/mosquitto.conf current default-branch blob c3bfef0f97afd2a441369d8be9d21d20a5dbe137 contains listener 1883 0.0.0.0 and allow_anonymous true (lines 1–2); persistence is disabled (line 3).
- **Impact:** Reachable clients may connect without identity and publish/subscribe to broker topics, enabling telemetry disclosure or forged transport/device events depending on topic usage.
- **Remediation:** Disable anonymous access; issue unique device/operator identities; configure least-privilege topic ACLs; use TLS or a trusted private overlay; restrict listener and firewall exposure; decide persistence and retention based on event-loss requirements.
- **Verification:** Anonymous connect/publish/subscribe fail; each device can access only its assigned topics; revoked identities fail; external traffic is encrypted; broker restart/retention behavior is tested.
- **Residual risk:** Compose/network exposure and live broker configuration were not tested in this audit.


## Evidence refresh — 2026-12-19 09:24 IST

### TRANSPORT-SEC-002 — anonymous MQTT listener remains configured

- **Status:** OPEN; source recheck only. No remediation or runtime verification is claimed.
- **Confidence:** High for the stated committed-source behavior.
- **Evidence:** `deployment/mosquitto/mosquitto.conf` blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137` contains `listener 1883 0.0.0.0`, `allow_anonymous true`, and `persistence false`.
- **Impact:** Reachable clients may connect without identity and publish/subscribe to broker topics, potentially exposing telemetry or allowing forged events.
- **Remediation:** Disable anonymous access; issue unique device/operator identities; enforce least-privilege topic ACLs, TLS peer verification, restricted listener/firewall exposure and an explicit persistence/retention policy.
- **Verification criteria:** Anonymous connect/publish/subscribe fail; per-device topic isolation and revocation tests pass; TLS identity is validated; restart/retention behavior and approved exposure are tested.
- **Residual risk / limitations:** Live broker configuration and network reachability remain NOT ASSESSED.
- **Standards mapping:** NIST SSDF PW.4/PW.7/PW.8 as applicable; CWE-798/CWE-295 for HRONE, CWE-862/CWE-306 and CWE-116 for CRM as applicable, CWE-798 for bootstrap/device credentials, and relevant OWASP ASVS 5.0 controls for web/API projects. Firmware/network controls are adapted to device provisioning, authenticated transport and signed update requirements.


## Transport MQTT configuration revalidation — 2026-12-19 10:24 IST

- Fresh `deployment/mosquitto/mosquitto.conf` blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137` contains `listener 1883 0.0.0.0`, `allow_anonymous true`, and `persistence false`.
- **Status:** anonymous MQTT/network-exposure finding remains OPEN. Broker runtime exposure and deployed ACLs remain NOT ASSESSED. No broker or device was changed.
- **Verification:** anonymous clients cannot connect; per-device identities and topic ACLs restrict publish/subscribe; revoked credentials fail; approved TLS trust is enforced; persistence/retention behavior is tested and documented.


## Reassessment — 2026-12-20 (default branch)

Fresh direct retrieval reconfirmed TRANSPORT-SEC-002 in `deployment/mosquitto/mosquitto.conf` (blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`): listener `1883` binds to `0.0.0.0`, anonymous access is enabled, and persistence is disabled. Fresh retrieval of `firmware/esp32-minimal/src/ota.cpp` (blob `8096f43b5379569460b7ba93e41f5700cf5b6ddb`) reconfirms the existing OTA trust-boundary review target. No broker, deployed device, network exposure, or firmware test was performed. Existing transport findings remain OPEN; do not change production broker/device configuration as part of this documentation reassessment.

## Fresh default-branch evidence refresh — 2026-12-20

- **TRANSPORT-SEC-002 — HIGH / OPEN; confidence HIGH.** Current `deployment/mosquitto/mosquitto.conf` blob: `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`. Lines 1–3 configure `listener 1883 0.0.0.0`, `allow_anonymous true`, and `persistence false`.
- **Impact/assets:** MQTT broker and transport/device telemetry/control messages. If reachable from an untrusted network, unauthenticated clients may subscribe/publish; persistence is disabled and may cause message loss across restart.
- **Remediation:** Require broker authentication and per-device/topic ACLs; use TLS where crossing trust boundaries; restrict listener/interface/firewall; decide persistence and QoS based on message criticality; rotate any exposed broker credentials through approved change control.
- **Verification:** anonymous CONNECT rejected; unauthorized publish/subscribe denied by topic; approved device identity can access only assigned topics; external reachability and restart/recovery behavior tested in staging.
- **Residual risk:** Actual host firewall, broker deployment and network reachability NOT ASSESSED. No broker or production configuration was changed.


## Fresh broker configuration evidence recheck — 2026-12-20 06:24 IST

- **TRANSPORT-SEC-002 — HIGH / OPEN / High confidence:** `deployment/mosquitto/mosquitto.conf` current blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137` was fetched directly. It configures listener 1883 on 0.0.0.0, allow_anonymous true and persistence false. This confirms an all-interface anonymous listener configuration; actual host/network reachability and data impact remain NOT ASSESSED.
- **Remediation:** require broker authentication, per-client/topic ACLs, deployment-appropriate TLS, network segmentation/firewall restrictions and an explicit persistence/retention decision. Do not change production broker settings without reviewed rollout and device compatibility plan.
- **Verification:** anonymous clients rejected; unauthorized topic publish/subscribe rejected; authorized device identities isolated; TLS identity validation works; intended retained/session behaviour survives controlled restart; exposure verified from approved network vantage points.
- **Verification boundary:** configuration retrieval only; no broker, device, firewall or production network was contacted or modified. Finding remains OPEN; no finding is VERIFIED.

## Fresh MQTT verification — 2026-12-20 09:24 IST

- **TRANSPORT-SEC-002 — HIGH / OPEN / High confidence:** Direct retrieval reconfirmed `deployment/mosquitto/mosquitto.conf` blob `c3bfef0f97afd2a441369d8be9d21d20a5dbe137`; lines 1–3 configure listener 1883 on `0.0.0.0`, `allow_anonymous true`, and `persistence false`. **Impact/assets:** MQTT broker, device telemetry and control topics; if reachable from an untrusted network, unauthenticated clients may publish/subscribe. Persistence disabled may lose broker state/messages across restart depending on QoS/session configuration. Actual host/network reachability and deployed overrides are **NOT ASSESSED**. **Remediation:** broker authentication, unique device identities, least-privilege topic ACLs, TLS where crossing trust boundaries, restricted listener/firewall, and documented persistence/retention decision. **Verification:** anonymous CONNECT rejected; unauthorized topic publish/subscribe denied; device isolation/revocation tests pass; TLS peer validation and controlled restart/retention tests pass; approved network vantage-point exposure check recorded. **Residual risk:** OPEN pending staging tests and reviewed rollout.
- **Control mapping:** NIST SSDF PW.4/PW.7; CWE-306 (missing authentication), CWE-284 (improper access control); CIS/network and Mosquitto vendor hardening guidance as applicable.
- **Run boundary:** configuration retrieval only; no broker connection, device, firewall, network or production configuration was changed. Finding remains OPEN and is not VERIFIED.

## 2026-12-20 — seven-finding source recheck ledger

Direct default-branch retrieval reconfirmed the seven existing security findings. Each remains OPEN; this is not a runtime penetration test.

| Finding | Severity | Confidence | Current evidence | Remediation and testable acceptance | Owner / dependencies | Residual risk |
|---|---|---|---|---|---|---|
| TRANSPORT-SEC-001 — unauthenticated driver/location/booking APIs | High | High | backend/app/main.py:83-234,234-314 exposes driver, location, booking, showroom, bus, trip and event operations without identity/role dependencies. | Add authenticated driver/device identity and operator/admin roles, per-driver ownership and booking-state authorization. Test anonymous denial, cross-driver isolation, invalid transitions and audit events. | Owner not established; depends on identity provider and device enrollment. | Live API reachability and real location data use NOT ASSESSED. |
| TRANSPORT-SEC-002 — anonymous MQTT on all interfaces | High | High | deployment/mosquitto/mosquitto.conf:1-3 sets listener 1883 0.0.0.0, allow_anonymous true, persistence false. | Disable anonymous access; unique device credentials/certificates, per-topic ACLs, TLS and restricted listener/firewall. Test anonymous denial, topic isolation, credential revocation and persistence/restart policy. | Owner not established; depends on device credential provisioning and approved network topology. | Actual broker/host reachability, deployed overrides and retained telemetry NOT ASSESSED. |
| TRANSPORT-SEC-003 — OTA TLS and publisher authenticity absent | High | High | firmware/esp32-minimal/src/ota.cpp:50,88 calls client.setInsecure() for manifest/firmware requests; checksum comes from same release origin. | Validate TLS peer and authenticate a signed manifest with embedded public key; verify digest only after signature; add anti-rollback, boot health and recovery. Test invalid chain, signature, digest, downgrade, replay and interrupted update on hardware. | Owner not established; depends on signing-key custody and board recovery strategy. | Fleet firmware state and hardware qualification NOT ASSESSED. |
| TRANSPORT-SEC-004 — workflow input interpolated into shell | High | High | .github/workflows/esp32-release.yml:29-30 interpolates inputs.version directly into a shell script. | Pass input via step environment, quote variable use and strictly validate SemVer. Hostile-input harness must prove no injected command executes; workflow permissions and release tag remain least-privilege/valid. | Owner not established; depends on release workflow test harness. | No workflow run or exploit test performed. |
| TRANSPORT-SEC-005 — shared default AP password/admin PIN | Critical | High | firmware/esp32-minimal/src/config.h:31-32 contains shared AP credentials; firmware/esp32-minimal/src/settings.cpp:34 initializes a shared administrator PIN. | Remove fleet-wide defaults; require per-device high-entropy enrollment and forced setup before settings/OTA; throttle failures. Test fresh/reset devices, uniqueness, default denial and controlled recovery. | Owner not established; depends on provisioning and fleet inventory. | Existing deployed devices may retain shared credentials; fleet inventory NOT ASSESSED. |
| TRANSPORT-SEC-006 — settings page exposes stored Wi-Fi password | High | High | firmware/esp32-minimal/src/main.cpp:434 renders stored Wi-Fi password into HTML; /settings GET is registered at line 507 without a visible authentication guard. POST checks a PIN at lines 439-453. | Never render stored secrets; leave password field empty and preserve existing value unless authorized replacement supplied; authenticate settings GET and POST. Test unauthenticated GET denial/no secret in HTML, empty-password preservation and cache/log redaction. | Owner not established; depends on device authentication design. | Prior disclosure and deployed device exposure NOT ASSESSED. |
| TRANSPORT-SEC-007 — weak POC database fallback and published data ports | High | High | docker-compose.poc.yml:8,10,23,37 contains change-me fallback and publishes PostgreSQL/Redis ports. | Fail closed when strong secrets are absent; bind only to isolated loopback/private network or remove host publication; enable Redis auth/ACL where needed. Render Compose and test port reachability, secret failure and DB/cache isolation. | Owner not established; depends on POC network boundary and secret provisioning. | Live host firewall, Compose overrides and actual exposure NOT ASSESSED. |

**Verification boundary:** source/configuration retrieval only. No broker, API, workflow, device, network, container or production test was run. No firmware or infrastructure was changed. Reviewer: automated repository audit, 2026-12-20; human reviewer NOT RECORDED. No finding is VERIFIED.
