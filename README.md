# Blackbird Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A **Blackbird cookbook** — username search across social platforms. Second-tier OSINT tool in the wave-8 set. Patterns are planned from the design, not yet from fleet runs. Search only usernames you own or are authorized to research. It is intended for Practitioners who check username presence across social platforms. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Repository role and status

**Status:** Active, public — first pattern pass landed. The offline pattern below is runnable; live-tool passes remain planned.

**What this repository is:** Blackbird patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Practitioners who check username presence across social platforms.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

None of the items below are required for the offline pattern; they apply to live-tool passes.

- Blackbird in the fleet Python environment
- A username you own or are authorized to research
- Python 3.11+

## Patterns

One offline pattern is runnable now. It uses bundled fixture data; no credentials, network calls, or upstream binaries are required.

| # | Example | What it demonstrates | Status |
|---|---------|----------------------|--------|
| 01 | `examples/pattern.py` | Normalize a Blackbird account result into a flat record. | Runnable offline with bundled fixture |
| 02+ | planned live-tool passes | Documented in the original roadmap notes | Not written |

## Repository layout

```text
blackbird-cookbook/
├── examples/          # runnable offline pattern
├── tests/             # stdlib unittest checks
├── README.md
└── LICENSE
```

## Verification

Run from the repository root:

```bash
python examples/pattern.py
python -m unittest discover -s tests
```

The pattern contains original MIT code only; the upstream tool keeps its own license and is not bundled here.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## More from this series

- [sherlock-cookbook](https://github.com/ZQM-Computing/sherlock-cookbook) — Username presence checks across public sites
- [maigret-cookbook](https://github.com/ZQM-Computing/maigret-cookbook) — Username search with extended site coverage and reporting
- [snscrape-cookbook](https://github.com/ZQM-Computing/snscrape-cookbook) — Social media scraping from Python and CLI
