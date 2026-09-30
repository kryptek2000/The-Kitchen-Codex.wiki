# ❓ Frequently Asked Questions

## 🍳 What is The Kitchen Codex?

The Kitchen Codex is a local-first recipe, cooking, meal-planning, and nutrition
workspace built around your personal Recipe Vault. It helps you collect recipes,
organize them, plan meals, build shopping lists, and cook — while keeping your
recipes under your own control.

Start with [[Home]] for an overview, or [[Getting Started]] to get going.

## 🧩 Is The Kitchen Codex only for Obsidian?

**No.** It is a standalone product.

Obsidian-compatible recipe storage may be one way users work with their Vault,
but the product is not intended to require Obsidian.

The recipe format is ordinary portable text, which is convenient because tools
like Obsidian can also read it — but that's a compatibility benefit, not a
dependency. See [[The Kitchen Codex Vault]].

## 📦 What is a Recipe Vault?

A Recipe Vault is the collection of recipes and related cooking data that The
Kitchen Codex works with — in practice, a folder on your own machine holding
your recipe files.

| | |
|---|---|
| **Local-first** | It lives on your machine, in your storage. |
| **Portable** | Plain text files you can read and reorganize anywhere. |
| **User-controlled** | You decide what goes in, what comes out, and what's shared. |

Full explanation on [[The Kitchen Codex Vault]].

## 🌐 Can I import recipes from websites?

**Yes.** The Kitchen Codex can import recipes from the web, and you can also
create recipes manually.

Two honest caveats about importing:

- **Extraction quality varies by site.** Well-structured recipe pages work best;
  some sites make it harder to pull ingredients and steps apart cleanly.
- **The Kitchen Codex does not guess.** If a source page doesn't state the
  servings, cook time, or an ingredient amount, the imported recipe won't invent
  one.

Imported recipes are yours to review and edit before you rely on them.

## 🤖 Does The Kitchen Codex use AI?

**Yes, for optional assistance where supported.** You can use the core recipe
features without it.

The division of responsibility matters more than the presence of AI:

- **AI assists interpretation** — it helps read and understand difficult or
  ambiguous recipe wording.
- **Deterministic systems retain authority** over nutrition validation and
  calculation. They decide whether a result is acceptable, what the arithmetic
  is, where the data came from, and what may be written to your Vault.
- **You remain in control** — nothing is silently saved or changed on your
  behalf.

See [[Nutrition]] for the details.

## 🚫 Does AI invent my nutrition data?

**No — and it is built so it can't pass an estimate off as a fact.**

When AI helps interpret a recipe, its output is an *input* to a deterministic
process, not the final authority. Validation, authenticated nutrition data, the
calculations, the provenance, and the persistence rules all stay with
deterministic, verifiable systems.

An AI-generated estimate is **not** the same thing as authenticated USDA data,
and it is never presented as though it were. Estimates and AI-assisted
interpretations remain **visibly distinct** from authoritative evidence, so you
can always tell which is which.

## ⚕️ Is nutrition information medical advice?

**No.** Nutrition information in The Kitchen Codex is informational only and is
not medical advice.

It shouldn't be used to diagnose, treat, or manage a health condition. Please
consult a qualified professional for advice about your health.

## 🔐 Does The Kitchen Codex own my recipes?

The Kitchen Codex is designed around user-controlled, portable recipe data.

Your recipes are stored as ordinary text files in a folder you control, and
you're welcome to export them and use them with other tools.

> Beyond that, the repository's own license and policy documents are the
> authoritative statements about terms — see the
> [main repository](https://github.com/kryptek2000/The-Kitchen-Codex) for those.

## 🚧 Is The Kitchen Codex finished?

The project is actively developed and the Wiki will evolve with it.

Some core workflows are solid and usable today. Other areas — most notably
[[Nutrition|AI Advanced Nutrition]] — are still in development. The [[Roadmap]]
page gives a broad, non-binding view of where things are headed, and we'd rather
tell you what's real now than promise dates we might miss.

## ❓ Something not covered here?

The [main repository](https://github.com/kryptek2000/The-Kitchen-Codex) holds
the detailed engineering documentation, and is the source of truth for how the
system actually behaves. This Wiki is the approachable guide for using the
product.

---

*← [[Home]] · [[Getting Started]] · [[The Kitchen Codex Vault]] · [[Nutrition]] · [[Roadmap]]*
