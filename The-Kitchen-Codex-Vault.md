# The Kitchen Codex Vault

## What is a Recipe Vault?

A **Recipe Vault** is the folder of recipes and related cooking data that The
Kitchen Codex works with.

That is the whole idea in one sentence: the app is a workspace *around* your
recipes, not a box they are trapped in.

Concretely, a Vault is a folder on your own computer containing Markdown recipe
notes. Each recipe has a small YAML header and the recipe itself —
ingredients, steps, times, servings, tags and notes. Images live alongside the
notes in an `Assets/` folder.

> You will see **"My Recipe Vault"** in the app and **"Recipe Vault"** in the
> documentation. They refer to the same personal collection.

<p align="center">
  <img src="https://raw.githubusercontent.com/kryptek2000/The-Kitchen-Codex/main/public/images/screenshots/recipe-detail.png" alt="Recipe detail for a saved personal copy of Artisan Sourdough Boule" width="860">
</p>

<p align="center"><em>A saved personal copy of a Signature Nine recipe. Starter originals remain read-only.</em></p>

## What lives in a Vault

| Item | Purpose |
|---|---|
| **Recipe notes** | Markdown files with YAML frontmatter: title, servings, times, tags, ingredients, instructions and personal metadata. |
| **`Assets/`** | Recipe images and generated images saved with the recipes. |
| **`Meal Plan.md`** | The weekly plan, when the Vault is used with Meal Planner. |
| **`Shopping List.md`** | The grocery list, when the Vault is used with Shopping List. |
| **`.kitchen-codex/initialization.json`** | Native-app marker recording that the managed Vault was initialized. It is not recipe content. |

The exact schema is owned by the application and documented in the repository.
The important user-facing property is that the files remain ordinary Markdown
and YAML — readable, editable and movable with other tools.

## Three kinds of recipe source

The app distinguishes where a recipe came from because the rules for changing it
are different.

| Source | What it means | Can I edit it? |
|---|---|---|
| **Starter** | The built-in Signature Nine collection. | No. Save a personal copy first. |
| **Personal** | A connected writable Vault, including the managed desktop Vault. | Yes. Saves are written through the canonical Vault path. |
| **Imported** | A folder loaded as a read-only session import. | No. Nothing is written; connect a writable Vault to save. |

### Starter recipes are templates, not your files

On current `main`, the Signature Nine are available immediately, before any
Vault is connected. Published v0.9.0 predates the Signature Nine collection.
They are deliberately read-only:

- **Save to My Vault** creates an editable personal copy.
- The original starter recipe is never modified.
- Saving the same starter again is detected rather than silently creating
  duplicates or overwriting a customized copy.
- On the native app's first save, the managed Vault is created and the nine
  starter recipes are seeded there once. Existing Vaults are never seeded or
  migrated automatically.

### Imported folders are read-only

Dropping a folder or choosing files creates an in-memory, read-only collection.
The app reads recipes, notes, `Meal Plan.md` and `Shopping List.md`, but writes
nothing to that folder. This is useful for inspecting a collection or working
from a backup without risking the original.

## How to connect a Vault

### Native desktop app

- **Managed Vault** — created on first save at
  `<Documents>/The Kitchen Codex/My Recipe Vault`.
- **Existing Vault** — choose **Connect Vault → Live Directory Sync → Choose
  Local Obsidian Vault Folder** and select the folder. The native folder picker
  is bridged to the same renderer adapter used by the browser workflow.

The desktop shell uses a descriptor-relative native filesystem helper. Every
operation is anchored to the accepted Vault root; the renderer has no direct
Node, filesystem or child-process access.

### Browser

- **Writable folder** — in a supported Chromium browser, choose **Connect Vault
  → Live Directory Sync → Choose Local Obsidian Vault Folder**. The File System
  Access API grants read/write access to that folder.
- **Read-only import** — drop a folder or choose files. Nothing is written.

Browser folder access is a Chromium feature. Firefox and Safari users can still
use the read-only import path, but durable saving requires a supported browser
or the native app.

## Obsidian is optional

The Kitchen Codex is a **standalone product**. It is not an Obsidian plugin and
does not require Obsidian.

The compatibility is real but simple: the app reads and writes portable
Markdown and YAML, the same kind of notes Obsidian works with. If you already
keep recipes in an Obsidian vault, that folder can be connected as a Recipe
Vault and the same files remain available in Obsidian.

> Compatibility is a benefit, not a dependency. You do not need an Obsidian
> install, an Obsidian account, or a specific folder structure to use The
> Kitchen Codex.

An experimental, desktop-only Obsidian plugin shell exists in the repository for
development. It is not a public plugin release and is not required for the
compatibility described above.

## Portability and backups

Because a Vault is a folder of ordinary files:

- **Back up** by copying the folder with your normal backup tool.
- **Move** it by moving the folder and reconnecting it.
- **Inspect** it with any text editor.
- **Leave** without exporting from a proprietary database — the recipes are
  already yours.

Recipe Card Studio can also export a recipe card as PNG, print output or
Markdown, and individual recipes can be downloaded as Markdown.

> **Cloud synchronization is not part of the current product.** If you place a
> Vault inside a third-party sync folder, that service's behavior and conflict
> handling are outside The Kitchen Codex.

## Known boundaries

The app is honest about what it does not guarantee:

- Changes made to files **outside the app** while it is running are not detected
  automatically.
- The app does not claim cross-process or cross-tab conflict resolution for
  simultaneous external edits.
- Browser File System Access collision protection covers concurrent operations
  within the active application realm, not universal filesystem atomicity.
- A read-only imported folder cannot be rescanned from disk; re-import it to
  pick up changes.

These are deliberate boundaries, not hidden behavior. When in doubt, make a
backup before editing the same Vault in two places at once.

---

**Related:** [[Getting Started]] · [[Personalization and Data]] ·
[[Nutrition]] · [[Troubleshooting]]
