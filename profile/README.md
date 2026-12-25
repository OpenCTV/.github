<picture>
  <source media="(prefers-color-scheme: dark)" srcset="openctv-lockup-white.svg">
  <img alt="OpenCTV" src="openctv-lockup-light.svg" height="48">
</picture>

**CTV runs better in the open.**

Every company that handles a streaming TV ad keeps its own record. When the records disagree, someone waits to be paid. OpenCTV builds open tools and data that show what ran.

### Released

| Release | What it does |
| --- | --- |
| [Ad Break Lens](https://github.com/OpenCTV/adbreaklens) | Checks a DASH manifest for known ad break mistakes, and shows the line and the fix. [Use it in your browser](https://openctv.org/adbreaklens/) or from the command line |
| [Stream pairs](https://openctv.org/stream-fixtures/) | 12 correct DASH streams, and the same 12 with one fault each, for testing players and checkers |
| [DASH ad insertion catalog](https://openctv.org/catalog/) | 493 publicly documented problems with ads in DASH streams, searchable by symptom, each with its sources. [Download the data](https://github.com/OpenCTV/dash-pathology-catalog) |

### In progress, not yet released

| Project | What it does |
| --- | --- |
| CTV supply market view | Which apps and channels sell ads, through which sellers, from public app-ads.txt and sellers.json files |
| [Local Source Identification](https://openctv.org/lsi/) | A draft specification for checking that a stream sold as a local TV station belongs to that station |

### Published, with code and data

| Topic | What it found | Code and data |
| --- | --- | --- |
| VAST player conformance | Six open-source clients checked against 108 requirements of VAST 4.3 | [methodtrace/2026-vast-client-conformance](https://github.com/methodtrace/2026-vast-client-conformance) |
| Household identity | How fast stored household assignments go out of date, from 18 years of public records | [methodtrace/2026-stale-household-assignments](https://github.com/methodtrace/2026-stale-household-assignments) |
| Dynamic ad insertion | When trigger timing changes which policy looks better | [methodtrace/2026-dai-timing](https://github.com/methodtrace/2026-dai-timing) |
| Live ad pods | The seconds in a live break that no amount of demand can fill | [methodtrace/2026-pod-unfilled-seconds](https://github.com/methodtrace/2026-pod-unfilled-seconds) |

All four, in plain language: [openctv.org/findings](https://openctv.org/findings/)

Releases ship when they install clean, the quickstart works and the tests pass.

[openctv.org](https://openctv.org) · hello@openctv.org

Founded and maintained by [Prashant Chaudhary](https://openctv.org/about/). Sister project: [ReachPost](https://reachpost.org). Apache-2.0 for code, CC-BY-4.0 for data. Not affiliated with any standards organization.
