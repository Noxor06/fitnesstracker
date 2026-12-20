# Fitness Tracker: Learning Web Development by Building

A self-hostable, multi-user web app for tracking **calorie intake** (food, macros, goals) and **calorie spending** (gym, jogging and other trainings), with a combined dashboard. The real goal is to **learn web development end to end**. The app is the vehicle.

> **Working agreement: AI as mentor, never as author**
> - ✅ AI may explain concepts, compare options and point to docs.
> - ✅ AI may show *generic* example snippets that are not this app's code.
> - ✅ AI may **review code I wrote** and name problems, but **never writes the fix**.
> - ✅ AI may help debug by asking guiding questions.
> - ❌ No AI autocomplete (Copilot and similar) in the editor. ❌ No generated app code, tests, specs or configs.

> **How to use this file**
> - Phases have no dates. I work in bursts, so progress is tracked by milestones and "done" checklists.
> - Every work session ends with a short entry in `LEARNING_LOG.md`: what I did, what I learned, the next step.
> - Every significant decision becomes an ADR in `docs/adr/`.
> - Work items live as GitHub Issues on a GitHub Project board.
> - The assessment of my original plan is in [Appendix A](#appendix-a--assessment-of-the-original-plan).

---

# Outline

| # | Phase | Original step | Milestone |
|---|---|---|---|
| 0 | Project setup & working agreements | n/a | |
| 1 | Requirements | 1 | |
| 2 | Web fundamentals | n/a (missing) | |
| 3 | Idiomatic Go & the Go ecosystem | n/a (missing) | |
| 4 | Architecture | 2, 3 | |
| 5 | Domain & data model, tech stack | 4 | |
| 6 | UX design & mock | 5 | |
| 7 | API outline & conventions | 6 | |
| 8 | Development practices (TDD, testing strategy, Git, CI) | 7 | |
| 9 | Frontend fundamentals & framework decision | 9 | 🏁 **M1: Foundations done** |
| 10 | Walking skeleton (deployed with CI) | 3, 11 | 🏁 **M2: "Hello world" runs on my server** |
| 11 | MVP vertical slices | 8, 9.1, 10 | |
| 12 | MVP hardening & first release | 10, 11 | 🏁 **M3: I log my workouts and food daily** |
| 13 | v1 vertical slices | 8, 9.1 | |
| 14 | Quality audit & 1.0 release | 10 | 🏁 **M4: Others can self-host it** |
| 15 | Beyond 1.0 (optional tracks) | 12 | ♾️ |

**The underlying principle:** learn and design the foundations first (Phases 0–9). Then build a thin, deployed **walking skeleton** (Phase 10). After that, grow the app in **contract-first vertical slices** (Phases 11–14). Each slice goes from API spec → backend with TDD → frontend → deploy → API review, and leaves the app usable.

---

# Phases

## Phase 0: Project setup & working agreements

**Goal:** A place to work, a way to track progress and a Git workflow I'm comfortable with.

**Learn**
- Git beyond commit/push: branches, merge vs. rebase, pull requests, `.gitignore`, writing good commit messages.
  - [Learn Git Branching](https://learngitbranching.js.org/) (interactive, visual)
  - [Pro Git book](https://git-scm.com/book/en/v2), chapters 2–3
  - [Conventional Commits](https://www.conventionalcommits.org/)
- GitHub Issues, Projects (board view), Milestones.

### Basic Requirements
- [ ] `git init` in `~/git/github/fitness-tracker`, with a public GitHub repo created
- [ ] `project.md` (this file), `LEARNING_LOG.md` and `docs/adr/` committed
- [ ] ADR template chosen (e.g. [Michael Nygard's format](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)) and **ADR-0001: "Record architecture decisions"** written
- [ ] GitHub Project board with columns *Backlog / Next / In progress / Done*, and milestones M1–M4 created
- [ ] Branch workflow decided: work on short-lived feature branches and merge into `main` via PR, even as the only developer (it trains the review habit)
- [ ] Editor set up for Go and web: LSP (gopls), formatter on save, **AI autocomplete disabled**

### Optional Additions
- [ ] Commit signing (SSH or GPG)
- [ ] Issue templates (feature / bug / learning task)
- [ ] `pre-commit` hooks for formatting

---

## Phase 1: Requirements

**Goal:** A written, prioritized requirements document. It's the reference for every later decision and the scope guard against feature creep.

**Learn**
- User stories ("As a … I want … so that …") and acceptance criteria (Given/When/Then)
- Functional vs. non-functional requirements; MoSCoW prioritization
- Defining an MVP: the smallest version I would actually use every day
- Resources:
  - [Atlassian: User stories](https://www.atlassian.com/agile/project-management/user-stories)
  - [Mountain Goat Software: User stories](https://www.mountaingoatsoftware.com/agile/user-stories)
  - [NN/g: Personas](https://www.nngroup.com/articles/persona/), only the core idea, keep it light

**Input gathered so far** (from the grilling session; refine it into proper user stories):

| Area | MVP | v1 | Later / optional |
|---|---|---|---|
| **Platform** | Self-hostable (one Docker image + compose, env-var config); multi-user; admin account; registration toggle + invites; mobile-first, installable PWA; metric units; English UI with all texts externalized (i18n-ready) | JSON/CSV export & import per user | Offline logging + sync, OIDC login, public-sign-up hardening, German UI, imperial units |
| **Intake mode** | Manual entries (kcal, protein, carbs, fat); own food & meal library; daily targets; history per day | | Open Food Facts search, barcode scanning, recipes |
| **Spending mode** | Shared *Training* base (date, duration, kcal burned, notes); kcal **estimate + manual override**; **Gym** module (exercise library, sets × reps × weight, prefilled last values, templates/routines, PRs, estimated 1RM); **Jogging** module (distance, duration, pace, optional laps, route name) | User-defined **Custom** training type; more built-in modules (Swimming, Sprint intervals, Cycling…) | GPX/FIT import, Garmin/Strava/Health Connect sync |
| **Body** | Profile (age, height, sex, activity level) → BMR (Mifflin-St Jeor); bodyweight log | Progress photos | Body measurements, adaptive TDEE from weight trend |
| **Dashboard** | Today: intake vs. spending (BMR + trainings), quick-add actions | Intake-vs-spending trend chart, strength progression, pace charts | Weekly/monthly reports |

**Hard non-functional requirements**
- Logging a gym set takes **≤ 2 taps** and works one-handed. A running session survives a screen lock or page reload.
- Health data is private per user. Progress photos are never publicly reachable.
- A self-hoster can go from zero to a running instance with `docker compose up` and a documented `.env`.
- Every training type shares the "burns calories" contract. Adding a new built-in type must not require changing the existing ones.

### Basic Requirements
- [ ] `docs/requirements.md` with a short vision and personas (me as the self-hoster/athlete; a friend who is just a user)
- [ ] User stories with acceptance criteria for **every MVP item** above, prioritized with MoSCoW
- [ ] Non-functional requirements written down (performance, privacy, security, usability, operability)
- [ ] Explicit **out-of-scope list** for the MVP
- [ ] Glossary of domain terms: *Training, Training Type, Session, Set, Rep, Lap, Food, Meal, Intake Entry, Target, BMR, TDEE, PR, 1RM…*
- [ ] User stories turned into GitHub Issues, labelled `mvp` / `v1` / `later`

### Optional Additions
- [ ] Look at 2–3 existing apps (e.g. open-source *wger*, plus a commercial calorie app) and note what to copy and what to avoid. Learn from them; don't clone them.
- [ ] Simple user journey maps: "log a gym session", "log lunch", "check today"

---

## Phase 2: Web fundamentals

**Goal:** Understand how the web works from the browser's side. This was missing from the original plan, and every later phase builds on it.

**Learn**
- **HTTP in depth:** request/response, methods, status codes, headers, cookies, caching, CORS, HTTPS, REST basics
  - [MDN: An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) and the linked guides on cookies and CORS
  - 📺 [Hussein Nasser](https://www.youtube.com/@hnasr) (backend/HTTP deep dives); pick videos on HTTP/1.1 vs 2, cookies, CORS
- **How browsers render pages:** DOM, CSSOM, render pipeline
  - [web.dev: How browsers work](https://web.dev/articles/howbrowserswork)
- **HTML:** semantic elements, forms, accessibility basics
  - [web.dev Learn HTML](https://web.dev/learn/html), [MDN Learn: HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
- **CSS:** box model, flexbox, grid, custom properties, responsive design, mobile-first
  - [web.dev Learn CSS](https://web.dev/learn/css), [Josh W. Comeau's blog](https://www.joshwcomeau.com/) (free interactive articles on flexbox/grid)
  - 📺 [Kevin Powell](https://www.youtube.com/@KevinPowell) (CSS); [Flexbox Froggy](https://flexboxfroggy.com/) and [Grid Garden](https://cssgridgarden.com/) (games)
- **JavaScript:** language basics, DOM manipulation, events, `fetch`, promises/async-await, modules
  - [javascript.info](https://javascript.info/), Parts 1 and 2
  - 📺 [Web Dev Simplified](https://www.youtube.com/@WebDevSimplified) for short explanations of individual topics
- **TypeScript basics:** types, interfaces, generics, why they help
  - [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- **Browser DevTools:** Elements, Network, Console, Application (cookies/storage), Lighthouse
  - [Chrome DevTools docs](https://developer.chrome.com/docs/devtools) or [Firefox DevTools docs](https://firefox-source-docs.mozilla.org/devtools-user/)
- **Structured backbone (pick chapters, don't do everything):** [The Odin Project, Foundations](https://www.theodinproject.com/paths/foundations/courses/foundations) and [Full Stack Open, Part 0](https://fullstackopen.com/en/part0)

### Basic Requirements
- [ ] Can explain what happens between typing a URL and seeing a page (DNS → TCP/TLS → HTTP → parse → render)
- [ ] Inspected a real site's requests in the DevTools Network tab: headers, cookies, status codes, timings
- [ ] **Kata 1:** a static, responsive, mobile-first "kcal calculator" page in plain HTML/CSS. It should look good at 375px and at 1280px.
- [ ] **Kata 2:** the same page made interactive with vanilla JS (BMR via Mifflin-St Jeor, form validation, DOM updates)
- [ ] **Kata 3:** a page that `fetch`es JSON from a public API and renders a list, with loading and error states
- [ ] Rewrote Kata 2 in TypeScript, using a simple build step or `tsc`
- [ ] Learning log entries summarize each topic in my own words

### Optional Additions
- [ ] Lighthouse score ≥ 90 on Kata 1 for accessibility and performance
- [ ] Dark mode via `prefers-color-scheme` and CSS custom properties
- [ ] [MDN: Web accessibility basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility)

---

## Phase 3: Idiomatic Go & the Go ecosystem

**Goal:** Go from "I can write Go" to "I write Go the way experienced Go developers do". This covers idioms, project layout, error handling, testing, tooling and the standard libraries for web backends.

**Learn**
- **Idioms and style**
  - [Effective Go](https://go.dev/doc/effective_go)
  - [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
  - [Google Go Style Guide](https://google.github.io/styleguide/go/), "Decisions" and "Best Practices"
  - [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)
  - 📺 [Rob Pike: Go Proverbs](https://www.youtube.com/watch?v=PAAkCSZUG1c) and [go-proverbs.github.io](https://go-proverbs.github.io/)
- **Key concepts to master:** small interfaces ("accept interfaces, return structs"), error handling and wrapping (`errors.Is/As`, `%w`), `context.Context`, zero values, composition through embedding, package design, avoiding global state, dependency injection by constructor, goroutines/channels (only what a web server needs)
- **Testing the Go way:** table-driven tests, subtests, test helpers, fakes vs. mocks, `httptest`, benchmarks
  - [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests) (teaches Go **and** TDD, and prepares Phase 8)
- **Project layout**
  - [go.dev: Organizing a Go module](https://go.dev/doc/modules/layout)
  - Be sceptical of the unofficial "golang-standards/project-layout"
- **Tooling:** `go mod`, `go vet`, `gofmt`/`goimports`, [golangci-lint](https://golangci-lint.run/), [govulncheck](https://go.dev/doc/tutorial/govulncheck), `go test -race -cover`, Delve debugger
- **The web backend ecosystem** (learn what each solves; decide in Phases 4/5)
  - HTTP: `net/http` with the Go 1.22+ routing patterns, [chi](https://github.com/go-chi/chi) as a lightweight router
  - Database: [pgx](https://github.com/jackc/pgx), [sqlc](https://sqlc.dev/) (SQL → type-safe Go); compare with an ORM such as GORM and understand why many Go developers avoid ORMs
  - Migrations: [goose](https://github.com/pressly/goose) or [golang-migrate](https://github.com/golang-migrate/migrate)
  - Logging: `log/slog` (standard library, structured)
  - Config: environment variables (12-factor)
  - OpenAPI: [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen)
  - Tests with a real DB: [testcontainers-go](https://golang.testcontainers.org/)
- **Reading real code:**
  - [Alex Edwards' blog](https://www.alexedwards.net/blog) (free articles on Go web patterns)
  - [Three Dots Labs blog](https://threedots.tech/) and their open-source "Wild Workouts" example (DDD/clean architecture in Go; advanced, skim it)
  - 📺 [Dreams of Code](https://www.youtube.com/@dreamsofcode) (practical Go)

### Basic Requirements
- [ ] Completed the relevant chapters of *Learn Go with Tests* ("Go fundamentals" plus the HTTP server and JSON chapters)
- [ ] **Kata: `kcalc` CLI** in Go, test-first. It computes BMR (Mifflin-St Jeor), training kcal (MET × kg × hours) and estimated 1RM (Epley: `w × (1 + reps/30)`). Must have idiomatic errors, table-driven tests, golangci-lint clean, and ≥ 80% coverage on the logic.
- [ ] A small JSON HTTP API in plain `net/http` (e.g. `POST /bmr`), tested with `httptest`, with graceful shutdown and `slog` logging
- [ ] Written a one-page "My Go conventions" cheat sheet (errors, naming, packages, testing) to use as a code-review checklist later
- [ ] Can explain: interfaces and implicit satisfaction, `context` cancellation, why to wrap errors, when to use pointers

### Optional Additions
- [ ] [Gophercises](https://gophercises.com/) (free exercises)
- [ ] Concurrency deep dive: [Go Concurrency Patterns (talk)](https://go.dev/talks/2012/concurrency.slide)
- [ ] Profiling with `pprof`

---

## Phase 4: Architecture

**Goal:** Understand the common architecture styles and choose one that fits *these* requirements. Record the decisions as ADRs.

**Learn**
- **Big-picture styles:** monolith vs. modular monolith vs. microservices; server-rendered vs. SPA vs. hybrid; API-first
  - [Martin Fowler: MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
  - [Microsoft Azure Architecture Center: Architecture styles](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/)
  - 📺 [ByteByteGo](https://www.youtube.com/@ByteByteGo) for short visual overviews
- **Inside the backend:** layered architecture, hexagonal (ports & adapters), clean architecture; where business logic lives; dependency direction
  - [Alistair Cockburn: Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
  - [Three Dots Labs: "Introducing Clean Architecture"](https://threedots.tech/post/introducing-clean-architecture/)
  - Warning: don't over-engineer. A modular monolith with clear packages is enough here.
- **Extensibility / plugin design**, needed for training types
  - Strategy pattern and interfaces in Go
  - "Registry" pattern: each type registers itself
  - Open/closed principle
- **Self-hostable app design:** [The Twelve-Factor App](https://12factor.net/)
- **Rendering and deployment shape:** how a Go binary can serve the compiled frontend's static files (one image) vs. separate containers

**Settled direction** (confirm or challenge it in the ADRs):
- **API-first.** The Go backend owns *all* business logic and exposes a documented JSON API. The frontend only presents data and collects input, so the frontend framework can be chosen later or even replaced.
- **Modular monolith.** One Go service with clear internal modules (e.g. `identity`, `intake`, `training`, `body`, `dashboard`), shipped as one Docker image, plus PostgreSQL.
- **Hybrid training types.** Built-in types are code modules implementing a shared "training type" contract (fields, validation, kcal estimate, stats). A generic *Custom* type lets users define simple fields at runtime (v1).

### Basic Requirements
- [ ] Notes comparing at least 3 styles against *my* requirements (self-hosting, multi-user, a solo learner, extensibility)
- [ ] **ADR-0002:** overall architecture (API-first modular monolith, or the alternative I prefer and why)
- [ ] **ADR-0003:** backend internal structure (layered vs. hexagonal-lite; package boundaries; dependency rules)
- [ ] **ADR-0004:** training-type extension mechanism. Defines the shared contract (what every type must provide) and how a new built-in type is added without touching existing ones.
- [ ] A **C4-style context and container diagram** (browser, Go app, PostgreSQL, file storage, reverse proxy) in `docs/architecture.md`
  - [c4model.com](https://c4model.com/); Mermaid diagrams render on GitHub
- [ ] Module map: which module owns which part of the domain

### Optional Additions
- [ ] Sketch of how a third party could contribute a new training type (contributor guide draft)
- [ ] Read about event-driven design inside a monolith (domain events like `TrainingLogged`) and decide whether it's useful here

---

## Phase 5: Domain & data model, tech stack

**Goal:** A domain model and database schema for the MVP, the core business rules on paper, and a decided tech stack.

**Learn**
- **Domain modelling:** entities, value objects, aggregates (lightweight DDD), invariants and business rules
  - [Martin Fowler: Domain-Driven Design (bliki)](https://martinfowler.com/bliki/DomainDrivenDesign.html), then the articles it links to
- **Relational design refresher:** normalization, keys, foreign keys, constraints, indexes, transactions
  - [PostgreSQL Tutorial (official docs)](https://www.postgresql.org/docs/current/tutorial.html)
  - [Use The Index, Luke](https://use-the-index-luke.com/)
- **Modelling polymorphism in SQL.** This is the core question for training types.
  - Fowler's [Single Table Inheritance](https://martinfowler.com/eaaCatalog/singleTableInheritance.html), [Class Table Inheritance](https://martinfowler.com/eaaCatalog/classTableInheritance.html) and [Concrete Table Inheritance](https://martinfowler.com/eaaCatalog/concreteTableInheritance.html)
  - PostgreSQL [JSONB](https://www.postgresql.org/docs/current/datatype-json.html), and when *not* to use it
- **Multi-tenancy basics:** every row belongs to a user, and queries are always scoped by owner
- **Time & units:** store UTC plus the user's timezone; what "a day" means for daily totals; store metric internally
- **Schema migrations:** forward-only migrations, why you never edit an applied migration
- **Domain formulas** (with sources):
  - BMR: Mifflin-St Jeor
  - Training kcal: MET × body mass (kg) × hours, with MET values from the [Compendium of Physical Activities](https://pacompendium.com/)
  - Running: ≈ 1 kcal × kg × km as a cross-check
  - 1RM: Epley / Brzycki

### Basic Requirements
- [ ] Domain model diagram (ERD) for the MVP: User, Profile, BodyWeight, Food, Meal, IntakeEntry, DailyTarget, Training (base), TrainingType, GymSession details (Exercise, Set, Template), JoggingSession details (Lap)
- [ ] **ADR-0005:** database = PostgreSQL (default) and access approach (e.g. pgx + sqlc vs. an ORM)
- [ ] **ADR-0006:** persistence for training types. Compare (a) a base table with per-type detail tables, (b) a single table with JSONB details, (c) a mix: built-ins as tables, Custom as JSONB with a stored field schema.
- [ ] Business rules written as a list of testable statements, e.g. "a set's weight ≥ 0", "manual kcal overrides the estimate", "a PR is the max estimated 1RM per exercise", "daily spending = BMR × activity factor + training kcal"
- [ ] First SQL schema draft, sanity-checked by hand against 5 real days of my own data
- [ ] **Tech stack table** in `docs/architecture.md`: Go version, router, DB driver/query tool, migration tool, logging, config, OpenAPI tooling, test tools. The frontend stays "decided in Phase 9".

### Optional Additions
- [ ] Seed data plan: a default exercise library (name, muscle group, equipment) and default MET values per type
- [ ] Soft delete vs. hard delete decision (it affects GDPR deletion later)

---

## Phase 6: UX design & mock

**Goal:** A clickable low-fidelity mock of the MVP that proves the "≤ 2 taps per set" logging flow before any frontend code is written.

**Learn**
- Mobile-first UX: thumb zones, touch target sizes (~44–48px), one primary action per screen, progressive disclosure
  - [Laws of UX](https://lawsofux.com/)
  - [NN/g articles](https://www.nngroup.com/articles/) (search "mobile", "forms", "dashboards")
  - [Material Design: accessibility & touch targets](https://m3.material.io/foundations/designing/structure)
  - [Apple HIG: Layout](https://developer.apple.com/design/human-interface-guidelines/layout)
- Information architecture: navigation for two modes (Intake / Spending) plus the Dashboard
- Visual basics: spacing scale, type scale, colour and contrast, design tokens
- Tools: paper first, then [Penpot](https://penpot.app/) (free, open source) or Figma's free tier
  - 📺 the official Penpot or Figma YouTube channels for the basics

### Basic Requirements
- [ ] Paper sketches of the key flows: onboarding/profile, log food, start a gym session from a template and log sets, log a jog, dashboard
- [ ] Navigation concept: how to switch between **Intake mode**, **Spending mode** and **Dashboard**
- [ ] Low-fi clickable mock in Penpot/Figma for all MVP screens, at phone size
- [ ] Gym logging flow verified: count the taps per set (target ≤ 2) and test it one-handed
- [ ] Hallway test: one friend clicks through the mock without help; write down the notes
- [ ] Mini design-token list: colours (light/dark), spacing, font sizes, radii

### Optional Additions
- [ ] High-fi mock of the dashboard and gym screens
- [ ] App icon and name

---

## Phase 7: API outline & conventions

**Goal:** The shape and rules of the API for the *whole MVP*: resources, relationships and conventions. Detailed per-endpoint specs are written later, slice by slice (contract-first).

**Learn**
- REST resource modelling, HTTP semantics (idempotency, safe methods), status codes
- Error format: [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- Pagination (cursor vs. offset), filtering, sorting, date/time formats (RFC 3339), versioning
- API style guides:
  - [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/)
  - [Google AIP](https://google.aip.dev/) (resource-oriented design)
  - [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- OpenAPI 3.1: [learn.openapis.org](https://learn.openapis.org/), [Swagger Editor](https://editor.swagger.io/), [Spectral](https://github.com/stoplightio/spectral) (linter)
- Modelling polymorphic payloads in OpenAPI (`oneOf` + `discriminator`), needed for training types
- Auth on the API: cookie sessions + CSRF vs. bearer tokens

### Basic Requirements
- [ ] **Resource map** for the MVP (names, relationships, owner scoping), e.g. `/api/v1/me`, `/foods`, `/meals`, `/intake-entries`, `/targets`, `/trainings` (with a `type` discriminator), `/training-types`, `/exercises`, `/templates`, `/body-weights`, `/dashboard/summary`
- [ ] **`docs/api-conventions.md`** covering naming, casing, methods, status codes, the Problem Details error format, pagination, timestamps/timezones, units, versioning and auth
- [ ] **The training-type API contract:** how type-specific fields travel through the shared `/trainings` endpoints
- [ ] Skeleton `openapi.yaml` (info, servers, security scheme, shared schemas such as Error and Pagination), linted with Spectral using a ruleset that matches my conventions
- [ ] **ADR-0007:** API style & conventions

### Optional Additions
- [ ] Compare with GraphQL and gRPC in half a page and note why REST fits here
- [ ] Rendered API docs (Redoc / Scalar / Swagger UI) served by the backend later

**Rule from here on:** the OpenAPI spec is the single source of truth. Nothing gets implemented before it is in the spec. Any endpoint that doesn't fit the resource map triggers a deliberate update of this outline.

---

## Phase 8: Development practices (TDD, testing strategy, Git, CI)

**Goal:** Choose how I write, test, review and integrate code. Testing is continuous, not a phase at the end.

**Learn**
- TDD: red → green → refactor; when TDD shines (domain logic) and when other approaches fit better (UI layout)
  - [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests) (continued)
  - [Martin Fowler: TestDrivenDevelopment](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
- The test pyramid / trophy: unit, integration (API + real DB), end-to-end (browser)
  - [Martin Fowler: The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- Test doubles: fakes, stubs, mocks; testing against a real Postgres with testcontainers
- Frontend testing basics (applied in Phase 9+): [Testing Library principles](https://testing-library.com/docs/guiding-principles), [Vitest](https://vitest.dev/), [Playwright](https://playwright.dev/)
- CI with GitHub Actions: workflows, jobs, caching, matrix builds, required status checks
  - [GitHub Actions docs](https://docs.github.com/en/actions)
- Code review against a checklist (self-review, plus AI review in mentor mode)
- Refactoring as a habit: [Refactoring.guru](https://refactoring.guru/refactoring) (free catalog)

### Basic Requirements
- [ ] **ADR-0008:** testing strategy. Covers what is TDD'd (all domain logic), what gets integration tests (every endpoint, against real Postgres), what gets E2E tests (critical user journeys), and coverage targets.
- [ ] **Definition of Done** for every slice, written in `CONTRIBUTING.md`:
  - spec updated
  - tests green
  - lint clean
  - accessibility checked
  - security checklist passed
  - docs updated
  - deployed
  - learning log written
- [ ] Self-review checklist (combining my Go conventions sheet, security checklist and accessibility checklist)
- [ ] Practice: redo the `kcalc` kata from Phase 3 strictly test-first and compare the result

### Optional Additions
- [ ] Mutation testing ([go-mutesting](https://github.com/avito-tech/go-mutesting)) to judge test quality
- [ ] Property-based testing for the formulas (`testing/quick` or rapid)

---

## Phase 9: Frontend fundamentals & framework decision

**Goal:** Understand *why* frontend frameworks exist, compare a few hands-on and choose one, with an ADR.

**Learn**
- The problem frameworks solve: state → UI synchronisation, components, reactivity, routing, build tooling
  - 📺 [Fireship](https://www.youtube.com/@Fireship) "… in 100 seconds" videos for React, Vue, Svelte, Vite and TypeScript
- Build tooling: npm/pnpm, [Vite](https://vite.dev/guide/), bundling, dev server, environment variables
- Official tutorials (do the first parts of each):
  - [Svelte tutorial](https://svelte.dev/tutorial)
  - [React: Learn](https://react.dev/learn)
  - [Vue guide & tutorial](https://vuejs.org/tutorial/)
- Client-side state, routing, forms and validation, talking to an API: `fetch` wrapper, generating a typed client from OpenAPI (e.g. [openapi-typescript](https://openapi-ts.dev/))
- Styling approaches: plain CSS / CSS modules vs. [Tailwind](https://tailwindcss.com/docs) vs. component libraries
- PWA basics (installable app, manifest, service worker overview)
  - [web.dev Learn PWA](https://web.dev/learn/pwa)
- Auth from the browser's view: cookies with `SameSite`, CSRF tokens, CORS (and why a same-origin setup avoids most of it)

### Basic Requirements
- [ ] **Vanilla prototype:** the gym "log a set" screen from the mock in plain HTML/CSS/TS, talking to a fake JSON file. Note every pain point (state sync, re-rendering, structure).
- [ ] **Comparison spike:** the *same* small screen built in 2–3 candidates (e.g. Svelte, React, Vue), at most one session each
- [ ] Comparison table: learning curve, ergonomics, ecosystem, job market, bundle size, TypeScript support, testing story, PWA support
- [ ] **ADR-0009:** frontend framework (default if undecided: Svelte)
- [ ] **ADR-0010:** styling approach + component library (if any) + design tokens from Phase 6
- [ ] **ADR-0011:** how the frontend is served. Suggested default: built static files served by the Go binary under `/`, with the API under `/api` (same origin, one image).

### Optional Additions
- [ ] Mini "todo-style" app in the chosen framework before starting the real one
- [ ] [Frontend Masters' free courses](https://frontendmasters.com/learn/) or [Full Stack Open, parts 1–2](https://fullstackopen.com/en/) for React

🏁 **Milestone M1: Foundations done.** Requirements, architecture, data model, API outline, mock and stack are all decided and documented.

---

## Phase 10: Walking skeleton (deployed with CI)

**Goal:** The thinnest possible end-to-end version: Go API + database + frontend shell, built by CI and running on my server behind the reverse proxy. Every later slice only adds to it. This is where my DevOps background pays off early.

**Learn**
- Multi-stage Docker builds for Go and a frontend build stage; small, non-root, distroless/scratch images
  - [Docker docs: multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- GitHub Actions → [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry); image tagging and versioning
- Configuration via env vars, secrets handling, `.env.example`
- Database migrations on startup vs. as a separate step
- Health checks: liveness vs. readiness
- Backups: `pg_dump`, restore testing, retention

### Basic Requirements
- [ ] Repo layout decided and documented (Go backend, frontend app, `openapi.yaml`, `migrations/`, `deploy/`, `docs/`)
- [ ] Go server with `GET /api/v1/health` (checks the DB connection), structured `slog` logs, graceful shutdown, config from env
- [ ] First migration (e.g. an empty `users` table) applied automatically and reproducibly
- [ ] Frontend shell in the chosen framework: app layout, navigation between **Dashboard / Intake / Spending** (empty pages), calls `/health` and shows the status
- [ ] Single Docker image (Go binary + static frontend), non-root, health check
- [ ] `deploy/compose.yaml` (app + Postgres + volume) and `.env.example`. This is the seed of the self-host blueprint.
- [ ] GitHub Actions CI on every PR: lint (golangci-lint, Spectral, frontend linter), tests, build. On `main`: push the image to GHCR.
- [ ] Deployed on my server behind the reverse proxy with TLS on my (sub)domain. Deployment is documented (manual pull or automated).
- [ ] Automated nightly `pg_dump` backup **and a tested restore**

### Optional Additions
- [ ] Automated deploy (e.g. a webhook, Watchtower, or a GitHub Actions SSH job)
- [ ] Dependabot/Renovate for dependency updates
- [ ] Separate staging instance

🏁 **Milestone M2: "Hello world" runs on my server**, built and shipped automatically.

---

## Phase 11: MVP vertical slices

**Goal:** Build the MVP feature by feature. Each slice follows the same loop:

> **Spec** (detail endpoints in `openapi.yaml`, lint) → **Backend** (TDD domain logic → handlers → integration tests) → **Frontend** (screens per mock, typed API client, component tests) → **Deploy** → **API review** (consistency with conventions) → **Learning log + close issues**

Each slice must meet the Definition of Done from Phase 8, including the **security** and **accessibility** checklists.

### 11.1 Identity: auth, users, admin
**Learn**
- Password hashing (argon2id), session management, secure cookies (`HttpOnly`, `Secure`, `SameSite`), CSRF, login rate limiting, account enumeration
  - [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/): Authentication, Password Storage, Session Management, CSRF Prevention
  - [The Copenhagen Book](https://thecopenhagenbook.com/) (free guide to implementing auth)
- Authorization: every query scoped to the logged-in user; admin role

#### Basic Requirements
- [ ] First-run admin setup (via env var or a setup screen)
- [ ] Login/logout with server-side sessions; session expiry
- [ ] Registration controlled by a toggle: `open` / `invite-only` / `closed`; admin creates invite links
- [ ] Password change; admin can disable users
- [ ] Middleware: auth, CSRF, request logging, panic recovery, security headers
- [ ] Integration tests prove that user A can never read or modify user B's data

#### Optional Additions
- [ ] "Remember me", a sessions overview with "log out everywhere"
- [ ] TOTP 2FA

### 11.2 Profile & bodyweight
#### Basic Requirements
- [ ] Profile: birth date, height, sex (for the formula), activity level, timezone
- [ ] BMR + baseline daily spending computed in the domain layer (TDD'd)
- [ ] Log, edit and delete bodyweight entries; simple list/history

#### Optional Additions
- [ ] Goal weight and goal type (cut / maintain / bulk) → suggested daily kcal target

### 11.3 Intake mode
#### Basic Requirements
- [ ] Food library: own foods with kcal and macros per 100 g or per portion
- [ ] Meals: saved combinations of foods
- [ ] Intake entries: log a food or meal (amount, time) or a quick manual entry (name + kcal + optional macros)
- [ ] Daily targets (kcal + macros); today's view with progress against targets
- [ ] History by day; edit and delete entries
- [ ] Fast entry: recent and frequent foods at the top

#### Optional Additions
- [ ] Copy yesterday's meal; meal categories (breakfast/lunch/…)

### 11.4 Spending mode: training core + Gym module
#### Basic Requirements
- [ ] Training base implemented as designed in ADR-0004/0006: shared fields + type registry + the "kcal estimate" contract + manual override
- [ ] Exercise library: seeded defaults + own exercises
- [ ] Gym sessions: exercises → sets (reps × weight); notes; duration; kcal estimate
- [ ] **Prefill:** the last values per exercise are suggested; logging a set takes ≤ 2 taps
- [ ] Active-session state survives a reload or screen lock (persisted server-side, or locally with clear rules)
- [ ] Templates/routines: create one, start a session from it
- [ ] PR detection and estimated 1RM per exercise (domain logic, TDD'd)
- [ ] Training history list (all types, filterable by type)

#### Optional Additions
- [ ] Rest timer, RPE/RIR per set, supersets, plate calculator

### 11.5 Spending mode: Jogging module
#### Basic Requirements
- [ ] Added as a **new module without changing the Gym module**. This proves the extension contract works; if it doesn't, fix the contract and update the ADR.
- [ ] Distance, duration, derived pace/speed, optional laps, route name, notes
- [ ] kcal estimate (MET- or distance-based) + override
- [ ] Personal bests (e.g. fastest 5 km)

#### Optional Additions
- [ ] Saved routes with default distance

### 11.6 Dashboard
#### Basic Requirements
- [ ] Today: intake (kcal + macros vs. targets) and spending (baseline + trainings); the net balance
- [ ] A small intake-vs-spending visual for today and the last 7 days
- [ ] Quick actions: add food, start a gym session, log a jog, log bodyweight
- [ ] All calculations happen in the backend (`/dashboard/summary`); the frontend only renders

#### Optional Additions
- [ ] Streaks, weekly summary card

---

## Phase 12: MVP hardening & first release

**Goal:** Make the MVP safe and pleasant enough for me (and invited friends) to use every day, then release v0.1.0.

**Learn**
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) and the [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) Level 1 checklist
- Security headers (CSP, HSTS…): [MDN HTTP security headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers#security), check with [securityheaders.com](https://securityheaders.com/)
- Accessibility: [web.dev Learn Accessibility](https://web.dev/learn/accessibility), [WCAG 2.2 quick reference](https://www.w3.org/WAI/WCAG22/quickref/), the axe DevTools browser extension
- E2E testing with [Playwright](https://playwright.dev/docs/intro)
- Semantic versioning & releases: [semver.org](https://semver.org/), [Keep a Changelog](https://keepachangelog.com/)

### Basic Requirements
- [ ] Security pass against the ASVS L1 checklist: input validation, rate limiting, headers, dependency scanning (`govulncheck`, `npm audit`), secrets
- [ ] Accessibility pass: keyboard navigation, labels, contrast, screen-reader smoke test, axe clean on all screens
- [ ] Playwright E2E tests for the critical journeys (login, log a meal, log a gym session, see the dashboard), running in CI
- [ ] PWA: web app manifest + icons, installable on my phone
- [ ] Error handling UX: friendly error states, no stack traces leaked
- [ ] `README.md` with a quick start for self-hosters; `CHANGELOG.md`; tag `v0.1.0` → a versioned image on GHCR
- [ ] **Two weeks of real daily use**, with friction points logged as issues

### Optional Additions
- [ ] Lighthouse performance ≥ 90 on mobile
- [ ] Friends invited onto my instance

🏁 **Milestone M3: I log my workouts and food daily** in my own app (this is the original step 12).

---

## Phase 13: v1 vertical slices

**Goal:** Fill out the product for long-term use and for other self-hosters. It uses the same slice loop as Phase 11.

### Basic Requirements
- [ ] **Custom training type** (user-defined): a user defines a type with generic fields (number, duration, distance, text) and a MET value or manual kcal. Stored per ADR-0006.
- [ ] At least one more built-in module (e.g. Swimming or Sprint intervals) to exercise the extension contract again
- [ ] **Progress photos**
  - [ ] Storage interface with a local-volume implementation
  - [ ] Upload validation (type and size), thumbnails, EXIF/GPS stripping
  - [ ] Strictly private access (no public URLs)
  - [ ] Included in backups
  - Learn: [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [ ] **Charts:** intake-vs-spending trend, bodyweight trend, strength progression per exercise, pace progression
  - Learn: pick a chart library that fits the framework
- [ ] **Data portability:** full per-user export (JSON + CSV) and import of my own export
- [ ] **Privacy / GDPR basics:**
  - [ ] Per-user data export (as above) and **account deletion** (including photos)
  - [ ] A privacy notice template for self-hosters
  - [ ] An understanding of why health data is a *special category* (Art. 9 GDPR)
  - Learn: [gdpr.eu](https://gdpr.eu/), [ICO guide to UK GDPR](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/) (clear explanations)

### Optional Additions
- [ ] Body measurements (waist, chest…)
- [ ] Adaptive TDEE estimate from the weight trend vs. intake
- [ ] Rest timer and RPE, if not done yet

---

## Phase 14: Quality audit & 1.0 release

**Goal:** A polished, documented, self-hostable 1.0 that other people can run. This replaces "write the test suite at the end": tests already exist, and this phase *audits* quality.

**Learn**
- Open-source project hygiene: [opensource.guide](https://opensource.guide/), [choosealicense.com](https://choosealicense.com/)
- Documentation structure: [Diátaxis](https://diataxis.fr/) (tutorials, how-tos, reference, explanation)
- Release automation: GitHub Releases, multi-arch images (amd64 + arm64 for Raspberry Pi self-hosters) with `docker buildx`

### Basic Requirements
- [ ] Quality audit:
  - [ ] Coverage report reviewed and gaps in domain logic closed
  - [ ] Flaky tests fixed
  - [ ] Lint rules tightened
  - [ ] Dead code removed
- [ ] API review across all slices: consistent naming, errors and pagination; the spec matches the implementation (contract tests)
- [ ] Performance check: slow queries (`EXPLAIN ANALYZE`), missing indexes, bundle size
- [ ] Security re-check (ASVS L1) and accessibility re-check
- [ ] Self-host documentation:
  - [ ] Installation guide
  - [ ] Configuration reference (every env var)
  - [ ] Reverse proxy examples (Caddy, nginx, Traefik)
  - [ ] Backup & restore guide
  - [ ] Upgrade guide (migrations)
- [ ] License chosen (e.g. AGPL-3.0 or MIT; record the reasoning in an ADR), `CONTRIBUTING.md` (incl. "How to add a training type"), `SECURITY.md`
- [ ] Multi-arch release `v1.0.0` on GHCR + GitHub Release with changelog
- [ ] A fresh install on a clean VM, following only the docs, works

### Optional Additions
- [ ] Helm chart (uses my Kubernetes experience)
- [ ] Demo instance with fake data
- [ ] Listing on [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted)

🏁 **Milestone M4: Others can self-host it.**

---

## Phase 15: Beyond 1.0 (optional tracks)

Pick any of these as their own mini-project. Each one teaches a distinct web-dev skill.

### Basic Requirements
- *(none, everything here is optional)*

### Optional Additions
- [ ] **Offline-first logging:** service worker, IndexedDB, background sync, conflict resolution (one of the hardest topics in web dev)
- [ ] **OIDC login** (Authelia / Authentik / Keycloak), which self-hosters often ask for
- [ ] **Open Food Facts** integration + barcode scanning (camera API)
- [ ] **i18n:** German UI, imperial units per user
- [ ] **S3-compatible storage** implementation (MinIO) for photos
- [ ] **Observability:** Prometheus metrics endpoint, Grafana dashboard, OpenTelemetry tracing
- [ ] **Public sign-up hardening:** email verification, password reset via email (SMTP), CAPTCHA/abuse protection, terms & privacy pages
- [ ] **Integrations:** GPX/FIT import, Strava/Garmin/Health Connect sync
- [ ] **Native-like features:** push notifications (rest timer, reminders)

---

# Appendix A: Assessment of the original plan

**Rating: 5.5 / 10.** The instincts are good, but the plan was too sequential and was missing the fundamentals.

**Strengths**
- Requirements first: most self-taught projects skip this.
- A separate API design step, so the contract is thought through before the code.
- Learning topics (architecture, implementation strategy, frontend) are explicit steps.
- A real, daily-use project gives lasting motivation.
- Testing, quality and hosting are in scope, not only "make it work".

**Weaknesses and how this plan fixes them**

| Problem in the original plan | Fix |
|---|---|
| No web fundamentals (HTTP, browser, HTML/CSS/JS, TS) | Phase 2 |
| Go idioms and ecosystem not addressed | Phase 3 |
| Architecture chosen before understanding the building blocks | Architecture moved after the fundamentals (Phase 4), decisions recorded as ADRs |
| Frontend mock (5) before any UX knowledge; frontend learning (9) after the backend | UX learning in the mock phase (6); frontend learning + framework ADR in the foundations (9) |
| API designed fully up front, which risks being wrong or over-designed | Two levels: outline & conventions up front (7), detailed contract-first specs per slice (11/13) |
| Layer-by-layer build (all backend → all UI) | Vertical slices: each slice is usable and deployed |
| Test suite at the end (10) | TDD + continuous testing from Phase 8; Phase 14 is an *audit* |
| Hosting at the end (11), despite having DevOps skills | Walking skeleton deployed with CI in Phase 10 |
| Missing: Git workflow, auth/security, privacy, accessibility, migrations, backups, documentation, project tracking | Phases 0, 11.1, 12, 13, 14 + the Definition of Done |
| No scope control | MVP / v1 / later split, out-of-scope list, milestones |
| Time-based assumptions don't fit irregular bursts | Milestones + checklists + learning log + GitHub board |

**Mapping:** original 1 → Phase 1 · 2 → Phase 4 · 3 → Phases 0 & 10 · 4 → Phase 5 · 5 → Phase 6 · 6 → Phase 7 (+ slices) · 7 → Phase 8 · 8 → Phases 11 & 13 (backend part) · 9 → Phase 9 · 9.1 → Phases 11 & 13 (frontend part) · 10 → Phases 8, 12, 14 · 11 → Phase 10 (+ 12, 14) · 12 → Milestone M3.

---

# Appendix B: Decisions from the grilling session

| Topic | Decision |
|---|---|
| Motivation | Private use + career skills + personal experience |
| Pace | Irregular bursts → milestone-based, no dates |
| Audience | Self-hostable blueprint; multi-user per instance; admin + registration toggle/invites |
| Device | Mobile-first PWA; offline is a later optional track |
| AI usage | Mentor mode (see top of this file) |
| Learning resources | Free, English, a curated mix of text and video from several sources |
| Modes | **Intake mode**, **Spending mode**, combined **Dashboard** (intake vs. spending) |
| Training types | Hybrid: built-in code modules sharing a common contract + a user-defined Custom type (v1) |
| MVP types | Gym + Jogging |
| kcal burned | Per-type estimate + manual override; baseline from BMR (Mifflin-St Jeor) |
| Photos | v1; storage interface, local volume default |
| Integrations | Export/import in v1; no third-party syncs planned |
| Units / language | Metric + English, i18n-ready |
| UX hard requirement | ≤ 2 taps per gym set, one-handed, session survives reload |
| Hosting | Public domain behind my reverse proxy on my server |
| Repo / CI | Public GitHub + GitHub Actions + GHCR |
| Ops | Backups (tested restore), health endpoint, structured logs |
| Architecture | API-first modular monolith (to be confirmed in ADR-0002) |
| Backend | Go |
| Database | PostgreSQL (to be confirmed in ADR-0005) |
| Frontend | Deferred to Phase 9 (vanilla prototype → spike → ADR); default Svelte |
| Styling | Own CSS basics, then a utility/component library chosen with the framework |
| Auth | Own server-side sessions; OIDC later |
| Testing | TDD for domain logic, continuous integration/E2E tests |
| Plan shape | Foundations → walking skeleton → contract-first vertical slices |
| Cross-cutting | Security, accessibility, GDPR basics, self-host docs/OSS |
| Tracking | Milestones + GitHub Issues/Project + `LEARNING_LOG.md` + ADRs |
