# Roadmap

This roadmap reflects current intentions rather than guaranteed milestones.

---

# Phase 1 — Foundation

Goal:

Establish the core architecture.

Tasks:

- [x] init command (CLI learner workflow deprecated/frozen per ADR 15)
- [x] manifest loading
- [x] content loader
- [x] progress tracking
- [x] configuration management
- [x] synchronization logic (CLI workspace management deprecated/frozen per ADR 15)
- [x] validator runner

---

# Phase 2 — Exercise Execution

Goal:

Complete the learner workflow (Note: CLI learner execution is deprecated/frozen per ADR 15 in favor of the Web Playground; CLI is retained solely for local development and regression testing).

Tasks:

- [x] exercise discovery
- [x] validation execution
- [x] progress persistence
- [ ] status reporting (Milestone 5)
- [x] exercise completion tracking

---

# Core Product — Web Playground (ADR 15)

Goal:

Deliver the browser-first learner interface and interactive validation loop as the primary product experience.

Tasks:

- [x] zero-setup interactive web client prototype
- [x] chromeless Monaco editor with type-hint macro bar
- [x] FastAPI validation API (`/api/v1/check`) and catalog service
- [ ] SPA packaging and embedded local serving (`revex serve`)
- [ ] two-way progress synchronization between web client and `.user_data/progress.json`
- [ ] structured error diagnostic contracts (AST vs Pyright discrimination)

---

# Phase 3 — Content Authoring

Goal:

Make exercise creation easier.

Tasks:

- [ ] content templates
- [ ] exercise generator
- [ ] metadata validation
- [ ] manifest generation

---

# Phase 4 — Feedback System

Goal:

Provide more useful learning feedback.

Tasks:

- [ ] targeted hints
- [ ] error codes
- [ ] validator-specific guidance
- [ ] learning objective reporting

---

# Phase 5 — Localization

Goal:

Improve multilingual support.

Tasks:

- [ ] Spanish content
- [ ] translation tooling
- [ ] language fallback strategy

---

# Phase 6 — Advanced Validation

Goal:

Support richer exercise types.

Tasks:

- [ ] custom validators
- [ ] AST pattern matching
- [ ] style validation
- [ ] type-checking rules

---

# Future Ideas

These are exploratory and not currently planned.

- SQLite progress storage
- LLM-generated interactive hints (personalized tutoring fallback when validation fails)
- Clipboard copy helper (auto-copy exercise workspace path to user's clipboard upon viewing)
- Plugin system
- Remote content distribution
- Community exercise packs
- Achievement system
- LSP integration
- Editor extensions


---

# Non-Goals (Permanent Invariants)

The project is strictly local-first and single-user (ADR 15). These are permanent architectural invariants, not temporary limitations:

- cloud accounts & remote authentication (e.g., OIDC/SSO)
- online synchronization / remote telemetry
- user tracking or multi-tenant database infrastructure
- mandatory internet access
- complex server hosting infrastructure

The project must always remain fully operational offline with complete local user data ownership.
