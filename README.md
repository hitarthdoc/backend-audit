# Backend architecture audit

This report follows the supplied `01-Backend-AI-Audit-Prompt-Template.md` and `02-Backend-Developer-Execution-and-Diagram-Guide.md`. Both originals are retained under `templates/`.

Read in this order:

1. [_reviewed-findings.md](_reviewed-findings.md): seven focused source-reviewed observations and remediation priorities.
2. [_traffic-topology.md](_traffic-topology.md): edge rules, 26 gateway route families, auth boundaries, transition flags and legacy fallback ownership.
3. [_index.md](_index.md): wave progress, all audit links, cross-service comparisons, data-plane registry and redacted security rollup.
4. [Football leaderboard detailed audit](football-service/leaderboard-detailed-audit.md) and [cricket leaderboard detailed audit](schedule-match-service/leaderboard-detailed-audit.md): deeper cache-hit/miss, selection and payload branch analysis.
5. [Leaderboard feature topology](features/leaderboard-topology.md): Block C synthesis after a read-only client caller check.
6. [_validation.md](_validation.md): rendering, node limits, source integrity and coverage checks.

## What is covered

- 110 isolated entry/package audits plus 409 lightweight supporting-module audits cover all 1,058 JS/TS files in the prescan.
- Two detailed leaderboard audits and one Python live-inference supplement bring the total to 522 flow/module documents.
- Block A flow documents contain all four diagrams, source inventory, field trace, outlier registry, storage contract table and reuse verdict.
- Block A-Shared documents use its two required diagrams without inventing HTTP routes for library modules. The SHARED_PACKAGE category on private utility modules is a template classification, not a claim that they are published workspace packages.
- 1,084 symbolic storage/call-site contract rows are consolidated from the audit Markdown. Unresolved receiver/key expressions are explicitly not proof of physical resource equality or collisions.

## What the report does not claim

This is a source-grounded structural architecture audit of the current workspace snapshot `a629878a` plus its existing local edits. It is **not** a checkout of the latest deployed `dev` branch. The unified card API developed in the separate deployment worktree is outside this snapshot.

Runtime flags, traffic, live cache contents, complete nested DTO lineage, model accuracy and capacity under load remain unverified. Individual audits preserve those unchecked items. A diagram of an imported module does not prove that every method in that module runs for every request.

The supplied scanner does not analyze Python, SQL, shell or YAML. Python main runtime has an explicit manual supplement; Python training/backfill utilities, migration semantics and full deployment configuration are not claimed as completed semantic audits. No production calls, database mutations, fixes, pushes or deployments were made for this report.

Candidate occurrences are not confirmed bug counts. In particular, bounded local caches, socket registries, immutable lookup sets and normal small JSON parsing must not be treated as defects without their specific ownership, lifecycle and runtime context.

## Evidence

- `evidence/`: isolated per-flow/module prescans.
- `prescan/2026-11-30/`: original full directory scans, per-file CSV, summary and snapshot manifest.
- `audit-manifest.json`: source-backed audit mapping.
- `rollup.json`: derivative of generated audit Markdown.
- `diagram-previews/`: rendered SVG examples from traffic topology and detailed leaderboard diagrams.
- Validation JSON files: complete diagram and source-integrity checks.
