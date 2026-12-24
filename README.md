# Vitaliy Zhyryk — Golang Backend Engineer

Warsaw, Poland · [LinkedIn](https://www.linkedin.com/in/vitaliyzhyryk/) · [LearnFlow](https://github.com/vZhyryk/learnflow)

---

Go backend engineer specializing in microservices, event-driven architectures, and
data-intensive systems — including multi-tenant analytics backends and SaaS platforms.
Clean, modular, layered design is an engineering constraint, not a style preference.
I rely on Go's native concurrency — goroutines, channels, bounded worker pools — for
async pipelines and background job processing. Graceful shutdown with context
propagation and structured error handling (`%w` wrapping, `errors.As`) are built in
from the start — not added when something breaks. I don't build things I can't ship
and observe.

---

## Stack

|  |  |
|---|---|
| **Language** | Go · goroutines · channels · bounded worker pools |
| **Frameworks / HTTP** | Gin · `net/http` stdlib |
| **Databases** | PostgreSQL · MariaDB · MongoDB · Redis |
| **Infra** | Docker · GitHub Actions · Jenkins · Linux |
| **Observability** | Prometheus · Grafana · SonarQube · structured logging |
| **Testing** | GoConvey · table-driven · integration against real DB |
| **Error handling** | `%w` wrapping · `errors.As` · structured error chains |
| **Security** | JWT blocklist (Redis) · refresh token rotation + replay detection · fail-closed design · timing-safe auth |
| **Payments** | Stripe · Przelewy24 |
| **Frontend** | Vue.js — 3+ yrs production |

---

## Currently Building: [LearnFlow](https://github.com/vZhyryk/learnflow)

SaaS learning platform in Go — scoped from day one as a production system, not a
tutorial app. Courses and content, 1:1 consultation booking, admin tooling.

**Architecture decisions:**

| Layer | Decision | Why |
|---|---|---|
| HTTP | `stdlib net/http`, no framework | Explicit middleware chains; full control of the request lifecycle |
| Persistence | Raw SQL with `pgx`, no ORM | Full control of queries, locks and transaction boundaries |
| Event delivery | Transactional outbox + Redis queue | A committed change never loses its event while Redis is down |
| Failure handling | Retries with backoff → dead-letter queue → admin alerts | Failed jobs are visible and re-driven, not lost in logs |
| Concurrency | One supervised consumer per event type, row and advisory locks | Predictable parallelism; safe to run several worker replicas |
| Structure | Clean Architecture · 4 layers · strict inward deps | Each layer is testable on its own |
| Observability | Prometheus, Alertmanager, Grafana | API, worker, queue and business metrics with alert rules |

**Built so far:**
- ~120 API routes · 42 tables · 26 migrations
- JWT sessions with refresh rotation and replay detection, rate limiting, audit trail
- Booking flow with emails, reminders, notifications, activity history and course progress
- GoConvey unit tests and integration tests on real PostgreSQL/Redis, ~93 % coverage
- GitHub Actions: linters, race tests, SonarCloud quality gate, vulnerability and secret scans, Docker builds
- Python CI scripts, including an advisory AI code review on the Gemini API

**Stack:** Go 1.26 · PostgreSQL 17 · Redis 7 · Prometheus · Grafana · Docker · GitHub Actions · Python
**Progress:** phases 1–4 of 9 done (backend core) · next: support chat over WebSocket
**Planned:** Nuxt frontend · Stripe and Przelewy24 payments · Cloudflare R2 storage

---

## Experience

**Go Backend Engineer** — Saving Cloud *(contract, ended Apr 2026)*
Multi-tenant analytics backend in Go for marketplace e-commerce — async event-driven
pipeline, pluggable multi-platform architecture, idempotency guarantees.

**Full-Stack Developer (Go / Vue.js)** — Darigo *(3 yrs · Germany · Remote)*
Reduced report generation from 2.5h → 30s.

Full work history → [linkedin.com/in/vitaliyzhyryk](https://www.linkedin.com/in/vitaliyzhyryk/)

---

*Warsaw · open to on-site, hybrid, remote*
