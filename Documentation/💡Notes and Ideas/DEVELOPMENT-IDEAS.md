# Development ideas in PLUGIN.RAVENNA

← [Notes and Ideas](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

These are directions that the code and its history show. This page holds no to-do list. Roadmap items live only in the monorepo `roadmap.htm`.

## A library with a plugin on top

Feature `agent` adds the agent, mDNS, MQTT and the runner. Without it, the crate is only the readers and needs `std`.

## Strict and lenient readers

`parse` is lenient for discovery. `parse_stream` is strict for a subscriber. One file holds both, so a consumer selects the level that it needs.

## Pinned by revision

Consumers pin this repository by git `rev` and test the corpus. A change in a reading fails in the consumer, not on the bench.

*Part of APK.audio. MIT Licence.*
