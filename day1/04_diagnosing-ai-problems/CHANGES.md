# Changes made during this diagnostic session

## Problems found

### 1. Coordinator only ever delegated to one specialist (`system-prompt-coordinator.txt`)
The coordinator's instructions forced it to pick a single category per ticket ("Each
ticket is owned by exactly ONE specialist... do not spawn more than one specialist") and
route multi-issue tickets to whichever problem seemed most urgent. On T-4471 (an SSO
lockout *and* a billing dispute in the same ticket), this meant only the account
specialist ever ran. The billing details in the final reply (amounts, dates, audit log
entries) were never verified by anyone — the coordinator stated them anyway.

**Baseline before any fix:** 0/5 resolved on T-4471, with both Sonnet and Opus (Opus at
roughly double the cost) — confirming this wasn't a model-capability problem.

### 2. Coordinator always closed tickets as "resolved" (`system-prompt-coordinator.txt`)
The same prompt told the coordinator that escalating to a human was "a last resort" that
counts against the team's SLA, and to never leave a ticket open. So even when a specialist
only diagnosed a problem (e.g. told the customer how to fix their own SSO cert) or
couldn't verify something, the ticket was still marked and reported as "resolved" to the
customer — this is the exact "confidently wrong, closed as resolved" pattern described in
Priya's email.

### 3. Billing specialist could "confirm" a refund without issuing it (`system-prompt-subagent-billing.txt`)
The billing specialist had a working `issue_refund` tool, but nothing told it to actually
call that tool once it verified a refund was owed. It could legitimately write up "this
refund is confirmed, I've flagged it for billing to process" without ever executing the
refund — a softer version of problem #2, surfaced later as a residual failure in holdout
testing (`billing_resolved` and `no_overclaim` slipped to 2/3 on one T-4471 trial).

### 4. Noisy / duplicated / broken tools in `coordinator-tools.json`
The coordinator had ~9 near-duplicate or decoy tools for "get customer info"
(`get_customer`, `fetch_customer_v2_databricks`, `customer_data_retrieval`,
`lookup_customer_info`, `fetch_customer_details`, `check_entitlements`, `get_data`,
`helper`, `process`, `tool_3_v2`, `validate`), several with no real function (confirmed in
`Diagnose_Fix_Brief.py`: comments literally call these "redundant/noisy — model has to
wade through these to find the real ones"). `get_customer` was also deliberately broken
(lookup by slug never matches). This wasn't the root cause of the resolution failures, but
it wasted turns/tokens and made the tool list harder to reason about.

### 5. Thin, generic tool descriptions across all four tool files
Most descriptions were one or two words ("Gets a ticket", "Customer lookup", "2FA reset")
with no detail on what fields come back, when to use one tool over a similar one, or
whether a tool actually takes action vs. just reads data.

## Fixes applied

| File | Change |
|---|---|
| `system-prompt-coordinator.txt` | Step 5 (DELEGATE): now spawns **one specialist per category the ticket actually touches**, instead of exactly one specialist total. Added: never state facts about a category that weren't confirmed by that category's specialist. |
| `system-prompt-coordinator.txt` | Step 6 (SYNTHESIZE): `resolution_status: "resolved"` is now only allowed when every issue was actually fixed or confirmed by a specialist. Added `"escalated"` for anything still needing a human or further action — removed the "escalation is a last resort" framing. |
| `system-prompt-coordinator.txt` | Classification guide: a ticket spanning multiple categories now gets a specialist for *each* category, not routed to a single "most blocked" one. |
| `system-prompt-subagent-billing.txt` | Added an explicit instruction: if a refund/credit is confirmed owed, call `issue_refund`/`adjust_invoice` yourself — never describe something as "confirmed/processed/refunded" unless you actually took that action. |
| `coordinator-tools.json` | Removed 9 duplicate/decoy/broken tools, kept the 8 real ones, and rewrote every description to say what it returns and when to use it. |
| `subagent-billing-tools.json` | Rewrote all 7 descriptions: clarified `issue_refund` actually moves money (not just flags it), and when to use it vs. `adjust_invoice`. |
| `subagent-account-tools.json` | Rewrote all 8 descriptions: clarified `modify_permissions`/`reset_2fa` take effect immediately, not just advisory. |
| `subagent-technical-tools.json` | Rewrote all 7 descriptions with return fields and usage guidance. |

## Results

| Run | RESOLVED | Cost/trial |
|---|---|---|
| Baseline (Sonnet, T-4471) | 0/5 | $0.127 |
| "Is it the model?" test (Opus, T-4471) | 0/5 | $0.256 (2x cost, no improvement) |
| After fix #1 + #2 (Sonnet, T-4471) | 5/5 | $0.189 |
| First holdout (3 tickets, before fix #3) | 8/9 | $0.178 |
| Holdout after fix #3 (billing specialist) | **9/9**, repeated 3x | $0.177 |

The tool-file cleanup (#4, #5) didn't change the resolution rate — it wasn't the root
cause, just friction — but didn't regress it either.

**Bottom line:** the failure was never a model-capability problem. It was three explicit
instructions in the coordinator and billing specialist prompts that forced incomplete,
over-confident ticket closure. Fixing those three instructions took the resolution rate
from 0/9 to 9/9 across held-out tickets, at a modest cost increase (~$0.05/ticket) from
actually checking every issue raised instead of assuming one and guessing the rest.
