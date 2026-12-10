# Sample Team Vault (dev profile)

Reference layout for the Team Knowledge Vault content repository (spec `01` §2). Used as a test fixture and as the seed for the `dev` build profile in `HusteDev/knowledge-share`.

| Folder | Synced | Purpose |
|---|---|---|
| `docs/`, `runbooks/`, `architecture/`, `templates/`, `attachments/` | yes | Shared team content |
| `_drafts/`, `personal/` | no (gitignored) | Local-only work in progress |
| `.team-vault/` | yes, never auto-staged | Signed policy and manifests |
| `.obsidian/` | no (gitignored) | Local Obsidian state |

## Signatures

`.team-vault/config.json` and `.team-vault/plugin-manifest.<channel>.json` require detached Ed25519 signatures (`*.sig`, spec `01` §3.1, §4). This sample ships **unsigned**: clients reject it with `CONFIG_INVALID` / `MANIFEST_SIGNATURE_INVALID` until a maintainer signs it with the signing CLI. Manifest SHA-256 values are placeholders.

`.team-vault/schemas/` is a copy of `docs/spec/schemas/`; CI fails if they drift.
