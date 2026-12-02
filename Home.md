<p align="center">
  <img src="https://raw.githubusercontent.com/kryptek2000/The-Kitchen-Codex/main/public/favicon.svg" width="76" alt="The Kitchen Codex">
</p>

# The Kitchen Codex

<p align="center"><strong>The beauty of a luxury digital cookbook. The power of an intelligent modern kitchen.</strong></p>

The Kitchen Codex is a standalone, local-first recipe vault and cooking
workspace. Keep your recipes in **My Recipe Vault**, cook with an editorial
Cooking Mode, plan the week, build shopping lists, understand nutrition, and
work alongside **SHISO**, your intelligent culinary companion.

Obsidian is optional. Recipes are stored as portable Markdown and YAML, so an
existing Obsidian recipe folder can be opened without a migration — but you do
not need Obsidian, or an existing recipe folder, to begin.

<p align="center">
  <img src="https://raw.githubusercontent.com/kryptek2000/The-Kitchen-Codex/main/public/images/screenshots/my-recipe-vault.png" alt="My Recipe Vault with a connected personal Vault" width="860">
</p>

<p align="center"><em>My Recipe Vault in a current development build. The published v0.9.0 release may differ.</em></p>

## Release status

| Track | Status |
|---|---|
| **Published release** | **v0.9.0** — explicit AI recipe images, verified-free recipe generation, licensed representative images, and the v0.9 nutrition safety repair. |
| **Current `main`** | Ahead of v0.9.0: Signature Edition design, SHISO Chat and Create, the native Electron desktop shell, pinned-USDA Basic Nutrition, Advanced Nutrition development, and SEC-1 security hardening. |
| **Next flagship objective** | **The Kitchen Codex v1.0.0 — Signature Edition** is planned, not released. No date or public installer is announced. |
| **Native Linux** | Owner-accepted development builds are produced from source. **No public desktop installer or download is currently offered.** |
| **Other platforms** | Windows, macOS, mobile and hosted distributions are not currently offered. |

> **How to read this Wiki:** pages describe current `main` behavior unless a
> page says otherwise. Features marked **current `main`** are merged and tested
> but are not part of the published v0.9.0 release. Nothing here is a promise of
> a future release date.

## Your recipes deserve a home

**My Recipe Vault** is the heart of the product: one place for the recipes you
save, create and return to.

- Browse a photographic, editorial collection.
- Search and filter by ingredient, cuisine, course, difficulty, time and tags.
- Create a recipe note, import from the web, or save a built-in Starter recipe
  as your own.
- Keep images, notes, ratings and cooking details with the recipe.
- Own the underlying Markdown. Your collection is not trapped in a proprietary
  database.

On current `main`, the **Signature Nine** starter collection is available
immediately. Starter recipes are read-only templates until you explicitly save a
personal copy to My Recipe Vault.

## One companion, different ways to begin

<p align="center">
  <img src="https://raw.githubusercontent.com/kryptek2000/The-Kitchen-Codex/main/public/images/shiso-official-portrait.png" alt="SHISO, the Kitchen Codex culinary companion" width="260">
</p>

**SHISO** is the intelligent culinary companion built into The Kitchen Codex.

- **Chat with SHISO** helps with your recipes, cooking questions and nutrition
  review.
- **Create with SHISO** is a separate recipe-creation experience for turning an
  idea into an editable draft.

SHISO is designed around a clear trust boundary. SHISO interprets, asks,
proposes and coordinates. Application code owns recipe identity, candidate
membership, deterministic calculation, nutrition provenance, image
authorization and persistence. Recipe edits and image operations remain
explicit-Save workflows. Nutrition is manual by default; an explicitly enabled,
scoped standing nutrition authorization can apply and save eligible analyzed
results without a separate per-result approval. In the current development
build, that save can include pending ingredient edits from a shared working
copy, so review the complete working recipe before enabling the grant or
choosing Save. Missing facts stay missing.

> **Availability:** SHISO is on current `main` and in native development
> builds. It is **not** part of the published v0.9.0 release.

→ [[SHISO]] explains what SHISO can do and where its authority stops.

## What you can do

| | |
|---|---|
| 📖 **Keep your recipes under your control** | A real local filesystem Vault when you use the native app, with portable Markdown and YAML underneath. |
| ✍️ **Create and organize recipes** | Write recipes by hand, save starter recipes as your own, and keep everything tagged and searchable. |
| 🌐 **Import recipes from the web** | Bring in a recipe by URL, or paste recipe text or HTML when a site is difficult to reach. |
| 🗓️ **Plan meals** | Fill a seven-day week for breakfast, lunch and dinner from recipes you already have. |
| 🛒 **Build shopping lists** | Turn planned meals into a categorized grocery list. |
| ⏱️ **Cook from recipes** | A focused, large-type Cooking Mode with step-by-step instructions and per-step timers. |
| 🧮 **Understand nutrition** | Current `main` adds deterministic Basic Nutrition from a pinned local USDA catalog; published v0.9.0 uses the earlier curated-local estimator. |
| 🎨 **Make it yours** | Editorial themes, personal ratings, favorites, scaling and printable recipe cards. |

## Built on a simple trust boundary

| Principle | What it means for you |
|---|---|
| **Local-first** | Recipes live in a real folder you control. Cloud synchronization is not part of the current product. |
| **Portable** | Markdown and YAML remain the source of truth. If you left the app, your recipes would still be readable. |
| **Explicit changes** | The app does not silently rewrite your Vault. Recipe edits and image operations are saved when you choose. Nutrition is manual by default; an optional scoped standing grant can apply and save eligible analyzed nutrition without a separate per-result approval. In the current development build, that save can include pending edits from a shared working copy. |
| **No invented facts** | Missing servings, times, ingredients or nutrition stay missing rather than becoming plausible-looking guesses. |
| **AI is optional** | Core recipe management works without AI. AI features depend on a configured provider, model, credential and entitlement. |

## Explore the Wiki

### Start here

| Page | What you'll find |
|---|---|
| [[Getting Started]] | Run the app, connect a Vault, add your first recipe and start cooking |
| [[The Kitchen Codex Vault]] | What a Recipe Vault is, where it lives, and how portability works |

### The cooking workspace

| Page | What you'll find |
|---|---|
| [[Everyday Cooking]] | Meal planning, shopping, Cooking Mode, timers, scaling and recipe cards |
| [[Nutrition]] | Basic and Advanced Nutrition, USDA provenance and honest estimates |
| [[Personalization and Data]] | Themes, ratings, storage locations, backups and privacy |

### Intelligence

| Page | What you'll find |
|---|---|
| [[SHISO]] | Chat, Create, conversation storage and the companion trust boundary |
| [[Kitchen Intelligence]] | AI Studio, providers, credentials, capability checks and costs |

### Help and project

| Page | What you'll find |
|---|---|
| [[FAQ]] | Short answers to the questions people ask most |
| [[Troubleshooting]] | Vault, import, AI, voice and build problems |
| [[Roadmap]] | What is published, what is on `main`, and what is only planned |
| [[Developers]] | Architecture, commands, testing, contributing and security |

## About this Wiki

This Wiki is the friendly, public-facing guide to The Kitchen Codex. The
repository's [`docs/`](https://github.com/kryptek2000/The-Kitchen-Codex/tree/main/docs)
folder holds the detailed engineering and architecture documentation.

When the two seem to disagree on an engineering detail, the repository
documentation and the source are authoritative. The Wiki aims to be accurate,
not to announce releases.

---

<p align="center"><strong>New here?</strong> Start with [[Getting Started]].</p>
