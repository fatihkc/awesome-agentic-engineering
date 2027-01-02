# Awesome Agentic Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Building and shipping software by directing AI coding agents across the development lifecycle.

Agentic engineering is the discipline of building and shipping software by directing AI coding agents across the development lifecycle: the engineer sets the goal, delegates to agents, and reviews and verifies what they produce. This list collects the highest-signal resources for learning it, from coding agents and harnesses to loop and context engineering, spec-driven development, evals, and real production case studies. It is maintained by Fatih Koc (https://fatihkoc.net), with a bias toward resources that hold up in real engineering practice rather than hype. Contributions are welcome. It also lives as a browsable site at <https://awesomeagenticengineering.com>.

## Contents
- [Start here](#start-here)
- [Foundations](#foundations)
- [Coding agents and tools](#coding-agents-and-tools)
- [Books](#books)
- [Courses](#courses)
- [Podcasts](#podcasts)
- [Blogs and newsletters](#blogs-and-newsletters)
- [Essays and writing](#essays-and-writing)
- [Videos and talks](#videos-and-talks)
- [Case studies and in practice](#case-studies-and-in-practice)
- [Communities](#communities)
- [How this list is maintained](#how-this-list-is-maintained)

## Start here
A short on-ramp. Start with the framing in Foundations, learn to direct one agent well with the three guides here, then watch it run in production in Case studies and in practice.
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) - How to actually direct a coding agent: workflows, context files, permissions, patterns.
- [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) - Twelve principles for reliable, production-grade LLM software.
- [Designing agentic loops](https://simonwillison.net/2025/Sep/30/designing-agentic-loops/) - Loop engineering: goals, tools, and safety constraints so an agent can iterate toward a solution.

## Foundations
A small set of the seminal work underneath agentic coding. Background, not the whole research pile.
- [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) - Keynote framing the Software 3.0 shift and how to choose autonomy levels when delegating to AI. By Andrej Karpathy.
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) - Distinguishes workflows from agents and catalogues composable patterns (prompt chaining, routing, orchestrator-workers). By Anthropic.
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) - The interleaved reason-and-act loop where a model alternates thought traces with tool actions, the primitive under most coding agents. Yao et al. (2022).
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) - The benchmark of 2,294 real GitHub issues that anchors how coding-agent progress is measured. Jimenez et al. (2023).
- [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) - Shows a purpose-built agent-computer interface for navigating repos, editing, and running tests sharply improves performance. Yang et al. (2024).

## Coding agents and tools
- [Claude Code](https://claude.com/product/claude-code) - Anthropic's agentic coding tool that runs in the terminal, IDE, and CI, understands a codebase, and executes edits, tests, and Git workflows.
- [OpenAI Codex CLI](https://github.com/openai/codex) - Open-source lightweight coding agent that runs locally in the terminal with sandboxed execution. By OpenAI.
- [Grok Build](https://cursor.com/) - AI code editor and agent for building software across desktop, CLI, and mobile, formerly Cursor, now part of SpaceX.
- [Aider](https://github.com/Aider-AI/aider) - Open-source terminal pair-programming agent that edits code in a local Git repository using an LLM of choice.
- [Cline](https://github.com/cline/cline) - Open-source autonomous coding agent available as an IDE extension, CLI, and SDK.
- [Pi](https://pi.dev) - Minimal, provider-agnostic coding agent harness designed to be extended and adapted to a team's own workflows rather than boxed into one UI, now powering other agents such as OpenClaw. By Mario Zechner and Armin Ronacher (Earendil).
- [OpenHands](https://github.com/OpenHands/OpenHands) - Open-source, self-hostable platform for running coding agents and automations.
- [Model Context Protocol](https://modelcontextprotocol.io/) - Open standard for connecting coding agents to external tools, data, and workflows. By Anthropic.
- [prdmanager](https://github.com/centurionhq/prdmanager) - Self-hosted work orders traced from business case to commit, so coding agents build with the reason in front of them. By Centurion.

## Books
- [AI-Assisted Programming](https://www.amazon.com/AI-Assisted-Programming-Planning-Testing-Deployment/dp/1098164563) - Using AI dev tools across the lifecycle: requirements, planning, design, coding, debugging, testing, deployment. By Tom Taulli (O'Reilly).
- [Beyond Vibe Coding](https://www.amazon.com/Beyond-Vibe-Coding-AI-Era-Developer/dp/B0F6S5425Y) - Moving from rapid AI prototyping to disciplined AI-assisted engineering: prompting, review, and shipping production software. By Addy Osmani (O'Reilly).
- [Vibe Coding: Building Production-Grade Software With GenAI, Chat, Agents, and Beyond](https://www.amazon.com/Vibe-Coding-Building-Production-Grade-Software/dp/1966280025) - Practices for building production software using generative AI and autonomous coding agents. By Gene Kim and Steve Yegge.
- [Vibe Engineering](https://www.manning.com/books/vibe-engineering) - An end-to-end process for AI-augmented development: agentic coding, validating AI-generated code, refactoring, and team collaboration. By Tomasz Lelek and Artur Skowronski (Manning).
- [AI-Assisted Coding: The Practical Guide](https://www.sap-press.com/ai-assisted-coding_6058/) - AI pair programming with tools like Copilot, Ollama, and Aider, covering prompts, generation, testing, and local models. By Kofler, Oggl, and Springer (Rheinwerk).
- [Agentic Coding with Claude Code](https://github.com/PacktPublishing/Agentic-Coding-with-Claude-Code) - Directing Claude Code as a development platform: context engineering, memory files, slash commands, hooks, MCP, and subagents. By Eden Marco (Packt).

## Courses
- [Claude Code: A Highly Agentic Coding Assistant](https://www.deeplearning.ai/courses/claude-code-a-highly-agentic-coding-assistant) - Free short course on Claude Code best practices: codebase exploration, planning, testing, refactoring, and MCP. (DeepLearning.AI and Anthropic)
- [Spec-Driven Development with Coding Agents](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents) - Writing project constitutions and feature specs to guide agents through a plan, implement, verify workflow. (DeepLearning.AI and JetBrains)
- [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) - Free course on integrating Claude Code into a workflow: tools, context, plan mode, custom commands, hooks, SDK, and MCP. (Anthropic Academy)
- [Claude Code: Software Engineering with Generative AI Agents](https://www.coursera.org/learn/claude-code) - Orchestrating Claude Code across Git worktrees with CLAUDE.md context, reusable commands, subagents, and QA patterns. By Jules White (Vanderbilt, Coursera).
- [Learn Grok Build](https://docs.grok.com/build/agents-window/learn) - Official tutorials for Grok Build (formerly Cursor) on AI foundations, coding with the agent, and reviewing and testing agent-generated code.

## Podcasts
- [The AI Native Dev](https://tessl.io/podcast/) - AI-native software development: coding agents, spec- and context-driven development, and running the SDLC with agents. Hosted by Guy Podjarny and Simon Maple.
- [Latent Space](https://www.latent.space/podcast) - Technical interviews for AI engineers with recurring deep dives on coding agents and harnesses (Claude Code, Cursor, Codex, Devin). Hosted by swyx and Alessio Fanelli.
- [The Pragmatic Engineer Podcast](https://newsletter.pragmaticengineer.com/podcast/archive) - Engineering interviews including Boris Cherny on building Claude Code and Kent Beck on TDD with agents. Hosted by Gergely Orosz.
- [The Every Podcast](https://podcasts.apple.com/us/podcast/ai-i/id1719789201) - Builders walking through their workflows, including shipping features with Claude Code and other agentic tools, formerly AI & I. Hosted by Dan Shipper and Natalia Quintero (Every).
- [Agentic Coding Today](https://podcasts.apple.com/us/podcast/agentic-coding-today/id1878647688) - Short-form show tracking coding agents like Claude Code and Codex: workflows, patterns, and what works versus hype.

## Blogs and newsletters
- [Simon Willison's Weblog](https://simonwillison.net/) - Near-daily hands-on writing on coding agents (Claude Code, Codex), model releases, and agentic engineering patterns.
- [Peter Steinberger](https://steipete.me/) - Field notes on agentic engineering workflows, Claude Code setups, and shipping code by directing agents.
- [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/) - Engineering newsletter with recurring coverage of AI coding tools, adoption data, and how teams ship with agents. By Gergely Orosz.
- [Anthropic Engineering Blog](https://www.anthropic.com/engineering) - Posts on Claude Code, harness design for long-running development, parallel agents, and coding-agent evals.
- [Exploring Generative AI](https://martinfowler.com/articles/exploring-gen-ai.html) - Ongoing Thoughtworks memo series on harness engineering, context engineering, and spec-driven development. By Birgitta Boeckeler and colleagues.
- [Geoffrey Huntley](https://ghuntley.com/) - Writing on building and running coding agents, loop-based methods (the ralph loop), and software-factory workflows.

## Essays and writing
- [Agentic Coding Recommendations](https://lucumr.pocoo.org/2025/6/12/agentic-coding/) - Field-tested advice on language choice, tool speed, logging, and codebase structure that make coding agents effective. By Armin Ronacher.
- [Revenge of the Junior Developer](https://sourcegraph.com/blog/revenge-of-the-junior-developer) - Six overlapping waves from completions to autonomous agents, agent clusters, and agent fleets. By Steve Yegge.
- [How the Claude Code Team Does Code Review](https://claude.dev/blog/solving-code-review-at-anthropic/) - Layered automation, including Claude reviewing its own work and a merge queue, cut human diff-reading time while merged pull requests more than doubled and the revert rate fell over 40 percent. By Addy Osmani, Morgan Westlee Lunt, and Qing Wang.
- [Ralph Wiggum as a Software Engineer](https://ghuntley.com/ralph/) - The Ralph technique: running a coding agent in a bash loop that repeatedly feeds one prompt, with progress persisted to files and git. By Geoffrey Huntley.
- [Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md) - Intentional compaction and a research, plan, implement workflow for coding agents in large legacy codebases. By Dex Horthy.
- [Not All AI-Assisted Programming Is Vibe Coding](https://simonwillison.net/2025/Mar/19/vibe-coding/) - Distinguishes unreviewed vibe coding from professional AI-assisted engineering where you review, test, and can explain the code. By Simon Willison.

## Videos and talks
- [Claude Code and the Evolution of Agentic Coding](https://www.youtube.com/watch?v=Lue8K2jqfKk) - How coding agents differ from autocomplete and how agentic coding workflows are evolving. By Boris Cherny (Anthropic).
- [No Vibes Allowed: Solving Hard Problems in Complex Codebases](https://www.youtube.com/watch?v=rmvDxxNubIg) - The Research, Plan, Implement workflow and intentional context compaction for coding agents in large codebases. By Dex Horthy.
- [Engineering Practices That Make Coding Agents Work](https://www.youtube.com/watch?v=owmJyKVu5f8) - Concrete practices, testing, and verification patterns for reliable results from Claude Code and Codex. By Simon Willison.
- [The New Code: Specifications as the Fundamental Unit of AI-Era Programming](https://www.youtube.com/watch?v=8rABwKRsec4) - Argues written specs, not code, become the primary artifact when directing AI. By Sean Grove (OpenAI).
- [Agentic Coding: The Future of Software Development with Agents](https://www.youtube.com/watch?v=nfOVgz_omlU) - Hands-on experience running Claude Code: tooling, permissions, and language choices for agentic coding. By Armin Ronacher.

## Case studies and in practice
- [How Claude Code Is Used in Practice](https://www.anthropic.com/research/claude-code-expertise) - Analysis of roughly 400,000 real sessions: success rates, the human and agent split between planning and execution, and how outcomes vary by expertise. By Anthropic.
- [Case Study: Refactoring at Scale with Agents](https://codescene.com/blog/case-study-refactoring-at-scale-with-agents) - Coding agents refactoring a 300,000-line C codebase from a Code Health of 5.6 to 10.0 over three weeks for about $4,000 in tokens, using a deterministic quality signal and frame-exact replay verification. By Adam Tornhill (CodeScene).
- [WhatsCode: Large-Scale GenAI Deployment at WhatsApp](https://arxiv.org/abs/2512.05314) - 25 months of agentic coding at WhatsApp: over 3,000 accepted code changes and privacy-verification coverage rising from 15 to 53 percent. Mao et al. (Meta).
- [AWS Emulator and the Engineer's Job When Agents Write the Code](https://www.allthingsdistributed.com/2026/11/aws-emulator-and-the-engineers-job-when-agents-write-the-code.html) - Agents wrote fidelity tests against live AWS, then built an open-source emulator from 400+ API models that must pass those same tests, with merge gates and adversarial security agents reviewing every change. By Swami Sivasubramanian, guest post on Werner Vogels' All Things Distributed.
- [Harness Engineering: Leveraging Codex in an Agent-First World](https://openai.com/index/harness-engineering/) - A three-person team's five-month, roughly one-million-line, 1,500-pull-request internal product built entirely by Codex, with humans designing the harness instead of writing code. By Ryan Lopopolo (OpenAI).
- [Redesigning Source Control at Anthropic](https://www.anthropic.com/research/redesigning-source-control) - How a seven-person team replaced git with Scion, a centralized, content-addressed version control system built for agents and CI rather than offline developers, as daily monorepo merges grew from 2,500 to over 30,000 in four months. By Anthropic.
- [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust) - Agents drafted the Rust port of the production Messages API in about a week, then chased down behavioral mismatches against shadowed live traffic, cutting CPU per request by roughly 70 percent. By Anthropic.

## Communities
- [Grok Community Forum](https://forum.cursor.com/) - Official forum for the Grok Build coding agent (formerly Cursor): agent workflows, model comparisons, and rules configuration.
- [Latent Space Discord](https://www.latent.space/p/community) - AI engineering community with channels for agents, evals, and coding tools, plus a weekly paper club.
- [Aider Discord](https://discord.com/invite/Y7X7bhMQFV) - Community for the Aider CLI pair-programming agent where users share configurations, model choices, and workflows.
- [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/) - Subreddit on Claude and Claude Code: agentic coding workflows, configurations, and results.
- [r/ChatGPTCoding](https://www.reddit.com/r/ChatGPTCoding/) - Tool-agnostic subreddit for AI-assisted and agentic coding (Claude Code, Cursor, Aider, and more).

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). Open a pull request with resources that clear the bar, and the maintainer will review and merge them.

## How this list is maintained
Every entry on this list is chosen and merged by a human. It is also partly maintained by the discipline it documents. Each week a curation agent (the [weekly-curator skill](.claude/skills/weekly-curator/SKILL.md)) drafts a pull request: it scans for newly-published, in-scope resources and checks the existing links for rot. The maintainer reviews and merges every change by hand, so nothing lands without a human. The agent does the legwork; the judgment stays human. This list is deliberately bounded: each section holds only its best entries (a per-section cap, enforced in CI), so a new resource earns its place by beating one already here. Every merged change is recorded in the [changelog](CHANGELOG.md), and a release is cut from it on the first of each month. Stars do not send notifications on GitHub, so to follow what gets added, use Watch, Custom, Releases, or subscribe to the [releases feed](https://github.com/fatihkc/awesome-agentic-engineering/releases.atom).
