# Everyday Cooking

The Kitchen Codex is built around the daily rhythm of cooking: find something,
plan it, shop for it, cook it, and remember what worked.

> **Availability:** The core planning, shopping, Cooking Mode, scaling, system
> read-aloud and Recipe Card Studio workflows are part of the published v0.9.0
> release. Heart voice and personal ratings are current `main` features and are
> marked below.

## Meal Planner

The Meal Planner organizes a **seven-day week** with **breakfast, lunch and
dinner** slots.

- Choose a recipe for any slot from your Vault.
- See the week at a glance, including how many meals are planned.
- Remove or replace a slot without changing the recipe itself.
- Generate a shopping list from the planned week.

The plan is stored with the Vault (`Meal Plan.md`), so it travels with your
recipes rather than living in a separate service.

## Shopping List

The Shopping List turns planned meals into a grocery list.

Default categories:

- Produce & Fresh Herbs
- Meat & Seafood
- Dairy & Eggs
- Pantry & Grains
- Spices & Baking
- Other

You can check items off, add custom items and copy the list as an Obsidian
Markdown checklist. The list reflects the meals currently scheduled on the
weekly plan; it is not a separate recipe database.

> If the shopping list looks empty, check that meals are scheduled in the Meal
> Planner. Ingredients come from the plan.

## Cooking Mode

Cooking Mode is the kitchen surface: large type, one step at a time, and the
controls you need without the rest of the app in the way.

- Step-by-step instructions with a clear current step.
- Per-step timers, plus custom timers.
- Completed-step tracking and a finished-state presentation.
- Keyboard navigation and screen-reader announcements.
- Serving context carried from the recipe detail.

### Read-aloud

Cooking Mode can read steps aloud with the system voice where the browser or
operating system exposes a speech engine. Current `main` adds an optional
experimental **Heart** voice:

- **Heart** uses a local native model cache and is disabled by default.
- If Heart is unavailable, the app can fall back to system speech where
  available. It does not download a model silently.

Heart is not part of published v0.9.0. See
[Voice provenance](https://github.com/kryptek2000/The-Kitchen-Codex/blob/main/docs/VOICE_PROVENANCE.md)
for the model, license and integrity details.

## Scaling

The serving scaler adjusts a recipe up or down from its base servings.

- Ingredient amounts are scaled deterministically.
- Nutrition figures follow the same serving-scaled contract where nutrition is
  available.
- The recipe's underlying measurements are preserved; scaling is a view, not a
  silent rewrite of the source note.

## Favorites and ratings

- **Favorites** keep the recipes you return to close at hand and are stored with
  the recipe.
- **Ratings** are personal, 1–5, and are written to the recipe's metadata.
- Ratings are **never presented as a community average**. The app does not
  fabricate aggregate opinions.
- Ratings are a current `main` feature; they are not part of published v0.9.0.

## Recipe Card Studio

Recipe Card Studio composes a printable card from a recipe.

- Four card themes: **Classic**, **Modern**, **Obsidian** and **Kraft**.
- Adjust servings for the card.
- Download as **PNG**.
- Print from the browser.
- Download the recipe as Markdown.

The card is a presentation layer over the recipe. It does not create a second
copy of the recipe data.

## Keep the collection healthy

**Vault Intelligence** helps with incomplete or damaged recipe records:

- Detect missing or broken local images.
- Analyze ingredient and instruction text to recover missing timings or
  servings where there is real evidence.
- Offer explicit recovery actions; it does not silently rewrite the Vault.
- Generated replacement images are a separate, explicit workflow.
- The old broken image file is not deleted by the repair.

Recovery is a suggestion workflow. You review what will change before it is
saved.

## Dataview-style table

The Vault also offers a table view for scanning recipes by metadata. It is a
different presentation of the same collection, not a separate database.

---

**Related:** [[The Kitchen Codex Vault]] · [[Nutrition]] · [[SHISO]] ·
[[Personalization and Data]]
