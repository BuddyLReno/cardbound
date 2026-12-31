# Cardbound hillclimb settings

Read by the `design-hillclimb` skill at the start of a review or climb.

## Council

The judge pool lives in `.delegate/config.json`. The agent building the screen never judges it, so pick the row for the model you are running as:

| Building with | `--judges` |
| --- | --- |
| Claude | `gemini,gpt,grok` |
| Gemini | `claude,gpt,grok` |
| Grok | `claude,gemini,gpt` |
| GPT | `claude,gemini,grok` |

Go by the model, not the CLI: Claude running inside the `grok` CLI is still Claude.

The council is locked for a whole climb. Finish a climb with the model that started it. If the builder has to change, start a fresh council directory with the new row and score the last kept screen twice again.

## Budget

Propose two rounds per climb by default, not four. Keep usage low: do not raise a judge's model or effort, or add rounds, without asking.

## Coverage

Not agreed yet. Settle the screens, themes, window sizes and languages when there is a UI to review, then record them here.

## Setup

- `mise.toml` supplies Node and points the council script at `.agents/skills`. Run `mise trust` once per checkout.
- Judges fail closed in a new clone. After reviewing `.delegate/config.json`, approve it with `node .agents/skills/delegate-setup/scripts/config.mjs write --scope project --cwd "$PWD" .delegate/config.json`.
