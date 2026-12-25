# The character of PLUGIN.RAVENNA

← [Philosophy](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

## What it cares about

It cares about evidence. An RTSP answer is not a RAVENNA device until its SDP says audio.

## Its voice

The crate header explains a chain and then states why each link is there. "Port 554 proves nothing on its own — IP cameras answer RTSP too" (`SRC/src/lib.rs:31`). The kept-nothing rule is stated as a load: "The restate timer is load-bearing" (README.md).

## Odd choices, and the scars behind them

- **One home for the wire readers.** The 2026-10-30 audit moved SDP, SAP, PTP and RTSP path code here, so four other plugins read one reading of each format (`src/lib.rs`).
- **The restate never fetches again.** A bus policy must not become a DESCRIBE on every device every 30 seconds (`src/agent.rs`).
- **A test that only counts publish calls** holds the no-keep policy: no direct publish call exists in the agent (`src/agent.rs`).

*Part of APK.audio. MIT Licence.*
