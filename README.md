# Tardigrade

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.12+-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Async_Proxy-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Self--Hosted-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)

A self-hosted Python reverse proxy (**FastAPI, SQLite, Docker**) that silently diverts automated attack agents into a fake copy of your web app. It enforces normal request order, mimics the app's errors, and plants canary API keys to catch reuse—leaving real users untouched.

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
