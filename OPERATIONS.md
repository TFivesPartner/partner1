# TFives operations — vendor pilot source package

This document describes how to **produce** and **distribute** isolated PromoCX source snapshots for Pilot Task 1 vendors, without giving vendors write access to the main `PromoCX` repository.

**Important:** Granting access to the snapshot/repo is **not** a complete pilot handoff. Each vendor must still receive the **brief PDF**, **cover note (Slots A/B)**, **schema export**, and **architecture diagram** (see `PARTNER_START_HERE.md`).

## Design goals

1. **One private snapshot per vendor** (or per wave), so access can be granted and revoked independently.
2. **Fixed analyse baseline** — vendors receive an explicit Git **commit SHA** and date; submissions are evaluated against that snapshot unless you publish an update.
3. **No secrets in the archive** — export uses **only Git-tracked files**; `.env`, `database/rds-credentials.env`, and other ignored paths are omitted automatically by `git archive`.
4. **Main repo unchanged** — vendors do not need collaborator access to production development branches.

## Recommended GitHub layout

| Item | Pattern |
|------|---------|
| Main development repo | `TFives/PromoCX` (or your canonical name) — vendors **not** added here for the pilot |
| Vendor mirrors | `TFives/promocx-pilot-<opaque-id>` e.g. `promocx-pilot-2026-a` — **one repo per vendor** |
| Access | Single vendor org/user as **read** collaborator on **their** mirror only |
| Default branch | `main` or `pilot-task1-baseline` containing the snapshot commit |

Use **opaque IDs** in repo names if you want to avoid revealing vendor identity in URLs.

## Step 1 — Create the snapshot artifact

From a clean clone of the **canonical** repo (with all pilot-relevant commits merged):

```bash
./scripts/create-vendor-pilot-snapshot.sh [GIT_REF]
```

- `GIT_REF` defaults to `HEAD`. Use a tag e.g. `pilot-task1-baseline` or a full SHA for reproducibility.
- Output: `vendor-pilot-package/snapshots/promocx-pilot-source-<shortsha>-<utcstamp>.zip`

The script also writes `vendor-pilot-package/snapshots/SNAPSHOT_MANIFEST_<same>.txt` with SHA, ref, and timestamp (copy this into the vendor email).

## Step 2 — Publish to a vendor-private repository

**Option A — New empty repo, push extracted tree**

```bash
unzip -q promocx-pilot-source-....zip -d /tmp/promocx-vendor-export
cd /tmp/promocx-vendor-export
git init -b main
git add .
git commit -m "PromoCX pilot snapshot <SHA> — design reference only"
git remote add origin git@github.com:TFives/promocx-pilot-XXXX.git
git push -u origin main
```

**Option B — Mirror from internal CI**

Run the same steps in a pipeline job that has permission to create/push to `TFives/promocx-pilot-*` with a deploy key.

## Step 3 — Vendor onboarding email (checklist)

- [ ] Link to **private** GitHub repo (or secure download if not using GitHub).
- [ ] Attach or link: **Pilot Task 1 brief**, **cover note** (Slots A & B), **schema export**, **architecture diagram**.
- [ ] Paste contents of **`SNAPSHOT_MANIFEST_*.txt`** (commit SHA, UTC time).
- [ ] Point to **`vendor-pilot-package/PARTNER_START_HERE.md`** and **`PARTNER_READING_LIST.md`** inside the repo.
- [ ] Restate: NDA, no cross-vendor sharing, design-only, Bedrock in vendor sandbox only.

## Step 4 — After the pilot

- [ ] Remove vendor collaborator access (or archive/delete the vendor mirror repo per retention policy).
- [ ] Retain manifest + SHA used for scoring in case of clarification disputes.

## Verification before first send

1. Unzip the artifact on a machine with **no** TFives `.env` — confirm app does not run without explicit env (expected).
2. `grep -R "sk-" .` or secret scanners on the zip — should find **no** live API keys (fix tracked leaks before export if any).
3. Confirm `database/rds-credentials.env` is **absent** from the zip.

## Related repo doc

See `docs/VENDOR_PILOT_TASK1_PACKAGE.md` for a short index from `docs/` into this folder.
