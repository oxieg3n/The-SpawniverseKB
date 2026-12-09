# File storage and update rules

## Classify before saving

| Material | Destination |
| --- | --- |
| Current public instructions, researched sources, reviewed public guides, reusable templates | `The-SpawniverseKB` |
| Original or licensed public web assets with a provenance record | KB public asset sources as needed; deployable copy in the production site's scoped directory |
| Earn/Analytics exports, financial/credit records, approvals, internal reports, unpublished creative drafts, client or partner details | `Oxieg3nAI/projects/the-spawniverse/` |
| User-supplied clock screenshot | Private project's `references/clock-reference.png`; reference only, no public asset clearance implied |
| Original video/audio, editable media projects and large exports | Existing approved private media storage; private Git manifest with stable pointers and hashes |
| Credentials, tokens, cookies, signed download URLs | Existing provider secret storage or temporary transfer only; never Git |
| Deployable HTML/CSS/JS | Existing `oxieg3n/poweredby` production repo, scoped to `/TheSpawniverse` |

## Public repository checks

Before every public commit, inspect both filenames and full diff. Remove operational snapshots, account balances, private names/contact lists, approval transcripts, unpublished media, private service identifiers, secrets, signed URLs and source comic scans. Check quoted examples, JSON, image metadata and archives too. A `.gitignore` does not remove a previously tracked file or protect content deliberately staged with force.

Do not copy the private archive into a public issue, attachment, release or deploy. Do not use public GitHub Issues for private operations. Keep public status limited to public-safe facts; private status belongs in the private project.

## Small durable updates

1. Read current branch and relevant instructions; preserve unrelated changes.
2. Use a scoped branch/PR when the repository requires it or when code needs review. Small authorized KB/backup changes may be committed directly when allowed.
3. Update the single authoritative file and its source/decision record. Archive superseded snapshots with dates rather than presenting them as current instructions.
4. Check the diff, then push normally. Never force or overwrite a newer head to make an update fit.
5. Read back the remote commit and changed paths. Report the repo/commit and the precise change.

## Private project organization

Use project-specific subfolders in `Oxieg3nAI`. For this project, the root is `projects/the-spawniverse/`; keep all work inside it unless the owner explicitly requests a shared-root change. `CURRENT-STATE.md` is the concise operating summary. `operations/` holds current ledgers/manifests/reports; `archive/YYYY-MM-DD/` holds original snapshots; `references/` holds private design/source references.

Use ISO dates and descriptive names. Mark a historical document as historical in its index without altering the original bytes. Retain checksums when backing up existing files. Do not claim missing media is backed up merely because a manifest contains its hash.

## Production promotion

Promote only reviewed public website files into `poweredby`. Its static asset tree must not receive private project files or the whole KB. Verify exclusions and actual HTTP behavior, not just directory naming. Record the KB editorial commit and production deployment together. No automatic website deployment is created by these instructions.
