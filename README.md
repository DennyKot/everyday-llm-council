# Everyday LLM Council for Claude Code

**Ask a council of AI experts. Get one ranked decision. No API keys.**

`everyday-llm-council` is a free, open-source **Claude Code skill** that runs a multi-agent debate on any question.
Several expert personas (architect, skeptic, security reviewer, customer…) answer on their own, **anonymously
peer-review and rank** each other's answers, and a **chairman** merges the best points into one final decision,
with a scorecard and the strongest dissenting view.

> Inspired by Andrej Karpathy's [**LLM Council**](https://github.com/karpathy/llm-council), made simple for everyday
> use. This is a community project. It is not affiliated with Andrej Karpathy or Anthropic.

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757)](https://docs.claude.com/en/docs/claude-code/skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Why use it

| | Karpathy's llm-council | **Everyday LLM Council** |
|---|---|---|
| Runs where | Local web app (FastAPI + React) | Inside Claude Code, as one `SKILL.md` |
| Models | Several LLMs via OpenRouter | Claude subagents with distinct **personas** |
| Setup | API keys, Python, Node | **None**: copy one folder |
| Stages | Answer → anonymous review → chairman | Same, plus personas, weighted criteria, an optional rebuttal round |
| Best for | Comparing models | **Everyday decisions**: naming, architecture, strategy, trade-offs |

One model with several perspectives finds holes that one answer misses. Anonymous ranking stops members from
favoring a colleague. The chairman must **decide**, not average the answers.

## Install

**Option 1: Claude Code plugin marketplace**

```text
/plugin marketplace add DennyKot/everyday-llm-council
/plugin install everyday-llm-council@everyday-llm-council
```

**Option 2: copy the skill folder** (gives you the short `/council` command)

```bash
git clone https://github.com/DennyKot/everyday-llm-council.git
# macOS / Linux
cp -r everyday-llm-council/skills/council ~/.claude/skills/council
# Windows (PowerShell)
Copy-Item -Recurse everyday-llm-council\skills\council $HOME\.claude\skills\council
```

For a single project, copy it to `.claude/skills/council` in that repo instead.

> Already have another skill called `council`? Rename the folder (e.g. `everyday-council`) and change the `name:`
> line in `SKILL.md` to match.

## Usage

Type `/council` followed by your question, or just ask Claude to "run a council on…" / "debate this" / "get a panel
of experts":

```text
/council Should we move our monolith to microservices this year?
/council Pick a name for my open-source CLI tool
/council Postgres or MongoDB for an event-sourcing app? Use 2 rounds.
/council Review this pricing page from 5 perspectives: founder, CFO, customer, competitor, skeptic
```

You can set the personas, number of rounds, or the judge's rule in your prompt.

## How it works

1. **Frame:** Claude restates the question and the deliverable, gathers context, writes weighted scoring criteria
   and picks 3–5 personas (always including a **Skeptic**).
2. **First opinions:** each persona answers on its own, in parallel, and may search the web for facts.
3. **Anonymous peer review:** answers are shuffled and relabeled *Response A, B, C…*. Each member critiques all of
   them and outputs a `RANKING: C > A > B > D`. Claude tallies the average rank.
4. **Optional rebuttal** (`rounds: 2`): members defend or revise their answers against the critiques.
5. **Chairman synthesis:** one judge merges the strongest points, resolves each disagreement explicitly, and returns:
   the final answer, a scorecard (options × criteria), resolved disagreements, the best dissent, and next steps.

Cost: about `2 × members + 1` subagent calls per round (default: 4 members, 1 round).

## Example: this skill named itself

The repo name was picked by running `/council` with four personas: SEO strategist, naming expert, target user, and
skeptic.

- Round 1 proposals: `claude-council`, `subagent-council`, `persona-council`.
- The members' web searches found `claude-council` and `llm-council-skill` were already taken several times.
- After anonymous review, all four ranked the same way (`C > A > D > B`), and three of the four separately revised to
  **`everyday-llm-council`**. It keeps the searched phrase "LLM council", adds the "everyday" positioning, and avoids
  looking like an official Karpathy or Anthropic project.
- Dissent kept on record: the skeptic preferred `everyday-council`, which avoids leaning on the "llm-council" name.

## FAQ

**Is this the official LLM Council?** No. It is an independent, simplified take inspired by
[karpathy/llm-council](https://github.com/karpathy/llm-council).

**Does it need an OpenRouter / OpenAI key?** No. It runs on Claude Code's built-in subagents.

**Does it work in Claude.ai or the API?** It is written for Claude Code, but any agent that supports
[Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) and subagents can run it.

**How is this different from asking one prompt for "pros and cons"?** Members work independently, judge each other
without knowing who wrote what, and a chairman has to pick an answer. That catches more blind spots than one answer
listing several angles.

## Contributing

Issues and PRs are welcome: new persona sets, better prompts, and examples of decisions the council got right (or
wrong).

## Credits

- Concept: [LLM Council](https://github.com/karpathy/llm-council) by Andrej Karpathy: first opinions, anonymous
  peer review, chairman synthesis.
- Skill: [DennyKot](https://github.com/DennyKot). License: [MIT](LICENSE).

<sub>Keywords: LLM council, Claude Code skill, Claude skills, multi-agent debate, AI expert panel, subagents,
AI decision making, Karpathy llm-council alternative, agent skills.</sub>
