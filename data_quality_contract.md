# Data Quality Contract: Retail Orders

**Dataset:** retail-orders-raw.csv
**Decision owner:** Sales / Business Head
**Data steward:** Data Analyst
**Source owner:** Order system team
**Check frequency:** Every data load

Owners, thresholds and response times below are proposed and need sign-off.

| Dimension | Rule | Failure threshold | Severity | Escalation action |
|---|---|---|---|---|
| Uniqueness | order_id is unique | Any duplicate | Critical | Block publish; source owner fixes within 1 day. Exact copies may be removed and logged |
| Validity | ISO date from 2025-01-01 to today | Any failing row | High | Quarantine row; notify source owner |
| Validity | quantity is a whole number > 0 | Any failing row | High | Quarantine row; notify source owner |
| Validity | unit_price >= 0 | Any failing row | High | Quarantine row; notify source owner |
| Validity | discount_pct is 0 to 100, not blank | Any failing row | High | Quarantine row; confirm with Finance |
| Completeness | city is filled | Warning above 0%, fail above 5% | Medium | Warn; on fail, source owner investigates within 3 days |
| Consistency | segment, category, status use standard values | Any unmappable value | Medium | Case differences are normalised and logged; unknown values are quarantined |
| Freshness | Latest valid order is at most 7 days old | More than 7 days | High | Mark dashboard stale; notify source owner |

## Publish decision
- Any Critical failure: do not publish.
- Quarantined rows above 5% of unique orders: do not publish.
- Other failures: publish only with a visible warning, approved by the decision owner.

## Escalation path
Data Analyst → Source owner (same day) → Decision owner (if unresolved after 1 working day for Critical, 3 for others).
