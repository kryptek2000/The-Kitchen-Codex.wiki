# Roadmap

This is a public, high-level view of where The Kitchen Codex is going. It is not
a schedule, a commitment or a promise of dates.

> **Current release:** **v0.9.0**. The next flagship objective is **The Kitchen
> Codex v1.0.0 — Signature Edition**, which is planned and **not released**.
> Current `main` contains work that is newer than v0.9.0.

## Status vocabulary

The project uses precise status language. These are not interchangeable:

| Status | Meaning |
|---|---|
| **Published** | Available in a tagged release. |
| **Current `main`** | Merged and verified in the repository, not necessarily released. |
| **Owner-accepted** | Exercised in the owner's native environment; not a public distribution claim. |
| **Development** | Present but still subject to audit, acceptance or release gating. |
| **Future / conditional** | Direction only; no shipping promise. |

Uncommitted work is never described as shipped, merged or on `main`.

## Published: v0.9.0

The current public release includes:

- **Explicit AI recipe images** — deliberate, priced, confirmed generation; no
  automatic calls and no silent fallback.
- **Verified-free recipe generation** — editable drafts from models verified for
  the recipe task, not merely for text.
- **Licensed representative images** — Openverse/Wikimedia search under a closed
  reusable-license allowlist, with attribution and local protected thumbnails.
- **Nutrition safety repair** — no fabricated algorithmic nutrition authority;
  untrusted machine nutrition is not saved automatically. Manual and legacy
  nutrition remains readable and editable.
- **Core workspace** — Recipe Vault, web import, Meal Planner, Shopping List,
  Cooking Mode with timers and system read-aloud, scaling and Recipe Card
  Studio.
- **Nutrition estimation** — a curated-local deterministic-first estimator, with
  an eligible AI-provider fallback when deterministic coverage is insufficient
  and an offline algorithmic fallback after that.
- **AI Studio and BYOK** — provider/model selection and session-scoped
  credentials.

Published release notes are in
[`CHANGELOG.md`](https://github.com/kryptek2000/The-Kitchen-Codex/blob/main/CHANGELOG.md).

## Current `main` — ahead of v0.9.0

These capabilities are merged and verified on current `main`, but they are **not
part of the published v0.9.0 release**:

- **Signature Edition design** — Botanical Precision palettes, editorial
  typography, the Signature Nine starter collection and responsive Vault
  surfaces.
- **SHISO Chat and Create** — one companion across conversation and recipe
  creation, with bounded device-local history and explicit recipe/image save
  authorization.
- **Native Electron desktop foundation** — a thin secure shell, context-isolated
  preload, descriptor-relative native Vault helper and managed My Recipe Vault.
- **Basic Nutrition** — pinned USDA FoodData Central calculation, deterministic
  ingredient/portion resolution, disclosed coverage and explicit
  **Save to Recipe Markdown** / **Save labeled partial subtotal** controls.
- **Advanced Nutrition** — authenticated USDA review, deterministic calculation,
  manual Apply/Save by default and an optional scoped standing nutrition
  authorization. When enabled, eligible analyzed nutrition can be applied and
  persisted without a separate per-result Apply or Save, subject to validation,
  conflict, stale-state, revocation and do-not-save constraints. In the current
  development build, that save can include pending ingredient edits from a
  shared working copy; review the complete working recipe before enabling it or
  choosing Save.
- **Personal ratings** — 1–5, stored with the recipe, never a community average.
- **Experimental Heart voice** — optional local read-aloud in Cooking Mode.
- **Security hardening** — SEC-1 runtime authority, stricter CSP, IPv6 SSRF
  hardening and authenticated image relay.

Merged and CI-tested does not mean publicly released, independently deployed or
visually accepted by the Product Owner.

## Next flagship objective: v1.0.0

**The Kitchen Codex v1.0.0 — Signature Edition** is the Product Owner-approved
next major public release target.

It is:

- **planned**, not released;
- **not dated**;
- **not a public installer announcement**;
- **not a promise that every current `main` feature ships in that release**.

Release authority remains with the Product Owner.

## Established capabilities

These are the capabilities the product is building on:

- Native desktop foundation with a secure local Vault.
- Unified Recipe Vault with Markdown/YAML storage and optional Obsidian
  compatibility.
- Signature Edition design system and responsive surfaces.
- Recipe creation, web/text import, favorites, ratings, scaling and durable
  writes.
- Meal planning and categorized shopping lists.
- Cooking Mode with per-step timers and a finished-state presentation.
- SHISO Chat/Create with recipe and nutrition tools.
- AI Studio with provider/model selection, capability visibility and connection
  diagnostics.
- Basic Nutrition and the Advanced Nutrition development path.
- Session-only and encrypted desktop credential storage.
- Security hardening across runtime authority, authentication, SSRF, CSP, rate
  limits and Vault write confinement.

## Current development priorities

- **Repository modernization** — clear product documentation, contributor
  guidance and discoverable architecture.
- **Architectural simplification** — dependency direction, conversation
  lifecycle ownership and maintainable composition boundaries.
- **SHISO conversation lifecycle consolidation** — one authoritative lifecycle
  across Chat and Create.
- **Advanced Nutrition intelligence and usability** — broader real-world
  ingredient review, clearer provenance and safer Apply flows.
- **SHISO and AI Studio refinement** — provider reliability, capability clarity
  and a coherent companion experience.
- **Flagship product polish** — editorial consistency, accessibility,
  responsive behavior and cooking-focused details.
- **Native distribution readiness** — packaging, prerequisites, install
  experience and release controls for supported platforms.

## Future or conditional direction

These are directions under consideration, not commitments:

- Collections refinement for named groups, cuisines and dietary collections.
- Spice Rack inventory and seasoning-aware planning.
- Additional supported platforms, including a mobile/PWA companion.
- Optional future integrations and capture sources.
- Commercial distribution, subscription packaging and hosted services, subject
  to product, provider and licensing readiness.

## Out of current scope

- Kitchen Codex Cloud or cloud synchronization.
- A public multi-user hosted service.
- Released mobile applications.
- Unlimited or free AI usage.
- Community ratings or fabricated aggregate data.
- Automatic paid image or AI operations.

## How to read this page

The project does not publish internal milestone dates here on purpose. Public
roadmaps age badly when they are specific, and the shape of the product changes
as real kitchens teach us what matters.

For exact released behavior, use the latest release and the changelog. For
implementation facts, use the repository documentation. For the friendly guide,
stay here.

---

**Related:** [[Home]] · [[Developers]] · [[FAQ]]
