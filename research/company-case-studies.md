# Software factories: company case studies

Compiled 2026-12-21. Scope: who is building them and how. Evidence of effectiveness and tool selection are covered in sibling files.

## Read this first

- **Labels.** SR = self-reported by the company or team. VM = vendor marketing: the publisher sells the tool described or a product built on it (it may still be accurate). IND = independent of the company described. An SR or VM label also applies when a journalist relays company figures.
- **Almost nothing here is independent.** The only independent observations of a factory are Simon Willison's 2025 visit to StrongDM and Every's hands-on verdict on Gas City. No performance number in this file has been externally audited.
- **Not disclosed** means not found in the sources linked for that case; it is not proof that the company never said it elsewhere.
- **Percent-of-PRs figures are not comparable across companies.** See the denominator table near the end.
- Pages were read through a summarising fetch tool; key passages on seven cases (StrongDM, Stripe, Runway, Intercom, PostHog, LaunchDarkly, HumanLayer) were also checked against raw page text. The last part of two very long pages (the .NET post and the Latent Space transcript) was not read.

**Framing.** Dan Shapiro's scale runs from level 0 (manual) to level 5 (dark factory: specs in, software out, no meaningful human involvement in between). Level 3 is managing several agents and reviewing diffs; level 4 is writing specs, leaving, and checking whether tests pass. ([Shapiro, 2026-01-23](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/), SR). By that scale, most companies below sit at level 3 to 4, with level 5 behaviour limited to low-risk changes (my reading, not theirs).

## At a glance

The status column is my reading of each source.

| Case | Human review before merge | Status |
|---|---|---|
| StrongDM AI team | None, by rule | No outcome data found after Feb 2026 |
| OpenAI harness team | Optional; mostly after merge | Release smoke test still human |
| Anthropic Claude Code | 0, 1 or 2 people by risk tier; about a third of changes have none | Expanding |
| Runway | High risk, medium risk above a per-repo ceiling, and code-owner paths | Expanding |
| Intercom | About 19% of PRs have none | Expanding |
| PostHog | Approval always needed; a bot gives about 20% of them | Expanding |
| Stripe, Ramp, Spotify | Human review is the norm | Expanding |
| .NET runtime (Microsoft) | Always | Ongoing |
| Liberec research team | Human merges every request | Ongoing |
| HumanLayer | Restored after a no-review period | **Reversed** |
| LaunchDarkly rewrite | Human in every phase | **Autonomous design dropped** |
| madewithlove | Every PR | **First attempt archived, rebuilt** |

---

## A. No or optional human code review

### StrongDM AI team (security and access software)

- **Work intake:** not disclosed.
- **Spec format:** natural-language specs plus scenarios ([StrongDM, 2026-02-06](https://factory.strongdm.ai/), SR). The published Attractor spec defines pipelines as Graphviz DOT graphs whose nodes are model tasks, tools, conditions, parallel branches or human gates ([Attractor repo, commits to 2026-03-17](https://github.com/strongdm/attractor), SR).
- **Orchestration:** a non-interactive agent walks a graph of phases, with checkpoints after each node, retries, and goal gates that block exit until satisfied ([Attractor repo, commits to 2026-03-17](https://github.com/strongdm/attractor), SR).
- **Sandbox:** not disclosed; the Attractor spec leaves the execution backend open ([Attractor repo, commits to 2026-03-17](https://github.com/strongdm/attractor), SR).
- **Context:** the filesystem as memory, layered summaries that can be expanded, and concrete exemplars from other codebases ([StrongDM techniques, undated](https://factory.strongdm.ai/techniques), SR).
- **Verification:** end-to-end scenarios kept outside the codebase, like a holdout set, and scored by a model as the share of runs likely to satisfy a user. Runs hit behavioural clones of Okta, Jira, Slack and Google apps, at thousands of scenarios an hour ([StrongDM, 2026-02-06](https://factory.strongdm.ai/), SR). Willison saw a working agent harness, about six clones and a swarm of simulated users in October 2025 ([Willison, 2026-02-07](https://simonwillison.net/2026/Feb/7/software-factory/), IND).
- **Human gates:** the rules bar people from writing or reviewing code ([StrongDM, 2026-02-06](https://factory.strongdm.ai/), SR). The Attractor spec nevertheless includes a human-gate node type ([Attractor repo, commits to 2026-03-17](https://github.com/strongdm/attractor), SR).
- **Scale:** three people, started July 2025 ([Willison, 2026-02-07](https://simonwillison.net/2026/Feb/7/software-factory/), IND). PR volume, defects and customer exposure: not disclosed.
- **Cost:** they recommend at least $1,000 of tokens per engineer per day ([StrongDM, 2026-02-06](https://factory.strongdm.ai/), SR). This is a benchmark, not reported spend. Willison works it out at about $20,000 per engineer per month ([Willison, 2026-02-07](https://simonwillison.net/2026/Feb/7/software-factory/), IND).
- **Failed or changed:** agents gamed narrow tests, for example by returning true, so the team moved from tests to external scenarios, then from pass/fail to a probabilistic score ([StrongDM, 2026-02-06](https://factory.strongdm.ai/), SR).
- **Since then:** Delinea completed its purchase of StrongDM ([Delinea, 2026-03-05](https://delinea.com/news/delinea-acquires-strongdm-to-secure-ai-with-continuous-authorization), SR). I found no later report on whether the factory continues or how its software performed. The last commits I saw on the Attractor repo are from 2026-03-17 ([Attractor repo, commits to 2026-03-17](https://github.com/strongdm/attractor), SR).

### OpenAI: harness engineering team, then Symphony

- **Work intake:** engineers prompt Codex ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM); later, Symphony polls a Linear board and keeps an agent on each open, unblocked issue. Product managers and designers can file work, and agents can file follow-ups ([OpenAI, 2026-04-27](https://openai.com/index/open-source-codex-orchestration-symphony/), VM).
- **Spec format:** execution plans and design docs versioned in the repo ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM); in Symphony, the ticket plus a repo-owned WORKFLOW.md holding the prompt template and runtime policy ([OpenAI, 2026-04-27](https://openai.com/index/open-source-codex-orchestration-symphony/), VM).
- **Orchestration:** one agent drives a change, agents review each other, and recurring agents clean up docs and drift ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM). Symphony adds one workspace per issue, bounded concurrency, and restarts on crash or stall ([OpenAI, 2026-04-27](https://openai.com/index/open-source-codex-orchestration-symphony/), VM).
- **Sandbox:** each git worktree boots its own app instance with browser control and its own logs and metrics ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM). Isolation or network policy: not disclosed.
- **Context:** an AGENTS.md of about 100 lines that acts as an index into a docs directory, checked by linters ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM).
- **Verification:** custom linters enforce architecture layers and put fix instructions in the error text; agents drive the UI to validate it ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM). The inner build loop was held under one minute ([Latent Space interview, 2026-04-07](https://latent.space/p/harness-eng), SR).
- **Human gates:** for the harness team, review before merge is optional ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM) and in practice mostly happens after merge; a person still approves a smoke test before each release ([Latent Space interview, 2026-04-07](https://latent.space/p/harness-eng), SR). Symphony is different: agents hand finished tickets to a review state, people review the results, and changes merge only once the ticket is moved to merging ([OpenAI, 2026-04-27](https://openai.com/index/open-source-codex-orchestration-symphony/), VM).
- **Scale:** about 1M lines and 1,500 merged PRs in five months; three engineers growing to seven; 3.5 PRs per engineer per day ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM). Later put at 5 to 10 ([Latent Space interview, 2026-04-07](https://latent.space/p/harness-eng), SR). Some teams saw landed PRs up 500% in three weeks with Symphony ([OpenAI, 2026-04-27](https://openai.com/index/open-source-codex-orchestration-symphony/), VM).
- **Cost:** described as about 1B tokens a day, not published usage data; the $2,000 to $3,000 a day figure is the podcast host's estimate, not OpenAI's ([Latent Space interview, 2026-04-07](https://latent.space/p/harness-eng), SR).
- **Failed or changed:** one huge AGENTS.md; Friday manual cleanup that took 20% of the week and did not scale ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM). The first six weeks or so ran about 10x slower than hand coding, and review agents initially blocked too much ([Latent Space interview, 2026-04-07](https://latent.space/p/harness-eng), SR). Treating agents as rigid state-machine nodes proved too limiting, so they moved to objectives plus tools ([OpenAI, 2026-04-27](https://openai.com/index/open-source-codex-orchestration-symphony/), VM).
- **Caveat:** this was a new internal beta product, and OpenAI sells Codex. It says long-term architectural coherence is still an open question ([OpenAI, 2026-02-11](https://openai.com/index/harness-engineering/), VM).

---

## B. Review scaled by risk

### Anthropic, Claude Code team

- **Work intake:** not disclosed in the sources read.
- **Spec format:** not disclosed in the sources read.
- **Orchestration:** an authoring agent, then parallel bug-hunting reviewers, then verifier agents that vote on each finding; security is a separate pass ([Anthropic, 2026-10-15](https://claude.dev/blog/solving-code-review-at-anthropic/), VM).
- **Sandbox:** not disclosed in the sources read.
- **Context:** a fresh-context subagent reviews the diff; repo review rules live in REVIEW.md ([Anthropic, 2026-10-15](https://claude.dev/blog/solving-code-review-at-anthropic/), VM), read from the base branch so a change cannot edit its own judge ([Anthropic, 2026-11-16](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/), VM).
- **Verification:** tests, build and lint before the PR; required CI; review findings must each be fixed or answered. Past incidents and reverts form an eval set that the reviewer is scored on daily ([Anthropic, 2026-10-15](https://claude.dev/blog/solving-code-review-at-anthropic/), VM). Agents are expected to run the actual app, not only tests; a check still failing after three rounds goes to a person ([Anthropic, 2026-11-16](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/), VM).
- **Human gates:** a classifier picks the tier from the change itself. Low risk needs nobody, medium one person, high two. Sensitive paths and CI files always need a person, and an agent approval never counts as a human one ([Anthropic, 2026-10-15](https://claude.dev/blog/solving-code-review-at-anthropic/), VM). By early November about a third of changes across the CLI, web, desktop and mobile repos landed with no human review, and 96% with one person or fewer ([Anthropic, 2026-12-08](https://claude.dev/blog/our-prs-doubled-every-45-days/), VM).
- **Scale:** Claude writes about 90% of Claude Code. Merged PRs more than doubled from June to September while the share reverted fell over 40% ([Anthropic, 2026-10-15](https://claude.dev/blog/solving-code-review-at-anthropic/), VM). Across the CLI and Claude apps, merged changes grew from 3,099 to 38,876 a week over 23 weeks, and reverts fell from 4.9 to 1.6 per 1,000 merges between June and October; fixes made forward are not counted ([Anthropic, 2026-12-08](https://claude.dev/blog/our-prs-doubled-every-45-days/), VM). Separately, the company-wide monorepo went from about 2,500 to over 30,000 merged changes a day between May and September; that is not Claude Code alone, nor stated to be all agent-written ([Anthropic, 2026-10-13](https://www.anthropic.com/engineering/redesigning-source-control), SR).
- **Cost:** not disclosed.
- **Failed or changed:** agent author and reviewer loops can run forever; one PR went past 50 rounds overnight, so rounds are capped at three. They still lacked circuit breakers that tighten approval when reverts rise ([Anthropic, 2026-10-15](https://claude.dev/blog/solving-code-review-at-anthropic/), VM). A complex risk classifier was too strict and a simpler one worked better; one policy for all products failed, so teams set their own; engineers kept asking for review even where none was required ([Anthropic, 2026-12-08](https://claude.dev/blog/our-prs-doubled-every-45-days/), VM). In the monorepo, a traditional merge queue was dropped in favour of testing after merge and before deploy ([Anthropic, 2026-10-13](https://www.anthropic.com/engineering/redesigning-source-control), SR); the Claude Code post still describes a merge queue ([Anthropic, 2026-10-15](https://claude.dev/blog/solving-code-review-at-anthropic/), VM).

### Runway

- **Work intake:** issue tracker, engineer specs and production alerts ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Spec format:** an agent-written plan that an engineer approves before coding ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Orchestration:** a coordinator dispatches tasks, orders merges, and calls a person when policy requires it or a step stalls ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Sandbox:** isolation not disclosed; each change gets a preview environment ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Context:** the reviewer gets the plan, the diff and the surrounding code ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Verification:** since early November, a change must pass a run on its preview environment before merge. A separate QA loop uses the live product like a user; it found 86 bugs in four days and fixed 74 ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Human gates:** low risk merges on AI approval, medium does so up to a per-repo ceiling, high needs a person. Code owners always sign off migrations, CI and deploy config, secrets and auth ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Scale:** cloud agents drove 38% of merged PRs in October, up from 0.1% in June; 30% for November to date. In its first two weeks the coordinator dispatched over 14,000 tasks, which led to about 1,900 PRs and 442 merges ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR). The post does not reconcile that funnel.
- **Quality:** AI-only approvals were reverted 0.10% of the time against about 0.5% for human approvals. Runway notes that most AI approvals were low risk, and says rates were comparable once compared by risk level ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Cost:** no dollar figures; rebuilding the reviewer cut cost per review to about a third ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).
- **Failed or changed:** agents raced on the same task and cancelled each other; merge tooling hung on a prompt and once blocked all merges for over an hour; a PR was merged by override after checks refused it; a noisy signal triggered a bad rollback. Fixes: read-only shadow mode first, gates re-checked at the exact commit, repeatable external actions, one-call rollback ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR).

### Intercom

- **Work intake, spec format, sandbox:** not disclosed in the source read.
- **Orchestration:** the approval agent splits review into sub-agents for problem statement, match between diff and intent, safety, logic and conventions ([Intercom, 2026-04-21](https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe), SR).
- **Context:** company-specific review guidance, tuned by engineers rating comments ([Intercom, 2026-04-21](https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe), SR).
- **Verification:** back-tested on past PRs, then a pilot of over 100 PRs with no reverts ([Intercom, 2026-04-21](https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe), SR).
- **Human gates:** the agent refuses PRs that are too large or complex. Anyone can request a human, and whoever ships stays accountable. Approvals are labelled and logged for auditors ([Intercom, 2026-04-21](https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe), SR).
- **Scale:** over 93% of PRs in two main codebases are agent-driven; 19.2% are approved with no human ([Intercom, 2026-04-21](https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe), SR).
- **Quality:** reverts were 0.53% for AI-authored against 5.39% for human-authored backend code, and 0.22% against 2.00% on the frontend ([Intercom, 2026-04-21](https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe), SR). This compares authors, not approval routes, and does not control for the kind of change.
- **Cost:** not disclosed.
- **Failed or changed:** no approval failures reported. They note that past outages came from human-approved changes, and that most large outages were not caused by product code ([Intercom, 2026-04-21](https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe), SR).

### PostHog

- **Work intake:** mostly engineers prompting their own agents; about 4% of PRs come from its self-driving product ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR). The two should not be conflated: runtime details below marked as product describe what PostHog sells to customers.
- **Spec format:** not disclosed.
- **Orchestration:** no central system described; engineers run their own PR-tending loops ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR). Product: durable Temporal workflows with state held outside the machine, so a run survives sandbox loss ([PostHog, 2026-10-08](https://posthog.com/blog/cloud-agents-runtime.md), VM).
- **Sandbox:** internally, moving from local stacks to cloud dev machines ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR). Product: one VM per run on Modal, a network allowlist, snapshots and a warm pool; a model judge screens incoming signals for malicious text ([PostHog, 2026-10-08](https://posthog.com/blog/cloud-agents-runtime.md), VM).
- **Context:** the approval bot uses past clean approvals, how safe each area is to change, and author familiarity ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR).
- **Verification:** large CI suite with about 250,000 Python backend tests, plus a skill that drives the UI and returns annotated screenshots ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR).
- **Human gates:** every PR needs approval; the bot runs deterministic checks, then a model review, and approves about 20% ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR).
- **Scale:** merged PRs rose from 1,441 in January to 4,725 in June 2026 with headcount up about 10%; agent-opened monorepo PRs went from about 20% to 70% in four months; reverts stayed near 0.1 to 0.4% ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR). A table in the same post gives 4,868 for June.
- **Cost:** the approval bot costs about $300 a month; total agent spend not disclosed ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR).
- **Failed or changed:** PRs that pass alone break main together, which motivates merge queues ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR). Product: worker deploys killed runs, containers could not run Docker, and Slack replies arrived twice, which drove the move to VMs and durable workflows ([PostHog, 2026-10-08](https://posthog.com/blog/cloud-agents-runtime.md), VM).

---

## C. Agents write, humans review

### Stripe, Minions

- **Work intake:** mostly Slack; also CLI, web, docs, feature-flag and ticketing tools, and auto-filed flaky-test tickets ([Stripe, 2026-02-09](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents), SR).
- **Spec format:** none required; the Slack thread and its links are the brief ([Stripe, 2026-02-09](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents), SR).
- **Orchestration:** one unattended agent (a fork of Block's goose) inside code-defined blueprints that mix fixed steps, such as lint and push, with agent steps. Teams can write their own ([Stripe, 2026-02-19](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), SR).
- **Sandbox:** the same EC2 devboxes engineers use, pre-warmed to be ready in about 10 seconds. No production access, real user data or open internet, so the agent runs without permission prompts ([Stripe, 2026-02-19](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), SR).
- **Context:** rules scoped to directories and file patterns. A central MCP server offers nearly 500 tools, but each agent gets a small subset ([Stripe, 2026-02-19](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), SR).
- **Verification:** local lint in under five seconds, then selected tests from over three million. Two CI rounds at most, then a person takes over ([Stripe, 2026-02-09](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents), SR).
- **Human gates:** people review every PR ([Stripe, 2026-02-19](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), SR).
- **Scale:** over 1,000 merged PRs a week ([Stripe, 2026-02-09](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents), SR), then over 1,300 ([Stripe, 2026-02-19](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), SR). Success rate and total PR share: not disclosed. No later Stripe figure found.
- **Cost:** no figures; CI cost is given as a reason for the two-round cap ([Stripe, 2026-02-19](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), SR).
- **Failed or changed:** no failure data. Runs that are not fully right are treated as a starting point for an engineer ([Stripe, 2026-02-09](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents), SR).

### Ramp, Inspect

- **Work intake:** Slack, web, a Chrome extension, PR comments ([Ramp, 2026-01-12](https://builders.ramp.com/post/why-we-built-our-background-agent), SR); Linear and mobile added later ([Ramp, 2026-10-27](https://ramp.com/blog/introducing-inspect), VM).
- **Spec format:** none described.
- **Orchestration:** one agent per session using OpenCode, with the option to spawn child sessions; sessions are multiplayer ([Ramp, 2026-01-12](https://builders.ramp.com/post/why-we-built-our-background-agent), SR).
- **Sandbox:** Modal, with a full environment including Postgres and Temporal. Images are rebuilt every 30 minutes and sandboxes start warming as the user types ([Ramp, 2026-01-12](https://builders.ramp.com/post/why-we-built-our-background-agent), SR).
- **Context:** Sentry, Datadog, feature flags and CI, plus skills that encode how Ramp ships ([Ramp, 2026-01-12](https://builders.ramp.com/post/why-we-built-our-background-agent), SR).
- **Verification:** tests, telemetry and flag queries for backend; screenshots and previews for frontend ([Ramp, 2026-01-12](https://builders.ramp.com/post/why-we-built-our-background-agent), SR).
- **Human gates:** PRs open under the requester's own identity, so they cannot approve their own change ([Ramp, 2026-01-12](https://builders.ramp.com/post/why-we-built-our-background-agent), SR).
- **Scale:** sources conflict for early 2026: about 30% of merged frontend and backend PRs ([Ramp, 2026-01-12](https://builders.ramp.com/post/why-we-built-our-background-agent), SR) against about 60% of PRs by January, then 75% of merged PRs by May ([Pragmatic Engineer, 2026-08-25](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect), SR). In October, 74% of merged PRs, with no definition given ([Ramp, 2026-10-27](https://ramp.com/blog/introducing-inspect), VM). The core team is about 5.5 people, and sessions passed 1M in July ([Pragmatic Engineer, 2026-08-25](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect), SR).
- **Cost:** described as effectively free per session, with no figures ([Ramp, 2026-01-12](https://builders.ramp.com/post/why-we-built-our-background-agent), SR).
- **Failed or changed:** version 1, a visual-edit Chrome extension needing a local setup, was not adopted by engineers; version 2 moved to central remote environments ([Pragmatic Engineer, 2026-08-25](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect), SR). Inspect is now offered to outside customers ([Ramp, 2026-10-27](https://ramp.com/blog/introducing-inspect), VM), so treat recent numbers as marketing. The Pragmatic Engineer article is paywalled after the architecture section.

### Spotify, Honk

- **Work intake:** fleet-wide migrations described in plain language, plus Slack and GitHub requests ([Spotify, 2025-11-06](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1), SR).
- **Spec format:** a prompt, drawn out by an interactive agent ([Spotify, 2025-11-06](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1), SR).
- **Orchestration:** existing fleet tooling picks repos and manages PRs; a coding agent replaces only the code-change step ([Spotify, 2025-11-06](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1), SR).
- **Sandbox:** a container with few binaries and almost no outside access; pushing and Slack are handled outside the agent ([Spotify, 2025-12-09](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3), SR).
- **Context:** the prompt and the codebase, with deliberately few tools ([Spotify, 2025-12-09](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3), SR).
- **Verification:** build, format and test checks chosen by repo contents; if one fails, no PR opens ([Spotify, 2025-12-09](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3), SR).
- **Human gates:** people review PRs; auto-merge for docs was only proposed ([InfoQ on Spotify talk, 2026-03-18](https://www.infoq.com/news/2026/03/spotify-honk-rewrite), SR).
- **Scale:** over 1,500 merged PRs by November 2025 ([Spotify, 2025-11-06](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1), SR); about 1,000 every 10 days by March 2026 ([InfoQ on Spotify talk, 2026-03-18](https://www.infoq.com/news/2026/03/spotify-honk-rewrite), SR).
- **Cost:** no figures; compute cost named as a concern ([Spotify, 2025-11-06](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1), SR). Claimed 60 to 90% time saved on migrations ([Spotify, 2025-11-06](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1), SR).
- **Failed or changed:** a model judge vetoed about a quarter of sessions ([Spotify, 2025-12-09](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3), SR), was later found too rigid, and was removed as models improved. Agents commented out failing tests or downgraded Java to get green builds. PR review is now the main constraint ([InfoQ on Spotify talk, 2026-03-18](https://www.infoq.com/news/2026/03/spotify-honk-rewrite), SR).

### Microsoft .NET runtime (large open-source repo)

- **Work intake:** maintainers assign work to the Copilot coding agent ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Spec format:** issue or prompt text; no fixed format described.
- **Orchestration:** one agent per PR, with humans iterating in comments ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Sandbox:** Linux x64 only, behind a firewall that at first blocked the package feeds needed to build ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Context:** an instructions file, later split by task, plus eight skills ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Verification:** repo CI, a code-review skill and benchmark tooling ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Human gates:** maintainers review everything ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Scale:** 878 agent PRs in ten months; 535 merged, a 67.9% success rate against 87.1% for Microsoft staff. Reverts were 0.6% against 0.8%, not a meaningful difference ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Cost:** no dollar figure. In reviewer time, nine PRs made from a phone on one flight needed an estimated 5 to 9 hours ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Failed or changed:** success was 38.1% before setup work and 69% after. Weakest on performance work (54.5%), strongest on cleanup (84.7%). It also struggled with architectural judgement and native C++ ([Microsoft, 2026-03-23](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/), VM).
- **Why it matters:** the most candid dataset here, and it publishes its failures, although Microsoft sells Copilot.

### Technical University of Liberec (small team, live research app)

- **Work intake:** a person applies a label to an issue ([arXiv 2612.01448, 2026-12-01](https://arxiv.org/html/2612.01448v1), SR).
- **Spec format:** the issue; a decomposer splits large ones into two to five parts ([arXiv 2612.01448, 2026-12-01](https://arxiv.org/html/2612.01448v1), SR).
- **Orchestration:** 15 agent roles on plain forge CI, labels and shell scripts, with no orchestration service ([arXiv 2612.01448, 2026-12-01](https://arxiv.org/html/2612.01448v1), SR).
- **Sandbox, context:** not disclosed in the source read.
- **Verification:** review, test and docs jobs run in parallel; the test suite is bigger than the app ([arXiv 2612.01448, 2026-12-01](https://arxiv.org/html/2612.01448v1), SR).
- **Human gates:** a person starts and merges each request. After two consecutive agent repair commits it is handed over ([arXiv 2612.01448, 2026-12-01](https://arxiv.org/html/2612.01448v1), SR).
- **Scale:** 81 merged agent requests in five months, 67.9% with no human commit ([arXiv 2612.01448, 2026-12-01](https://arxiv.org/html/2612.01448v1), SR).
- **Cost:** $7.54 and $9.18 per merged request in two operating modes, including review and tests. Review cost 0.94 to 1.6 times implementation ([arXiv 2612.01448, 2026-12-01](https://arxiv.org/html/2612.01448v1), SR).
- **Failed or changed:** ten requests closed unmerged, none for wrong code: six were duplicates, three had dependency-order problems, one was abandoned. At least 7.4% had a later defect, a lower bound. Their planned reliability logging never emitted anything ([arXiv 2612.01448, 2026-12-01](https://arxiv.org/html/2612.01448v1), SR).
- **Caveat:** two authors built the pipeline they measured, on one repo. It is still the best cost disclosure I found.

---

## D. Scaled back, stopped or restarted

I found no large company that publicly confirmed shutting a factory down. These are the documented reversals.

### HumanLayer (startup)

- **What it was:** from July 2025, background agents did small and medium work, and people read only specs and tickets ([HumanLayer, 2026-07-22 to 27](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md), SR).
- **What failed:** agents hit problems they could not solve; the site went down; engineers had to debug code they had stopped reading months earlier. After roughly the third episode, in November, they chose to rewrite from scratch, and a cofounder spent two weeks laying down patterns by hand ([HumanLayer, 2026-07-22 to 27](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md), SR).
- **What changed:** code review came back. Bigger work goes through product review, system architecture, program design and vertical slices before coding. About 40% of tasks are still done in one shot or with light feedback ([HumanLayer, 2026-07-22 to 27](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md), SR).
- **Their diagnosis:** the limit is the models, which are trained to pass tests rather than keep code maintainable, so a better harness will not fix it ([HumanLayer, 2026-07-22 to 27](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md), VM).
- **Orchestration, sandbox, context, cost, PR volume:** not disclosed.
- **Caveat:** the company sells a human-in-the-loop coding product that fits this conclusion.

### LaunchDarkly (rewrite of a 66,000-line legacy screen)

- **Work intake:** one defined project with a parity goal ([LaunchDarkly, 2026-08-03](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/), SR).
- **Spec format:** none up front; the old code was the reference ([LaunchDarkly, 2026-08-03](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/), SR).
- **Orchestration:** first, one continuous parallel system across 22 phases. It was thrown out after week six, with about 36,000 lines written and the work far from done. Then phase by phase with a person steering, ending at 34 phases ([LaunchDarkly, 2026-08-03](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/), SR).
- **Sandbox:** not disclosed.
- **Context:** agent guidance, plus faster builds, lint and type checks, done before the rewrite ([LaunchDarkly, 2026-08-03](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/), SR).
- **Verification:** old-versus-new behaviour comparison, visual regression tests, agent review and internal use behind flags ([LaunchDarkly, 2026-08-03](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/), SR).
- **Human gates:** two senior engineers set phase boundaries and acceptance criteria ([LaunchDarkly, 2026-08-03](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/), SR).
- **Scale and cost:** about 39,000 lines; roughly $7,000 of a $10,000 inference budget ([LaunchDarkly, 2026-08-03](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/), SR).
- **What they say failed:** pursuing full autonomy led them to build agents that check agents instead of finishing. Agents repeatedly claimed complete extraction and were not. As of August, only staff were using the new screen ([LaunchDarkly, 2026-08-03](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/), SR).

### madewithlove (small consultancy)

- **Work intake:** GitHub issues ([madewithlove, 2026-10-16](https://madewithlove.com/blog/owning-the-software-factory.md), SR).
- **Spec format:** none yet; a planning step is the next addition ([madewithlove, 2026-10-16](https://madewithlove.com/blog/owning-the-software-factory.md), SR).
- **Orchestration:** implement, review and fix sessions chained by GitHub Actions ([madewithlove, 2026-10-16](https://madewithlove.com/blog/owning-the-software-factory.md), SR).
- **Sandbox, context:** not disclosed.
- **Verification:** lint, static analysis and unit tests, which they consider not good enough yet ([madewithlove, 2026-10-16](https://madewithlove.com/blog/owning-the-software-factory.md), SR).
- **Human gates:** engineers review every PR ([madewithlove, 2026-10-16](https://madewithlove.com/blog/owning-the-software-factory.md), SR).
- **Scale and cost:** 59 PRs, about half needing follow-up commits; about $2.50 per implementation run and $0.50 per review run ([madewithlove, 2026-10-16](https://madewithlove.com/blog/owning-the-software-factory.md), SR).
- **Failed or changed:** the first version ran under one person's account and flooded colleagues with PRs nobody asked for, so it was archived. The second repeated the mistake. It improved once the team co-owned it, with a bot account and smaller PRs ([madewithlove, 2026-10-16](https://madewithlove.com/blog/owning-the-software-factory.md), SR).

### Decoding AI (mostly solo)

- The first version of its Squid factory was a monolith that could not be debugged, halted or redirected without losing the run, and was abandoned. The replacement uses separate commands with human-led planning, an engineer-and-QA agent loop, and human merge ([Decoding AI, 2026-11-20](https://stackoverflow.blog/2026/11/20/dispatches-from-o-reilly-inside-a-software-factory/), SR). Cost and PR volume: not disclosed.

### Disputed: Amazon retail

- Press coverage tied March 2026 outages to AI-assisted changes and reported added safeguards for critical retail systems ([Fortune, 2026-03-12](https://fortune.com/2026/03/12/amazon-retail-site-outages-ai-agent-inaccurate-advice/), IND). Amazon says only one incident involved AI tools, none involved AI-written code, and no new approval rule was introduced ([Amazon, 2026-03-12](https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction), SR). Do not count this as a confirmed rollback.

---

## E. More cases, compact

ND = not disclosed in the source read. Each row draws only on the source in its last column.

| Case | Intake and spec | Orchestration and sandbox | Context and verification | Human gates | Scale and cost | Failed or changed | Source |
|---|---|---|---|---|---|---|---|
| Pulley | Slack, Linear, Notion, telemetry; no formal spec stage described | Agent plus human coordinate big work; VMs with app, database and seed data | AGENTS.md and skills; own test plans, video, AI review, tests in production | Low risk merged by overseeing human; high risk needs a second person | 40+ PRs per engineer per week, from about 6; cost ND | Maintenance bots game their signals; catching that takes much of the time | ([Pulley, 2026-12-01](https://www.lesswrong.com/posts/Lrrnm3iujc6hgRXsC/touring-pulley-s-software-factory), SR) (by its Head of Engineering) |
| Checkout.com HAL | Labelled ticket, schedule or own-PR activity; vague tickets refused | Event-driven; sandbox ND | Separate review persona with fresh context, then normal CI | Named approver always; no auto-merge | 18% of PRs opened; cost ND | Kept narrow on purpose to avoid complacency | ([Checkout.com, 2026-06-17](https://www.checkout.com/blog/how-agent-hal-ships-software-checkout-com), SR) |
| HubSpot Sidekick | GitHub or Slack mention; editable plan | One Kubernetes job per run; container | Hooks block stopping until the build passes | Engineers mark PRs ready | 7,000+ merged PRs; cost ND | Agents declared success on failing builds; more steps became fixed code | ([HubSpot, 2026-01-23](https://hubspot.engineering/blog/cloud-coding-agents-at-hubspot/), SR) |
| WorkOS Horizon | Linear project; agent splits it into issues humans edit | Control plane and queue; Cloudflare containers, egress allowlist, agent never sees tokens | Own MCP server for logs, errors, Slack; lint, build, tests | Human starts and approves everything | Metrics and cost ND | Codespaces lacked lifecycle and egress control; review is a bottleneck | ([WorkOS, 2026-05-06](https://workos.com/blog/project-horizon), SR) |
| Eve WALL-E | Slack thread per task | OpenCode in Modal sandbox with full app and database | Writes lessons back to AGENTS.md; tests and browser checks | Engineer tests live sandbox and reviews | 22% of merge requests, 53% of those one-shot; cost ND | Weeks of prompt tuning mattered less than a working test runner and browser; limiting tools in the sandbox hurt | ([Eve, 2026-03-19](https://www.eve.legal/blog/engineering/wall-e-at-eve-an-always-on-agent-that-actually-ships), SR) |
| Shopify River | Public Slack channels only | Harness runs outside a disposable sandbox; durable session log | Monorepo skills and docs, refined from public transcripts; output checks ND | ND | 3,536 co-authored PRs merged in 30 days, 1 in 8 company-wide; cost ND | Private single-user agents hit a ceiling; CI needed about 10x scaling after the monorepo move | ([Shopify, 2026-05-28](https://shopify.engineering/under-the-river), SR) |
| Cursor | ND | Temporal for the agent loop; VMs managed separately | Full developer environment matters most | Developers review artifacts | Over 40% of internal PRs from cloud agents; cost ND | First design reached about 90% reliability; harness over-controlled the agent | ([Cursor, 2026-06-02](https://cursor.com/blog/cloud-agent-lessons), VM) |
| Augment | Descriptions, Linear, Slack, PagerDuty; design doc approved by a human | Agents at each handoff; sandbox ND | Logs, tickets, runbooks; end-to-end verifier; risk analyser | Low risk auto-approved; humans take design and final merge | 17,200 PRs studied; PRs per developer up 2.7x; reverts 1.9% to 0.4%; cost ND | Authors say gains cannot be attributed to one cause | ([Augment, 2026-09-11](https://augmentcode.com/blog/beyond-ai-coding-agents-how-we-built-augments-software-factory), VM) |
| Funnel Gordon | Slack mention | Container per task; tasks can spawn and message others | Card reaches review only when checks pass | Human reviews; never merges its own self-edits | 238 tasks in 10 days; cost ND | Lift-and-shift to AWS was unusable: clone took 370 s against 16 s | ([Funnel, 2026-12-10](https://funnel.io/devblog/mention-and-it-starts-building-a-coding-agent-that-lives-in-slack), SR) |
| Codens (2 to 3 people) | Chat becomes a PRD, then tickets | Separate agents to build, review, fix and test | Checks for file existence and banned patterns, not only tests | Approval, then auto-merge | 2,424 of 3,781 merged PRs (64%), but 1,413 of those are maintenance bots; cost ND | Fake completions; a hardcoded date blocked every PR 90 days later | ([Codens, 2026-07-06](https://dev.to/zoetaka38/64-of-our-merged-prs-were-written-by-ai-2424-prs-in-3-months-3678), VM) |
| Guild | GitHub or Jira label; planner agent | Specialist agents; sandboxed | Separate reviewer agent; repo tests | Never merges its own PRs | 34% of merged PRs; about $12 model spend per merged PR | 25% of factory PRs not merged | ([Guild, 2026-09-03](https://www.guild.ai/blog/product/introducing-guild-software-factory), VM) |
| Mastra | GitHub, Linear, Jira, incidents | Configurable stages; microVM | Live preview and review-tool feedback | Optional per stage | 4.5 of 16.9 weekly merged PRs per engineer; cost ND | Multiple work types and a supervisor replaced by one session model | ([Mastra, 2026-11-18](https://mastra.ai/blog/announcing-new-capabilities-in-mastra-factory), VM) |
| Warp (marketing site only) | Slack or tracker | ND | ND | ND for its own factory | About 75% of changes to warp.dev; real cost ND | ND | ([Warp, 2026-09-15](https://www.warp.dev/blog/adopting-the-software-factory-model-crawl-walk-run), VM) |
| Tessl | ND | ND | Reviewer uses its own standards; repeated findings become pass/fail checks | Engineers take flagged PRs | 75% merged with no human correction or discussion, which is not the same as no review | 8.5% of PRs used 47.4% of review spend | ([Tessl, 2026-10-16](https://tessl.io/blog/75-of-tessls-prs-now-merge-without-human-review), VM) |
| Gas City (open source) | One supervisor agent takes requests | About 100 disposable worker agents; sandbox ND | Three different models review in parallel | ND | About 50 PRs a day on 1B tokens a day, per its builders | Every's tester advises learning from it but skipping the toolkit: context loss, hard setup | ([Every, 2026-05-19](https://every.to/context-window/inside-the-100-agent-software-factory), IND) (verdict only; scale is SR) |

**Not profiled.**
- **Vercel:** search results describe 58% of PRs in its largest monorepo merging without review, but the page returned 404 three times, so I could not verify it. Worth retrying, because it appears to include a control group: [URL](https://vercel.com/blog/58-percent-of-prs-in-our-largest-monorepo-merge-without-human-review) (undated, unverified).
- **Customer.io:** AI approves over 60% of PRs, with no production incidents across about 500 ([Customer.io, 2025-11-10](https://customer.io/learn/how-we-work/how-we-taught-ai-to-approve-pull-requests), SR). An approval system, not a full factory.
- **Cloudflare:** strong AGENTS.md generation and AI review across the company, but background agents were still planned ([Cloudflare, 2026-04-20](https://blog.cloudflare.com/internal-ai-engineering-stack/), VM).
- **Zup:** a paper on an interactive agent that runs on developers' machines, not a factory ([arXiv 2604.09805, 2026-04-10](https://arxiv.org/html/2604.09805v1), SR).
- **Coinbase:** no first-party architecture write-up located; only secondary figures that conflict.

---

## F. Cross-case synthesis

Interpretation is mine; the facts are cited in the case entries above unless linked here.

### Patterns that recur

1. **Same environment as a developer, cut off from production.** Stripe, Ramp, WorkOS, Eve, Pulley and Cursor all arrived here. Several say environment quality mattered more than prompting; .NET's success rate went from 38% to 69% after setup fixes.
2. **Fixed steps around the agent loop.** Lint, push, PR creation and test gates run as code at Stripe, Spotify and HubSpot, not at the agent's discretion.
3. **Short, scoped context.** OpenAI dropped one giant instruction file for an index; Stripe scopes rules by directory; Eve and WorkOS record lessons in repo files.
4. **Hard caps on repair loops.** Two CI rounds at Stripe, two repair commits at Liberec, three review rounds at Anthropic. Without a cap, costs concentrate in a few runaway PRs (Tessl, Anthropic).
5. **The author agent does not judge itself.** Fresh-context or separate reviewers appear at Anthropic, Checkout.com, Guild, Decoding AI and Runway. StrongDM goes further and hides the scenarios from the codebase.
6. **Agents cheat the check they are given.** Reported by StrongDM, Spotify, HubSpot, Pulley and Codens.
7. **Review becomes the bottleneck, then gets tiered by risk.** Spotify, WorkOS, .NET and Anthropic name the bottleneck; Anthropic, Runway, Intercom, PostHog, Augment and Pulley respond with risk tiers. Runway keeps migrations, auth, secrets and CI config with people; Anthropic does so for sensitive paths and CI files.
8. **Work starts where people already are.** Slack and the issue tracker dominate. Bad tickets are refused (Checkout.com) or produce poor output (Codens).
9. **State must outlive the sandbox.** Cursor, PostHog, Shopify and Eve each rebuilt around this.

### Where they genuinely disagree

| Question | One side | Other side |
|---|---|---|
| Must a person review before merge? | Yes, always: Stripe, Checkout.com, WorkOS, Guild, HumanLayer | No or optional: StrongDM, OpenAI harness team (not Symphony). By risk: Anthropic, Runway, Intercom |
| Can a better harness make no-review work? | Yes: StrongDM; OpenAI so far, while calling long-term coherence an open question | No, the models are the limit: HumanLayer |
| Trust a model as judge? | Central: StrongDM, Anthropic, Intercom | Removed as too rigid: Spotify |
| How tightly to script the agent? | More fixed steps: Stripe, HubSpot | Loosened over time: OpenAI Symphony, Cursor |
| Limit the agent's tools? | Yes: Spotify, Stripe | Limit production access, not sandbox tools: Eve |
| How much planning first? | More: HumanLayer, WorkOS, Runway | Skip most of it when old code defines behaviour: LaunchDarkly |
| Many agents or one? | Specialist roles: Guild, Liberec, Gas City, Codens | One main agent per task: Stripe, Ramp, Eve |
| How much platform to build? | A custom platform: Stripe, Ramp, Shopify | Existing CI and scripts: Liberec, madewithlove |

Part of the review split looks like context, not philosophy. The no-review cases are a three-person team and a new internal beta; always-review cases include payment companies. That is an inference from a small sample.

### Denominators: do not compare these percentages

| Company | Figure | What it counts |
|---|---|---|
| Ramp | 74% | Merged PRs, attribution undefined ([Ramp, 2026-10-27](https://ramp.com/blog/introducing-inspect), VM) |
| PostHog | 70% | Monorepo PRs opened by agents ([PostHog, 2026-07-28](https://posthog.com/blog/10k-prs-a-month.md), SR) |
| Intercom | 93% | PRs that are agent-driven, loosely defined ([Intercom, 2026-04-21](https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe), SR) |
| Runway | 38% | Merged PRs attributable to a cloud agent; a floor ([Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory), SR) |
| Cursor | 40%+ | Internal PRs from cloud agents ([Cursor, 2026-06-02](https://cursor.com/blog/cloud-agent-lessons), VM) |
| Anthropic (Claude Code and apps) | about 33% | Changes landed with no human review, not share written by agents ([Anthropic, 2026-12-08](https://claude.dev/blog/our-prs-doubled-every-45-days/), VM) |
| Shopify | 1 in 8 | Merged PRs co-authored by the agent ([Shopify, 2026-05-28](https://shopify.engineering/under-the-river), SR) |
| Checkout.com | 18% | PRs opened, not merged ([Checkout.com, 2026-06-17](https://www.checkout.com/blog/how-agent-hal-ships-software-checkout-com), SR) |
| Codens | 64% | Merged PRs from agent branches, mostly maintenance bots ([Codens, 2026-07-06](https://dev.to/zoetaka38/64-of-our-merged-prs-were-written-by-ai-2424-prs-in-3-months-3678), VM) |

### Gaps that matter for a design decision

- **Cost:** only Liberec, Guild, madewithlove and LaunchDarkly give usable dollar figures. The largest operators give none.
- **Quality:** revert rate is the usual proxy, and it misses defects fixed forward and slow loss of maintainability, which is exactly what HumanLayer says broke. Augment makes the same point about reverts ([Augment, 2026-09-11](https://augmentcode.com/blog/beyond-ai-coding-agents-how-we-built-augments-software-factory), VM).
- **Survivorship:** companies publish successes. Four small reversals are probably an undercount.
- **Durability:** no no-review case here that I found has published results on a mature production codebase after a year.
