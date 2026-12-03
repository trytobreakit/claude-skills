---
name: pre-publish-privacy-check
description: Review files or pending git changes for secrets and personal information before they are pushed to a public repo or published anywhere public. Use when the user asks to check, scan, or review something before publishing, pushing, sharing, or making a repo public.
---

# Pre-publish privacy check

Find things that should not go public **before** they go public. Deleting later doesn't help: git history,
caches, and screenshots keep them.

## What to check
Decide the scope first: by default, the pending changes (`git diff` and `git diff --staged`, plus untracked
files from `git status`). If the user asks for a full check or the repo is about to be made public, check every
tracked file **and** the git history (`git log -p`).

Look for:
1. **Secrets:** API keys and tokens (long random strings, prefixes like `sk-`, `ghp_`, `AKIA`, `xox`),
   private keys (`-----BEGIN ... PRIVATE KEY-----`), passwords, connection strings, `.env` contents, cookies,
   session or invite links.
2. **Personal info:** email addresses, phone numbers, home addresses, full names, family members, schools,
   schedules, precise locations.
3. **Machine details:** local paths with usernames (`/Users/<name>/`, `C:\Users\<name>\`, `/home/<name>/`),
   hostnames, internal IPs.
4. **Work information:** employer or client names, internal tool or project names, internal URLs, work code.
5. **Private project content** the user has said stays private (ask if unsure what that covers).
6. **Files that shouldn't be tracked:** `.env`, key files, local settings, large media, exports, logs.
7. **Images and attachments:** list them; screenshots often contain names, emails, tabs, or notifications.
   Ask the user to eyeball any you can't inspect.

## Output
A short report:
- **Blockers:** must fix before publishing (file, line, what it is, suggested fix)
- **Check these:** might be fine, the user decides
- **Checked and clean:** what was covered, so the user knows the scope

Then suggest fixes: remove or replace with placeholders, move to `.gitignore`, and use environment variables for
secrets. If a secret was **already pushed** anywhere, say clearly: rotate or revoke it now; deleting it from
the file is not enough.

Do not push, publish, or rewrite git history yourself unless the user asks.

## Known limits
- A second pair of eyes, not a guarantee. Pattern-matching misses unusual secret formats and catches false positives.
- Can't reliably read text inside images or videos.
- Pair it with an automated scanner (GitHub secret scanning + push protection, or `gitleaks`).
