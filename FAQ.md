# Frequently Asked Questions

Short answers to the questions people ask most. Follow the links for the full
story.

## Getting started

### What is The Kitchen Codex?

A standalone, local-first recipe vault and cooking workspace. It helps you keep
recipes in **My Recipe Vault**, plan the week, build shopping lists, cook with a
focused Cooking Mode, understand nutrition, and work with **SHISO**, an optional
AI companion.

Start with [[Getting Started]].

### Do I need Obsidian?

**No.** The Kitchen Codex is a standalone product. It uses portable Markdown and
YAML, so an existing Obsidian recipe folder can be connected without migration,
but Obsidian is not required. See [[The Kitchen Codex Vault]].

### Is there a public installer or mobile app?

**Not yet.** The published release is **v0.9.0**. Native Linux development
builds are produced from source and owner-accepted, but no public desktop
installer or download is currently offered. Windows, macOS, mobile and hosted
distributions are not currently offered.

### Is The Kitchen Codex free?

The source code is MIT-licensed. AI provider usage is separate and may cost
money; the project does not provide unlimited or free AI usage. See
[[Kitchen Intelligence]].

### Does it work offline?

Core recipe management, Meal Planner, Shopping List, Cooking Mode and Basic
Nutrition work locally. Web import, AI features and licensed image search need a
network and, for AI, a configured provider.

## Vault and data

### Where are my recipes stored?

In a folder you choose, as Markdown files with YAML frontmatter. In the native
app, the managed Vault is:

```
<Documents>/The Kitchen Codex/My Recipe Vault
```

You can also connect an existing folder. See [[The Kitchen Codex Vault]].

### What happens when I save a starter recipe?

On current `main`, the Signature Nine starters are read-only templates. **Save
to My Vault** creates an editable personal copy. The original is not modified,
and saving the same starter again is detected rather than silently duplicating
or overwriting.

### Can I edit the Markdown directly?

Yes. The files are ordinary Markdown and YAML. The app does not detect external
edits made while it is running, so avoid editing the same recipe in two places
at once.

### Is there cloud sync?

No. Cloud synchronization is not part of the current product. You can place a
Vault in a third-party sync folder, but that service's conflict handling is
outside The Kitchen Codex.

### How do I back up my collection?

Copy the Vault folder. Recipes, images, the meal plan and the shopping list are
all ordinary files. No database export is required.

## SHISO and AI

### What is SHISO?

The intelligent culinary companion. **Chat with SHISO** helps with recipes,
cooking questions and nutrition review. **Create with SHISO** turns an idea into
an editable recipe draft. See [[SHISO]].

### Is SHISO in v0.9.0?

**No.** SHISO is on current `main` and in native development builds. Published
v0.9.0 predates it; v0.9.0 users may see the earlier Ask My Kitchen surface.

### Does AI write to my Vault automatically?

No, not by default. Recipe edits and image operations are explicit-Save
workflows. Advanced Nutrition has one deliberate exception: a user may
explicitly enable a scoped, revocable standing nutrition authorization. When
enabled, eligible analyzed nutrition can be applied and persisted through the
canonical write path without a separate per-result Apply or Save. Validation,
unresolved choices, conflicts, stale state, revocation and a "do not save"
instruction still constrain it.

In the current development build, Advanced Nutrition can operate on a shared
recipe working copy. Pending ingredient edits in that copy may be included in
the standing save. If you want to keep unrelated changes unsaved, disable
standing nutrition authorization and review the complete working recipe before
choosing Save. See [[Nutrition]].

### Does AI invent nutrition data?

No. Published v0.9.0 uses manual and legacy nutrition plus a curated-local
deterministic-first estimator, with an eligible AI-provider fallback when
coverage is insufficient. Current `main` adds pinned-USDA Basic Nutrition
(AI-free) and Advanced Nutrition review. In both cases, estimates are labelled
and machine output is not given fabricated authority; current `main`
additionally keeps authenticated USDA data distinct from AI estimates.

### Why is AI unavailable?

Common reasons:

- No provider credential is configured.
- The selected model is not verified for that task.
- The provider quota, rate limit or connection failed.
- The deployment protects AI endpoints with `AI_ENDPOINT_TOKEN`, and the
  browser client cannot attach the bearer token.
- A ChatGPT-plan connection is disconnected, expired, unentitled, or secure
  storage is unavailable.

See [[Troubleshooting]].

### Can I use my ChatGPT subscription?

On the native desktop app, an optional **Sign in with ChatGPT** connection is
available on current `main`. It is experimental, disabled by default, separate
from an OpenAI API key and subject to provider eligibility. It fails closed
rather than falling back to paid API usage. See [[Kitchen Intelligence]].

## Nutrition

### What is the difference between Basic and Advanced Nutrition?

On current `main`, **Basic** is deterministic, local and AI-free, built on a
pinned USDA catalog. **Advanced** adds a review/edit workspace for difficult
ingredient wording, portions and unresolved matches, with manual Apply/Save by
default or an explicitly enabled standing nutrition authorization. Published
v0.9.0 predates this split and uses the earlier manual/legacy and curated-local
estimator described above. Advanced is a development capability on current
`main`, not part of published v0.9.0. See [[Nutrition]].

### Is nutrition information medical advice?

**No.** It is informational only. Do not use it to diagnose, treat or manage a
health condition. Consult a qualified professional for health advice.

### Why does a recipe show partial nutrition?

On current `main`, Basic Nutrition keeps resolved, qualitative and unresolved
lines distinguishable and never presents a partial subtotal as a complete recipe
total. Published v0.9.0 does not have the same labelled partial-subtotal save
flow; see the release distinction in [[Nutrition]].

## Cooking and personalization

### Does Cooking Mode have timers?

Yes. Cooking Mode supports per-step timers and custom timers, and system
read-aloud is available in published v0.9.0 where the browser or operating system
provides a speech engine. Current `main` adds the optional native Heart voice,
which is experimental and disabled by default. See [[Everyday Cooking]].

### Are ratings community averages?

No. Ratings are personal, 1–5, stored with the recipe. The app does not fabricate
community ratings or aggregate opinions.

### Can I print a recipe?

Yes. Recipe Card Studio supports four card themes, PNG download, browser print
and Markdown download. See [[Everyday Cooking]].

### Can I change the theme?

Yes. The app includes Obsidian Dark, Warm Parchment, Nordic Sage and The Blood
Moon. See [[Personalization and Data]].

## Project and help

### Is v1.0.0 released?

**No.** **The Kitchen Codex v1.0.0 — Signature Edition** is the planned next
flagship release objective. It is not released, and no date is announced. See
[[Roadmap]].

### How do I report a bug?

Use the repository's issue tracker with the bug report template. Include the
version or build commit, operating system, runtime, reproduction steps and
sanitized logs. Never include API keys, private recipes or Vault contents.

### How do I report a security issue?

Do **not** open a public issue. Use the private advisory flow:

<https://github.com/kryptek2000/The-Kitchen-Codex/security/advisories/new>

### How can I contribute?

Start with the repository's
[`CONTRIBUTING.md`](https://github.com/kryptek2000/The-Kitchen-Codex/blob/main/CONTRIBUTING.md)
and [[Developers]].

---

**Still stuck?** See [[Troubleshooting]].
