# The Kitchen Codex Vault

## What is a Recipe Vault?

A **Recipe Vault** is the collection of recipes and related cooking data that The
Kitchen Codex works with. That's the whole idea in one sentence: the app is a
workspace *around* your recipes, not a box they're trapped in.

Concretely, your Vault is a folder on your own computer holding recipe files.
Each recipe is an ordinary text file with a small structured header and the
recipe itself — ingredients, steps, times, servings, tags, and notes.

You might see it referred to as **"My Recipe Vault"** in the app, or as **The
Kitchen Codex Vault** in the documentation. They're the same thing.

## Why it's built this way

Four ideas shape the Vault:

- **Local-first.** Your recipes live on your machine, in your storage. Working
  with them doesn't require handing your collection to a server to be useful.
- **Portable.** Recipes are plain text files. If you ever left The Kitchen
  Codex, you'd still have your recipes — readable, editable, and reorganizable
  with any text editor or another tool.
- **User-controlled.** You decide what goes in, what comes out, and what gets
  shared. Nothing about your Vault is published on your behalf.
- **Built to avoid unnecessary lock-in.** The format is deliberately ordinary.
  A recipe shouldn't stop being yours because of the app you typed it into.

## Working with your Vault today

The Kitchen Codex currently supports two ways to get recipes in:

- **Connect a local folder** and grant the app access, so recipe edits and new
  recipes are written straight to your files. This uses a browser feature
  available in Chromium-based browsers such as Chrome, Edge, Brave, and Arc.
- **Drag and drop** recipe files, or a whole folder of them, into the app to
  import and parse them.

You can also **export** a recipe as a portable text file at any time.

## About Obsidian

The Kitchen Codex is a **standalone product**. It is not an Obsidian plugin, and
it does not require Obsidian.

That said, the portable text format The Kitchen Codex uses is the same kind of
Markdown note format that tools like **Obsidian** work with, including a
structured header, tags, and links between notes. If you already keep your
recipes in a folder of notes, that folder can work well as a Recipe Vault, and
you can open the same files in Obsidian or any text editor whenever you like.

In short: compatible storage is *one* way to work with your recipes, not a
requirement.

## Looking ahead

Additional storage and sync options are something we are exploring. See
[[Roadmap]]. Nothing in this Wiki should be read as a promise that a particular
sync or hosting option has already shipped.

## Related pages

- [[Getting Started]] — connect your Vault and add your first recipes
- [[Home]] — what The Kitchen Codex does
- [[FAQ]] — common questions about your data
