# Troubleshooting

Most problems fall into a few categories: Vault access, import quality, provider
configuration, or building from source. Start with the section that matches what
you see.

## Vault and folder access

### The folder picker is missing or the Vault will not connect

Browser folder access uses the File System Access API, which is a Chromium
feature.

- Use Chrome, Edge, Brave or Arc.
- Firefox and Safari can use the read-only folder import, but not writable
  folder access.
- Make sure you granted **read/write** access, not read-only access.
- Reconnect the Vault if the browser permission was reset.

The native Linux app uses its own folder picker and does not depend on the
browser API.

### My imported folder is read-only

That is intentional. Dropping a folder or choosing files creates a **read-only
session import**. Nothing is written to that folder.

To save recipes, connect a writable Vault folder first. See
[[The Kitchen Codex Vault]].

### I saved a starter recipe and cannot edit the original

Starter recipes are read-only templates. **Save to My Vault** creates a separate
personal copy. Edit the copy, not the starter.

### My changes are not appearing after I edited files outside the app

The app does not watch for external file changes while it is running. Reload or
reconnect the Vault so it reads the current files.

Avoid editing the same recipe in two apps at once. The app does not claim
cross-process conflict resolution.

### The shopping list is empty

The Shopping List is generated from meals scheduled in the Meal Planner. Add
meals to the weekly plan first.

## Importing recipes

### A website will not import

Some sites block automated access, sit behind a paywall, or render ingredients
in a way the extractor cannot read reliably.

Try the **Paste Recipe Text / HTML** route in the grabber. Paste the visible
recipe content and import that instead.

### The imported recipe is missing servings or cook time

The app does not fill gaps by guessing. If the source did not state the value,
the imported recipe leaves it blank. Add it yourself in the recipe editor.

### The imported recipe has the wrong ingredients or steps

Extraction quality varies by site. Review the result before saving, correct the
fields you can, and use the original page as the reference. A clean,
well-structured recipe page produces the best result.

## AI and providers

### AI features are unavailable

Check, in order:

1. **Provider configured** — AI Studio has a selected provider and model.
2. **Credential present** — a session key or desktop-stored key is available.
3. **Capability** — the model is verified for the task, not just for chat.
4. **Entitlement** — the feature tier allows the operation.
5. **Network and quota** — the provider is reachable and the account has credit.
6. **Deployment token** — a public deployment may require `AI_ENDPOINT_TOKEN`.

The app fails closed rather than silently switching to a different provider or
paying for a different model.

### A paid image generation was blocked

Paid or variable image generation requires an explicit confirmation. Pricing may
also be blocked if it changed from free to paid, or if the catalog price is stale
or unverified. Reopen the confirmation and review the current provider, model
and price.

### The browser cannot use AI on a public deployment

If the deployment sets `AI_ENDPOINT_TOKEN`, AI endpoints require a bearer token.
The current browser client does not attach that token, so those calls fail
closed. Use a local development configuration or the native desktop path.

This is a known limitation, not a missing key in your browser.

### Sign in with ChatGPT will not connect

The ChatGPT-plan connection is native-only, experimental and disabled by
default. It also requires operating-system secure storage.

It fails closed when:

- secure storage is unavailable;
- only Linux `basic_text` obfuscation is offered;
- the stored state is corrupt or cannot be decrypted;
- the account is disconnected, expired or not entitled.

Reconnect the account. Do not expect a fallback to plaintext storage or paid API
usage.

### Advanced Nutrition is not visible

Advanced Nutrition is a development capability on current `main`, not part of
published v0.9.0. It also depends on product entitlement and a valid analyzed
review. See [[Nutrition]].

## Cooking Mode and voice

### There is no sound in Cooking Mode

Read-aloud depends on the browser or operating system speech engine. Some
browsers expose no voices until the page has had a user interaction, and some
Linux setups have no system speech voices installed.

Current `main` also offers the experimental **Heart** voice in native builds. It
requires the local model cache and is disabled by default. If Heart is
unavailable, the app can fall back to system speech where available; it does not
download a model silently.

### A timer did not chime

Check that the tab or app is still running and that system audio is enabled.
Browsers may throttle background tabs. Keep the Cooking Mode window active while
cooking.

## Building from source

### `bun install --frozen-lockfile` fails

Use Bun as the canonical package manager and make sure the lockfile matches the
repository. Do not introduce a competing lockfile.

### The native desktop build cannot find headers

The native Vault helper needs:

- a C++17 compiler (`g++` by default, or `CXX`);
- Node N-API headers containing `node_api.h`;
- Linux headers containing `openat2.h` (usually `linux-libc-dev`).

The helper is platform- and architecture-specific and is generated during the
build. See the repository's
[desktop guide](https://github.com/kryptek2000/The-Kitchen-Codex/blob/main/desktop/README.md).

### The production server will not start

Build first, then start the production bundle:

```bash
bun run build
bun run start
```

The development server is `bun run dev`, not the production bundle.

## Getting help

### What to include in a bug report

- The Kitchen Codex version or build commit.
- Operating system and runtime: native desktop, local browser, or optional
  Obsidian integration.
- The affected feature.
- Reproduction steps.
- Expected and observed behavior.
- Sanitized logs or screenshots.

Do **not** include API keys, tokens, private recipes, personal conversations or
Vault contents. Use synthetic fixtures and redact paths where necessary.

### Security issues

Do not open a public issue. Use the private advisory flow:

<https://github.com/kryptek2000/The-Kitchen-Codex/security/advisories/new>

---

**Related:** [[FAQ]] · [[The Kitchen Codex Vault]] ·
[[Kitchen Intelligence]] · [[Developers]]
