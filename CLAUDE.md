# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **synthetic data substrate** for building always-on ops agents. There is no application code, no build, no test suite — every file here is either input data for an agent to read, or output an agent has written. All companies, names, error messages, and contract terms are fictional.

The intended deployment pattern: push this repo to GitHub, then point a scheduled routine (`/schedule`) at it. The routine wakes on cron, reads the repo state, and commits its outputs back. `/loop /triage` is the local equivalent for iterating on the agent prompt.

## Architecture: how the data cross-references

The repo's value is the **cross-references between directories** — an agent's job is to join them. None of these joins are encoded in any single file; they have to be inferred:

- **`issues/*.json` ↔ `runbooks/*.md`** — match by symptom. E.g. PROD-4498's "login 502 windows" matches `runbooks/auth-502-windows.md` symptom-for-symptom.
- **`issues/*.json` ↔ `deploys/recent.json`** — correlate by timestamp (±60 min), service name, and files-changed. E.g. PROD-4521's NPE at `PaymentService.java:142` opened 14 minutes after the `payment-service v4.8.2` deploy that changed `PaymentService.java`.
- **Issue ↔ issue** — separate tickets sometimes share a root cause. E.g. PROD-4487 (Acme tenant checkout broken) and PROD-4521 (NPE in PaymentService) are the same bug surfacing two ways via the cohort-B guest-checkout flag flip in `tenant-config-service v3.2.1`.
- **`contracts/*.md` ↔ `compliance-policy.md`** — clause-by-clause check. The policy is the spec; each contract is a candidate violation.

Conventions in the issue schema worth knowing: `severity: null` means **untriaged** (the triage agent's signal to act); `assignee: null` is normal; `reporter` ending in `monitoring-alerts@` indicates an automated alert vs. a human report.

## The triage agent

`.claude/commands/triage.md` defines a `/triage` slash command. Each invocation: list `issues/`, skip any with non-null severity or an existing `triage-reports/<issue-id>.md`, then write one report per remaining issue. Report format and severity rubric (P0–P3) are in the command file. **The agent never modifies `issues/*.json`** — outputs go to `triage-reports/` only, keeping source data clean and the agent safely idempotent.

When extending or debugging the agent, edit `.claude/commands/triage.md` (the prompt) rather than this file. To force a re-run on an issue, delete its report from `triage-reports/`.

## Other agents the data supports

The README's "Card C" refers to a **Compliance Drift** agent (scan `contracts/` against `compliance-policy.md`, open an issue per violation). A **Deploy Risk Watcher** is also natural (on each new entry in `deploys/recent.json`, cross-reference against open incidents). Neither is built yet; both would follow the same shape as `/triage` — a markdown prompt under `.claude/commands/` plus an output convention.

## Running things

There is nothing to build, lint, or test. Operations are:

- `/triage` — run the triage agent once
- `/loop 30m /triage` — local always-on (interval is tunable; omit it for model-paced)
- `/schedule` — remote cron routine (requires the repo pushed to GitHub first)

Time references in issues and deploys are absolute UTC ISO-8601. When reasoning about "recent" deploys vs. an issue's `opened_at`, compare timestamps directly — do not assume "today" matches anything in the data.
