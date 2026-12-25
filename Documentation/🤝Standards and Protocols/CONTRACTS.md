# PLUGIN.RAVENNA contracts

← [Standards and Protocols](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

Every contract that this code keeps. The paths are under `SRC/`.

## MQTT topics

| Topic | Direction | Retained | Payload | Kept by |
|---|---|---|---|---|
| `APK.audio/System/Protocols/ravenna/Device/{host}/{session}/{key}` | publish | no (QoS 0) | one text value | `SRC/src/agent.rs:37` |

`key` is one of `stream`, `host`, `format`, `sample_rate`, `channels`, `destination`, `rtp_port`, `ptime_ms`, `clock_domain`, `refclk`, `direction`, `status`, `last_online`, `online_since`. The plugin subscribes to no topic of its own.

## Network input

| Step | Contract | Kept by |
|---|---|---|
| Browse | `_ravenna._tcp` and `_rtsp._tcp` | `SRC/src/agent.rs:34` |
| Describe | `rtsp://<ip>:<port>/by-name/<session>`, percent encoded | `SRC/src/rtsp.rs:46` |
| Parse | SDP (RFC 4566) with `m=audio` | `src/sdp.rs` |

## The shared AoIP library

Other plugins take these readers with `default-features = false`.

| Module | Standard | Used by |
|---|---|---|
| `sdp` | RFC 4566, AES67, SMPTE ST 2110-30 | RAVENNA, SAP, DANTE, AES67 |
| `sap` | RFC 2974, port 9875 (`SRC/src/sap.rs:42`) | SAP, AES67 |
| `ptp` | IEEE 1588-2008, IEEE 802.1AS | PTP, AES67 |
| `rtsp` | `/by-name/` path | RAVENNA, AES67 |

The fixtures in `SRC/vectors/sdp/` are a contract: `sdp::corpus()` gives each file with its expected result, and consumers run it in their own tests.

## Configuration (`config.ini`, `[ravenna]`)

`raise` = `on-sighting`, `enabled`, `restate_s` 30, `rtsp_timeout_s` 4, `presence_protocols` = `ravenna`, `presence_inactive_after_s` 0, `panels_expire_after_s` 120.

## Shared runner contracts

The binary is built on `apk-plugin-runner` (the `APK.plugin.SDK` repository). The runner keeps these contracts for this module. The file paths are those of the monorepo engine tree.

| Contract | Value | Kept by |
|---|---|---|
| Broker | `MQTT_HOST`, `MQTT_PORT`, `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:338`, `DISCOVERY.Engine/SRC/RUNNER/src/session.rs:27` |
| Config, retained | `APK.audio/System/Protocols/ravenna/config` (`config.ini` as JSON), `/status` = `online`, `/host` on a broker that the bench owns | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:181` |
| Last will, retained | `APK.audio/System/Protocols/ravenna/incoming/state` = `unavailable` | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:36` |
| Tick | `APK.audio/System/Protocols/ravenna/incoming/telemetry` with `uptime_s`, `pid`, `last_tick_age_s` | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:68` |
| API description, retained | `APK.audio/System/Protocols/ravenna/incoming/api`; `APK.audio/System/Protocols/ravenna/outgoing/api_get` asks for it again | `DISCOVERY.Engine/SRC/RUNNER/src/api.rs:5` |
| Self test | `APK.audio/System/Protocols/ravenna/outgoing/selftest` and `/outgoing/selftest_run`; the result comes back in `incoming/` | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:337` |
| Config override | `APK_PLUGIN_CONFIG` = a `config.ini` file that replaces the compiled-in one | `DISCOVERY.Engine/SRC/RUNNER/src/group.rs:34` |
| Watchdog and stop | `APK_PLUGIN_STALL_SECS` (default 120), `APK_PLUGIN_DRAIN_SECS` (default 8), `APK_POD` | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:370` |
| Command line | no argument runs the agent; `--help` and `--version` print and exit | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:365` |
| Disable | `enabled = false`: the process idles and reports "disabled in config" | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:434` |
| Loopback telemetry | `GET /status` and `GET /telemetry` on `127.0.0.1:8213`; `APK_TELEMETRY_PORT` moves it, `0` turns it off | `agent.toml` `[telemetry]`, `DISCOVERY.Engine/SRC/RUNNER/src/loopback.rs:53` |
| Presence, retained | `APK.audio/Discovery/…/{deviceId}`: the status of each device | `DISCOVERY.Engine/SRC/RUNNER/src/presence/mod.rs:3` |
| Device panels, retained | `APK.audio/System/Gui/Panels/<key>`, built from `gui/manifest.json` and its template | `DISCOVERY.Engine/SRC/RUNNER/src/panels.rs:92` |

## Device root and presence record

| Item | Contract | Kept by |
|---|---|---|
| `APK.audio/System/Protocols/ravenna/Device/{host}` | the device root that the host presence record points to. `{host}` and `{session}` are sanitized names | `SRC/src/agent.rs:99`, `:347` |
| Presence `extra.ravenna.streams[]` | for each stream: `session`, `format`, `sample_rate`, `channels`, `destination`, `rtp_port`, `ptime_ms`, `clock_domain`, `refclk`, `direction` | `SRC/src/agent.rs:334` |

A host goes inactive only when its last stream goes.

## SAP packet

`sap::encode` writes and `sap::parse` reads SAP version 1 with payload type `application/sdp`. Groups: `239.255.255.255` (AES67) and `224.2.127.254` (global), port 9875. Encrypted and compressed packets are refused (`SRC/src/sap.rs:42`, `:55`, `:120`).

## Panel manifest

`gui/manifest.json` declares the family `ravenna`: `tab` `2_RAVENNA`, `tree` `7_Device_Consoles`, `bim.part` `protocol/ravenna`. The template is `gui/ravenna/ravenna.json`.

## Log lines and problem records (shared runner)

| Topic | Direction | Retained | Content | Kept by (engine tree) |
|---|---|---|---|---|
| `APK.audio/System/Log/ravenna/{level}` | publish | no | contract `LogLine`: every line the runner or `elog!` prints | `DISCOVERY.Engine/SRC/RUNNER/src/report.rs:5`, `:273` |
| `APK.audio/System/Problems/ravenna/{key}` | publish, clear | yes | contract `ProblemRecord`: raised while a fault lasts | `DISCOVERY.Engine/SRC/RUNNER/src/report.rs:177`, `:185` |

## RTSP and SDP details

| Item | Contract | Kept by |
|---|---|---|
| Request | `DESCRIBE <url> RTSP/1.0`, `CSeq: 1`, `Accept: application/sdp`, `User-Agent: APK.audio-discovery`; only `RTSP/1.0 200` is used; at most 8192 bytes are read | `SRC/src/agent.rs:116`, `:147` |
| Announcement used | first IPv4 address; an IPv6-only announcement is ignored | `SRC/src/agent.rs:269` |
| SDP read for a stream | `s=`, `c=`, `m=`, `a=rtpmap`, `ptime`, `clock-domain`, `ts-refclk`, `recvonly`/`sendonly`/`sendrecv`/`inactive` | `SRC/src/sdp.rs:131` |
| `format` value | `<codec> <rate>Hz <n>ch`, `audio`, or `not an audio stream` | `SRC/src/sdp.rs:109` |

## Exported library API

| Item | Kept by |
|---|---|
| `sdp::parse` returns `StreamInfo` | `SRC/src/sdp.rs:131` |
| `sdp::parse_stream` returns `StreamDesc` or an error: L16/L24 only (AM824 refused), 1 to 64 channels | `SRC/src/sdp.rs:332` |
| `sdp::generate(StreamDesc)` writes AES67 or ST 2110-30 SDP | `SRC/src/sdp.rs:296` |
| `sdp::conformance_level` (A, AX, B, BX, C, CX), `sdp::channel_order`, `Encoding`, `Profile` (`aes67`, `st2110-30`) | `SRC/src/sdp.rs:225`, `:263`, `:278` |
| `sap::encode`, `sap::parse`, `sap::msg_id_hash` (FNV-1a folded to 16 bits) | `SRC/src/sap.rs:55`, `:70`, `:120` |
| `rtsp::url_encode`, `url_decode`, `by_name_url` | `SRC/src/rtsp.rs:13`, `:28`, `:46` |
| `ptp::parse` (PTPv2, ports 319 and 320, group `224.0.1.129`), `ptp::encode_delay_req`, `PtpMessage`, `clock_id_to_mac` | `SRC/src/ptp.rs:38`, `:423`, `:451` |
| Cargo features: `agent` (default), `serde` | `SRC/Cargo.toml:19` |

## Container and build

| Item | Contract | Kept by |
|---|---|---|
| Compose | project `apk-audio`, service `ravenna`, container `Plugin-RAVENNA`, profile `discovery`, extends `plugin-host` | `Docker/docker-compose.yml` |
| Labels | `audio.apk.raise`, `audio.apk.serves`, `audio.apk.purpose` (with `.what`, `.why`), `audio.apk.endpoint.1` (`tcp://127.0.0.1:554`) | `Docker/docker-compose.yml` |
| From `plugin-host` | host network, all capabilities dropped, read-only root, `/tmp` tmpfs, volumes `apk-audio-logs` on `/logs` and `apk-audio-mac-lookup-cache` on `/var/lib/apkaudio/mac`, healthcheck `apk-plugin-health` | `DISCOVERY.Engine/Docker/plugin-base.yml` |
| Environment from `plugin-host` | `MQTT_HOST` (from `APK_BAREMETAL_MQTT_HOST`, default `127.0.0.1`), `MQTT_PORT` (from `APK_BAREMETAL_MQTT_PORT`, default `1883`), `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD`, `APK_NODE`, `APK_IMAGE_REV` | `DISCOVERY.Engine/Docker/plugin-base.yml` |
| CI | reusable workflow `APK.plugin.SDK/.github/workflows/plugin-ci.yml@sdk-v2.5` | `.github/workflows/ci.yml` |

## Self-test checks

Names in the report, kept by `SRC/src/self_test.rs`: `landing_spots_build`, `config_section_still_names_this_module`, `an_sdp_yields_a_stream`. The exported entry is `self_test_json(depth_word)`.

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/Protocols/ravenna/Device/desk_local/Desk_preMO` | `SRC/src/agent.rs:585` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<protocol>/Device/<device path>` |
| `APK.audio/System/Protocols/ravenna/Device/desk_local` | `SRC/src/agent.rs:591` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<protocol>/Device/<device path>` |
| `APK.audio/System/Protocols/ravenna/Device/desk` | `SRC/src/agent.rs:678` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<protocol>/Device/<device path>` |

## Audit coverage

Line-by-line contract audit. Blank lines, punctuation-only lines, comment lines, Rust `use` lines and `#[cfg(test)]` modules were filtered out before reading; their contents are not audited.

Read: `Docker/docker-compose.yml`, `.github/workflows/ci.yml`, `SRC/Cargo.toml`, `SRC/agent.toml`, `SRC/config.ini`, `SRC/gui/manifest.json`, `SRC/src/agent.rs`, `bin/apk-ravenna.rs`, `lib.rs`, `ptp.rs`, `rtsp.rs`, `sap.rs`, `sdp.rs`, `self_test.rs`, the files in `SRC/vectors/sdp/`.

Not read: the panel template `SRC/gui/ravenna/ravenna.json`, `README.md` and other `Documentation/` pages, lock files, pictures, `.gitignore`.

The runner line references under `DISCOVERY.Engine/SRC/RUNNER/` belong to another repository. Only those lines and their neighbours were checked, not that whole source.

*Part of APK.audio. MIT Licence.*
