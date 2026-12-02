# Nutrition

> ⚠️ **Nutrition information in The Kitchen Codex is informational only. It is
> not medical advice.** Do not use it to diagnose, treat or manage a health
> condition. Consult a qualified professional for advice about your health.

Nutrition is a supporting feature, not the point of the product. The goal is a
useful, honest picture of what is in a recipe — and a clear account of how
complete that picture is.

## Basic Nutrition

Basic Nutrition is the everyday, deterministic path.

- It runs **locally** against a **pinned USDA FoodData Central catalog**.
- It uses **no AI** and makes **no AI provider calls**.
- It matches ingredients, resolves supported portions and quantities, then
  calculates from authenticated data.
- Coverage is explicit: **resolved**, **qualitative** and **unresolved** lines
  remain distinguishable.
- A partial subtotal is **never presented as a complete recipe total**.
- Values can be shown for the whole recipe and per serving.
- Nutrition scales with servings where the underlying measurements allow it.
- Provenance and confidence travel with the result.

<p align="center">
  <img src="https://raw.githubusercontent.com/kryptek2000/The-Kitchen-Codex/main/public/images/screenshots/basic-nutrition.png" alt="Deterministic Basic Nutrition results" width="860">
</p>

<p align="center"><em>Basic Nutrition from the pinned local USDA catalog. No AI or paid request is depicted.</em></p>

### What "coverage" means

A recipe is not a lab sample. Some ingredient lines resolve cleanly to a food and
a portion; others are qualitative ("a handful of herbs") or simply not in the
catalog. The app keeps those categories visible instead of quietly treating
every line as complete.

That is why a recipe can show useful nutrition while still saying that some
lines are unresolved. The number is a partial estimate, and it is labelled that
way.

## Advanced Nutrition

> **Availability:** Advanced Nutrition is a development capability on current
> `main`. It is **not** part of the published v0.9.0 release.

Advanced Nutrition is for the harder cases: ambiguous ingredient names,
preparation differences, source portions, weights and unresolved matches. It
adds a review and edit workspace on top of the deterministic foundation.

The workflow is deliberately staged:

1. **Generate Nutrition** — explicit, deterministic, local and AI-free. It
   loads the authenticated USDA catalog, matches what it can and discloses
   coverage.
2. **Analyze with SHISO** — explicit and Advanced-only. AI helps interpret
   difficult wording and proposes candidate matches. It is never automatic on
   Generate or on opening a saved report.
3. **Review** — verified USDA selections, source-backed contributions, labelled
   estimates, unresolved lines and proposed changes remain visible.
4. **Apply / Save** — explicit user approval through the trusted Vault path.

### Evidence hierarchy

Advanced Nutrition prefers evidence in this order:

1. Authenticated, appropriate USDA data.
2. Verified external nutritional evidence.
3. A clearly labelled reasoned estimate with assumptions and uncertainty.
4. Unresolved, when no defensible evidence or estimate exists.

An AI estimate is **not** authenticated USDA data, and it is never presented as
though it were.

### Manual by default, with an optional standing grant

By default, the user reviews and authorizes nutrition changes through the
application controls.

A user may separately enable a **scoped, revocable standing nutrition
authorization** for eligible analyzed results. When enabled:

- It applies only to nutrition — not to unrelated recipe edits or image
  operations.
- It is bound to the active Vault and recipe identity.
- It requires a valid applied review.
- It remains subject to conflict, stale-state and unresolved-choice checks.
- Revoking it stops future automatic nutrition writes.
- A clear "do not save" instruction always wins.

This is the only standing write authorization in the nutrition path. It is
opt-in, narrow and reversible.

## Basic vs Advanced at a glance

| | Basic Nutrition | Advanced Nutrition |
|---|---|---|
| Deterministic USDA generation | Yes | Yes |
| Nutrition and macros card | Yes | Yes |
| Whole recipe and per serving | Yes | Yes |
| Partial/unknown coverage disclosure | Yes | Yes |
| Open the review/edit workspace | No | Yes |
| Change USDA matches, portions or weights | No | Yes |
| Apply/save a reviewed result | No | Yes |
| AI interpretation and estimates | No | Yes, explicitly |
| Availability | Published v0.9.0 | Current `main`, development |

## Entitlement, not just configuration

A configured AI key does not create product entitlement. Basic and Advanced are
product tiers, resolved by the server through the existing product-access
contract.

- **Basic** is the everyday tier.
- **Advanced** is planned as a paid tier. Production per-account entitlement,
  billing and identity are not part of the published release; the current
  deployment tier is testing-only.
- A Basic user can still view saved nutrition, including historical AI
  estimates, but the displayed provenance is never relabelled and saved data is
  never silently overwritten.

## Design commitments

- Nutrition is **advisory**, never medical advice.
- Basic calculation is **deterministic and AI-free**.
- AI may interpret; it does not own validation, calculation, provenance or
  persistence.
- Estimates stay **visibly distinct** from authenticated evidence.
- Nothing is written silently. The default is explicit Apply and Save.
- The app **does not fabricate** nutrition it cannot support.
- Provider charges are separate from The Kitchen Codex.

---

**Related:** [[Kitchen Intelligence]] · [[SHISO]] · [[Everyday Cooking]] ·
[[FAQ]]
