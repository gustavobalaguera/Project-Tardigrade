# Tardigrade (Future Plans, Still Under Active Development)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.12+-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Async_Proxy-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Self--Hosted-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)

A self-hosted Python reverse proxy (**FastAPI, SQLite, Docker**) that silently diverts automated attack agents into a fake copy of your web app. It enforces normal request order, mimics the app's errors, and plants canary API keys to catch reuse—leaving real users untouched.

**UNDER DEVELOPMENT**

> **Zero application code changes. Zero defender-side LLM costs. Zero central telemetry.**

---

## Why This Project Exists

Autonomous offensive AI frameworks (such as ARTEX) can recon, probe, and chain web/API vulnerabilities in minutes. Traditional WAFs respond with noisy `403 Forbidden` or `429 Too Many Requests` errors, which gives autonomous agents immediate feedback to pivot, rotate IPs, or change payloads.

**Tardigrade** takes a deception-first approach:
1. **Positive-Security Workflow Graph:** Enforces expected parent-child navigation on sensitive routes (`/admin`, `/export`, `/checkout`, `/refund`) without touching normal browsing.
2. **Silent Tarpit Diversion:** Out-of-order probes are quietly routed into a deterministic, app-mimicking tarpit seeded with indistinguishable `sk_live_...` canary credentials.
3. **High-Signal Containment:** When an agent replays a minted canary against a real endpoint, Tardigrade logs a PII-redacted critical incident and triggers automated, expiring IP bans via **Fail2Ban**.

---

## Architecture Overview

Tardigrade runs as an HTTP sidecar behind standard edge TLS termination (NGINX, Caddy, Traefik, AWS ALB, or Kubernetes Ingress—never bound directly to port 443).

```mermaid
flowchart LR
    Client["Client / AI Agent"] -->|HTTPS :443| Edge["Edge Proxy (NGINX / Caddy / ALB)"]
    Edge -->|HTTP| Sidecar["Tardigrade Sidecar (FastAPI / Uvicorn)"]
    Sidecar -->|Valid Workflow| App["Real App (Internal Network)"]
    Sidecar -->|Violation / Tainted| Tarpit["Built-In Seeded Tarpit + Canary Minting"]
    Tarpit -->|Tier 2/3 Redacted JSONL| F2B["Fail2Ban / Alert Webhook"]
    Admin["Localhost / Internal Only (127.0.0.1)"] -.->|Config & Metrics| Sidecar
```

## Key Security & Engineering Highlights

Designed to be production-grade rather than a proof-of-concept honeypot:

* **10 ms p99 Latency Budget:** Benchmarked (`bench.py`) to add **≤ 10 ms at p99** on normal pass-through traffic. Live SQLite WAL state runs on SSD; workflow checks evaluate `method + path` only.
* **Match Normalized, Forward Original:** Canonicalizes URLs (`..`, `//`, percent-encoding) to prevent rule bypasses while forwarding the original raw path and query string upstream so signed URLs and app routing never break.
* **Real-User Safe by Default:**
  * Unauthenticated or expired requests pass through to the real app for authentic `401`/`302` handling.
  * Supports multi-tab browsing, page reloads, and HMAC-hashed machine/API allowlists.
  * Ships with `--observe-only` mode to measure `"sessions that hit a rule"` before enabling active diversion.
  * **Fail-Open Design:** Internal proxy errors fail open so production traffic stays up (built to run as 2+ replicas behind an edge proxy).
* **Kerckhoffs-Safe Mimicry & Self-DoS Protection:** Zero hardcoded decoy strings in the public repo. Decoys are seeded per domain via `HMAC-SHA256(SECRET_KEY, domain)`, wrapped in the real app's error envelope (`fingerprint.json`), and bounded by a 100-slot global semaphore with per-session caps and a `~40 ms` latency floor.
* **Privacy & Secret Hygiene:** Scrubs `Cookie`, `Set-Cookie`, `password`, `token`, and non-canary `Authorization` headers **at capture** (before touching memory or disk). Session keys and allowlist tokens are stored as HMAC hashes—never plaintext.
* **Isolated Control Plane:** Admin endpoints (config reload, canary list, metrics) bind strictly to `127.0.0.1` / internal network and are never exposed on the public listener.

---

## 3-Tier Low-Noise Alerting & Containment

| Tier | Trigger | Automated Action | SOC Alert? |
| :--- | :--- | :--- | :--- |
| **Tier 1** | Workflow graph violation on a protected route | Log + silently divert session to tarpit | **No** *(weekly sampling counter)* |
| **Tier 2** | Client follows fake error breadcrumb into decoy route | Stall in maze + save redacted transcript (`0600`) | **Low / Bundled** |
| **Tier 3** | Client replays minted `sk_live_...` canary on any real route | Collapse incident + write to Fail2Ban jail (expiring IP ban) | **Yes (Critical, rate-limited)** |

*Note: Tier 3 cooldowns and global hourly caps mute duplicate webhook pages to prevent alert-flooding, while **never** muting local JSONL/SQLite logs.*

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Proxy & Tarpit Core** | Python 3.12+, FastAPI, Uvicorn, `httpx`, Pydantic, PyYAML |
| **State & Canary Store** | SQLite (WAL mode) behind a pluggable `StateStore` interface |
| **Deployment & Isolation** | Docker, Docker Compose (agnostic to NGINX, Caddy, Traefik, K8s, or systemd) |
| **Containment & Alerting** | Fail2Ban (expiring bans), structured JSONL (`0600`), generic webhook stub |
| **Local Red-Team Harness** | Mock vulnerable FastAPI app + automated ARTEX-style attack script |

---

## Quickstart (60-Second Local Demo)

Run the full sidecar in front of the included mock vulnerable app on your local machine:

```bash
# 1. Clone the repository
git clone [https://github.com/gustavobalaguera/tardigrade.git](https://github.com/gustavobalaguera/tardigrade.git)
cd tardigrade

# 2. Start the sidecar and isolated mock backend
docker compose up --build -d

# 3. Run the automated attack simulation (recon -> violation -> decoy -> canary reuse)
python scripts/attack_sim.py
```

### Verify Performance & Clean Uninstall
```bash
# Verify the <= 10 ms p99 latency budget on normal traffic
python scripts/bench.py

# Clean uninstall: stopping the sidecar restores direct app access with zero app changes
docker compose stop proxy
```

---

## Threat Model & Scope

Security tools should be honest about their boundaries. Full details live in [`THREAT_MODEL.md`](THREAT_MODEL.md) and [`SECURITY.md`](SECURITY.md).

* **In Scope:** Out-of-order API probing, semantic auth/2FA bypass attempts, automated scanner/agent recon, and post-probe credential pivots against web apps and APIs.
* **Out of Scope:** Off-platform canary reuse (e.g., an attacker testing a minted key directly against Stripe or GitHub without passing through the proxy), attackers using valid pre-stolen credentials inside a full headless browser, and direct cloud IAM abuse.

---

## Roadmap

* **V1 (Current MVP):** Dual-listener FastAPI proxy core, Pydantic-validated `config.yaml`, path normalization test suite, workflow graph engine, seeded tarpit with `fingerprint.json` mimicry, SQLite canary store, Fail2Ban filter, `--observe-only` mode, and `bench.py` / `attack_sim.py`.
* **V2 (Planned):** `sidecar init` & `sidecar doctor` CLI, external preflight secret scanning (invoking user-installed TruffleHog/Betterleaks), 24-hour passive Learning Mode, hot-reloadable `virtual_patches` rules, and an owned-domain `crt.sh` subdomain coverage scanner.
* **V3 (Future):** Optional Rust (`axum`/`tokio`) single-binary sidecar and self-hosted Cloudflare Workers + D1 edge deployment.

## License & Authorized Use

Licensed under the **Apache License 2.0**. See [`LICENSE`](LICENSE) for details.

*Disclaimer: Tardigrade is intended strictly for defending systems you own or have explicit written authorization to protect. Captured attacker transcripts are stored locally with redacted credentials.*
