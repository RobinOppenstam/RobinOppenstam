<a href="https://www.hexitlabs.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Robin Oppenstam. Independent Applied AI Engineer. AI agents for the work you repeat." width="100%">
  </picture>
</a>

## Independent Applied AI Engineer

I’m Robin Oppenstam, founder of [HexIT Labs](https://www.hexitlabs.com/). I build AI agents, automate workflows and run the systems I ship. Four years in sales taught me how easily useful information gets lost between a call, a CRM and the next meeting.

I work directly with companies and as a subcontractor for consultancies and product teams. I’m based in Thailand (UTC+7) with European overlap. I work in English and Swedish.

[Discuss a workflow](https://www.hexitlabs.com/#contact) · [Consultant profile (PDF)](https://www.hexitlabs.com/studio/robin-oppenstam.pdf) · [LinkedIn](https://www.linkedin.com/in/robin-oppenstam-487466151/)

## Selected work

**[CellFlow](https://www.hexitlabs.com/work/cellflow) · In production · Sole engineer**

Around 30 people use this sales CRM. I integrated three telephony providers and built a workflow that turns calls into meeting briefs. If the summary arrives after a rep has written a note, the rep’s note wins.

**[AI study coach](https://www.hexitlabs.com/work/study-coach) · Internal testing · Lead developer**

I lead a five-person team building a study coach that cites each student’s own material. I built routing across Anthropic, OpenAI and Gemini with per-student cost controls. Eight evaluation suites cover the internal agents.

**[Proposal pipeline](https://www.hexitlabs.com/work/proposal-pipeline) · Internal tool**

One company website becomes three working proposals. Claims need supporting quotes. Checks send errors back for correction, and a person reviews the results before outreach.

## How I ship

I set the goal, check the integrated result on staging and approve the release. A coordinator agent handles the work between those steps.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/orchestration-dark.svg">
  <img src="assets/orchestration-light.svg" alt="I set the goal. A coordinator agent plans a task graph, hands out work to builder agents on their own branches, and merges what passes. An AI reviewer and CI must both pass, or the work goes back. Then staging, my approval and production." width="100%">
</picture>

- **Agents don't collide.** Each one gets a small task, a set of files and its own branch. Tasks that touch the same files run in order.
- **Each job gets the right model.** A stronger model plans and coordinates, lighter ones build, and a separate reviewer scores the result. If the reviewer is down, a model from another vendor takes over.
- **No agent can lower the bar.** Changes to the tests and rules behind the gate are never merged automatically.

## Open source

| Project | What it does |
|---|---|
| [**sema-evals**](https://github.com/RobinOppenstam/sema-evals) | Tests whether AI agents notice that a definition has changed before they act on it. [See the results](https://robinoppenstam.github.io/sema-evals/). |
| [**Vigil**](https://github.com/hexitlabs/vigil) | Checks what an AI agent is about to do and blocks the dangerous calls. 22 rules, no dependencies, under 2 ms. |
| [**Sema**](https://github.com/emergent-wisdom/sema) | Shared definitions for multi-agent systems. I'm a contributor, and wrote its Claude Code enforcement hook. |
| [**claude&#8209;ralph**](https://github.com/RobinOppenstam/claude-ralph) | Runs Claude Code in a loop until every item in a spec is done. A port of [snarktank/ralph](https://github.com/snarktank/ralph). |
| [**HexOS**](https://github.com/hexitlabs/hexos) | Self-hosted runtime for teams of AI agents on Telegram, Slack and more. Built on OpenClaw. |

I also built a multi-agent system that audits code on its own. Its findings have earned [13 paid vulnerability reports](https://hackenproof.com/hackers/oppenstam-robin), four of them critical.

<sub>TypeScript · Python · React · Cloudflare Workers · Postgres · Claude Code</sub>
