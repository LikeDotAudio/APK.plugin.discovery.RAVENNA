# PLUGIN.RAVENNA operator manual

← [Manual and Artifacts](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

This plugin finds RAVENNA and AES67 audio streams. For each stream it shows the format, the address and the clock data. It receives no audio and makes no connection.

## Before you start

- The broker must run on the node.
- The node must be on the same network segment as the audio devices.
- The devices must announce with mDNS and answer RTSP `DESCRIBE`.

## Start the plugin

1. Open a terminal in the APK.audio monorepo.
2. Start the container:

```sh
COMPOSE_PROFILES=discovery docker compose -f 'PODS/POD.THICK/PLUGINS/PLUGIN.RAVENNA/Docker/docker-compose.yml' up -d --build
```

3. Subscribe to `APK.audio/System/Protocols/ravenna/Device/#`.
4. Wait up to 30 seconds.

## Screen description

Each audio stream presents its own panel. The panel shows fields only.

![Shipped RAVENNA stream panel template](../%F0%9F%93%B8Shots/panel.png)

The picture shows the shipped template with no stream. The Touch Panel Builder draws it.

## Operate

1. Read the host name and the session name from the topic.
2. Read `destination` and `rtp_port` to find the multicast stream.
3. Read `format`, `sample_rate`, `channels` and `ptime_ms`.
4. Read `clock_domain` and `refclk` to check the PTP reference.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| A stream does not show | Its SDP has no `m=audio` line | Check the device; cameras are refused on purpose |
| A stream does not show | The RTSP `DESCRIBE` took more than 4 seconds | Check the RTSP server of the device |
| A device goes away late | mDNS sent no goodbye | Wait for the record to expire |
| The tree is empty | The agent is down | Start the container |

## Limits

- The plugin only reads descriptions.
- The messages are not retained.
- The plugin does not fetch an SDP again to restate it.

*Part of APK.audio. MIT Licence.*
