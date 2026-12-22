# Maintenance / Cutover Runbook Template

- **Change Ticket / ID:** CHG-XXXX
- **Window (Start – End):** YYYY-MM-DD HH:MM – HH:MM TZ
- **Change Lead:** [Name]
- **Target Systems / Scope:** [e.g., App Tier, Identity/LDAP, Print Services]
- **Freeze / SOX Approval:** [ ] Approved / [ ] N/A

---

## 1. Go / No-Go Gate (T-24 Hours)
- [ ] Pre-flight readiness script executed on all target hosts (`preflight_check.sh`)
- [ ] Full, verified backups confirmed (restorable snapshot/export)
- [ ] Downstream dependency owners notified (DB, Storage, Security, App Ops)
- [ ] Rollback procedure peer-reviewed and time-boxed inside the window

## 2. Execution Schedule
| Step | Time (TZ) | Action | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | HH:MM | Confirm monitoring alerts muted / maintenance mode on | Ops | [ ] |
| 2 | HH:MM | Capture pre-change baseline (services, ports, configs) | Eng | [ ] |
| 3 | HH:MM | Execute primary change / patching batch | Eng | [ ] |
| 4 | HH:MM | Reboot (if required) and verify host return | Eng | [ ] |
| 5 | HH:MM | Post-change functional smoke test | App/Biz | [ ] |
| 6 | HH:MM | Re-enable monitoring & close maintenance window | Ops | [ ] |

## 3. Rollback Triggers & Procedure
**Trigger rollback if any of the following occur:**
- Critical service fails to recover within **15 minutes** of change completion
- Error rate spikes above baseline during smoke testing
- Insufficient window remaining to complete validation before business hours

**Rollback Steps:**
1. Halt remaining batch/wave immediately.
2. Revert configuration / restore snapshot from T-24 verified backup.
3. Re-run smoke test and notify Change Lead + stakeholders.

## 4. Sign-Off
- **Technical Validation:** ____________________  Time: ________
- **Business / App Sign-Off:** _________________  Time: ________
