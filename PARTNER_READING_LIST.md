# Partner reading list — Pilot Task 1

Use this list to navigate the snapshot. Strong submissions **cite specific files, tables, and routes** from the repo and assessment docs — generic answers score poorly.

## Assessment and readiness documents

| Path | Notes |
|------|--------|
| `MULTI_TENANCY_ASSESSMENT.md` | Required for tenancy gap audit |
| `docs/PRODUCTION_AND_MULTITENANT_READINESS_ASSESSMENT.md` | Required |
| `AWS_readiness/SECURITY_MULTITENANCY_AND_CONFIG_ASSESSMENT.md` | Supporting |
| `docs/ENTERPRISE_PRODUCTION_AND_MULTITENANCY_READINESS.md` | Supporting |
| `AWS_readiness/PRODUCTION_AND_SECURITY_READINESS_ASSESSMENT.md` | AWS posture |
| `AWS_readiness/IMPLEMENTATION_ROADMAP.md` | Context |
| `AWS_readiness/TFIVES_INCREMENTAL_IMPLEMENTATION_PLAN.md` | Context |

## Infrastructure and API (current state)

| Path | Notes |
|------|--------|
| `serverless.yml` | Lambda + HTTP API, packaging |
| `lambda/api-simple.js`, `lambda/textHandler.js`, `lambda/urlHandler.js`, `lambda/urlScanWorker.js`, `lambda/checkSla.js`, `lambda/api.js` | Handlers / Express wiring |
| `src/api/simple-server.js` | Local API entry (mirrors patterns) |
| `src/api/` (routes) | Route modules |
| `amplify.yml` | Amplify build |
| `package.json` | Dependencies |
| `docs/#Refinement of Engine/#LAMBDA_DEPLOY_RUNBOOK.md` | Lambda deploy patterns |
| `docs/LAMBDA_DATABASE_ENV.md` | DB env (if present) |
| `docs/DEPLOY_LAMBDA_AND_AMPLIFY.md` | SPA ↔ API (if present) |

## Database (pg Pool — not Prisma)

| Path | Notes |
|------|--------|
| `src/services/postgresqlDatabaseService.js` | `pg` `Pool` lifecycle |
| `src/api/load-env.js` | Local vs RDS env switching (if used) |
| `database/migrations/` | Schema evolution; cross-check with **TFives schema export** |

## Authentication (confirm with Cover Note Slot A)

| Path | Notes |
|------|--------|
| `src/components/AuthPage.jsx` | Login UI |
| `src/components/AuthGuard.jsx` | Client token gate |
| `src/services/secureAuthService.js` | JWT verification pattern |
| `src/aws-exports.js` | Cognito config (may be placeholders in repo) |

## Workflow engine (Bedrock integrates here — do not replace)

| Path | Notes |
|------|--------|
| `src/services/workflowEngine.js` | Core engine |
| `src/services/workflowStatusService.js` | Status transitions |
| `src/api/routes/workflows.js` | HTTP surface |
| `database/migrations/002_workflow_builder.sql` | Workflow tables (and related migrations) |

## Agentic layer (in-process today; brief: no external models in this path yet)

| Path | Notes |
|------|--------|
| `src/services/agenticAI/orchestrationService.js` | Orchestration |
| `src/services/agenticAI/agentSystemInitializer.js` | Bootstrap |
| `src/services/agenticAI/agentRegistry.js` | Registry |
| `src/services/agenticAI/baseAgent.js` | Base agent |
| `src/services/agenticAI/agents/preMlrGateAgent.js` | Agent |
| `src/services/agenticAI/agents/fairBalanceAgent.js` | Agent |
| `src/services/agenticAI/agents/isiValidationAgent.js` | Agent |
| `src/services/agenticAI/agents/compliancePredictionAgent.js` | Agent |
| Other files under `src/services/agenticAI/agents/` | Completeness |

## Optional LLM modules (outside agentic path — brief: consolidate vs Bedrock vs retain)

| Path | Notes |
|------|--------|
| `src/services/autoResponseGeneratorService.js` | Env-driven calls |
| `src/services/trainingContentGeneratorService.js` | Env-driven calls |

## Frontend ↔ API

| Path | Notes |
|------|--------|
| `vite.config.js` | Dev proxy / build |
| `.env.example` | Documented env names only (no secrets) |

## Materials provided outside this archive (TFives)

- Cover note (**Slot A** auth, **Slot B** RDS Proxy vs direct).
- Anonymised **RDS schema export** (no row data).
- **Current-state AWS architecture** diagram (PDF/image).
