# Ny Harena Ravelomanantsoa

**Systems, Full-Stack & DevOps Engineer** · TypeScript · Rust · Python · Go · Linux

[Portfolio](https://nyharena25.github.io/) · [0xTsoa](https://0xtsoa.dev/) · [LinkedIn](https://www.linkedin.com/in/rnyharena-dev/) · [GitLab](https://gitlab.com/nyharena25) · [Dev.to](https://dev.to/nyharena25) · [rnyharena25@gmail.com](mailto:rnyharena25@gmail.com)

**Working languages:** English (EN) & French (FR) *(native Malagasy)*

---

I design and ship production-oriented software across the stack: server-authoritative full-stack and mobile platforms, immutable Linux OS images and desktop shells, static developer tooling, and local AI runtimes.

My work focuses on systems where correctness, reproducibility, and clear trust boundaries matter — enforcing business invariants in PostgreSQL rather than trusting clients, pinning and signing artifacts in CI, and preferring deterministic verification over guesswork.

---

## Engineering Approach

- **Server-authoritative state & explicit trust boundaries** — Keep critical invariants, concurrency locks, and access control inside the database and gateway layer (PostgreSQL RPCs, Row-Level Security, partial unique indexes, JWT-scoped channels) instead of client code.
- **Reproducible, verifiable delivery** — Pin upstream refs to commit SHAs, validate structured data at build time with strict schemas, sign OCI/OS images with `cosign`, and gate releases with automated tests, vulnerability scans, and smoke suites.
- **Specification before implementation** — Write architectural decisions, failure modes, and acceptance criteria upfront so complex multi-repo systems stay maintainable and auditable.
- **Pragmatic AI integration** — Use deterministic static analysis and structured tool boundaries wherever possible, reserving LLMs for synthesis and ensuring graceful offline/non-API fallbacks.

---

## Selected Public Work

### [0xTsoa](https://github.com/nyharena25/0xTsoa) · [0xtsoa.dev](https://0xtsoa.dev/)
**Zero-database open-source registry for reproducible Linux desktop configurations and guided CLI/TUI installer.**

- Indexes 173+ Linux desktop setups and components across 17 categories (Wayland, Hyprland, KDE Plasma, GNOME, X11) as typed, Git-versioned JSON files with no runtime database.
- Enforces three independent CI assurance layers: strict Zod schema validation, 40-character upstream commit SHA pinning, and SHA-256 digest checks on install scripts.
- Automates upstream README sanitization, nightly sync PRs, GitHub Issues–backed voting, and static client-side search with Pagefind; paired with the `zerotsoa` TUI for OS/display-server detection, dry runs, and rollbacks.
- *Stack:* Astro, TypeScript, Zod, Pagefind, Tailwind CSS, Vitest, GitHub Actions, Vercel.

---

### [Ek-Ambulance (SAHAYAK-EMS)](https://github.com/nyharena25/Ek-Ambulance)
**Server-authoritative emergency medical dispatch platform with geospatial matching and real-time telemetry.**

- Turborepo monorepo combining Patient and Driver mobile apps (React Native / Expo), a Staff KYC and Operations console (Vite), and a shared TypeScript domain package.
- Enforces mission creation, expanding-wave geospatial dispatch (3 / 6 / 10 km), and lifecycle transitions inside PostgreSQL 17 + PostGIS through 64 authenticated SQL RPCs, 29 RLS policies, an append-only `mission_events` audit log, and a partial unique index preventing double driver assignment.
- Routes traffic through Kong with per-IP rate limits and delivers real-time mission state and driver GPS telemetry via Centrifugo v5 + Redis over JWT-authorized WebSocket channels, with `pg_cron` handling escalation ticks and data-retention purges.
- *Stack:* TypeScript, React Native, Expo, XState, Zustand, PostgreSQL 17, PostGIS, Supabase, Kong, Centrifugo, Redis, Docker.

---

### [ZeroOS](https://github.com/nyharena25/zeroos-image) & [ZeroAI](https://github.com/nyharena25/ZeroAI) *(Active Development)*
**Specification-first immutable Linux operating system, custom Plasma 6.8 shell, and local Rust AI agent runtime.**

- **[`zeroos-image`](https://github.com/nyharena25/zeroos-image):** Daily CI-built, `cosign`-signed Fedora `bootc` image derived from Universal Blue Aurora-DX, packaged into an offline Anaconda installer ISO that verifies image signatures before disk write, preserves existing Windows EFI partitions, and provisions Btrfs on LUKS2 + TPM2.
- **[`zeroos-shell`](https://github.com/nyharena25/zeroos-shell):** Custom desktop shell built natively on KDE Plasma 6.8 — 11 QML plasmoids, compiled C++ QML modules, KWin layout scripts, and Rust D-Bus services (GPU telemetry, KRunner integration). Enforces strict D-Bus-only isolation (no shell execution from UI) and headless Plasma smoke testing in CI.
- **[`ZeroAI`](https://github.com/nyharena25/ZeroAI):** Independent local bilingual (EN/FR) agent runtime in Rust (Edition 2024) designed around capability-gated tool execution, local privacy, and automated supply-chain and static checks (`just check`, `cargo-deny`, `gitleaks`).
- *Stack:* Rust, QML, C++, KDE Plasma / KWin, D-Bus, Fedora `bootc`, Podman, Cosign, LUKS2 / TPM2, Just.

---

### [Merge Auditor](https://github.com/nyharena25/merge-auditor) · [Live Demo](https://merge-auditor.vercel.app/)
**Static source-level architecture compatibility auditor (`git merge --dry-run` for multi-repo merges).**

- Parses actual source code across two Next.js, React, or Node.js repositories to capture `file:line` evidence: served HTTP endpoints, outgoing client calls (`fetch`, `axios`, `useSWR`), ports, environment variables, CORS, auth/data signatures, route collisions, and dependency drift.
- Cross-references frontend calls against backend routes to compute a deterministic compatibility verdict, a step-by-step verification TODO list, and an ordered integration plan rendered as conventional `git log` commits.
- Supports both read-only web/CLI audits and optional GitHub actuation via Octokit (`feature/fusion-draft` branch, PR, `FUSION_PLAN.md`, and labeled issues).
- *Stack:* TypeScript, Node.js, Express 5, Commander, Octokit, `simple-git`, `semver`.

---

### [CarbonOS (`AI-Carbon-Footprint`)](https://github.com/nyharena25/AI-Carbon-Footprint)
**Full-stack GHG Protocol (Scopes 1, 2 & 3) carbon accounting and decarbonization platform.**

- Implements corporate, individual, and household emissions modeling grounded in 2024–2025 IEA, Ember, UK DEFRA, ADEME, IPCC AR6, and US EPA USEEIO datasets, including SBTi 1.5°C trajectories and CSRD/CBAM risk tracking.
- Combines a FastAPI + SQLAlchemy/Alembic API (JWT and API-key auth), multi-language CSV/Excel/PDF ingestion (EN/FR/ES/DE), automatic desktop/mobile routing, and a LangGraph ReAct advisor with a deterministic offline fallback.
- Verified by an automated pytest unit and API test suite running against isolated in-memory databases.
- *Stack:* Python, FastAPI, SQLAlchemy, Alembic, LangGraph, OpenAI SDK / OpenRouter, Streamlit, Docker, Pytest.

---

## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | TypeScript, Rust, Python, Go, SQL / PL/pgSQL, Bash, QML, C++ |
| **Web & Mobile** | React, Next.js, React Native (Expo), Astro, Vite, Tailwind CSS, XState, Zustand |
| **Backend & Data** | PostgreSQL (PostGIS, RLS, RPCs, `pg_cron`), Supabase, FastAPI, Node.js / Express, Go (`pgx`, WebSockets), Redis, Kong, Centrifugo, Meilisearch |
| **Linux & Systems** | Fedora `bootc`, Podman / OCI, KDE Plasma / KWin / D-Bus, GNOME Shell (GJS), GTK4, Wayland / X11, LUKS2 / TPM2 |
| **DevOps & Observability** | Docker & Compose, GitHub Actions, Terraform, Cosign, Trivy, Gitleaks, Prometheus, Grafana, Loki, Alertmanager |
| **AI Tooling & QA** | LangChain / LangGraph, OpenAI SDK / OpenRouter, Ollama, Zod, Vitest, Pytest |

---

## Availability & Contact

Open to international engineering roles (remote or relocation) across full-stack, backend, systems, and developer tooling teams. Comfortable operating asynchronously across time zones and collaborating in **English** or **French**.

- **Email:** [rnyharena25@gmail.com](mailto:rnyharena25@gmail.com)
- **LinkedIn:** [linkedin.com/in/rnyharena-dev](https://www.linkedin.com/in/rnyharena-dev/)
- **Portfolio:** [nyharena25.github.io](https://nyharena25.github.io/)
- **GitLab:** [gitlab.com/nyharena25](https://gitlab.com/nyharena25)
