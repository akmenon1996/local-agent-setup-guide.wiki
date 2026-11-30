# Local writing and small thinking

Local models can help with short drafts, rewrites, summaries, extraction and bounded low-stakes questions, alongside coding. Use the [local-work-router skill](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/skills/local-work-router/SKILL.md) and [workflow guide](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/local-workflows.md).

```sh
./local-task --ensure --mode writing --label 'Short source summary' --max-tokens 256 < task.txt
./local-task --mode reasoning --label 'Check a small argument' --max-tokens 256 < reasoning-task.txt
```

Both modes use the instrumented worker and shared usage ledger. The guide still checks the source, factual caveats, omissions and explanation; a valid schema or correct final option does not prove the reasoning is sound. Keep arithmetic, eligibility and ranking in deterministic tools.

## Actual trial result

Six short synthetic tasks on the installed 9B model produced three accepted proposals and three requiring guide repair. A single targeted correction then failed and was rejected. One rewrite dropped an original date; an option answer was correct with a false justification; a retry confused which of3seconds and4seconds was faster. These findings support bounded supervised use, not a general reliability or savings claim. See [the dated evaluation](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/evaluations/2026-11-29-writing-reasoning.md).

## Improve without expensive loops

Use compact tasks, explicit relevant files, small output budgets and independent acceptance checks. Preserve originals when summarizing. Stop after one unsuccessful targeted correction, or repair directly when that is cheaper. The weekly review can research one useful technique and run at most two bounded baseline trials when there is a reason. Research findings and private workflow outcomes belong in the private brain; only reviewed reusable guidance belongs here.

[[Model review process|Model-reviews]] · [[First setup|Getting-started]]
