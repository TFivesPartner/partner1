# PromoCX — Pilot Task 1 (design-only)

Welcome. This repository snapshot is provided under your **NDA** with TFives. Use it only to prepare your **design and planning** deliverables for **Pilot Task 1** (Lambda → ECS Fargate, tenancy hardening, Amazon Bedrock in the workflow engine).

## Rules (from the issued brief)

- **No changes** to TFives AWS accounts, production repositories, or pipelines as part of this task.
- **No sharing** of this material with other vendors or third parties.
- **Bedrock testing** happens in **your** AWS sandbox only, not TFives infrastructure.
- Submit deliverables as instructed in the brief (ZIP to the named TFives contact).

## What to read first

1. The **Pilot Task 1 brief** (issued separately by TFives).
2. **`PARTNER_READING_LIST.md`** in this folder — curated code paths and assessment documents you must cite for a strong submission.
3. **`SNAPSHOT_MANIFEST.txt`** at the **root of this ZIP** — use the **commit SHA** and date as your analysis baseline.

## What this snapshot contains

- Tracked source code and documentation from the PromoCX repository **as of the snapshot commit**.
- **Excluded by Git (not in this archive):** local `.env` files, `database/rds-credentials.env`, `node_modules/`, build outputs, and other ignored paths. Use **`.env.example`** as the reference for variable names only.

## Access to this repository alone is not sufficient

**Read-only access to this codebase (or a snapshot ZIP) does not, by itself, satisfy everything you need for Pilot Task 1.** You must also receive from TFives, **separately**:

- The **issued Pilot Task 1 brief** (deliverables and evaluation criteria)
- **Cover note** with **Slot A** (confirmed production authentication) and **Slot B** (RDS Proxy vs direct RDS endpoint)
- **Anonymised RDS schema export** (for tenancy / table-level analysis)
- **Current-state AWS architecture** diagram (as deployed)

If any of the above is missing, request it before you finalise connection pooling, auth middleware, and tenancy hardening designs.

## Production facts

Do **not** infer production authentication or database connectivity from the repo alone. TFives provides a **cover note** with confirmed **Slot A** (auth) and **Slot B** (RDS Proxy vs direct RDS), plus an **anonymised schema export** and **current architecture diagram** — design against those together with this code.

## Questions

Use the clarification process defined in your brief (written questions, advance notice, shared answers where applicable).
