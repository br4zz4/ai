---
name: ward:handle-secrets
description: Use when working with ward secrets in a project — create/edit/get/set/unset/inspect secrets, create vaults, scope which secrets a command sees (vault:secret-path), run commands with injected env vars (exec/secrets/tree), or debug merge/key issues.
---

# ward:handle-secrets

The skill for handling ward — the hierarchical secrets manager. Use it to set up
secrets, create/edit vaults, scope commands to the right values, and debug merge
or key issues.

## Scope syntax (read this first)

Every path command (`get`, `set`, `unset`, `exec`, `secrets`, `tree`, `inspect`)
targets the merged tree with a **scope**: `[vault:]secret-path`.

- **Qualified** — `myapp:environments.staging` → one vault, strict.
- **Unqualified** — `environments.staging` → no vault. For `exec`/`secrets`/`tree`
  it OVERLAYS the same secret-path across every vault (unioned); for `get` it is a
  single lookup (ambiguous across vaults → error).
- **Flags** — `--vault myapp --secret environments.staging` is equivalent to the
  qualified positional form; `-s/--scope` takes the whole scope string.
- **Compat**: a plain dot (`myapp.environments.staging`) is a bare secret-path, NOT
  the vault `myapp`. Use the colon form to target a vault.

## File hierarchy

Always create ward files in the correct location:

- **Project-level secrets** → `.ward/vault/secrets.ward` (base, shared across envs)
- **Per-environment secrets** → `.ward/vault/<env>.ward` (e.g. `staging.ward`)
- **Shared secrets (monorepo)** → a path declared under `vaults` in `.ward/config.yaml`
- **Out-of-vault files** → only when the path is explicitly declared in `config.yaml`

Before creating any file, run `ward vaults` to see which paths are registered. New
files must live inside a registered vault path or be added to `config.yaml` first.
Never create `.ward` files in arbitrary locations. Structured plaintext config that
should not be encrypted uses the `.plain.ward` extension.

## Setting up ward in a project

```sh
ward init
```

Creates `.ward/config.yaml`, generates the vault key `.ward/<vault>.key` (gitignore
it), and the first `.ward/vault/secrets.ward`. For CI, use the `WARD_KEY` token it
prints:

```sh
export WARD_KEY=ward-AAAA...
```

## Creating and editing

```sh
ward new staging                        # → .ward/vault/staging.ward, opens $EDITOR
ward edit .ward/vault/staging.ward      # decrypt, edit, re-encrypt
```

`ward edit` takes whatever identifies the file; what is omitted is prompted for,
never guessed:

```sh
ward edit                               # asks which vault, then which file
ward edit myapp                         # asks which file in that vault
ward edit myapp environments/staging    # vault + path, opens directly
ward edit myapp:environments.staging    # scope notation (needs the vault key)
```

Set or remove a single value by scope (no editor):

```sh
ward set myapp:staging.database_url postgres://...   # colon qualifies the vault
ward set --vault myapp --secret staging.api_url https://...
ward unset myapp:staging.old_key
```

## Reading, viewing, inspecting

```sh
ward tree                                # full merged tree with origins
ward tree myapp:environments.staging     # scoped to one vault's subtree
ward secrets myapp:environments.staging  # env vars that would be injected
ward secrets environments.staging        # overlay: union across all vaults
ward get myapp:staging.database_url      # single merged value
ward inspect myapp:environments.staging  # ancestry chain
ward vaults                              # list vaults and discovered files
```

## Running commands with secrets

```sh
ward exec myapp:environments.staging -- rails server
ward exec environments.staging -- docker compose up          # overlay across vaults
ward exec myapp:environments.staging -- env | grep DATABASE
```

## Debugging

**Wrong or missing value:**
1. `ward tree <scope>` — check each value's origin
2. `ward inspect <scope>` — verify the ancestry chain
3. `ward vaults` — confirm the file is discovered

**Conflict / collision:**
Two files at the same level define the same key, or an overlay unions the same env
var name from unrelated scopes. Resolve by removing the key from one file, moving it
to a common ancestor, narrowing the scope, or using `--prefixed` to keep both.

**Key not found:**
- Check `.ward/config.yaml` for `key_file`/`key_env`, or set `WARD_KEY`
- Confirm `.ward/<vault>.key` exists and is non-empty

**File not discovered:**
- `ward vaults` must list the file's directory; use `ward new` (auto-registers)

## Monorepo — shared vault + overlay

```yaml
# .ward/config.yaml
vaults:
  - name: myapp
    path: ./.ward/vault
  - name: commons
    path: ../.commons/ward/vaults/shared
```

Consume app-specific and shared values together with an unqualified overlay:

```sh
ward exec environments.staging -- deploy    # merges myapp + commons at that path
```

Or union explicit scopes:

```sh
ward exec myapp:environments.staging commons:environments.staging -- deploy
```
