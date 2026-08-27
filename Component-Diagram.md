# Component Diagram

OriginPass is a single Django deployment. There is no separate API service, no client-side framework and no message broker: one process handles every request and renders HTML server-side, following the MVT pattern. This page describes how that process is divided internally, what each part is allowed to know about the others, and why the dependencies run in the direction they do.

Django applications do not declare interfaces the way a language with explicit contracts does. What is listed below as a provided interface is the set of names another component is expected to import, and everything else in that component is internal by convention rather than by enforcement.

## Diagram

```mermaid
graph TB

  V["Visitor / Buyer<br/>no account"]
  O["Company owner<br/>role = COMPANY"]
  A["Administrator<br/>role = ADMIN"]

  subgraph http["HTTP layer"]
    URL["config.urls<br/>root URLconf"]
    MW["Middleware chain<br/>Security · Session · CSRF<br/>Authentication · Messages · XFrameOptions"]
    DJA["django.contrib.admin<br/>back office"]
  end

  subgraph appl["Application layer"]
    ACC["accounts<br/>User · Role · UserManager<br/>RegistrationForm · LoginForm<br/>admin_required"]
    COM["companies<br/>Company + state machine<br/>CompanyApplicationForm · RejectionForm<br/>owner views · review views"]
    PRO["products<br/>Product · CustodyTransfer<br/>generate_passport_code"]
    VER["verification<br/>ScanEvent · Verdict<br/>DeviceCategory"]
    AUD["audit<br/>AuditEntry, append-only<br/>integrity: sign · matches · verify_chain"]
  end

  subgraph pres["Presentation layer"]
    TPL["templates/<br/>base · accounts · companies · error pages"]
    STA["static/<br/>originpass.css · favicon.svg"]
  end

  subgraph cmd["Management commands"]
    VI["verify_integrity"]
    SD["seed_demo"]
  end

  subgraph data["Data layer"]
    ORM["Django ORM"]
    DB[("PostgreSQL 17")]
    FS[("Media files<br/>company-logos/ · product-images/")]
  end

  KEY["SECRET_KEY<br/>environment, never in the database"]

  V --> URL
  O --> URL
  A --> URL
  URL --> MW
  MW --> ACC
  MW --> COM
  MW --> DJA

  ACC -.-> TPL
  COM -.-> TPL
  TPL --> STA

  COM --> ACC
  COM --> AUD
  PRO --> COM
  PRO --> AUD
  PRO -.-> ACC
  VER -.-> PRO
  AUD -.-> ACC
  AUD -.-> KEY

  DJA --> PRO
  DJA --> VER

  VI --> AUD
  VI --> PRO
  SD --> COM
  SD --> ACC

  ACC --> ORM
  COM --> ORM
  PRO --> ORM
  VER --> ORM
  AUD --> ORM
  ORM --> DB
  COM -.-> FS
  PRO -.-> FS
```

A solid arrow is a Python import: the component cannot be loaded without the one it points at. A dashed arrow is resolved at run time — a model reference given as a string, a setting read when it is needed, a template rendered, a file written to storage — and can be broken without breaking the import graph.

## Application components

| Component | Responsibility | Provided interface | Depends on |
|---|---|---|---|
| `accounts` | The account behind every authenticated action: registration, login, logout, roles and the access check the administrator's pages sit behind | `User`, `Role`, `RegistrationForm`, `LoginForm`, `admin_required` | Nothing inside the project |
| `companies` | A company application and its life cycle, the owner's side of it and the administrator's review | `Company`, `CompanyStatus`, `CompanyType`, `VerificationTrack`, `CompanyApplicationForm`, `RejectionForm` | `accounts`, `audit` |
| `products` | One passport per physical unit, and the signed chain of custody that follows it | `Product`, `CustodyTransfer`, `ProductStatus`, `TransferState`, `generate_passport_code` | `companies`, `audit`, `accounts` |
| `verification` | The record written on every verification, holding no personal data | `ScanEvent`, `Verdict`, `DeviceCategory` | `products` |
| `audit` | The append-only trail, and the signing and chaining that make any record hard to rewrite | `AuditEntry.record`, `AuditEntry.verify_chain`, `sign`, `matches`, `verify_chain`, `GENESIS` | `accounts`, `SECRET_KEY` |
| `config` | Settings, the root URLconf, the WSGI and ASGI entry points and the public landing page | `settings`, `urls`, `wsgi`, `asgi` | Every application, by name |

## Supporting components

| Component | Kind | Notes |
|---|---|---|
| Middleware chain | Framework component | Security, session, common, CSRF, authentication, messages and clickjacking, in that order. Every request passes through it before any view runs |
| `django.contrib.admin` | Framework component | The back office. Currently the only interface to `products` and `verification`, since neither has views of its own yet |
| `templates/` | Presentation | One base template, one folder per application, and the three error pages. No CSS framework |
| `static/` | Presentation | One stylesheet and one favicon, both written for this project |
| `verify_integrity` | Executable, `audit` | Walks the audit trail, every product signature and every chain of custody, and names the first record that does not hold up. Exits non-zero on a failure, so it can be run on a schedule |
| `seed_demo` | Executable, `companies` | Populates five companies, one in each status, for the interface and the deliverable walkthrough. Refuses to run unless `DEBUG` is on |
| PostgreSQL 17 | Data store | Run from `docker-compose.yml` in development, as a service container in CI. A missing `DATABASE_URL` is an error rather than a silent fallback to another engine |
| Media storage | Data store | Company logos and product images on the filesystem, served by Django only while `DEBUG` is on |
| GitHub Actions | Build | Runs the migration check, the test suite and both `ruff` commands on every push and pull request, against a real PostgreSQL service |

## Dependency rules

Three rules hold across the diagram, and each one is a decision rather than an accident.

**Dependencies point one way.** `products` imports `companies`, because it has to refuse a passport from a company that is not approved and refuse a product type that does not match the company type. `companies` does not import `products`, and must not: the two would then be impossible to load, migrate or reason about separately. The same holds for `verification`, which points at `products` and is pointed at by nothing.

**`audit` sits underneath the domain and does not look back up.** It records status changes for companies, products and custody transfers, yet it imports none of them. An entry names its target through `target_type` and `target_id` rather than through a foreign key, so the trail can record anything without the trail itself having to know what that thing is. The cost is that a target cannot be followed by a join; the benefit is that adding a fourth kind of auditable object needs no change to `audit` at all.

**`accounts` is the floor.** Every other component reaches it, and it reaches none of them. All but one do so through `settings.AUTH_USER_MODEL`, which Django resolves at run time, so the import graph stays flat. `companies` is the exception: its views import `admin_required` and `Role` directly, because it is the only component that today has an administrator's side to protect.

The result is a graph with no cycles. Read bottom to top, the order in which the components can be loaded is `accounts`, `audit`, `companies`, `products`, `verification`.

## Where a rule lives

The layering inside a component matters as much as the boundaries between them, and it is uniform across all five.

| Concern | Lives in | Example |
|---|---|---|
| Business rules and invariants | Models, and where the database can express them, constraints | A negative decision must state a reason; a commercial company must carry a registry code |
| Input validation | Forms | The verification track has to match the company type, reported on the field that caused it |
| Access control | Decorators | `login_required` for the owner's pages, `admin_required` for the review queue |
| Orchestration | Views | Load, check permission, call the model, redirect |
| Presentation | Templates | |

A view never decides what a status change means. `Company.approve`, `Company.reject`, `Company.suspend`, `Company.reactivate` and `Company.resubmit` each set the status, enforce the reason where one is required, and append the audit entry — so no view can perform half of a transition, and a second caller of the same transition cannot forget the trail.

## Deployment view

```
Developer machine
├── Django development server              python manage.py runserver
├── PostgreSQL 17                          docker compose up -d db  →  localhost:5432
│                                          volume pgdata
└── Media and static files                 filesystem

GitHub Actions runner
├── Python 3.12 + requirements.txt
├── PostgreSQL 17 service container
└── makemigrations --check · test · ruff check · ruff format --check
```

There is one process and one database. Nothing is queued, cached or replicated, and nothing needs to be at the volume this project targets.

## What is not wired yet

`products` and `verification` have models, migrations, admin registrations and tests, but no views and no URLs of their own. This is visible in the diagram: no arrow reaches them from the middleware chain, only from `django.contrib.admin`. Sprint 1 created the tables and their invariants; the interfaces that exercise them — product registration, the public verification page reached by QR, custody transfers and the analytics — belong to the sprints that follow, and will attach to the same components rather than introduce new ones.

The one component the later sprints are expected to add is the anchoring step described on the [Domain Model](Domain-Model) page, which publishes the head of the audit chain somewhere the operator does not control. It would depend on `audit` and on nothing else.

## Related pages

- [Domain Model](Domain-Model) — the entities these components operate on, their relationships and their state machines
- [Requirements Specification](Requirements-Specification) — the functional, usability and database requirements the components implement
- [Sprint 1 Review](Sprint-1-Review) — what was delivered and how it was verified
