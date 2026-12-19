# context-engines-physical-ai-talk

Talk repo for the AI Council 2027 physical AI proposal: a context engine (ontology, graph, routed stores, per-agent working copies) running on Hexi, a six-legged ROSpider robot, with a before-and-after fetch-and-carry demo, its code and a setup checklist.

Temp and scratch files go in this repo's git-ignored `tmp/`.

Stack: python (conventions: ~/.claude/rules/languages/python.md, loaded when matching files are present)

## Related repositories

This repo holds the demo, the code and the published research. Three others own the rest; ask them by issue.

| Repository | What it owns |
|---|---|
| `talks-knowledge` | The abstract and its source table (`abstracts/ai-council-2027/d-context-engine-physical-ai.md`), the corpus copy of the research sweep (`talks/2026-12-19_physical-ai-context-sweep.md`), the talk register |
| `conference-management` | Event facts: `events/registry.yaml` and `events/cfp_pipeline.yaml` |
| `conference-knowledge` | Venue and logistics notes |

This talk stands alone: do not link this repo to any other talk's repo (Michael, 2026-12-19).

## Public repository

Everything here is public. American English, no em-dashes, and never the name of a client or consulting firm.
Before committing `README.md` or `docs/`, run
`python3 ~/repos/workflow/llm-coding-workflow/scripts/check_american_english.py --published`.

## Tracking

- OKR: 2026q4.G...; TALK.WIN (KR cfp-pipeline)
- Hecaton tier: active
- Terminal at login: yes
- Created by: talks-knowledge
