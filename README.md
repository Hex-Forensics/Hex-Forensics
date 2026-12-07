<p align="center">
  <img src="banner.svg" width="860" alt="FORSENSICS-COLLAB: digital forensics, OSINT, crawl engineering">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-020a02?style=for-the-badge&logo=python&logoColor=39ff14" alt="Python">
  <img src="https://img.shields.io/badge/django-020a02?style=for-the-badge&logo=django&logoColor=39ff14" alt="Django">
  <img src="https://img.shields.io/badge/typescript-020a02?style=for-the-badge&logo=typescript&logoColor=39ff14" alt="TypeScript">
  <img src="https://img.shields.io/badge/react-020a02?style=for-the-badge&logo=react&logoColor=39ff14" alt="React">
  <img src="https://img.shields.io/badge/sqlite-020a02?style=for-the-badge&logo=sqlite&logoColor=39ff14" alt="SQLite">
  <img src="https://img.shields.io/badge/linux-020a02?style=for-the-badge&logo=linux&logoColor=39ff14" alt="Linux">
</p>

<p align="center">
  <img src="terminal.svg" width="860" alt="Terminal session: whoami returns forsensics-collab; focus is digital forensics, OSINT, web crawling and data pipelines; projects are restricted; status online.">
</p>

## `> cat about.txt`

Investigation tooling for the open web. The work here turns very large, messy sets of
domains and pages into evidence an analyst can act on: what a site is, who it targets,
which indicators it exposes, and where the trail leads next.

Everything is built to run unattended at scale, stay inside a fixed budget, and leave a
record that can be checked afterwards.

<p align="center">
  <img src="stats.svg" width="860" alt="155K+ URLs processed, 78K+ pages analysed, 256 parallel workers, 84K domains triaged in one sweep">
</p>

## `> ./capabilities --list`

| Module | What it does | How |
| :-- | :-- | :-- |
| `recon.crawler` | Fetches and reads public pages at scale | Multi-threaded frontier, URL identity keys, per-domain caps, robots-aware fetching |
| `osint.discovery` | Finds targets nobody handed over | Search-driven discovery, outbound-link ranking, lookalike and clone-domain sweeps over DNS |
| `forensics.trace` | Turns pages into evidence | Indicator extraction, site-type classification, audience detection, stored page records |
| `chain.trace` | Follows funds across wallets | Multi-hop flow tracing, contract checks, exchange and bridge attribution |
| `ai.review` | Triage that a person would take weeks to do | Batched LLM classification, self-learning search queries, hard spending caps |
| `data.pipeline` | Keeps the dataset clean | Deduplication, resumable runs, retry passes, CSV and Markdown export |
| `viz.console` | Shows the operation live | Streaming dashboard, activity console, radar and pipeline views |

<p align="center">
  <img src="panels.svg" width="860" alt="Loaded modules: recon.crawler, osint.discovery, forensics.trace, ai.review, data.pipeline, viz.console. Radar scope scanning.">
</p>

## `> ./pipeline --explain`

```text
 SEEDS / QUERIES
       │
       ▼
 ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐
 │ DISCOVER  │──▶│   FETCH   │──▶│  EXTRACT  │──▶│ CLASSIFY  │──▶│  REPORT   │
 │ search,   │   │ 256 thr., │   │ text,     │   │ rules +   │   │ dashboard,│
 │ links,    │   │ dedupe,   │   │ links,    │   │ LLM batch │   │ exports,  │
 │ clones    │   │ robots    │   │ indicators│   │ review    │   │ documents │
 └───────────┘   └───────────┘   └───────────┘   └───────────┘   └───────────┘
       ▲                                               │
       └────────── new queries learned from results ◀──┘
```

## `> cat arsenal.txt`

```text
LANGUAGES    Python · TypeScript · SQL
BACKEND      Django · Django REST Framework · threaded crawl engine
FRONTEND     React · Vite · canvas and SVG visualisation
STORAGE      SQLite (WAL) · JSON run archives · Markdown and CSV exports
AI           LLM classification · web-search discovery · cost accounting
NETWORK      DNS resolution pools · HTTP clients · robots.txt handling
REPORTING    PDF specifications with diagrams · live dashboards
QUALITY      pytest suites · type-checked builds
```

## `> ls -la ~/projects`

| Project | Type | Status |
| :-- | :-- | :-- |
| Web intelligence crawler | Discovery, crawl and classification engine with a live console | `private` · active |
| Wallet intelligence dashboard | Analyst dashboard for wallet and flow investigation | `private` · active |

Source is private by default. Access is granted per engagement.

## `> ./contact --open`

```text
CHANNEL   open an issue on this repository
REPLY     through GitHub
```

<p align="center">
  <img src="footer.svg" width="860" alt="End of transmission">
</p>
