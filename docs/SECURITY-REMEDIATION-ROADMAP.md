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
