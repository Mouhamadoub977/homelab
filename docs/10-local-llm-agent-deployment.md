# 10 — Local LLM agent: deployment design (in progress)

**State 2026-12-21: design approved, phases 0–1 done (see [09](09-maintenance-audit-upgrade.md)); nothing of the agent is deployed yet.** This document is updated phase by phase, and each claim is backed by terminal output.

## 1. What is being deployed

A question-answering agent over open public data (clay shrink-swell risk, drought natural-disaster recognitions, housing stock) for three French départements. A user asks a question in French; the agent:

1. writes a SQL query with a **local** language model (Qwen2.5 7B through Ollama, no external LLM provider);
2. passes it through guards (single `SELECT`, read-only database);
3. runs it on a DuckDB file;
4. answers in plain French, with the figures checked by code against the result.

The model proposes, the code verifies. The agent is built with LangGraph; the data is a read-only DuckDB file of about 22 MB.

### Why this host

| Option | Outcome |
|---|---|
| Static hosting of the website | Cannot run a Python process or a model |
| Free Hugging Face Docker Spaces | No longer free |
| In-browser model (WebLLM) | 3B model too weak on the evaluation, 7B is a ~4.7 GB download for each visitor |
| Cloud VM | Possible, but cost and another machine to secure |
| **This homelab** | 6 cores / 12 threads with AVX2, enough RAM, already administered; a real infrastructure exercise |

### Why the 7B model (measured, not assumed)

| Model | Reference set (20 questions) | Held-out control set (10) | Median latency (Apple silicon) |
|---|---|---|---|
| Qwen2.5 7B | 18/20 | 10/10 | 5.8 s |
| Qwen2.5 3B | 13/20 | 2/10 | 3.6 s |

The 3B model's collapse on the held-out set shows over-fitting of the prompt to the reference questions. On a simulated 2-thread CPU the 7B answered in 22–41 s when warm; the real latency on this host is to be measured in phase 2.

## 2. Target architecture

```mermaid
flowchart LR
    V["Visitor's browser\n(static website)"] -->|"HTTPS"| F["Tailscale Funnel\n(TLS terminated by tailscaled)"]
    F -->|"127.0.0.1:8765"| API

    subgraph HOST["homelab-01"]
        subgraph FRONT["network: agent-front (no internet egress)"]
            API["agent-api container\nFastAPI + LangGraph\nDuckDB file, read-only\nnon-root · read-only FS · no capabilities"]
        end
        subgraph BACK["network: agent-back (internal: true)"]
            OL["ollama container\nqwen2.5:7b\nno published port"]
        end
        API --> OL
        OTHER["PostGIS · Silo · Airflow\n(no shared network)"]
    end
```

Design rules:

- **One way in.** The only public entry point is Funnel → `127.0.0.1:8765`. Docker publishes nothing on `0.0.0.0`.
- **No egress.** Neither container can reach the internet. The model is pulled once, then the network is cut.
- **Separation.** The agent shares no network with PostGIS, Silo or Airflow.
- **Least privilege.** Containers run as a non-root user, with a read-only root file system, `cap_drop: [ALL]`, `no-new-privileges`, and memory, CPU and PID limits. The DuckDB file is mounted read-only.
- **Reproducibility.** Images pinned by digest, Python dependencies pinned, configuration in Git (without secrets).

## 3. Threat model

**Already implemented and tested** in the agent code: SQL guards, read-only DuckDB, query timeout, generation cap and model timeout. **Planned** for the deployment (phases 2–4): everything else in this table.

| Threat | Control |
|---|---|
| Prompt injection asking for other data or system access | The model only writes SQL; guards accept a single `SELECT`; DuckDB opened read-only with external access disabled and configuration locked; 20 s query timeout |
| Abuse / denial of service (CPU is the scarce resource) | One inference at a time, queue of 2, per-IP and global hourly/daily caps, questions ≤ 300 characters, generation capped (500 tokens), 120 s model timeout |
| Container escape or lateral movement | Non-root, no capabilities, read-only FS, no egress, isolated networks, resource limits |
| Reaching other homelab services | Separate networks; other services bound to `127.0.0.1`; nothing shared |
| Data leak through logs | No IP addresses stored; questions logged without identifiers |
| Cross-site misuse of the API | CORS restricted to the website's origin |
| Supply chain | Pinned image digests and dependencies, reviewed before upgrade |
| Need to stop everything quickly | Kill switch (section 5) |

## 4. Phases

| Phase | Content | Needs physical access | State |
|---|---|---|---|
| 0 | Read-only audit | No | Done ([09](09-maintenance-audit-upgrade.md)) |
| 1 | OS upgrade and reboot | Recommended | Done, kernel `7.0.0-48` |
| 1b | IPv6 exposure test, UFW activation | **Yes** for UFW | Pending |
| 2 | Ollama container on an internal network, model pulled then network cut, latency and temperature measured | No | Next |
| 3 | API container, hardening, attack tests (injection, oversize, flood, egress) | No | Planned |
| 4 | Funnel: tailnet ACL `funnel` attribute, HTTPS, test from outside the home network, kill switch rehearsal | Recommended | Planned |
| 5 | Website: live question box with step streaming, fallback to recorded replays when offline | No | Planned |
| 6 | Documentation and lessons | No | Ongoing |

## 5. Kill switch (to be validated in phase 4)

```bash
sudo tailscale funnel --https=443 off
```
Stops public exposure immediately; the containers keep running locally.

```bash
sudo docker compose -f ~/homelab-services/agent/compose.yaml down
```
Stops and removes the agent's containers. The model and the data remain on disk.

The website falls back to the recorded replays when the API does not answer, so stopping the agent never breaks the page.
