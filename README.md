# Tardigrade

**The Drop-In Agentic Tarpit & API Workflow Sidecar**

![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB.svg?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Async_Proxy-009688.svg?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Self--Hosted-2496ED.svg?logo=docker&logoColor=white)

Status: **under active development.** V1 is in progress. The repo will hold code, tests and docs as each step lands.

Tardigrade is a self-hosted Python reverse proxy that sits in front of a real web app or API. It quietly moves automated attack agents into a fake copy of the app. Real users stay untouched.

**Zero app code changes. Zero defender-side LLM costs. Zero central telemetry.**

## Why This Project Exists

Autonomous offensive tools (such as ARTEX) can map, probe and chain web and API weaknesses in minutes. A normal WAF replies with a clear `403 Forbidden` or `429 Too Many Requests`. That reply tells the agent to pivot, rotate IPs or change its payloads.

Tardigrade uses deception first:

1. **Workflow Graph:** Enforces expected parent-child order on sensitive routes (`/admin`, `/export`, `/checkout`, `/refund`).
2. **Tarpit Diversion:** Bad requests go to a seeded, app-mimicking decoy with fake `sk_live_...` canary keys.
3. **Containment:** When an agent replays a canary on a real route, Tardigrade logs a redacted incident and can write an expiring IP ban for Fail2Ban.

## Architecture

Tardigrade runs behind standard edge TLS termination (NGINX, Caddy, Traefik, AWS ALB, Kubernetes Ingress). It never binds to port 443 directly.

```mermaid
flowchart LR
    Client["Client / AI Agent"] -->|"HTTPS :443"| Edge["Edge Proxy (NGINX / Caddy / ALB)"]
    Edge -->|"HTTP"| Sidecar["Tardigrade Sidecar (FastAPI / Uvicorn)"]
    Sidecar -->|"Valid Workflow"| App["Real App (Internal Network)"]
    Sidecar -->|"Violation / Tainted"| Tarpit["Seeded Tarpit + Canary Minting"]
    Tarpit -->|"Tier 2/3 Redacted JSONL"| F2B["Fail2Ban / Alert Webhook"]
    Admin["Admin Listener (127.0.0.1 only)"] -.->|"Config & Metrics"| Sidecar
```

### The 3-Check Core

Every request on a monitored route passes three fast in-memory checks. A failure taints the session and sends it to the tarpit.

* **Check 1, Order (Workflow Graph):** Checks `method + path` parent-child rules on sensitive routes. Paths are canonicalized (`..`, `//`, percent-encoding) for matching. The original raw path and query string go upstream. Unauthenticated or expired requests pass straight to the real app for a real `401` or `302`. Multi-tab use, reloads and bookmarks stay safe. A TTL-bound taint mark on `(anonymous cookie + User-Agent)` stops an attacker who re-authenticates with stolen credentials.
* **Check 2, Rate:** Per-IP and per-session token buckets. On a burst, Tardigrade delays the reply and returns `429` with a long `Retry-After`.
* **Check 3, Payload:** Cached regex and shape checks on allowed routes. It catches quotes, SQL and comment markers, unexpected parameter names, large fields and deep JSON. Limits: 64 KB raw body, 128 KB decompressed body (`gzip`, `deflate`, `br`, `zstd`), 16 JSON nesting levels. Per-route `free_text_fields` exempt real prose fields.
* **Recon and correlation:** Distinct `404` rates and directory sweep shapes across all routes. A small correlation window over `(client IP, header order hash, User-Agent)` catches many workers that split probes across sessions.

### Trusted Edge IP Handling

The client IP is only as good as the edge proxy in front of it.

* `trusted_proxies` in `config.yaml` is a CIDR list.
* Forwarded headers (`X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP`) are used only when the direct peer is in that list.
* IPv4-mapped IPv6 addresses (`::ffff:1.2.3.4`) unwrap to IPv4 first. IPv4 then normalizes to `/32`, true IPv6 to `/64`. These go into the allowlist check, the rate buckets and the Fail2Ban output.

### Tarpit and Canaries

* **Path-seeded decoys:** Each unknown path gets a deterministic response seeded with `HMAC-SHA256(SECRET_KEY, domain + path)`. Status codes, body size and headers follow the real app's `fingerprint.json`. Different paths give different replies. A repeat probe of one path gives identical bytes.
* **Realistic timing:** Tarpit delays come from a rolling sample of the last 200 real upstream latencies.
* **Two tarpit modes:** Slow drip (varied errors or `429` + `Retry-After`) and a human-check page.
* **Self-DoS guardrails:** 100-slot global semaphore, per-session slot caps of 5 to 10.
* **Durable canaries:** New `sk_live_...` canaries are written to SQLite WAL at once, with a `placement` tag. A crash never loses a Tier 3 alert. Lures such as `/.env` and `/.git/config` hold only the tagged canary and plain placeholder values. The lure list is a config option and is off by default in `--observe-only`.

### Hot State

Rate buckets, sliding windows and taint flags live in memory. A background task flushes them to SQLite WAL every 1 to 2 seconds. A normal request never waits on a disk write. Canary rows write at once because minting is rare.

## Alerting and Containment

All sensitive headers (`Cookie`, `Set-Cookie`, `password`, `token`, non-canary `Authorization`) are redacted at capture, before memory or disk. Session keys and allowlist tokens are stored only as HMAC hashes. The admin listener binds to `127.0.0.1` only.

| Tier | Trigger | Action | SOC alert? |
| --- | --- | --- | --- |
| **1** | Order, rate or payload violation | Log and silently divert to tarpit | **No** (weekly sampling counter) |
| **2** | Client follows a decoy breadcrumb | Stall in maze, save redacted transcript (`0600`) | **Low / bundled** |
| **3** | Canary replayed on any real route | Collapsed incident, Fail2Ban jail line | **Yes** (Critical, rate-limited) |

Tier 3 has per-canary cooldowns and an hourly cap on webhook pages. Local JSONL and SQLite logs are never muted.

Fail2Ban support is a config switch. The default only logs the ban line. When enabled, it writes `/32` IPv4 and `/64` IPv6 entries, checks `allowlist_ips` first, uses short bans of 15 to 30 minutes to protect shared NAT and mobile users, and emits an event on every ban.

## Tech Stack

| Component | Technology |
| --- | --- |
| Proxy and tarpit core | Python 3.12+, FastAPI, Uvicorn, `httpx`, Pydantic, PyYAML |
| State and canary store | SQLite (WAL mode) behind a pluggable `StateStore` interface |
| Decompression | `brotli`, `zstandard` |
| Deployment | Docker, Docker Compose, optional Caddy profile |
| Containment and alerts | Fail2Ban log writer (optional), structured JSONL (`0600`), generic webhook |
| Red-team harness (Step 5) | Mock vulnerable FastAPI app, attack script, local ARTEX and Ollama run |

## Threat Model and Scope

Full details will live in `THREAT_MODEL.md` and `SECURITY.md`, added in Step 1.

* **In scope:** Out-of-order API probing, semantic auth and 2FA bypass attempts, automated scanner and agent recon, and credential pivots against web apps and APIs.
* **Out of scope:** TCP and port scans below HTTP, off-platform canary reuse, valid pre-stolen credentials used fully in order, and memory-corruption or zero-day bugs hit through valid requests.
* **Known V1 limits:** Taint state is in memory. A crash or restart clears it, so an attacker starts clean. State is also not shared across two or more replicas without Redis or sticky sessions. Both are planned for V2.

## Roadmap

Each V1 step ends with a verification gate.

**V1 (in progress), Core Sidecar and ARTEX Benchmarks**

1. **Foundation, config and proxy core:** Repo and governance files, Pydantic-validated `config.yaml`, IP normalizer, dual listeners (public proxy and `127.0.0.1` admin), path canonicalization, container layout. Gate: URL normalization tests pass, `bench.py` shows 10 ms or less p99 overhead.
2. **The 3-check engine and recon detection:** Workflow graph, rate buckets, payload checks with encoding limits, recon and cross-worker correlation, in-memory hot state, `--observe-only` mode. Gate: zero false positives on real browser flows, bad traffic tainted, budget held.
3. **Tarpit, fingerprinting and canaries:** `fingerprint.json` mimicry, sampled delays, seeded decoys, two tarpit modes, semaphore limits, durable canary minting, clean lures. Gate: same path gives same bytes, different paths vary, canary survives a restart.
4. **Privacy, alerting and safe containment:** Redaction at capture, 3-tier alerting, optional Fail2Ban writer with allowlist and short bans. Gate: canary replay test passes end to end.
5. **Red-team harness and ARTEX benchmarks:** Mock app, attack script, isolated ARTEX run with Ollama, published numbers (p99 delta, turns burned, tokens spent, canary hit rate, time to trap).

**V2 (planned), UX, Adaptive Baselines and Virtual Patching**

* `sidecar init` and `sidecar doctor` CLI.
* Baseline learning from observe-only logs, with live session drift scoring.
* Cross-task reputation store in SQLite, with optional ASN lookup.
* Hot-reloadable `virtual_patches` and retroactive log replay.
* Local-only status dashboard on `127.0.0.1`.
* Shared state across replicas via Redis.

**V3 (future), Separate Scale Option**

* Optional Rust sidecar (`axum` / `tokio`) for very low memory and sub-millisecond overhead.

A Cloudflare Workers deploy is a separate project. Python will not run there, and Workers limits how long a response can stay open, which the tarpit needs.

## License and Authorized Use

Licensed under the **Apache License 2.0**. The `LICENSE` file is added in Step 1.

Tardigrade is meant only to defend systems you own or have written permission to protect. Captured attacker transcripts stay local, with credentials removed.
