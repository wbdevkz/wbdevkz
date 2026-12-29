# Which investment survives a 15% budget cut?

*Illustrative board memo for a fictional payments company. All figures and decision thresholds are assumptions for this exercise.*

**Decision requested.** Protect payment reliability, release a small tranche for an AI review pilot, and defer a new distribution channel for one quarter. Revisit the trade-off in six weeks with evidence from Finance, Operations and Engineering.

## Allocation

The annual envelope falls from 120 to 102 million RUB. Existing obligations consume 72 million. That leaves 30 million for change.

| Initiative | Annual request, million RUB | Decision | Accountable lead |
| --- | ---: | --- | --- |
| Payment reliability | 18 | Fund now | Payments engineering lead |
| AI-assisted review | 12 | Release 3 for discovery and hold 9 pending evidence | Operations lead |
| New channel | 20 | Defer | Commercial lead |

The immediate commitment is 93 million including fixed costs. The remaining 9 million stays uncommitted. Funding reliability and the channel together would exceed the available envelope by 8 million.

## Why this order

My working assumption is that retries after timeouts can still cause duplicate postings. Adding a channel would increase exposure. In week one I would ask Operations for reconciled duplicate counts per million payments, customer remediation costs and the age of unresolved cases. Finance should estimate the contribution margin lost by delaying the channel.

If reconciliation disproves this failure mode and the channel has a stronger risk-adjusted return, reopen the allocation before spending the reliability envelope. The channel alone leaves 10 million available.

## Release gates

1. **Payments.** The payments lead owns reconciliation and rollback. Reproduce concurrent retries and a lost acknowledgement. Require one debit per successful request key and a balanced ledger. Stop rollout on an unexplained mismatch. [Run the concurrency exercise](https://github.com/wbdevkz/java-backend-lab). The exercise covers one wallet. A production release also needs settlement reconciliation across systems.
2. **AI review.** Start in shadow mode with no authority to block a transaction. Compare reviewer time and missed cases against the existing process on the same labelled cases. Review errors by segment. Release the remaining 9 million only if the pilot reduces median handling time by at least 15% without worsening missed cases or exposing customer data. If the sample is inconclusive, hold funding. [Inspect missing evidence handling](https://github.com/wbdevkz/multi-agent-banking).
3. **People.** Give each critical service a deputy. In week five, have the deputy lead a recovery drill while the primary owner observes. Track unresolved dependencies in the [delivery review exercise](https://github.com/wbdevkz/delivery-review).

At week six, bring the board a one-page comparison of actual exposure, pilot results, forgone margin and the next reversible commitment.
