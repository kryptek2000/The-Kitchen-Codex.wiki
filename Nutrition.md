# Nutrition

> ⚠️ **Nutrition information in The Kitchen Codex is informational only. It is
> not medical advice.** Do not use it to diagnose, treat or manage a health
> condition. Consult a qualified professional for advice about your health.

Nutrition is a supporting feature, not the point of the product. The goal is a
useful, honest picture of what is in a recipe — and a clear account of how
complete that picture is.

> **Release boundary:** Published **v0.9.0** uses manual and legacy nutrition
> plus a **curated-local deterministic-first estimator**, with an eligible AI
> provider as fallback when deterministic coverage is insufficient. The pinned
> USDA FoodData Central catalog, the AI-free **Basic Nutrition** card, labelled
> partial subtotals and **Advanced Nutrition** are current `main` development
> functionality, not v0.9.0.

## Published v0.9.0

The published release is built around three behaviours.

### Manual and legacy nutrition

- Nutrition already stored in recipe frontmatter remains **readable, editable,
  scalable and round-trip safe**.
- Manual edits are recorded as user-defined values rather than silently
  relabelled as machine output.
- Legacy values with no provenance remain readable; the app does not invent a
  source for them.
- The v0.9.0 safety repair explicitly preserves existing manual and legacy
  nutrition.

### Curated-local deterministic-first estimation

The v0.9.0 **Estimate Nutrition (AI)** action is deterministic-first:

1. It tries the **curated local food reference**.
2. If every measurable, non-qualitative ingredient resolves, it returns a
   whole-recipe deterministic result with provenance and confidence metadata.
3. Only when deterministic coverage is insufficient does it try an **eligible
   configured AI provider** for a structured estimate.
4. If that provider path fails, it falls back to the offline algorithmic
   estimator.

The label on the button does not change the order: the local deterministic
result is preferred before any provider call.

### The v0.9.0 safety repair

- Fabricated algorithmic nutrition authority was removed.
- **Automatic application or saving of untrusted machine nutrition is
  disabled.**
- Eligible deterministic results can still be reviewed and saved to recipe
  Markdown; manually entered values remain editable.
- Existing nutrition is not silently overwritten or relabelled.

> v0.9.0 does **not** include the pinned USDA FoodData Central Basic Nutrition
> workflow, the AI-free **Calculate Basic Nutrition** card, or the current
> labelled partial-subtotal save flow. Those are current `main` features.

## Current `main`: Basic Nutrition

Basic Nutrition is the current everyday, deterministic path.

- It runs **locally** against a **pinned USDA FoodData Central catalog**.
- It uses **no AI** and makes **no AI provider calls**.
- **Calculate Basic Nutrition** matches ingredients, resolves supported portions
  and quantities, then calculates from authenticated data.
- Coverage is explicit: resolved, qualitative and unresolved lines remain
  distinguishable.
- A partial subtotal is **never presented as a complete recipe total**.
- Values can be shown for the whole recipe and per serving, and scale with
  servings where the underlying measurements allow it.
- Provenance and confidence travel with the result.

<p align="center">
  <img src="https://raw.githubusercontent.com/kryptek2000/The-Kitchen-Codex/main/public/images/screenshots/basic-nutrition.png" alt="Current development Basic Nutrition results" width="860">
</p>

<p align="center"><em>Current development Basic Nutrition: deterministic, local, pinned-USDA calculation with labelled coverage. No AI or paid request is depicted. This is not the v0.9.0 nutrition workflow.</em></p>

### What "coverage" means

A recipe is not a lab sample. Some ingredient lines resolve cleanly to a food and
a portion; others are qualitative ("a handful of herbs") or simply not in the
catalog. The app keeps those categories visible instead of quietly treating
every line as complete.

That is why a recipe can show useful nutrition while still saying that some
lines are unresolved. The number is a partial estimate, and it is labelled that
way.

### Basic Nutrition save controls

Basic Nutrition never saves silently. The review panel offers one explicit
control, depending on coverage:

| Coverage | Control | What it means |
|---|---|---|
| Complete | **Save to Recipe Markdown** | Saves the deterministic whole-recipe result. |
| Partial | **Save labeled partial subtotal** | Saves the known subtotal with an explicit partial label; full recipe totals remain unknown. |

A saved partial subtotal stays labelled. Recalculate and review before saving
again.

## Current `main`: Advanced Nutrition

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
4. **Apply / Save** — manual by default, or covered by an explicitly enabled
   standing nutrition authorization as described below.

### Evidence hierarchy

Advanced Nutrition prefers evidence in this order:

1. Authenticated, appropriate USDA data.
2. Verified external nutritional evidence.
3. A clearly labelled reasoned estimate with assumptions and uncertainty.
4. Unresolved, when no defensible evidence or estimate exists.

An AI estimate is **not** authenticated USDA data, and it is never presented as
though it were.

### Manual by default, with an optional standing grant

By default, the user reviews an eligible result and chooses Apply and Save
through the application controls.

A user may explicitly enable **Allow SHISO to manage and save nutrition
automatically** — the scoped standing nutrition authorization. When enabled:

- Eligible analyzed nutrition can be **applied and persisted through the
  canonical write path without a separate per-result Apply or Save**.
- The authorization is scoped to the **active recipe and Vault**.
- Validation, unresolved ingredient choices, conflicts, stale state, revocation
  and an explicit "do not save" instruction remain authoritative constraints.
- Revoking the authorization prevents future authorized operations under the
  implemented lifecycle.
- It is a nutrition authorization, not a general recipe-edit authorization.
  Image operations keep their own authorization requirements.
- It is **not** unrestricted AI access to user data. It is a narrow persistence
  grant for eligible nutrition results.

This is the only standing write authorization in the nutrition path. It is
opt-in, scoped and reversible.

### Shared working copy and pending edits

In the current development build, Advanced Nutrition can operate on a shared
recipe working copy. If that copy contains pending ingredient edits, those edits
may be included in the standing save. This is current behavior, not a general
recipe-edit authorization.

If you want to keep unrelated changes unsaved, disable standing nutrition
authorization and review the complete working recipe before choosing Save. A
manual save can still include other pending changes.

## Basic vs Advanced on current `main`

| | Basic Nutrition | Advanced Nutrition |
|---|---|---|
| Pinned USDA deterministic generation | Yes | Yes |
| AI-free calculation | Yes | Deterministic stages are AI-free; AI is explicit |
| Nutrition and macros card | Yes | Yes |
| Whole recipe and per serving | Yes | Yes |
| Partial/unknown coverage disclosure | Yes | Yes |
| Open the review/edit workspace | No | Yes |
| Change USDA matches, portions or weights | No | Yes |
| Save a reviewed result | Explicit save | Manual Apply/Save, or standing authorization |
| AI interpretation and estimates | No | Yes, explicitly |
| Availability | Current `main` | Current `main`, development |

Published v0.9.0 predates this Basic/Advanced split. It uses the earlier
manual/legacy and curated-local estimator described above.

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
- Published v0.9.0 and current `main` nutrition are described separately, not
  blended into one release claim.
- Basic calculation on current `main` is **deterministic and AI-free**.
- AI may interpret; it does not own validation, calculation, provenance or
  persistence.
- Estimates stay **visibly distinct** from authenticated evidence.
- Saves are explicit by default. The scoped standing nutrition authorization is
  the only standing write exception.
- The app **does not fabricate** nutrition it cannot support.
- Provider charges are separate from The Kitchen Codex.

---

**Related:** [[Kitchen Intelligence]] · [[SHISO]] · [[Everyday Cooking]] ·
[[FAQ]]
