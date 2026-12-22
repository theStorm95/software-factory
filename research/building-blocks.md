# Software factory building blocks: components and options

Research date: 2026-12-21. Scope: components and current options. Company case studies and evidence of what works are covered in sibling files.

**How to read the citations**

- **acc.** = page opened on 2026-12-21; the page itself carried no useful date. Other dates are the publication or release date.
- **repo** = GitHub repository metadata read on 2026-12-21 (licence, last push, latest release).
- **[S]** = seen only in a search-engine summary; I did not open the page. Treat as a lead.
- **Vendor claim** = the vendor's own statement, not independently checked. Feature descriptions throughout come from vendor docs or READMEs, so treat them all as vendor claims unless a different source is named.
- **Inference** = my judgement, not a sourced fact.
- Fit: **Solo** = one developer; **Small** = roughly 2-15 people with no platform owner; **Platform** = someone owns internal infrastructure full time.

## Key findings

1. **You can now assemble most of a factory from features in tools you may already pay for.** GitHub, Anthropic, OpenAI, Cursor/Grok Build and Cognition each cover several layers. The pieces least available off the shelf are the specs, the acceptance scenarios and the policy on what may merge unattended (inference from the tables below).
2. **Vendor churn is the largest practical risk.** In 2026 Cursor became Grok Build, Google Jules went read-only, Gemini CLI lost consumer access, Vibe Kanban's company closed, and two well-known open-source sandbox repos stopped being maintained. See [Deprecated, renamed or fading](#deprecated-renamed-or-fading). Keep specs, instructions, checks and workflow definitions in your own repo.
3. **GitHub plan limits decide what a small private-repo factory can enforce.** Protected branches need Pro or above, native merge queue needs Enterprise Cloud, and deployment reviewers need Enterprise. Details are in [layer 7](#7-merge-deploy-and-rollback).
4. **Bot-authored pull requests are second-class in some products.** Agent Merge does not auto-enrol them when the bot has no Copilot licence, and Bugbot caps and ignores some bot activity. Test this before designing around it.
5. **Hidden acceptance scenarios have no turnkey product that I found.** StrongDM describes the pattern, but its published specs cover the agent and orchestrator. Expect to build this layer.
6. **Unattended agents need an isolation boundary around the whole process.** Anthropic says its per-command Bash sandbox is not enough on its own.

## 1. Work intake and queue

**What it does:** turns an idea, bug or alert into a bounded task with an owner, state and priority. In a factory the issue tracker often doubles as the state machine the orchestrator polls.

| Option | What you get today | Maturity | Pricing | Lock-in | Fit |
| :- | :- | :- | :- | :- | :- |
| GitHub Issues plus Actions | Agentic Workflows run agents on issue and repo events; Copilot automations add [schedules and repo events](https://github.blog/changelog/2026-06-02-schedule-and-automate-tasks-with-copilot-cloud-agent/) (2026-06-02) [S] | Agentic Workflows [GA 2026-10-28](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/) | Runner time plus AI credits or your own model key | Medium: GitHub-only, but definitions live in the repo | Solo, Small, Platform |
| Linear | [Agents act as delegates](https://linear.app/docs/agents-in-linear) [S]; its own cloud coding agent runs in [configurable sandboxes](https://linear.app/changelog/2026-08-20-coding-environments) (2026-08-20) | Agent platform on [every plan](https://linear.app/pricing.md) (acc.) | [Free, $10, $16 per user, then custom](https://linear.app/pricing.md) (acc.). Coding sessions: [tokens at provider rates plus $0.25 per 20 minutes](https://linear.app/changelog/2026-08-20-coding-environments) (2026-08-20) | Medium: state lives in Linear, exposed by API | Solo, Small |
| Jira | Lists [Claude, Cursor, Codex, Copilot, MCP agents and a native agent](https://www.atlassian.com/software/jira/dev.md); planning and scaling features are waitlisted (acc.) | Agents in Jira reported [GA in May 2026](https://community.atlassian.com/forums/Jira-articles/Introducing-Agents-in-Jira/ba-p/3194583) [S] | Not checked | High if already standardised on Atlassian | Platform |
| Slack or Teams mention | Grok Build agents start from [Slack, Teams, Linear, Jira and GitHub under team service accounts](https://cursor.com/changelog) (2026-12-07); Devin takes [chat, tracker, incident and webhook triggers](https://docs.devin.ai/product-guides/automations) (acc.) | Shipping | Agent usage | High: conversation is a poor system of record (inference) | Small |
| Beads | Task store for agents, backed by the Dolt database, used by Gas City ([repo](https://github.com/gastownhall/beads), MIT, pushed 2026-12-22) | Active open source | Free | Low | Solo |

**Build versus buy (inference):** buy the tracker. Build only a readiness gate, such as a label plus a required template, so agents never pick up vague work. Avoid chat as the only record.

## 2. Specs, planning and repo instructions

**What it does:** gives the agent intent, constraints and acceptance criteria, plus standing knowledge of how the repo works.

| Option | What you get today | Maturity | Pricing | Lock-in | Fit |
| :- | :- | :- | :- | :- | :- |
| AGENTS.md / CLAUDE.md | Plain Markdown instructions. [AGENTS.md](https://github.com/agentsmd/agents.md) is an open format (repo, MIT). Claude Code [can read AGENTS.md in place of CLAUDE.md](https://code.claude.com/docs/en/memory.md) (acc.) | Established | Free | Very low | All |
| GitHub Spec Kit | Processes for features, bug fixes and idea assessment, across multiple agents ([repo](https://github.com/github/spec-kit), MIT, v1.5.1, 2026-12-15) | Active, frequent releases | Free | Low: files in repo | Solo, Small |
| OpenSpec | Per-change proposal, spec, design and task files; positions itself for existing codebases ([repo](https://github.com/Fission-AI/OpenSpec), MIT, v2.4.2, 2026-12-21; vendor claim) | Active | Free | Low | Solo, Small |
| Kiro (AWS) | Spec-led IDE. Autonomous mode and cloud automations are [web-only](https://kiro.dev/faq/index) [S] | Commercial product | [$0 to $200 per user; Teams $20 per seat](https://kiro.dev/pricing/) (acc.) | Medium to high: agent and credits are bundled | Small |
| Tessl | Manages skills, evals and agent runs across teams | Software factory positioning announced [November 2026](https://sdtimes.com/ai-native-software-development/tessl-launches-software-factory-platform-to-support-ai-codings-transition-from-assistance-to-execution/) [S] | [$0, $100 per month, custom](https://tessl.io/pricing) (acc.) | Medium | Small, Platform |

Two broader method packs are also active: [BMAD](https://github.com/bmad-code-org/BMAD-METHOD) (repo, MIT licence text) and [Superpowers](https://github.com/obra/superpowers) (repo, MIT).

**Build versus buy (inference):** start with one instruction file and one spec template. Adopt Spec Kit or OpenSpec only if you want a ready-made process. The spec content is yours to write; no tool supplies it. Paid tools earn their place when many repos need shared, versioned context.

## 3. Agent harness and runtime

**What it does:** runs the model-tool loop that reads code, edits, executes and reports. The choice is a local CLI you wrap, an SDK you program, or a hosted agent.

### Local CLIs and SDKs

| Option | Current state | Pricing | Lock-in | Fit |
| :- | :- | :- | :- | :- |
| Claude Code and Agent SDK | Print mode has [turn and dollar caps](https://code.claude.com/docs/en/cli-reference.md) (acc.). Repo shows no recognised licence ([repo](https://github.com/anthropics/claude-code)) | [Pro $20, Max $100, Ultra $200 monthly](https://claude.com/pricing) (acc.), or API rates. Scripted runs signed in with a plan [draw on plan limits](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan) (acc.) | Medium: Claude models | All |
| Codex CLI | Apache-2.0, very active ([repo](https://github.com/openai/codex)) | [Plus $20, Pro from $100, Business $25 billed monthly](https://learn.chatgpt.com/docs/pricing), or API rates (acc.). API-key use excludes cloud features | Medium: mainly OpenAI | All |
| OpenCode | MIT ([repo](https://github.com/anomalyco/opencode), pushed 2026-12-22) | Free plus model cost | Low | Solo, Small |
| Pi | MIT; the repo moved to earendil-works ([repo](https://github.com/earendil-works/pi)) | Free plus model cost | Low; suits custom harnesses (inference) | Solo, Platform |
| OpenHands | MIT and self-hostable ([repo](https://github.com/OpenHands/OpenHands)) | [Free; Teams $500 per month for 10 users; custom](https://openhands.dev/pricing) (acc.) | Low | Small, Platform |

**Terms note:** Anthropic says plan limits [assume ordinary individual usage](https://code.claude.com/docs/en/legal-and-compliance.md), and that developers building products or services should use API keys (acc.). A one-person factory on your own repos appears to sit within plan use, but a shared or high-volume one should budget for API billing (inference; confirm with Anthropic).

Google's current terminal agent is [Antigravity CLI](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) (2026-05-19), which replaced Gemini CLI for consumer users. I did not check its pricing or licence.

### Hosted agents

| Option | Current state | Pricing | Watch for | Lock-in (inference) | Fit |
| :- | :- | :- | :- | :- | :- |
| GitHub Copilot cloud agent | Works on one branch and opens [one pull request per task; Actions-based sessions stop at 59 minutes](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent) (acc.) | [Pro $10, Pro+ $39, Max $100](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing) with metered credits (acc.) | GitHub-hosted repos only. Individual sign-ups were reported [paused on 2026-06-01](https://github.blog/changelog/2026-06-01-updates-to-github-copilot-billing-and-plans/) [S]; current status unverified | High: GitHub host | Solo, Small, Platform |
| Claude Code cloud sessions | Schedules, API calls and GitHub events can start runs; that trigger feature is a [research preview](https://code.claude.com/docs/en/routines.md) (acc.). [Self-hosted runners](https://code.claude.com/docs/en/self-hosted-environments.md) are public beta on Team and Enterprise (acc.) | Plan usage | Scheduled tasks belong to one person's account and act as that person | Medium to high: Claude models, Anthropic control plane | Solo, Small |
| Claude Managed Agents | API-hosted harness and sandbox, [beta](https://platform.claude.com/docs/en/managed-agents/overview) (acc.) | [Tokens plus $0.08 per running session-hour](https://platform.claude.com/docs/en/about-claude/pricing) (acc.) | Claude only; most deployments are not eligible for zero data retention | High: Claude API | Small, Platform |
| Codex Cloud | Runs tasks in [isolated workspaces with reusable environments](https://learn.chatgpt.com/docs/cloud.md) (acc.) | ChatGPT plan or credits | Code Review plus the Linear and GitHub integrations rely on [Codex Cloud (Legacy), which OpenAI plans to deprecate](https://learn.chatgpt.com/docs/environments/cloud-environments) (acc.) | High: OpenAI plan and models | Solo, Small |
| Grok Build (formerly Cursor) | Cloud agents, [event automations](https://docs.grok.com/build/agents-window/cloud-agent/automations.md) and [self-hosted execution](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted.md), with inference still hosted (acc.) | Cloud agents start at [Premium, $30](https://grok.com/pricing); [third-party models cost extra](https://docs.grok.com/build/agents-window/models-and-pricing.md) (acc.) | Old Cursor plans are legacy. OpenAI model availability is unconfirmed | Medium to high: several model vendors, hosted agent loop | Small |
| Devin | Hosted agent, review and [event automations with spend caps and rate limits](https://docs.devin.ai/product-guides/automations) (acc.) | [Free, $20, $200; Teams $80](https://docs.devin.ai/admin/billing/self-serve.md) (acc.). A third party adds [$40 per full Teams seat](https://composio.dev/content/best-ai-software-factories) (2026-11-20) | Jira and Teams integrations are Enterprise-only | High: hosted agent and sessions | Small, Platform |

**Build versus buy (inference):** do not write an agent loop first. Wrap an existing CLI behind a thin command that takes a task file and returns a branch and a result file. That interface is your protection against vendor change. Move to an SDK only when you need custom tools or your own service.

## 4. Orchestration

**What it does:** decides what runs next, in which isolated workspace, with what retries, limits and human gates.

| Option | What it is | Maturity | Pricing | Lock-in | Fit |
| :- | :- | :- | :- | :- | :- |
| Ralph loop | A shell loop that feeds the same prompt and plan to a fresh agent, one task at a time. Its author limits it to [new codebases](https://ghuntley.com/ralph/) (2025-07-14) | Technique, not a product | Free plus tokens | Very low | Solo |
| Built-in agent features | Claude Code offers [/goal](https://code.claude.com/docs/en/goal.md), where a separate model checks completion, plus [subagents, workflows, projects and teams](https://code.claude.com/docs/en/agents.md) (acc.) | Mixed: agent teams experimental, agent view research preview, projects public beta | Plan or API | Medium | Solo, Small |
| Symphony (OpenAI) | A specification and Elixir reference that maps each Linear issue to an isolated agent run; OpenAI [will not maintain it as a product](https://openai.com/index/open-source-codex-orchestration-symphony) (2026-04-27) | Reference; v0.0.3, 2026-09-15 ([repo](https://github.com/openai/symphony), Apache-2.0) | Free | Low code lock-in; Linear and Codex app-server assumed | Small, Platform |
| Agentic Workflows (GitHub) | Markdown compiled to Actions YAML. Supports [Copilot, Claude, Codex, Antigravity and Pi, read-only by default](https://github.github.com/gh-aw/) (acc.) | GA 2026-10-28; v1.4.8 is the latest non-prerelease, 2026-12-05 ([repo](https://github.com/github/gh-aw), MIT) | Actions plus model usage | Medium | Solo, Small, Platform |
| Gas City | Configurable multi-agent platform with formulas, review gates and a dashboard | v1.5.3, 2026-12-16 ([repo](https://github.com/gastownhall/gascity), MIT) | Free | Low to medium: brings its own task store and concepts | Solo expert, Platform |
| Temporal | General durable workflow engine: retries, timers, waits for people | Mature. Its OpenAI Agents SDK [sandbox support is pre-release](https://docs.temporal.io/develop/python/integrations/openai-agents-sdk) (acc.) | [Self-host free; cloud pay-as-you-go; Business from $500](https://temporal.io/pricing) (acc.) | Medium | Platform |
| Inngest | Event-driven durable functions | Mature hosted service (inference). Server licence is [SSPL with delayed Apache-2.0](https://github.com/inngest/inngest) (repo) | [Free; Pro from $99](https://www.inngest.com/pricing) (acc.) | Medium | Small |

**Gas Town status:** the original has had no release since [v1.2.1 on 2026-06-06](https://github.com/gastownhall/gastown) (repo), though the repo still receives pushes. Its creator, Steve Yegge, wrote that it stopped working well for him after a model change, [quoted by Simon Willison](https://simonwillison.net/2026/Aug/4/steve-yegge/) (2026-08-04). Evaluate Gas City instead.

**Local parallel sessions:** git worktrees separate files, not ports, databases or credentials (inference). [Claude Code supports them natively](https://code.claude.com/docs/en/worktrees.md) (acc.). [Orchestrator.inc](https://github.com/OrchestratorInc/agent-orchestrator), formerly Composio's agent-orchestrator, adds a desktop board (repo, Apache-2.0).

**Build versus buy (inference):** begin with one queue, one worker and one task per run. Use CI as the scheduler until you need runs that wait days, survive restarts or fan out across repos. A durable engine is justified then, not before. Multi-agent hierarchies add cost and failure modes, so earn them with measured need.

## 5. Sandboxes and development environments

**What it does:** gives each run a reproducible environment and limits what a mistaken or manipulated agent can reach.

Anthropic's guidance is that its Bash sandbox alone is [not sufficient for fully unattended runs](https://code.claude.com/docs/en/sandbox-environments.md), because file tools, MCP servers and hooks run outside it. It recommends a container, VM or whole-process sandbox (acc.).

| Option | Isolation | Maturity | Pricing in the vendor's own units | Lock-in | Fit |
| :- | :- | :- | :- | :- | :- |
| Dev container | Container | Established | Your compute | Very low | All |
| Docker Sandboxes | [microVM](https://docs.docker.com/ai/sandboxes/) (acc.) | Release stage not stated in docs | [Local free; cloud default size $0.14 per hour](https://www.docker.com/blog/introducing-cloud-sandboxes/) (2026-09-24). Confirm commercial terms | Medium | Solo, Small |
| E2B | Hosted sandbox | Established | [$0.000014 per vCPU-second and $0.0000045 per GiB-second; Pro adds $150 per month](https://e2b.dev/pricing) (acc.) | Low to medium | Small, Platform |
| Vercel Sandbox | Hosted sandbox | Docs updated 2026-12-16 | [$0.128 per active CPU-hour and $0.0212 per provisioned GB-hour](https://vercel.com/docs/sandbox/pricing) (2026-12-16) | Medium | Small |
| Modal | Hosted sandbox | Established | [Active billing: $0.00003942 per core-second and $0.00000667 per GiB-second. Fixed billing: $0.00001389 and $0.000005](https://modal.com/pricing) (acc.) | Medium | Small, Platform |
| Daytona | Hosted sandbox | Hosted service active; [public repo unmaintained since June 2026](https://github.com/daytonaio/daytona) (repo) | [$0.0504 per vCPU-hour and $0.0162 per GiB-hour](https://www.daytona.io/pricing) (acc.) | Medium | Small, Platform |
| OpenShell | Self-run sandbox, policy and credential layer; [now a CNCF project](https://github.com/ai-openshell/openshell) (repo) | Early: v0.1.13, 2026-12-16, Apache-2.0 | Free | Low | Platform |

These prices are **not directly comparable**. Modal prices cores while others price vCPUs, Modal offers active or fixed billing, and Vercel bills active CPU. Test your own workload.

**Build versus buy (inference):** a dev container plus CI runner is enough for a solo start. Buy hosted sandboxes when concurrency exceeds your machine. Run your own fleet only for private-network, compliance or special-hardware needs.

## 6. Verification

**What it does:** decides whether the output is acceptable without relying on the author agent's word. This layer controls how much human review you can safely remove (inference).

| Layer | Options | Status and price | Lock-in | Fit |
| :- | :- | :- | :- | :- |
| Deterministic CI | Tests, types, lint, security scans in GitHub Actions or your existing CI | Mature; existing CI cost | Low | All |
| Browser checks | [Playwright](https://playwright.dev/docs/test-agents) includes planner, generator and healer agents (acc.); [agent-browser](https://github.com/vercel-labs/agent-browser) is a CLI (repo, Apache-2.0) | Active, free | Low | All |
| AI review: Copilot | Can review and [count as an approver; approvals are GA](https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/) (2026-10-28) | AI credits; also uses [Actions minutes](https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/) [S] | Medium | Solo, Small, Platform |
| AI review: Claude | [Code Review is GA on Team and Enterprise](https://code.claude.com/docs/en/claude-ship.md); solo plans can run [/ship](https://code.claude.com/docs/en/ship-command.md) locally (acc.) | [Token-billed; no spend cap until you set one](https://code.claude.com/docs/en/code-review-costs.md) (acc.) | Medium | Solo locally; Small, Platform hosted |
| AI review: CodeRabbit | Cross-platform reviewer | [From $1 per review; per-seat pricing for existing subscriptions](https://www.coderabbit.ai/pricing) (acc.) | Low | Solo, Small |
| AI review: Greptile | Reviewer plus separate QA runs | [Base review $1; QA run $3](https://www.greptile.com/pricing) (acc.) | Low | Solo, Small |
| AI review: open source | [PR-Agent](https://github.com/The-PR-Agent/pr-agent), community-maintained and distinct from Qodo's product (repo, MIT) | Free plus model cost | Low | Solo, Platform |
| Agent and prompt evals | [promptfoo](https://github.com/promptfoo/promptfoo) (repo, MIT) or [Langfuse](https://github.com/langfuse/langfuse) (repo, MIT core with separate enterprise code) | Active | Low | Small, Platform |
| Service emulators | [LocalStack for SaaS](https://www.localstack.cloud/localstack-for-saas-applications) covers Stripe, Plaid, Xero, Resend, Slack and Logo.dev (acc.) | Public beta; included with accounts during beta | Medium | Small, Platform |

**Holdout scenarios.** StrongDM keeps user-level scenarios [outside the codebase and has a model judge repeated runs](https://factory.strongdm.ai/), using behavioural copies of third-party services (2026-02-06; vendor claim). The reason is that an agent able to edit tests can bend them to fit the code. I found no turnkey equivalent. A minimal version is a separate repo or CI secret store of scenarios that the coding agent cannot read, run by a different job that returns only a short failure summary (inference).

**Build versus buy (inference):** buy generic review; build your acceptance scenarios. Reviewing with the same model family as the author leaves correlated blind spots, so use a different model, deterministic checks, or both. Do not let an AI approval alone satisfy a required human approval by accident: Claude's approval, for example, [can count toward a GitHub rule](https://code.claude.com/docs/en/approvals.md) (acc.).

## 7. Merge, deploy and rollback

**What it does:** serialises changes, applies risk policy, limits blast radius and makes reversal cheap.

### GitHub plan limits that shape the design

| Control | Private repo availability | Source |
| :- | :- | :- |
| Protected branches | Pro, Team, Enterprise. Free covers public repos only | [Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) (acc.) |
| Rulesets | Pro, Team, Enterprise Cloud. Free covers public repos only | [Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) (acc.) |
| Native merge queue | Organisation-owned on Enterprise Cloud. Public organisation repos also qualify | [Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) (acc.) |
| Required reviewers on a deployment environment | Not on Free, Pro or Team; public repos only on those plans | [Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) (acc.) |

### Options

| Option | What it does | Maturity and price | Lock-in | Fit |
| :- | :- | :- | :- | :- |
| Protected main plus required checks | The basic merge gate | Mature; plan limits above | Low to medium | All |
| Copilot Agent Merge | Fixes failed workflows, conflicts, review comments and scan alerts. [On all paid Copilot plans; does not auto-enrol pull requests from users or bots without a licence](https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/) (2026-12-15) | Available; I found no GA label | Medium | Solo, Small, Platform |
| Claude PR Steward and Approvals | Steward pushes fixes and [is designed not to merge](https://code.claude.com/docs/en/claude-ship.md); [Approvals](https://code.claude.com/docs/en/approvals.md) applies a path and risk policy (acc.) | Both public beta, Team and Enterprise only; token-billed | Medium | Small, Platform |
| Graphite | Stacked pull requests and a stack-aware merge queue; [bought by Cursor](https://techcrunch.com/2025/12/19/cursor-continues-acquisition-spree-with-graphite-deal) (2025-12-19) | Current pricing and post-rebrand plans not verified | Medium | Small |
| Vercel Rolling Releases | [Staged traffic with rollback; one project on Pro](https://vercel.com/docs/rolling-releases) (2026-12-10) | Included on Pro and Enterprise | High: Vercel apps only | Solo, Small |
| Argo Rollouts | Kubernetes canary and blue-green with [metric-driven rollback](https://github.com/argoproj/argo-rollouts) | Active: v1.11.0, 2026-12-09; free | Low on Kubernetes | Platform |
| LaunchDarkly Release Autopilot | Recommends flags, wraps changes, releases in stages and cleans up. [A person must approve each flag plan](https://launchdarkly.com/docs/home/release-autopilot) (acc.) | [GA reported 2026-11-16](https://launchdarkly.com/blog/release-autopilot-releases-that-run-themselves/) [S]; select plans | Medium to high | Platform |

**Build versus buy (inference):** use the rollback your host already provides. Without native merge queue, set worker concurrency to one per repo, require branches to be current, and merge serially. On Free, Pro or Team private repos, make the merge itself the human approval point because deployment reviewers are unavailable. Treat database migrations, authentication, billing and infrastructure as human-approved paths regardless of tooling: code rollback does not undo data changes.

## 8. Observability, cost, permissions and secrets

**What it does:** records what each run did and cost, stops runaway work, and keeps credentials out of the agent's reach.

| Need | Options | Status and price | Lock-in | Fit |
| :- | :- | :- | :- | :- |
| Run traces | Claude Code exports [OpenTelemetry metrics and events; traces are beta](https://code.claude.com/docs/en/monitoring-usage.md) (acc.) | Free export; you supply storage | Low | Small, Platform |
| Trace store | [Langfuse](https://langfuse.com/pricing), now under ClickHouse copyright ([repo](https://github.com/langfuse/langfuse)) | [Free, $29, $199, $2,499 per month; self-host free](https://langfuse.com/pricing) (acc.) | Low | Small, Platform |
| Trace standard | OpenTelemetry generative-AI conventions | First release [v0.1.0, 2026-11-21](https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0); pre-1.0, so expect field changes | Low | Platform |
| Per-run caps | Claude Code [dollar and turn limits](https://code.claude.com/docs/en/cli-reference.md); Agentic Workflows [defaults to 1,000 credits, about $10, per run](https://github.github.com/gh-aw/) (acc.) | Built in; Claude's figure is a client-side estimate | Low | All |
| Model gateway | [LiteLLM](https://github.com/BerriAI/litellm) (repo, MIT core with separate enterprise code) or a commercial gateway | Active, but see the security note below | Medium | Platform |
| Credential brokering | OpenShell [injects credentials only for approved endpoints](https://github.com/ai-openshell/openshell) (repo); [Agent Vault in Infisical](https://infisical.com/docs/documentation/platform/agent-vault/overview) uses a similar pattern (acc.) | OpenShell is early | Medium | Small, Platform |
| Permissions | Agentic Workflows separates a [read-only agent from a scoped job that applies writes](https://github.github.com/gh-aw/) (acc.) | GA | Medium | All |

**Cost baseline.** Anthropic reports averages of about $13 per developer per active day and $150-250 per developer per month [across enterprise deployments](https://code.claude.com/docs/en/costs.md) (acc.; vendor claim). That describes developers using a tool, not agents running around the clock, so do not budget a factory from it.

**Security note on LiteLLM.** Compromised PyPI releases were reported in [March 2026](https://www.sonatype.com/blog/compromised-litellm-pypi-package-delivers-multi-stage-credential-stealer) [S] and again on [2026-10-21, version 1.107.0](https://www.mend.io/?p=26750) (page opened). A gateway holds every model key, so pin and verify releases or choose a managed alternative.

**Limits of brokering (inference):** hiding a token does not limit what the agent can do through the proxy. Scope the underlying permission as well.

**Build versus buy (inference):** build a small run ledger first: task, commit, model, prompt version, cost, checks and outcome. Buy tracing when you need search across many runs. Start with provider spend limits and per-run caps; add a gateway when several teams or providers need shared control.

## End-to-end software factory products

| Product | What it offers | Status | Pricing | Lock-in | Fit |
| :- | :- | :- | :- | :- | :- |
| Factory | Droid agents across local and cloud. Workstreams is reported as the [successor to Missions](https://www.startuphub.ai/ai-news/artificial-intelligence/2026/factory-replaces-prompting-with-delegated-agents.md) (2026-12-04). Factory's [pricing page](https://factory.com/pricing) banners it as a release but names no plan or price for it (acc.) | Commercial | [$0, $20, $100, $200; Teams $60 plus $40 per person; custom](https://factory.com/pricing) (acc.). [Missions need prepaid Extra Usage](https://docs.factory.com/pricing.md) (acc.) | High; bring your own models | Solo, Small, Platform |
| Warp Factories | [Factory defined as code; supports several agents](https://www.warp.dev/factories) (acc.) | Early access | [$3.50 per agent-hour pay as you go, or $250 per team plus $3.00; compute and inference extra](https://www.warp.dev/pricing) (acc.) | Medium | Small, Platform |
| Devin | See layer 3 | Commercial | See layer 3 | High | Small, Platform |
| 8090 Software Factory | [Requirements, blueprints, work orders, tests and feedback](https://docs.8090.ai/) (acc.) | Commercial | No price on the [page I opened](https://www.8090.ai/pricing) (acc.); [$200 per user plus usage](https://rywalker.com/research/8090-software-factory) reported [S] | High | Small, Platform |

## Open-source factories

| Project | What it offers | Status | Licence | Fit |
| :- | :- | :- | :- | :- |
| Mastra Factory | Intake, staged board, sandboxed agents, human rules by stage | [Beta, not yet 1.0](https://mastra.ai/blog/announcing-new-capabilities-in-mastra-factory) (2026-11-18) | [Apache-2.0 with separate enterprise code](https://github.com/mastra-ai/mastra) (repo) | Small, Platform |
| SuperPlane | YAML workflows across agents, CI and approvals; [single-VM self-host or cloud](https://github.com/superplanehq/superplane) | Active (repo, pushed 2026-12-22) | Apache-2.0 with separate enterprise code | Small, Platform |
| Archon | YAML workflows, queues, approvals and [per-run cost](https://github.com/coleam00/Archon) | Active (repo, pushed 2026-12-22) | MIT | Solo, Small |
| Fabro | [Process graph with verification gates and mixed models](https://github.com/fabro-sh/fabro) | Active; recent builds are nightlies (repo, 2026-12-18) | MIT | Solo expert |
| Attractor (StrongDM) | [Three natural-language specs](https://github.com/strongdm/attractor) you ask an agent to implement; no product | Last push 2026-03-17 (repo) | Apache-2.0 | Platform, or as reading |
| Vercel ai-sdk-factory | [Public example with a deployable template](https://vercel.com/blog/building-a-software-factory-for-ai-sdk); people approve merges (2026-08-12) | Example, tied to Vercel services | Described as open source; licence not checked | Small on Vercel |

**Build versus buy (inference):** an end-to-end product is quickest if you accept its workflow and hosting. An open-source factory gives you control but adds an operating burden. In either case, test exportability: can you leave with specs, run history, workflow definitions and scenarios?

## Deprecated, renamed or fading

| Item | Status | Use instead |
| :- | :- | :- |
| Cursor | [Now Grok Build](https://cursor.com/changelog) after SpaceX's purchase (acc.); rebrand announced [2026-11-30](https://forum.cursor.com/t/cursor-is-now-grok-build/179623) | Use current Grok Build plans and docs |
| Google Jules | [Read-only after 2026-11-11; closes 2026-12-31](https://jules.google/docs/changelog/) (acc.) | Any hosted agent in layer 3 |
| Gemini CLI | [Consumer and free access ended 2026-06-18](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/); paid API keys and enterprise licences continue (2026-05-19) | Antigravity CLI |
| container-use (Dagger) | [Archived](https://github.com/dagger/container-use) (repo) | Dev containers, Docker Sandboxes |
| Daytona open-source repo | [Unmaintained since June 2026](https://github.com/daytonaio/daytona) (repo); hosted service continues | Hosted Daytona or another sandbox |
| Vibe Kanban | [Company closed; project moved to community maintenance](https://www.vibekanban.com/blog/shutdown) (acc.) | A tracker plus a maintained orchestrator |
| Codex Cloud (Legacy) | [Planned for deprecation](https://learn.chatgpt.com/docs/environments/cloud-environments) (acc.) | Avoid new dependence on its GitHub and Linear paths |
| Infisical Agent Proxy and open-source agent-vault | [Proxy deprecated](https://infisical.com/docs/documentation/platform/agent-proxy/local-agent-proxy.md) (acc.); [standalone repo no longer recommended](https://github.com/Infisical/agent-vault) (repo) | Agent Vault inside Infisical |
| Codegen standalone | [Discontinued January 2026 after ClickUp acquired it](https://mastra.ai/articles/best-software-factory) (2026-10-22, competitor's account) | ClickUp-only version |
| Snarktank Ralph | [No push since 2026-02-02](https://github.com/snarktank/ralph) (repo) | Your own loop or /goal |

**Bot-related limits:** Bugbot [caps reviews on bot-opened pull requests and ignores manual commands from bots](https://docs.grok.com/build/agents-window/bugbot.md) (acc.).

## Conflicts and unverified items

- **Workstreams:** the feature description rests on one trade article (The New Stack blocked access). Factory's site shows it as released, but plan, price and maturity are unclear.
- **OpenAI models in Grok Build:** secondary reports disagree. The [current model page](https://docs.grok.com/build/agents-window/models-and-pricing.md) names Anthropic, Google and SpaceXSI, and more, but not OpenAI (acc.).
- **Copilot sign-ups:** I could not confirm whether the June pause on new individual plans has ended.
- **Warp pricing:** Warp's live page conflicts with a [November comparison](https://composio.dev/content/best-ai-software-factories) (2026-11-20). I used the live page.
- **Jira agents:** GA date comes from a search summary; the page returned no usable text.
- **Docker Sandboxes:** local use is described as free, but I did not find explicit commercial licence terms.
- **Not tested:** I installed and ran nothing. Maturity labels rest on documentation, releases and repo activity, not hands-on use.

## Reference shapes

Everything in this section is **my inference**, not a sourced recommendation.

| Layer | A. Minimal solo | B. Small team | C. Platform team |
| :- | :- | :- | :- |
| Intake | GitHub Issues with a ready label | Linear or GitHub Issues, with a readiness checklist | Existing Jira or Linear, plus alerts, through one intake API |
| Specs | AGENTS.md and one spec template | Same, plus Spec Kit or OpenSpec if useful | Versioned templates, ownership and risk classes |
| Harness | One CLI: Claude Code, Codex or OpenCode | One primary agent, plus a second model for review | Internal task interface over at least two harnesses |
| Orchestration | One-task loop or scheduled CI job; concurrency of one | GitHub Agentic Workflows, or a trial of SuperPlane, Archon or Mastra Factory | Temporal or equivalent, with queues, retries and human waits |
| Sandbox | Dev container or Docker Sandboxes | CI runners or one hosted sandbox provider | Self-hosted or private-network fleet with egress policy |
| Verification | CI, browser smoke tests, AI review, a few hidden scenarios | Same, plus a separate scenario repo and per-pull-request review | Scenario service, service emulators, evals on every harness change |
| Merge and deploy | Human merges; host's instant rollback | Human merges by default; low-risk paths may be automated later | Risk-based policy, merge queue, canary, metric-driven rollback |
| Control | Per-run and provider spend caps; narrowly scoped token | Run ledger, shared budget, separate bot identity | Tracing, credential broker, gateway, audit log, cost by team |
| Private GitHub plan | Pro at minimum, to protect main | Team; process merges serially | Enterprise Cloud for native merge queue and deployment reviewers |
| Main thing not to build yet | Multi-agent hierarchy | Workflow engine or sandbox fleet | Custom model-tool loop, unless needs demand it |

**Suggested order for any shape:** make one task type reproducible in a sandbox; add checks the agent cannot edit; record cost and outcome; increase concurrency; only then remove human approvals, one low-risk path at a time.

**Decisions that would change the choice:** whether code may leave your network, GitHub or another host, public or private repos, deployment platform, monthly budget, and which changes may ever merge without a person.
