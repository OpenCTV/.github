<picture>
  <source media="(prefers-color-scheme: dark)" srcset="openctv-lockup-white.svg">
  <img alt="OpenCTV" src="openctv-lockup-light.svg" height="48">
</picture>

**Delivery, measurement and identity for connected TV, out in the open.**

Open tools and open data for connected TV advertising. A streaming ad break passes through an ad server, a stitcher, a manifest, a player and the beacons that count it, and each keeps its own record. OpenCTV checks that chain against its own specifications, publishes what it finds with the code to rerun it, and builds open tools that show where the records first stop agreeing.

### Published findings

| Topic | What it found | Code and data |
| --- | --- | --- |
| VAST player conformance | Six open-source clients checked against 108 requirements of VAST 4.3 | [methodtrace/2026-vast-client-conformance](https://github.com/methodtrace/2026-vast-client-conformance) |
| Household identity | How fast stored household assignments go out of date, from 18 years of public records | [methodtrace/2026-stale-household-assignments](https://github.com/methodtrace/2026-stale-household-assignments) |
| Dynamic ad insertion | When trigger timing changes which policy looks better | [methodtrace/2026-dai-timing](https://github.com/methodtrace/2026-dai-timing) |
| Live ad pods | The seconds in a live break that no amount of demand can fill | [methodtrace/2026-pod-unfilled-seconds](https://github.com/methodtrace/2026-pod-unfilled-seconds) |

All four, in plain language: [openctv.org/findings](https://openctv.org/findings/)

### Tools, in shipping order

| Repo | Status | What it does |
| --- | --- | --- |
| `divergence-library` | In progress | How CTV ad transactions go wrong, plus the shared schemas |
| `hls-manifest-diff` | Next | Compare two HLS manifests by meaning, not text |
| `stream-fixtures` | Planned | Reproducible broken streams, each tied to a library entry |
| `cuechain` | Planned | One ad break signal, followed across every cue |
| `openctv` | Planned | One command, one report, one evidence chain |

Releases ship when they install clean, the quickstart works and the tests pass. There are no dates on the roadmap.

[openctv.org](https://openctv.org) · hello@openctv.org

Founded and maintained by [Prashant Chaudhary](https://openctv.org/about/), Santa Clara, California. Sister project: [ReachPost](https://reachpost.org). Apache-2.0 for code, CC-BY-4.0 for the library, schemas and fixtures. Not affiliated with any standards organization.
