# 🧮 Nutrition

> ⚠️ **Nutrition information in The Kitchen Codex is informational only. It is
> not medical advice.** Do not use it to diagnose, treat, or manage a health
> condition, and consult a qualified professional for advice about your health.

Nutrition is a supporting feature, not the point of the product. The goal is to
give you a useful, honest picture of what's in a recipe — and to be clear about
how confident that picture is.

## 📊 Basic Nutrition

The standard nutrition experience is built on a **deterministic foundation**.
When the ingredients in a recipe can be resolved against a curated local food
reference, whole-recipe nutrition is calculated directly from that data.

| This means Basic Nutrition… | |
|---|---|
| **Uses nutrition already in your recipes** | Where you or an import provided it. |
| **Calculates** | From resolved ingredient data when it can, so the arithmetic is reproducible rather than guessed. |
| **Carries provenance and confidence** | So results can be traced back to where the numbers came from. |
| **Scales with your portions** | Adjust servings and the nutrition figures adjust with them. |

When the data isn't fully resolvable, results are clearly marked as less certain
rather than presented with false confidence.

## 🤖 AI Advanced Nutrition

> **AI Advanced Nutrition is an advanced feature under active development.** It
> is not part of the current release.

The idea is straightforward: some recipe wording is genuinely hard to read.
"1 cup chopped nuts," a vague "handful of greens," or an ingredient named three
ways in one recipe can defeat a purely mechanical reading. AI can help make
sense of that language so the deterministic machinery has something usable to
work with.

### The governing principle

> ### AI interprets. Deterministic systems decide. You stay in control.

AI is used to help *interpret difficult recipe wording* — nothing more. The
following stay firmly in the hands of deterministic, verifiable systems:

| Deterministic systems remain responsible for… | |
|---|---|
| ✅ **Validation** | Whether a result is acceptable at all |
| ✅ **Authenticated USDA identity and data** | Matching ingredients to authoritative, authenticated nutrition data |
| ✅ **Calculations** | The arithmetic itself |
| ✅ **Provenance** | Where every value came from |
| ✅ **Persistence rules** | What may be written to your Vault, and when |

An AI-assisted interpretation is an *input to* that process. It is never the
authority for the number that ends up on your screen.

### Estimates are always labelled

Estimates and AI-assisted interpretations are **visibly distinct** from
authoritative evidence. You should always be able to tell which is which.

An AI estimate is **not** the same thing as authenticated USDA data, and it is
never presented as though it were. Where a value's confidence is lower, the app
says so rather than dressing up a guess as a measurement.

## ✅ Design commitments

- Nutrition is **advisory**, never medical advice.
- The **user remains in control** of their nutrition data.
- **Nothing is silently written** to your Vault.
- **Provenance is preserved** so you can tell where a value came from.
- The app **does not fabricate** nutrition it cannot support.

---

*← [[Home]] · [[Getting Started]] · [[The Kitchen Codex Vault]] · [[Roadmap]] · [[FAQ]]*
