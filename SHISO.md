# SHISO

<p align="center">
  <img src="https://raw.githubusercontent.com/kryptek2000/The-Kitchen-Codex/main/public/images/shiso-official-portrait.png" alt="SHISO" width="240">
</p>

**SHISO** is the intelligent culinary companion built into The Kitchen Codex.
One companion, different ways to begin.

> **Availability:** SHISO is on current `main` and in native development
> builds. It is **not** part of the published v0.9.0 release. v0.9.0 users may
> see the earlier **Ask My Kitchen** surface instead.

## Two surfaces, one companion

| Surface | What it is for |
|---|---|
| **Chat with SHISO** | Questions about your recipes, cooking guidance, vault search, nutrition review and image workflows. |
| **Create with SHISO** | Turning a dish idea into an editable recipe draft. |

They are separate on purpose. Conversation, recipe creation, Vault state and
nutrition review have different authorization and persistence rules.

<p align="center">
  <img src="https://raw.githubusercontent.com/kryptek2000/The-Kitchen-Codex/main/public/images/screenshots/shiso-chat.png" alt="SHISO Chat workspace in its empty state" width="820">
</p>

<p align="center"><em>SHISO Chat in its empty state. No live AI exchange is depicted. Nutrition persistence is manual by default; if you enable the scoped standing nutrition authorization, eligible analyzed nutrition can be applied and saved without a separate per-result Apply or Save, and pending edits in a shared working copy may be included.</em></p>

## What Chat can help with

SHISO is connected to application-owned tools, not to an unrestricted copy of
your filesystem. Depending on the conversation and the configured provider, it
can:

- **Find recipes in your Vault** by title, ingredient, category or metadata.
- **Open and discuss a recipe** you select, including ingredients, steps and
  timing.
- **Review nutrition** using the authenticated USDA catalog and the Advanced
  Nutrition review workflow.
- **Investigate difficult ingredient lines** — ambiguous amounts, preparation
  wording or unresolved matches.
- **Inventory recipe images** and identify missing or broken ones.
- **Generate a recipe image** when you explicitly request it and confirm the
  provider/pricing step.
- **Edit a working recipe** and save it only when you explicitly authorize the
  save.

SHISO can explain, compare, suggest and propose. It cannot make a recipe exist
in your Vault by asserting that it does.

## What Create can help with

Create turns an idea into a **Generated Draft**: title, description, servings,
ingredients and steps. The draft is editable before it becomes a recipe.

- The result is an **unsaved draft** until you choose Save.
- A generated draft does not silently become part of My Recipe Vault.
- Image generation is a separate, explicit step after the recipe exists.
- Verified-free generation is single-attempt and terminal; a failure does not
  silently switch to a paid provider or model.

## The trust boundary

SHISO is designed so that fluent language never becomes authority over facts.

| SHISO can… | Application code owns… |
|---|---|
| Interpret intent, ask clarifying questions, propose options | Recipe identity and candidate membership |
| Explain a recipe or nutrition result | Deterministic calculation and USDA identity |
| Suggest an ingredient correction or portion | Validation and provenance |
| Request an image operation | Image authorization, pricing disclosure and save |
| Draft a recipe | The canonical schema and the save path |
| Recommend what to cook | Which recipes actually exist in your Vault |

This is the product's core rule:

> **SHISO interprets. Deterministic systems decide. You stay in control.**

## Saving and authorization

Recipe edits and image operations are **explicit-Save workflows**. SHISO cannot
write a recipe or image to your Vault merely because a sentence sounds like
approval.

Nutrition has one deliberate exception:

- By default, Advanced Nutrition results are reviewed and applied manually.
- A user may explicitly enable **Allow SHISO to manage and save nutrition
  automatically** — a scoped, revocable standing nutrition authorization.
- When enabled, eligible analyzed nutrition can be **applied and persisted
  through the canonical write path without a separate per-result Apply or
  Save**.
- The grant is scoped to the **active recipe and Vault**.
- Validation, unresolved ingredient choices, conflicts, stale state, revocation
  and an explicit "do not save" instruction remain authoritative constraints.
- Revoking it prevents future authorized operations under the implemented
  lifecycle.
- It is a nutrition authorization, not a general recipe-edit authorization.
  Image operations keep their own authorization requirements.
- It is **not** unrestricted AI access to user data. It is a narrow persistence
  grant for eligible nutrition results.

**Shared working copy:** In the current development build, Advanced Nutrition can
operate on a shared recipe working copy. If that copy contains pending ingredient
edits, those edits may be included in the standing save. If you want to keep
unrelated changes unsaved, disable standing nutrition authorization and review
the complete working recipe before choosing Save. A manual save can still
include other pending changes.

See [[Nutrition]] for the full Basic and Advanced distinction.

## Conversations and privacy

SHISO conversations are **device-local**:

- Stored through the application's local settings adapter, not in your Recipe
  Vault.
- Bounded in size, with oldest messages dropped when the limit is reached.
- Indexed by a metadata-only history rail so you can rename or delete
  conversations.
- Not synchronized to a Kitchen Codex cloud service. There is no such service.

SHISO's Vault capability receives application-owned recipe snapshots. It does
not open directories, read files directly, write files, or expose raw Markdown
and frontmatter to the model.

Provider requests are still provider requests. The configured AI provider
processes the conversation and the context needed for the request under its own
terms and privacy policy. The Kitchen Codex does not control that provider.

## What SHISO does not do

- It does not invent recipes and present them as vault entries.
- It does not turn an AI estimate into authenticated USDA data.
- It does not overwrite a recipe or image without explicit save authorization,
  and it does not change nutrition except through manual Apply/Save or an
  explicitly enabled standing nutrition grant.
- It does not fabricate community ratings or aggregate opinions.
- It does not make paid image calls without the required confirmation.
- It does not replace the deterministic recipe, planning or nutrition
  authorities.

## Provider dependency

SHISO needs a configured AI provider. The exact providers and models available
depend on the deployment and AI Studio configuration.

- **Native ChatGPT plan** — optional, experimental, disabled by default. A
  disconnected, expired or unentitled account fails closed with a reconnect
  state; it does not fall back to a paid API provider.
- **API providers** — configured in AI Studio with the appropriate credential
  and model capability.
- **No provider** — SHISO is unavailable. Core recipe management still works.

See [[Kitchen Intelligence]] for provider setup, credentials and costs.

---

**Related:** [[Kitchen Intelligence]] · [[Nutrition]] ·
[[Everyday Cooking]] · [[FAQ]]
