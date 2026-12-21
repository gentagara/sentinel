# Sentinel — Design Document

*A self-hosted uptime and incident monitor. Personal CV project.*
*Written 2026-12-21. Status: draft, awaiting approval.*

---

## 1. Intent: why this exists

**The problem.** Websites, APIs and servers go down or slow down, and the people running them often find out from angry users. Reliability and usability problems are the ones I've run into myself.

**The project.** Sentinel watches the services you register. It checks them on a schedule over the network, stores every result, detects outages and unusual slowdowns, opens incidents and sends alerts. It also shows all of this on a web dashboard.

**Why this project, for me.** It's a CV project built around a real problem that ties together the subjects I enjoyed most:

| Subject | Where it lives in Sentinel |
|---|---|
| Operating Systems | Scheduler, worker processes, supervision and restarts, process-safe shutdown |
| Computer Networks | Hand-written TCP, DNS and TLS checks; timeouts; latency measurement |
| Databases | Schema design, time-series results, indexing, uptime computed in SQL, rollups |
| Data / Internet Security | Password hashing, tokens, hashed API keys, rate limiting, SSRF protection, cert-expiry warnings |
| AI / Data | Per-monitor latency baseline and anomaly detection |
| Software Engineering | Tests, CI, Docker, documentation, design doc, deployment |

**Career direction:** backend, data or AI. Sentinel should read as "built and understands a real backend system end to end".

**What success looks like (end of month 1):**
- Sentinel runs with `docker compose up`, both locally and at a public URL.
- A live demo works: break the flaky test server, then watch Sentinel detect it, open an incident, alert, and resolve it when the server recovers.
- A README with an architecture diagram, setup steps and a "design decisions" section.
- **I can explain every part of the code in an interview.**

---

## 2. Goals, non-goals, anti-goals

### Goals (core, must ship)
1. Register monitors of type **HTTP** or **TCP**, each with a target, an interval and a timeout. HTTP monitors also have an expected status code and a maximum response time.
2. A **scheduler** decides which checks are due. A **pool of worker processes** runs them in parallel, and a **supervisor** restarts workers that crash or hang.
3. Every check result is stored in **PostgreSQL**: the time, whether it succeeded, the latency, the status code and any error.
4. An **incident engine** with debounce. A monitor counts as DOWN after *N* consecutive failures (default 3) and as UP again after *M* consecutive successes (default 2). Each incident keeps a timeline of events.
5. **Alerts** when an incident opens or resolves, sent through at least one channel: a webhook (Discord, Slack or a generic URL) or email.
6. A **REST API** (FastAPI) with user sign-up and login, plus create, read, update and delete for monitors, a results history and incidents.
7. A **web dashboard** listing monitors with their status, latency and 30-day uptime, plus a detail page with a latency graph and incident history.
8. **Anomaly detection** that flags a check whose latency is far from that monitor's normal value for that hour of day. This is statistical: a rolling mean and standard deviation, or median and MAD.
9. A **flaky test server**: a small app in the repo that can be told to be healthy, slow, error or silent. It's used for testing and for the demo.
10. **Engineering basics:** unit tests for the core logic, a CI pipeline that runs them on every push, Docker Compose for the whole stack, and a README.

### Stretch (only after core is done)
- DNS-resolution checks and TLS checks: handshake time plus a warning when the certificate expires in under *X* days.
- A public status page for a chosen set of monitors.
- Rolling up old raw results into hourly summaries, with a retention policy.
- A smarter anomaly model, such as seasonal decomposition or an isolation forest.
- Multiple checker locations.

### Non-goals (deliberately not doing this month)
- Running checkers in several geographic regions.
- Teams, organisations and role-based permissions. It's one user per account and nothing more.
- SMS or phone-call alerts.
- Mobile apps.
- Any ML beyond the statistical baseline in the core goals.

### Anti-goals (if any of these happen, the project has failed even if it "works")
- **Code I can't explain.** Every line is typed by me and understood by me.
- A project that's 60% done across ten features instead of 100% done across the core.
- Sentinel being usable to hammer or probe other people's systems.
- Sentinel crying wolf: false "DOWN" alerts caused by single blips.

---

## 3. Constraints

- **Time:** 1–2 hours a day for about one month, roughly 30–50 hours in total.
- **Working agreement:** Claude explains each concept, then tells me what to write. I type it in VS Code, and Claude reviews it. The plan is broken into small steps, each with *what you'll learn* and *how to check it works*.
- **Machine:** Windows 11 Home, Python 3.14 installed, Git installed. Docker and PostgreSQL are **not** installed yet. WSL has Ubuntu 22.04 registered, but the "Virtual Machine Platform" Windows feature is **not enabled**, so WSL2 doesn't run yet.
- **Windows has no `fork()`.** On Windows, Python's `multiprocessing` starts processes with *spawn* instead of *fork*. To actually learn fork semantics, which was an OS learning goal, **the scheduler and workers run inside Linux (Docker) from week 1**, not just at deploy time.
- **Be a polite network citizen:** a minimum check interval (30 s on public deployments) and sensible timeouts. Never flood a target.
- **Budget:** free or near-free tools only.

---

## 4. Approaches considered

### What to build
| Option | Summary | Why not / why |
|---|---|---|
| **A. Uptime and incident monitor** ✅ | Checks services, stores results, incidents, alerts, dashboard, anomaly detection | **Chosen by me.** It's built on my real "reliability" annoyance, uses every subject naturally, can be demoed live, and fits a backend/data CV. |
| B. A small database engine | A SQL parser, B-tree, write-ahead log and TCP server in C++ or Java | Very impressive technically, but less "real-world problem", no natural place for AI, and a month only covers a small subset. |
| C. A home network security watchdog | Packet capture, intrusion detection, ML | Packet capture on Windows needs the Npcap driver; hard to demo outside my own network. |

### Stack: *Claude's recommendation, accepted*
| Option | Trade-off |
|---|---|
| **Python + FastAPI + PostgreSQL + Docker** ✅ | Quick to set up, so more of the month goes on the system itself. Python's `multiprocessing` exposes processes directly. Strong ecosystem for the data and AI parts. FastAPI is modern and well known. |
| Java + Spring Boot + PostgreSQL | Also a strong CV stack, but heavier setup and more framework to learn, which eats into a tight month. |

### Concurrency model: *Claude's call*
Checks spend most of their time waiting on the network. `asyncio` alone could run thousands of them in one process, and that would be the "efficient" answer. We use a **process pool** anyway, for three reasons:
1. **Crash isolation.** One hung or crashing check can't take the whole monitor down.
2. **Supervision.** The supervisor can detect dead workers and restart them, which is how real systems stay reliable.
3. **Learning goal.** This is the OS part of the project: processes, IPC queues, signals and clean shutdown.

*Interview answer:* "I used processes for isolation and supervision. Inside each worker, checks could later use `asyncio` to scale further." That trade-off goes in the README.

---

## 5. Architecture

```
                 ┌──────────────┐
                 │  Scheduler   │  every second: which monitors are due?
                 └──────┬───────┘
                        │ jobs (multiprocessing.Queue)
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
     ┌─────────┐   ┌─────────┐   ┌─────────┐     Supervisor watches
     │ Worker 1│   │ Worker 2│   │ Worker N│ ◄── worker heartbeats,
     └────┬────┘   └────┬────┘   └────┬────┘     restarts dead/hung ones
          │ results (Queue)           │
          └─────────────┬─────────────┘
                        ▼
                ┌───────────────┐      ┌──────────────────┐
                │ Result writer │ ───► │   PostgreSQL     │
                └───────┬───────┘      └────────▲─────────┘
                        ▼                       │
                ┌───────────────┐               │
                │Incident engine│──► Alerts     │
                │ + anomaly det.│  (webhook/    │
                └───────────────┘   email)      │
                                                │
     Browser ──► Dashboard ──► FastAPI REST API ┘
```

**Two deployable processes, plus Postgres:**
1. `api`: FastAPI. Handles auth, monitor CRUD, and the dashboard pages and data.
2. `checker`: scheduler, supervisor, workers, result writer, incident engine, anomaly detector and alerts.
3. `db`: PostgreSQL.
4. `flaky`: the test server (development and demo only).

All four run under `docker compose`. The API and checker share the database; they don't talk to each other directly.

### Data model (first draft; exact columns are the builder's call)
- `users`: id, email (unique), password_hash, created_at
- `api_keys`: id, user_id, key_hash, prefix, created_at, last_used_at
- `monitors`: id, user_id, name, type (`http`/`tcp`), target, interval_s, timeout_s, expected_status, max_latency_ms, enabled, current_state (`UP`/`DOWN`/`UNKNOWN`), consecutive_failures, consecutive_successes, next_check_at
- `check_results`: id, monitor_id, checked_at, success, latency_ms, status_code, error. **Index on `(monitor_id, checked_at DESC)`.**
- `incidents`: id, monitor_id, opened_at, resolved_at, cause
- `incident_events`: id, incident_id, at, kind, message
- `alert_channels`: id, user_id, kind (`webhook`/`email`), target
- `anomalies`: id, monitor_id, check_result_id, at, latency_ms, expected_ms, score

### Key behaviours
- **Uptime %** = successful checks ÷ total checks in the window, computed in SQL.
- **Debounce:** state only changes after N failures or M successes in a row, to prevent false alarms.
- **Hung worker detection:** each worker sends a heartbeat. If there's none within `timeout + grace`, the supervisor kills it and starts a new one, and the job is recorded as a failed check with error `worker_timeout`.
- **Graceful shutdown:** on SIGTERM, stop scheduling, let running checks finish (with a deadline), then exit.
- **One checker instance only.** Running two schedulers at once would double-check every monitor, and coordinating them is out of scope. *Claude's call.*
- **Anomalies are shown, not alerted.** They appear on the dashboard as warnings. Only incidents (DOWN/UP) send alerts, which keeps alerts trustworthy. *Claude's call.*
- **Who writes what:** the API writes monitor *configuration*; only the checker writes *state* (`current_state`, counters, `next_check_at`), results, incidents and anomalies. That avoids two processes fighting over the same fields.

---

## 6. Decisions made (*marked as Claude's calls where so*)

1. **HTTP checks use a library (`httpx`); TCP checks are hand-written with `socket`.** *Claude's call.* A hand-written HTTP client that copes with redirects, chunked bodies and keep-alive would eat the month. The "low-level networking" learning happens in the TCP check, and in the DNS and TLS checks if the stretch goals are reached (`socket`, `ssl`, timing each phase by hand).
2. **SSRF rule.** *Claude's call.* Sentinel has a setting `ALLOW_PRIVATE_TARGETS`:
   - **Self-hosted, single user (local development):** `true`. You may monitor `localhost`, `192.168.x.x` and so on. That's how the flaky server and your own database get monitored.
   - **Public demo deployment:** `false`. Targets that resolve to private, loopback or link-local addresses, or to cloud metadata IPs, are rejected, both when the monitor is saved and again at check time, since DNS answers can change.
   - The minimum interval applies everywhere.
3. **The public demo has locked-down sign-up:** a single read-only demo account, or sign-up through an invite code. *Claude's call.* An open sign-up for a tool that sends requests to arbitrary URLs is an abuse risk.
4. **Auth:** passwords hashed with **argon2** (or bcrypt), JWT access tokens for the dashboard, API keys stored only as a hash and shown once. *Claude's call.*
5. **Dashboard:** server-rendered HTML pages (Jinja2 templates from FastAPI) with a small charting library. No separate React app. *Claude's call.* That keeps the month on the backend, which is the CV focus.
6. **Hosting:** chosen in week 4, based on what free or cheap options exist then. No provider is fixed in advance.
7. **Database migrations:** Alembic. *Claude's call.*
8. **Testing:** `pytest`. Core logic (debounce, uptime maths, anomaly scoring, SSRF validation) is written as pure functions so it can be unit-tested without a network or database.

---

## 7. Four-week outline

| Week | Goal | Done when… |
|---|---|---|
| **0 (setup, ~1–2 sessions)** | Enable WSL2 and install Docker Desktop. Create the Git repo and GitHub repo. Set up VS Code and the Python environment. Run Postgres in Docker Compose. | `docker compose up db` works and I can connect to Postgres. |
| **1** | Database schema with migrations. The flaky test server. HTTP and TCP check functions. A simple loop that checks and stores results. | Results for the flaky server appear in `check_results`. |
| **2** | Scheduler, worker pool, supervisor, heartbeats, graceful shutdown. The incident engine with debounce. Unit tests. | Killing a worker process gets it restarted. Breaking the flaky server opens an incident, and fixing it resolves the incident. |
| **3** | FastAPI with auth, monitor CRUD, results and incidents endpoints. Dashboard pages. Webhook alert. SSRF validation. | I can sign up, add a monitor in the browser, see its graph, and get a Discord or Slack message on an outage. |
| **4** | Anomaly detection. CI pipeline. Full Docker Compose. Deployment. README with architecture and decisions. Demo script. | It's live at a public URL, CI is green, and the README is done. |

If a week overruns, cut from **stretch** first, then simplify the dashboard. Never skip tests on the incident engine.

---

## 8. Left to the builder (decided during implementation)

- Exact column types, constraints and indexes beyond those listed.
- Project folder layout and module names.
- Choice of charting library.
- Default values: worker count, heartbeat grace period, anomaly threshold.
- Exact API route names and response shapes.
- Alert message format.
