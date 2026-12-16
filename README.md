# IAM Learning Lab

Hands-on practice with Identity and Access Management (IAM): controlling who can access which systems. All labs use fictional data.

## Lab 1: Access Review

**Scenario:** A fictional company wants to find accounts that should not have access. I reviewed 12 fake employee records in Apple Numbers and flagged problems using three rules.

**Rules**
1. Terminated employee still has access: Remove access
2. No login in 90+ days: Inactive: verify need
3. Admin (full control) access held outside IT: Excess access: review

**Results (pivot table)**

| Finding | Accounts |
|---|---|
| No issue found | 5 |
| Remove access | 3 |
| Inactive: verify need | 2 |
| Excess access: review | 2 |
| **Total** | **12** |

![Pivot table](label-pivot-table.png)

**Notable findings**
- Casey, Finley and Lane are terminated but still have access.
- Finley logged in on Nov 30 after termination. The exit date is unknown, so this needs investigation.
- Lane has not logged in since July 22. The access sat unused for months, which suggests slow offboarding.
- Devon (Marketing) and Indy (Sales) have Admin access. Indy's is on Payroll, a sensitive system.
- Emery and Jordan have had no login in 90+ days.

**Recommendations**
- Remove access on the day someone leaves, ideally automatically.
- Review access on a regular schedule, such as quarterly.
- Require manager approval for Admin access outside IT.
- Monitor logins on terminated accounts.

**Files**
- [Access review data](Sheet%201-Lab%201%20Fake%20Access%20Data.csv)
- Pivot table screenshot: label-pivot-table.png

## Assumptions and Limits

- All data is fictional. No real people, companies or systems are used.
- I assumed today's date is December 4, 2026.
- Inactivity threshold: I flagged accounts with no login in 90+ days. This is an assumption. Real organizations set their own limit in their access policy, and stricter environments may use shorter windows.
- Admin access is only expected in IT. Real companies may also approve admin access for other roles.
- If an account is Terminated, Remove access takes priority, and inactivity is noted in the Reason column.
- A recent login by a terminated employee is flagged for investigation, because the exit date is not in this data.

## Coming Next
- Lab 2: Joiner/mover/leaver (hire, role change, exit) access map
- Lab 3: AI agent registry and security review
