# Personalization and Data

The Kitchen Codex is designed to feel personal without taking ownership of your
recipes. This page covers appearance, personal metadata, where data lives and
how to keep it safe.

> **Availability:** This page describes current `main`. Published v0.9.0
> predates the Signature Edition typography, The Blood Moon theme, and canonical
> Markdown persistence for favorites and ratings.

## Themes

The app ships with four editorial themes. **The Blood Moon** was added after
published v0.9.0; v0.9.0 includes the first three.

| Theme | Character |
|---|---|
| **Obsidian Dark** | Deep charcoal, warm amber highlights, low-glare cooking |
| **Warm Parchment** | Cream paper, terracotta accents, cookbook warmth |
| **Nordic Sage** | Scandinavian pine and herb mint, calm and clean |
| **The Blood Moon** | Oxblood, ember and warm ivory, dramatic and warm |

Themes change the application surfaces, not the recipe files.

Current development builds use the Signature Edition typography system:
**Fraunces** for editorial display and **Plus Jakarta Sans** for interface text.
Published v0.9.0 predates the full Signature Edition rollout.

## Personal metadata

Some things are personal even when the recipe is shared.

| Data | Where it lives | Notes |
|---|---|---|
| **Favorite** | Recipe frontmatter (`isFavorite`) | Read support for legacy aliases; writes normalize to the canonical field. |
| **Rating** | Recipe frontmatter | Personal 1–5 rating. Never a community average. Current `main`. |
| **Notes** | Recipe note body | Your own cooking notes and changes. |
| **Meal plan** | `Meal Plan.md` in the Vault | Travels with the collection. |
| **Shopping list** | `Shopping List.md` in the Vault | Travels with the collection. |

Because favorites and ratings are stored with the recipe, they survive a reload
and remain readable if you open the Markdown elsewhere.

## Where data lives

| Data | Location | Scope |
|---|---|---|
| **Recipes** | Your Recipe Vault folder | Local files you control |
| **Recipe images** | The Vault's `Assets/` folder | Local files |
| **Meal plan and shopping list** | The Vault | Local files |
| **SHISO conversations** | Device-local application settings | Not in the Vault; bounded and device-specific |
| **Theme and UI preferences** | Device-local application settings | Not in the Vault |
| **Session provider keys** | Server memory for the active session | Expire and can be revoked |
| **Desktop provider keys** | Encrypted desktop credential store | AES-256-GCM with an Electron-protected key |
| **ChatGPT plan tokens** | Encrypted Electron `safeStorage` envelope | Native only; never in the renderer or Vault |

There is no Kitchen Codex account and no Kitchen Codex cloud synchronization in
the current product. The local server binds to loopback in the native app.

## Backup and portability

The simplest backup is a copy of the Vault folder.

- Recipes are Markdown with YAML frontmatter.
- Images are ordinary files under `Assets/`.
- Meal plans and shopping lists are Markdown.
- No database export is required to keep your recipes.

You can move the folder, open it in another editor, or connect it to a different
installation. If you use a third-party sync service on that folder, its conflict
behavior is outside The Kitchen Codex.

## Privacy boundaries

- **Local-first:** recipes live in a folder you choose.
- **No account:** local recipe management does not require sign-in.
- **AI is opt-in:** only configured providers receive AI requests.
- **Keys stay out of the UI and Vault:** session keys live in server memory;
  desktop keys use protected storage.
- **Conversations are separate:** SHISO history is device-local, not written
  into recipe notes.
- **Web import is explicit:** you supply the URL or text; the server fetches it
  with SSRF protections.
- **No cloud sync:** the product does not currently synchronize Vaults between
  devices.

> AI providers process the requests you send under their own terms and privacy
> policies. The Kitchen Codex cannot make a third-party provider's handling
> local.

## Obsidian compatibility

Obsidian is optional. The Vault format is portable Markdown and YAML, so an
existing Obsidian recipe folder can be connected without migration. You can keep
editing the same files in Obsidian, subject to the usual rule: avoid editing the
same recipe in two places at once.

An experimental desktop-only Obsidian plugin shell exists in the repository for
development. It is not a public plugin release and is not required for
compatibility.

## Known limits

- External file changes made while the app is running are not detected
  automatically.
- The app does not claim cross-process conflict resolution.
- Browser folder access requires a Chromium-based browser.
- Read-only imported folders are session-only; re-import to refresh them.
- Cloud sync, mobile apps and hosted accounts are not part of the current
  product.

## Security

For vulnerability reporting, use the private advisory flow in
[`SECURITY.md`](https://github.com/kryptek2000/The-Kitchen-Codex/blob/main/SECURITY.md).
Do not post credentials, private recipes or Vault contents in a public issue.

---

**Related:** [[The Kitchen Codex Vault]] · [[Kitchen Intelligence]] ·
[[Troubleshooting]] · [[FAQ]]
