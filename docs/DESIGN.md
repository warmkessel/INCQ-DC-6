# INCQ-DC-6 — System Design and Requirements
Revision 0.1 | Design baseline | 2026-12-30

Shared infrastructure and normative MQTT/configuration/security contract: [INCQ-ESP32-Common](https://github.com/warmkessel/INCQ-ESP32-Common). This is an initial design, not a description of existing firmware.

## 1. Product scope
Standalone or Camp-paired six-channel controller for camper DC loads, compatible physical switches and remote supervision. Examples: interior/exterior lights, compatible low-voltage fans, pumps, equipment control inputs. Six physical relay channels, not climate zones. Each channel has identity 1–6, short alias (e.g. IL), name, group, input mapping, mode, safe startup policy, permitted control roles, timeout and optional interlock. Support independent and grouped requests. Product never promises measured load state absent feedback.

## 2. Board and electrical design
Initial [Waveshare ESP32-S3-Relay-6CH](https://docs.waveshare.com/ESP32-S3-Relay-6CH) board has six relays, Wi-Fi/BLE, isolated RS485, Pico-compatible expansion and 7–36 V nominal power input. Published relay rating is <=10 A at 30 V DC or 250 V AC; actual permitted load depends on DC switching, inrush, inductive load, temperature, wiring and duty cycle. Board contact maximum is not a design target. Verify exact hardware revision, GPIO mapping, polarity, relay type, boot behavior, supply transients and available expansion pins using schematic, then bench-test. Use correct fusing/wire sizing, suitable suppression and appropriately rated drivers/contactors for loads exceeding contact ratings; avoid exposing hazardous voltage. Do not replace or bypass furnace or heat-pump safety circuits. No wiring instructions assume a switch topology; inspect switch type, load and existing controller first.

Preserving original switches is a primary requirement where electrically feasible. Parallel contact can provide OR behavior but cannot guarantee remote off if original maintained switch remains on. Input-sense plus relay control may instead provide synchronized soft-switch behavior, but must preserve intended manual fallback and use appropriate isolation and voltage translation. Existing switch must remain functional during firmware failure whenever design permits; document and test exact electrical topology per channel. Do not claim existing switch state from relay state alone. Distinguish physical input, commanded relay state, inferred load state and verified feedback. Do not directly connect 12 V signals to ESP32 GPIO. Optional expansion and switch input hardware may be necessary. A failed or disconnected controller must not cut essential camper safety systems.

## 3. Control features
Channel modes: on/off, momentary pulse (bounded duration), timer/auto-off, optionally interlocked group and verified follow-input. Explicit set ON/OFF preferred over toggle (toggle duplicate risk); toggle requires idempotent request ID and confirmed current state. User-defined safe startup: default OFF unless load analysis requires documented retained state or manual hardware bypass. Never blindly restore hazardous motion/heat/pump operation after reboot. Configure per-channel min/max timing, max on duration where applicable, pulse limits, permitted automation, feedback availability, manual override precedence and event debounce. Validate interlock and group changes before actuation; break-before-make where required and tested. Local/manual input responsiveness independent of network. Implement bounded command queue, atomic relay state transitions and watchdog-safe driver. On feedback mismatch/timeouts expose unknown/fault; do not retry indefinitely.

## 4. Common configuration and MQTT
Adopt common canonical base D = incq/v1/{networkId}/devices/{deviceId}, including info, capabilities, status, availability, config/schema, config/get, config/set, config/state, config/response, command/response, pairing/status. Existing DC-6 repo was empty at baseline; there is no verified legacy wire contract to preserve. If an earlier external firmware implementation is located, document its actual topics and provide explicit compatibility mapping without duplicating authority.

Relay-specific topics:
| Relative topic | Meaning |
|---|---|
| relays/{channel}/state | Retained confirmed command/output state, verification quality, source, revision |
| relays/{channel}/set | Non-retained authorized request |
| relays/{channel}/response | Accepted/rejected/confirmed outcome |
| inputs/{inputId}/state | Input state and quality where input hardware present |
| sensors/{sensorId}/sample | Optional normalized sensor telemetry |
| events/alarm | Fault/automation event |

Configuration must be possible entirely via authorized MQTT requests (except physical trust/recovery requirements): device name, broker profiles, discovery, channel names/aliases, groups, startup mode, timer/pulse limits, input mappings, interlocks, automations, sensors, permissions, notification subscriptions and telemetry intervals. Read schema/state and patch with expected revision. Reject unknown/invalid values atomically and redact secrets. Persist accepted configuration not frequent telemetry. Example:
~~~json
{"requestId":"c-6","expectedRevision":8,"changes":{"channels":[{"id":1,"name":"Interior lights","alias":"IL","startup":"off","mode":"on_off"}]}}
~~~
Exact array/patch semantics to be formalized (prefer channel-ID keyed patch so unrelated channels remain unchanged). Request example for relays/1/set:
~~~json
{"requestId":"r-21","state":"on","expectedRevision":19,"ttlSeconds":30,"sentAt":"2026-12-30T12:00:00Z"}
~~~
Reject retained, expired or duplicate actuation; return same result for duplicate request ID. Device owner is final authority, publishes state promptly. Remote acknowledgment does not certify current at load. Publish local input changes and actual controlled output state to all authorized peers. Supports standalone/password and secure Camp pairing, multiple authorized managers and revocation using common components.

## 5. Command and HTTP interface
Compact commands (case-insensitive tokens, unique alias validation): IL ON / IL OFF; 1 ON (channel ID); IL (status); IL T (toggle with request ID); ALL OFF (permitted channels only); ST (channel status); ? (help); ? IL (alias help); GET <key>; SET <key> <value> (admin); INFO, NET, BT, VER, DIAG. Return compact OK IL ON or ERR IL denied/unavailable; no success before owner acceptance. Use structured MQTT as canonical internal command and alias resolver. Mesh sender identity must be authorized, not inferred from nickname. Meshtastic and MeshCore gateways use same syntax, page compact multi-channel response and rate-limit. Camp gateway uses Heltec active protocol, no assumption of simultaneous dual boot. Local manual control continues when gateway offline.

HTTPS status/config/help and POST commands through common interface, plus compact authenticated HTML UI; GET for reads, optional explicitly enabled legacy HTML GET/SET compatibility only with CSRF, replay and auth safeguards, no secrets/credentials in URL. Prefer state-changing POST/PATCH. Password/paired mode supported across interfaces; disable anonymous control. Responsive simple web UI with on/off buttons, feedback quality, network status, alias, group and timer settings; device-specific config schema lets Camp render it.

## 6. Sensors and thermostat integration
Optional sensor adapters: 1-Wire DS18B20, I2C BME280/SHT31, RS485 Modbus, BLE Ruuvi, generic MQTT via common components. Verify pin/power availability and isolation; do not repurpose relay pins. Processor temperature is diagnostic only. Configuration chooses sensor identity, name, calibration, freshness and reporting; publish normalized C readings, humidity/pressure when available, source and sample timestamp. Optional local temperature automation requires valid fresh sensor, configurable hysteresis/timeout and appropriate equipment protection. If sensor invalid follow explicit safe state, report fault. For [INCQ Thermostat](https://github.com/warmkessel/INCQ-Thermostat) equipment driver, designate a specific relay/approved interface, assign owner and permissions, honor equipment interlocks and timing, publish status; do not independently run conflicting local thermostat policy. Climate system owns zone setpoints, range alarms and email policies; DC-6 publishes readings/fault events to common notifications infrastructure when configured. No assumption of HVAC load rating or independent room control.

## 7. Camp and notifications
Paired DC-6 appears in Camp Settings. Show Device button on home screen only when at least one compatible device is paired; list permitted named channels and groups, display feedback quality, commands and results, help and configuration. Allow remote MQTT configuration, sensor values, health, firmware, network settings and authorized pairing/revoke.
Common alarm service can route equipment faults, sensor stale events, optional configured temperature range events and low power events to a gateway worker. Email first, configured recipient and test flow, TLS provider, dedup, retries and delivery visibility; later Meshtastic/MeshCore/push channels. Avoid duplicate messages when multiple Camp gateways present. Offline local alarm and control remain; no claim of email delivery without service. Credentials gateway-side.

## 8. Resilience and security
Use common TLS, scoped ACLs, per-device credentials, secure pairing, command authorization, audit records, LWT and reconnect, revision deduplication, no retained writes, signed OTA/rollback. Local input and product task independent of Wi-Fi. Define device startup/failure policy, manual bypass and network-loss behavior per channel. For high-risk loads use independently engineered safeguards; do not use network or ESP32 as sole safety control. Avoid continuous storage writes; keep status in RAM and persist meaningful operator config. OTA only when safe and authorized; firmware update failure restores previous valid image where supported. RS485 mode if installed requires known register map and voltage/isolation; no unvalidated write operations.

## 9. Roadmap and acceptance criteria
Phases: common dependency and board profile; six-channel driver and safe startup/hardware feedback; local input support with documented original switch topology; MQTT schema/commands and web UI; secure pairing/Camp; mesh gateway; sensor adapters and thermostat integration; diagnostics and OTA. CI builds for board variations and host-side simulation.

Acceptance before deployment:
- All six channels individually addressed, aliases unique, permitted bulk actions reported correctly.
- Original switch behavior verified for actual circuit, including powered-off network/device failure where feasible.
- Safe boot and power interruption; no unintended energization; timer and interlock tests; real load and inrush/thermal tests with appropriate protection.
- Remote set and local input changes synchronized; no repeated toggle/pulse under duplicate packets; correct unknown/confirmed distinction.
- Configuration validated, persists restart, rolls back failed network profile; no leaked secret.
- Unauthorized MQTT/HTTP/mesh rejected; authorized pair/revoke, offline and reconnect, no stale retained commands.
- Camp Device button conditional; help and compact commands; sensor invalid/failover, compatible thermostat owner requests; notification retry/dedup.
- Watchdog, long-duration load, memory, writes, build reproducibility, signed OTA rollback.
Actual GPIO mappings, input sensing circuit, relay profile, old firmware compatibility, load rating and tested electrical integration are unresolved until hardware and source inspection.
