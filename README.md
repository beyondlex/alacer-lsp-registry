# alacer-lsp-registry

Community LSP recipe registry for [alacer](https://github.com/beyondlex/alacer) —
the searchable catalog behind "search for a language server and install it",
the way neovim's mason does.

## What this is

A **data** file listing which language servers exist and how to install each
one. alacer fetches it, lets the user search it, and installs the selected
entry through its own installer.

This repository is the default source. alacer reads it from a configurable URL,
so a team or a user can point alacer at their own mirror or fork instead.

## What this is not

**Not code.** Nothing here is executed. alacer treats every field as untrusted
data and passes it through the same validation its built-in recipes and user
config go through:

- Only two install kinds are accepted: `npm` and `github_release`.
- Recipes use fixed argv, never a shell command string.
- A `github_release` entry must carry a `sha256` checksum for every platform
  asset it declares; there is no "skip verification" switch.
- A `github_release` URL is always
  `https://github.com/<repo>/releases/download/<tag>/<file>` — no other URL
  shape is reachable from a registry entry.
- alacer never requests sudo and never runs a system package manager.

An entry that fails validation is rejected on its own; it does not break the
rest of the catalog.

## Status

**Schema not finalized.** The file layout is still being designed — whether it
reuses alacer's built-in `recipes.toml` `[[recipes]]` shape or carries extra
browsing metadata (`description`, `languages`) is an open question. Nothing
here should be consumed yet.

The design notes live in the alacer sidecar repository.

## Contributing

Not yet. Once the schema lands, this README will document the entry format and
what a pull request needs to include (real `sha256` values for every declared
platform, in particular — a wrong checksum makes an install fail outright).
