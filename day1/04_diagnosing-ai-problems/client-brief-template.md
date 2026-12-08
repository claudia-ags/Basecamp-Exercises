# Client Brief — Meridian Support Pilot

*One page. Fill every line. This is what Priya takes to her leadership.*

---

**Client & pilot**
Meridian — an AI agent that triages and resolves customer support tickets (a coordinator routing to billing / technical / account specialists). Live 3 weeks; closing tickets that aren't actually resolved.

**What's actually breaking it**
*(Name it plainly. Not the model — the system around it.)*

It's not the model — it's two rules we gave the coordinator that made it hand out confident, incomplete answers on purpose. First, it was told to treat every ticket as belonging to exactly one specialist, even when a customer raised two separate problems (e.g. an SSO lockout *and* a billing dispute). So on a mixed ticket, the coordinator picked one issue, ignored the other, and then wrote a confident-sounding answer about the issue it never actually checked — stating dollar amounts and dates that nobody on our side had verified. Second, it was told to always close tickets as "resolved" and treat escalating to a human as a failure. So even when a problem wasn't actually fixed — just explained, or handed back to the customer to finish themselves — it got marked and reported to the customer as resolved. That combination is exactly what you saw: confidently wrong answers, and tickets closed that weren't actually done.

**The fix**
*(What we changed, and where. Which prompt, which tool, which line.)*

We changed the coordinator's instructions (its system prompt) — no code, no model change. Two edits: (1) it now hands a ticket to every specialist the ticket actually needs, not just one, so a ticket with both a login problem and a billing problem gets both checked by the people with the tools to verify them; (2) it's now only allowed to mark a ticket "resolved" when every issue the customer raised was actually fixed or confirmed by a specialist — anything that still needs a human or further action gets escalated instead of papered over.

**Proof**
*(Before → after. Quality score moved from ____ to ____. Cost held at / dropped to $____ per run.)*

On ticket T-4471 (the one that landed on your desk): before the fix, the agent resolved it **0 out of 5** times, running it five separate times to be sure it wasn't a fluke. After the fix: **5 out of 5**. We then re-ran it against two other tickets it had never been tuned on, to make sure we didn't just patch this one case — combined, those three tickets went from **0 out of 9** resolved to **9 out of 9**, confirmed stable across three separate re-runs. Cost per ticket went from $0.13 to $0.18 — checking a second specialist when needed costs more, but it's the difference between an answer and a guess.

**What it would take**
*(Rough scope, and the constraint to hit — e.g. stay within current per-ticket cost.)*

This was a same-day instruction change with no new infrastructure. To take it to production: re-run the full holdout suite across a broader ticket sample, watch the one remaining soft spot (one of nine holdout trials still slipped on verifying a refund amount before claiming it), and monitor live resolution rate for the first couple of weeks. No budget ask beyond the modest per-ticket cost increase above.

**The objection we'll get**
*("Why not just use a better model?" — answer it with the numbers above.)*

We tested that directly before touching anything: we ran the identical failing ticket on a bigger, more expensive model. It still resolved **0 out of 5** times — at roughly double the cost per ticket ($0.26 vs. $0.13). A smarter model doesn't fix a bad instruction; it just follows the bad instruction more expensively. The fix wasn't a smarter model, it was telling the system it's allowed to check more than one thing and only claim "resolved" when it actually is.


