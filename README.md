# patch-readiness-and-cutover-kit
Non-destructive Linux pre-flight readiness script paired with reusable Go/No-Go cutover runbook and RAID log templates.
# Patch Readiness & Cutover Governance Kit

A lightweight, NDA-safe toolkit for running **predictable, auditable maintenance windows**—built for hybrid Linux/Windows environments, ERP/LDAP cutovers, and pre-freeze patching cycles.

## The Problem
Teams routinely enter high-stakes maintenance windows with scattered spreadsheets, unverified disk/service headroom, missed cross-team dependencies, and unclear rollback triggers—leading to unplanned downtime or delayed SOX approvals.

## What's Inside
| File | Purpose |
| :--- | :--- |
| [`scripts/preflight_check.sh`](scripts/preflight_check.sh) | Non-destructive Bash script verifying root disk headroom, available memory, and critical `systemd` services before patching or cutover. |
| [`templates/cutover_runbook_template.md`](templates/cutover_runbook_template.md) | Standardized Go/No-Go checklist, time-boxed execution schedule, validation steps, and rollback triggers. |
| [`templates/raid_log_template.csv`](templates/raid_log_template.csv) | Ready-to-import Risks, Assumptions, Issues, and Dependencies tracker for cross-functional delivery. |

## Quick Start
```bash
chmod +x scripts/preflight_check.sh
./scripts/preflight_check.sh
