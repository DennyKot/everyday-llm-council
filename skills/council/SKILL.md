---
name: council
description: Everyday LLM Council for Claude Code. Council / consortium debate. Several agents with distinct personas (e.g. architect, skeptic, security/cost reviewer, domain expert, customer) each answer a question on their own, then critique and rank each other's anonymized answers over rounds, and a Judge/Synthesizer merges the strong points, resolves conflicts and tallies votes into one final answer. A simple everyday version inspired by Andrej Karpathy's llm-council; no API keys. Use when the user says "council", "debate", "consortium", "panel of experts", "multiple perspectives then decide", or wants a high-stakes choice (naming, architecture, strategy, positioning, trade-offs) stress-tested from several angles.
---

# Council debate

A structured multi-agent debate in three stages (after karpathy/llm-council: first opinions → anonymous peer
review and ranking → chairman synthesis), extended with personas and an optional rebuttal round.

Invoking this skill is the user's explicit request to spawn subagents: use the Agent tool for the council members.

## 0. Frame (you, no agents)

1. Restate the **question** and the **deliverable** in one or two lines (e.g. "a ranked shortlist of 5 titles
   with a subtitle each").
2. Gather the **context** the members need: read the relevant files, README, or the user's brief yourself, and
   condense it into a context block (≤ 400 words). Members start cold; everything they need goes in their prompt.
3. Write **scoring criteria** (3–6, weighted) that the judge and reviewers will use.
4. Pick **3–5 personas** suited to the question. Each persona has a name, a lens, and what it is suspicious of.
   Always include one **Skeptic / Devil's advocate**. Examples:
   - Engineering: Architect, Skeptic, Security reviewer, Cost/Ops reviewer, Maintainer.
   - Product naming / marketing: Marketplace SEO strategist, Brand/naming expert, Target customer (e.g. the parent
     buying it), Competitor analyst, Skeptic (trademark, clichés, policy).
   - Strategy: Operator, Finance, Customer advocate, Skeptic, Long-term visionary.
5. Defaults: 4 members + judge, 1 critique round. Use `rounds: 2` (an extra rebuttal) only for contested,
   high-stakes questions. If the user named personas, rounds or the judge's rule, use theirs.

Tell the user the framing (question, personas, criteria) in a few lines, then proceed without waiting unless
something essential is unknown.

## 1. First opinions (parallel)

Spawn every member **in one message** (parallel Agent calls, `subagent_type: general-purpose`). Members may use web
search when facts matter (market data, competitors, current trends). Prompt template:

```
You are <PERSONA>, a member of an expert council. Your lens: <LENS>. You distrust: <SUSPICIONS>.
QUESTION: <question>
DELIVERABLE: <deliverable>
CONTEXT: <context block>
CRITERIA: <criteria with weights>
Work independently. Research if useful (cite sources briefly). Answer in ≤ 450 words:
1. Your proposal (concrete, in the deliverable's format).
2. Why it wins on each criterion.
3. The biggest risk of your own proposal.
```

## 2. Peer review (parallel)

Anonymize the answers as **Response A, B, C…** (shuffle the order; strip persona names so nobody favors a
colleague). Write them to one file in the scratchpad, then send each member the review prompt in parallel: resume the
same members with SendMessage (cheaper; they keep their persona) and tell them to judge their own answer as harshly as
the others; spawn fresh reviewers only if the members can't be resumed. Also pass on any fact errors you spotted
(e.g. a false claim several members made). Review prompt:

```
You are <PERSONA> (same lens). Below are anonymized council responses to: <question>.
<Response A … Response N>
CRITERIA: <criteria>
1. For each response: its strongest point and its most serious flaw (2 lines each).
2. Items worth stealing from any response (be specific).
3. Your FINAL RANKING, best first, on its own line exactly as:  RANKING: C > A > B > D
4. If you would now change your own proposal, give the revised version (≤ 150 words).
```

Tally the rankings yourself: average rank per response (1 = best). Note where members disagree strongly.

**Optional rebuttal round** (`rounds: 2`): send each member the critiques of their own response and the tally; ask
for a final ≤ 200-word defended or revised proposal.

## 3. Judge / Synthesizer (one agent)

If the revised proposals have converged, judge it yourself; otherwise spawn one Judge with: the question, criteria, all first opinions
(now with persona names), all reviews, the tally and any rebuttals:

```
You are the council's Chairman. Do not average; decide.
- Merge the strongest points; drop ideas the council showed to be flawed.
- Resolve each disagreement explicitly: state it, pick a side, say why in one line.
- Respect the vote tally but you may overrule it with a stated reason.
Output:
1. FINAL ANSWER in the deliverable's format.
2. Scorecard: top options × criteria (1–5), total weighted.
3. Key disagreements and how they were resolved.
4. Dissent: the best minority view worth keeping in mind.
5. Next steps / what to verify (facts the council couldn't confirm).
```

## 4. Report to the user

Give the Judge's final answer first, then the scorecard and tally (a compact table), the resolved disagreements, the
dissent, and next steps. Keep the raw member transcripts out of the reply unless asked; offer to save them. If the
result is meant for others (a team, a decision doc), save it as a markdown file the user names or in the
scratchpad and say where.

## Rules

- Members never see persona names of the responses they review (anonymity is what makes the ranking honest).
- Each member must be concrete: no "it depends" without a pick.
- Facts members claim (search volumes, trademarks, competitor data) are flagged as unverified unless cited.
- Cost: 2 × members + 1 agent calls per round. Don't exceed 5 members or 2 rounds unless the user asks.
