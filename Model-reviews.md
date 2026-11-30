# Review better local coding models

Use [the model maintenance guide](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/model-maintenance.md), [reusable review prompt](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/templates/model-review-prompt.txt) and [comparison scorecard](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/templates/model-comparison.csv).

## Regular research

A weekly check is a useful starting cadence. Search dated primary model cards, releases and runtime documentation since the last successful review. Accessible firsthand X reports can provide leads; verify important claims and state when a source cannot be accessed. Shortlist at most three plausible models and recommend at most one challenger for evaluation.

Cloning the repository creates no schedule. Configure your own weekly heartbeat in your timezone. Keep this research separate from the hourly usage collector, which does not load models or perform research. Stay quiet on unchanged, non-actionable results.

## Evidence before a switch

Compare the baseline and challenger on the same bounded coding tasks and independent acceptance tests, with comparable budgets and model-appropriate prompt framing. Measure time to accepted result, guide repairs, practical memory pressure, exact artifact/runtime compatibility, license and storage costs. Repeat promising results. Record unknowns rather than filling gaps with estimates.

Research monitors do not download weights or promote models. Once evaluation is authorized and supports a change, test under a separate alias, update the model/framing/configuration consistently, verify an actual instrumented call and dashboard review outcome, and preserve the previous working configuration for rollback.

Newer releases, leaderboard scores and local output token counts alone are insufficient reasons to switch. No token or dollar savings are established by these counts.
