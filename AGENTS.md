# AGENTS.md

## Purpose

This repository is the canonical source for public-safe personal scripts, apps, and reusable configurations. Do not assume this repository is private.

## Mandatory workflow for agents

1. Read `catalog.json`, `README.md`, and [the delivery policy](docs/FILE_DELIVERY_POLICY.md) before changing an existing program.
2. Prefer one stable canonical download path per program; update the contents of that path instead of making multiple `final_v2_v3` files.
3. Preserve old versions in Git commit history. Do not rewrite history to simulate a replacement.
4. Verify generated files, avoid accidentally overwriting a newer revision, and read back changes after a successful GitHub write.
5. Update version metadata, catalog, and download links when appropriate; keep README pointing to the latest stable path.
6. Never put private or personal documents, student identities, credentials, tokens, cookies, or private network subscriptions into this **public** repository.
7. If an intended upload is unsupported or unavailable, state explicitly that the GitHub backup is incomplete; provide a verified local deliverable instead.
8. Do not claim that a raw-link update automatically installs or removes software on user devices.
9. Before every public commit, perform a sensitive-data audit of all changed files and any source material copied into them. Specifically check subscription URLs and query tokens, proxy profiles, `Authorization` / Bearer values, API keys, cookies, passwords, private config, personal identifiers, logs, and account-specific data.
10. Treat an airport subscription URL as a password. Never place a real subscription URL or token in source code, README examples, test fixtures, comments, screenshots, catalog metadata, or public release notes; use clearly fake placeholders only.
11. If a credential or private configuration is found, block the public commit. Do not echo the secret in the report; identify only the file and location with the value redacted. If a credential has already entered public Git history, deleting the current file is insufficient: advise immediate revocation / rotation, then assess history cleanup separately and only with explicit authorization.

See [docs/FILE_DELIVERY_POLICY.md](docs/FILE_DELIVERY_POLICY.md) for detailed Chinese-language rules.
