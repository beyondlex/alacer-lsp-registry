# Registry schema

`registry.toml` is the catalog alacer fetches. It is **data**: alacer parses it,
validates every field, and installs through its own installer. Nothing in this
file is executed, and no field can widen what the installer is allowed to do.

This document describes the shape. The Rust side that consumes it is not
written yet — treat the field names as a proposal, not a contract.

## Why entries carry `extensions`

A built-in recipe does not declare file extensions: its server is a preset, and
the preset owns the extension map. A registry entry has no preset behind it — the
whole point is to offer languages alacer does not ship — so the entry has to
declare the extensions itself, or an installed server would never be selected
when a matching file opens.

Installing an entry therefore writes two tables into the user's `config.toml`:

```toml
[lsp.servers.<name>]
command = "<command>"
args = ["<args>"]
extensions = ["<ext>", ...]

[lsp.registry.<name>]
kind = "npm"            # or "github_release"
package = "<package>"   # npm
version = "<version>"
```

Those are the same tables a user writes by hand today, so a registry install and
a hand-written config are indistinguishable to the rest of alacer.

## Document

```toml
schema_version = 1

[[servers]]
# --- identity -----------------------------------------------------------
name = "kotlin"              # the [lsp.servers.<name>] key; a plain id
display_name = "Kotlin Language Server"
description = "One line shown in the search results."
languages = ["kotlin"]       # search terms, not the extension map

# --- what gets written into config.toml ---------------------------------
command = "kotlin-language-server"
args = ["--stdio"]
extensions = ["kt", "kts"]   # REQUIRED: see above
language_id = "kotlin"       # optional; defaults to `name`

# --- the install recipe -------------------------------------------------
kind = "npm"                 # only "npm" or "github_release"
package = "@example/kotlin-ls"
version = "1.2.3"
```

### Fields

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | The `[lsp.servers.<name>]` key. Must be a plain id: letters, digits, `-`, `_`. |
| `display_name` | yes | What the search results show. |
| `description` | no | One line of prose for the search results. |
| `languages` | no | Extra search terms. Does not affect file resolution. |
| `command` | yes | The executable alacer spawns. Must be a plain id (no path separators). |
| `args` | no | Fixed argv. Written verbatim; never joined into a shell string. |
| `extensions` | yes | File extensions this server claims. Without them the install is inert. |
| `language_id` | no | The `textDocument/didOpen` language id. Defaults to `name`. |
| `kind` | yes | `npm` or `github_release`. Nothing else is accepted. |
| `package` | npm | A bare npm name or one `@scope/name`. No embedded version. |
| `version` | yes | The pin. npm defaults to `latest` when omitted; a release needs it for the URL. |
| `repo` | release | `owner/name`. No scheme, no query string. |
| `tag` | release | Tag template; defaults to `{{version}}`. Only `{{version}}` is expanded. |
| `assets` | release | One `[[servers.assets]]` per platform: `target`, `file`, `bin`. |
| `checksums` | release | `sha256:<64 hex>` per declared `target`. Mandatory. |

### A `github_release` entry

```toml
[[servers]]
name = "example"
display_name = "example-ls"
command = "example-ls"
extensions = ["ex"]
kind = "github_release"
repo = "owner/example-ls"
version = "1.4.0"
tag = "v{{version}}"

  [[servers.assets]]
  target = "macos-aarch64"
  file = "example-ls-{{version}}-darwin-arm64.tar.gz"
  bin = "bin/example-ls"

  [servers.checksums]
  "macos-aarch64" = "sha256:…"
```

`target` is one of `macos-aarch64`, `macos-x86_64`, `linux-x86_64`,
`windows-x86_64`. The URL is always
`https://github.com/<repo>/releases/download/<tag>/<file>` — no other shape is
reachable from an entry. Archives may be `.zip`, `.tar.gz`/`.tgz` or
`.tar.xz`/`.txz`; `bin` is the path inside the unpacked archive that gets
linked into alacer's managed `bin/`.

An entry with no asset for the running platform is not installable, and the
search result says so rather than failing at download time.

## What an entry cannot do

These are enforced by alacer's installer, not by this file, and they do not
depend on this repository being trustworthy:

- No shell. A recipe is fixed argv; `args` is never joined into a command string.
- No kind outside `npm` and `github_release`. `rustup_component` and
  `go_install` stay built-in: they change toolchains and environment variables.
- No `sha256`-less release. Every declared asset needs a checksum, and there is
  no skip-verification switch.
- No URL template. Only `{{version}}` is expanded, in `tag` and `file`.
- No `sudo`, and no system package manager.

An entry that fails validation is rejected on its own; one bad entry does not
break the rest of the catalog.
