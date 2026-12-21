# Ny Harena Ravelomanantsoa

**Full-Stack & Systems Engineer** · TypeScript · Python · Rust · PostgreSQL · Linux<br>
English & French (native Malagasy) · [Portfolio](https://nyharena25.github.io/) · [rnyharena25@gmail.com](mailto:rnyharena25@gmail.com)

I build software where correctness matters: business rules enforced in the database, artifacts pinned and signed in CI, and checks that are deterministic rather than guessed.

## Selected work

| Project | What it is | Stack |
|---|---|---|
| [**0xTsoa**](https://github.com/nyharena25/0xTsoa) · [live](https://0xtsoa.dev/) | Zero-database registry of 173 reproducible Linux desktop setups. Zod schema validation, commit-SHA pinning and SHA-256 script checks in CI; static search; guided TUI installer. | Astro, TypeScript, Zod, Pagefind, GitHub Actions |
| [**Ek-Ambulance**](https://github.com/nyharena25/Ek-Ambulance) | Ambulance dispatch platform where the database, not the phone, owns mission state: PostgreSQL RPCs, 29 RLS policies, PostGIS wave dispatch, append-only event log, JWT-scoped realtime. | React Native, PostgreSQL 17, PostGIS, Supabase, Kong, Centrifugo |
| [**Merge Auditor**](https://github.com/nyharena25/merge-auditor) · [live](https://merge-auditor.vercel.app/) | `git merge --dry-run` for architecture. Reads two repos' source, matches client calls to server routes with `file:line` evidence, outputs a verdict, TODO list and commit plan. | TypeScript, Node.js, Express, Octokit |
| [**CarbonOS**](https://github.com/nyharena25/AI-Carbon-Footprint) | GHG Protocol (Scopes 1–3) carbon accounting on IEA, IPCC AR6, ADEME and DEFRA datasets. REST API with auth, multi-language file import, LangGraph advisor with offline fallback, pytest suite. | Python, FastAPI, SQLAlchemy, LangGraph, Pytest |
| [**zeroos-shell**](https://github.com/nyharena25/zeroos-shell) · [**zeroos-image**](https://github.com/nyharena25/zeroos-image) | Personal immutable Linux OS (in progress). Signed Fedora `bootc` image with offline, signature-verifying installer; KDE Plasma 6.8 shell with QML plasmoids and Rust D-Bus services, smoke-tested headless in CI. | Rust, QML, C++, Podman, Cosign |

## How I work

- **Server owns the truth.** Invariants, locks and access control live in the database or gateway, not in client code.
- **Reproducible delivery.** Pinned versions, schema-validated data, signed images, gated CI.
- **Design first.** Decisions and acceptance tests are written before the code.
- **AI where it earns its place.** Static analysis first; LLMs only for synthesis, always with a fallback.

## Stack

- **Languages:** TypeScript, Python, Rust, SQL / PL/pgSQL, Bash, QML
- **Web & mobile:** React, Next.js, React Native (Expo), Astro, Vite, Tailwind
- **Backend & data:** PostgreSQL (PostGIS, RLS), Supabase, FastAPI, Node.js, Redis, Kong, Centrifugo
- **Systems & DevOps:** Fedora `bootc`, KDE Plasma / D-Bus, Docker, GitHub Actions, Terraform, Cosign, Trivy, Prometheus, Grafana

## Contact

Open to international roles, remote or relocation. Email [rnyharena25@gmail.com](mailto:rnyharena25@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rnyharena-dev/) · [GitLab](https://gitlab.com/nyharena25)
