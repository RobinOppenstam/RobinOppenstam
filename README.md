<a href="https://www.hexitlabs.com/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/hexit-static.png">
    <img src="assets/hexit-labs.svg" alt="HexIT Labs · Robin Oppenstam, independent applied AI engineer. AI agents for the work you repeat." width="100%">
  </picture>
</a>

## Independent Applied AI Engineer

I’m Robin Oppenstam, founder of [HexIT Labs](https://www.hexitlabs.com/). I build AI agents, automate workflows and run the systems I ship. Four years in sales taught me how easily useful information gets lost between a call, a CRM and the next meeting.

I work directly with companies and as a subcontractor for consultancies and product teams. I’m based in Thailand (UTC+7) with European overlap. I work in English and Swedish.

[Discuss a workflow](https://www.hexitlabs.com/#contact) · [Consultant profile (PDF)](https://www.hexitlabs.com/studio/robin-oppenstam.pdf) · [LinkedIn](https://www.linkedin.com/in/robin-oppenstam-487466151/)

## Selected work

**[CellFlow](https://www.hexitlabs.com/work/cellflow) · In production · Sole engineer**

Around 30 people use this sales CRM. I integrated three telephony providers and built a workflow that turns calls into meeting briefs. Advisers receive the context behind each booking in a portal that allocates meetings by area and quota.

**[AI study coach](https://www.hexitlabs.com/work/study-coach) · Internal testing · Lead developer**

I lead a five-person team building a study coach that cites each student’s own material. I built routing across Anthropic, OpenAI and Gemini with per-student cost controls. Eight evaluation suites cover the internal agents.

**[Proposal pipeline](https://www.hexitlabs.com/work/proposal-pipeline) · Internal tool**

One company website becomes three working proposals. Claims need supporting quotes. Checks send errors back for correction, and a person reviews the results before outreach.

## How I ship with coding agents

I define what the change needs to do and how we’ll test it. A coordinator agent maps dependencies so agents can work on separate branches in parallel. Changes that touch the same files run in sequence.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/orchestration-dark.svg">
  <img src="assets/orchestration-light.svg" alt="The coordinator assigns work to coding agents. Failed checks send changes back for revision. Once review and CI pass, I test the merged result on staging and approve the release." width="100%">
</picture>

**Before merge** · Every change needs passing CI tests and a score of at least 4 out of 5 from a separate AI reviewer. If either check fails, the agent gets the feedback and revises the change. Changes to the tests or review rules always require human approval.

**Before release** · I test the complete workflow on staging, including cases where the timing matters. In CellFlow, for example, I check that a late AI summary can fill an empty brief but can’t overwrite a sales rep’s notes. I make the final release decision.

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
