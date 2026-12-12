# factory-logs

What the factory did, kept for review.

- `prompts/`: the instructions each agent was given
- `standards/`: the rules the standards reviewer checked against
- `graph/`: the agent graph and runtime plan that ran
- `runs/`: raw run logs (one JSONL line per agent event), status reports sent to the big screen
- `handoffs.log`: one line per handoff between stations
- `gate-report.md`, `review-*.md`: the last automated gate and the two reviewers' verdicts
- `decisions.md`: unclear points in the problem and what the factory decided, with why
- `screenshots/`: browser screenshots from the end-to-end tests, if any

Secret values are replaced with [REDACTED].
Updated 2026-12-12T07:15:24.956Z.
