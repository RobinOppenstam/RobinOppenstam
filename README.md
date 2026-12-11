<a href="https://www.hexitlabs.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Robin Oppenstam. I turn manual work into systems that run." width="100%">
  </picture>
</a>

### Applied AI engineer. I build agents and automated workflows, and I run them in production.

I sold building materials for four years before I wrote software for a living. I still start the same way: find out how the work gets done today, then build the system that takes it over.

I run [HexIT Labs](https://www.hexitlabs.com/) and work remotely from Thailand on European hours. **I'm open to subcontracting for consultancies and product teams.** Message me on [LinkedIn](https://www.linkedin.com/in/robin-oppenstam-487466151/).

## Client work

**CellFlow**, a sales CRM with built-in calling. I built it alone, from first commit to production, and about 30 people use it. It joins three telephony providers behind one interface, and an LLM transcribes and summarises the calls.

**An AI study coach** for university students, where I'm lead developer. It answers from each student's own material with citations, routes between Anthropic, OpenAI and Gemini, and keeps internal agents behind evaluation suites. It's in internal testing ahead of beta.

## How I ship

I set the goal and approve the release. In between, a coordinator agent runs a team of coding agents.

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
