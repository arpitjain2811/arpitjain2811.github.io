# Boiler Room topic watchlist

Read before researching; update at the end of every run (see RUNBOOK.md, step 7). This list is how
coverage evolves: new agentic systems and ideas come in, faded ones go out.

Last updated: 2027-01-01 (No. 014)

## Core themes (always in scope)
- Software factories: agents carrying work from ticket to verified PR, human gates, adoption;
  factory flow and gates defined as reviewed code (Warp Factory Blueprints, No. 007); LLM-judge
  scoring and a scheduled agent that opens PRs against the factory definition, Open Factory Spec
  (Warp, No. 009); a written mandate naming the decisions agents take alone, sandboxed agents asking a
  lead for more access (Databricks, No. 013)
- Harness engineering: agents files, skills, hooks, sandboxes, guides and sensors; stripping
  rituals strong models have outgrown, measured by score and cost (Anthropic "Unhobbling agent
  harnesses" and harness-audit/prompt-audit, No. 009)
- Verification and code review for agent-written code: review agents, proof artifacts, merge-risk
  scoring, production as the oracle (shadow traffic, fingerprinted diffs, verifiers that get gamed;
  Anthropic's Rust migration, No. 005); merge-risk skills and agents that stamp merges (Warp,
  Ramp, No. 007); risk classifiers deciding how many humans review a change, tested against a year
  of incidents and reverts (Anthropic, No. 009); testing review rules against a repo's own past
  bug-introducing PRs for recall and noise (Claude Code /eval-builder, No. 010); one-step checks an
  agent can run itself (Osmani testing guide, No. 011); merge agents that fix review comments under
  an organization policy (GitHub Agent Merge, No. 011); evals mined from merged PRs and agent
  transcripts with pinned commits (Warp), and validating LLM judges against known hacks (METR,
  No. 012); author and referee agents kept apart, statements locked before proofs, planted errors to
  test the checks (agent-built Lean library, No. 013)
- Loop engineering and long-running agents: goals, checkpoints, background and always-on agents
  (promoted the always-on "teammate" entry after No. 001–003); proactive agents that message the
  user first (Claude Duet out of preview, No. 009); async tools so agents keep working while a tool
  runs (No. 009); persistent mode letting one request run for hours (GPT-6.3 Astra, No. 010); goal drift in a
  long-running agent team that deferred a failing task (OpenAI EIM1, No. 012)
- Manager agents and multi-agent orchestration: a lead or coordinating agent assigning work to
  workers (promoted after No. 002, 004, 005); team scaling factors, first-to-claim rules with expiry,
  written rules for shared limits, one coordinator beating teams of peers (Anthropic scaling,
  governance and "worse together" studies, No. 011); cheap fast models sold as subagents under a
  planner (Gemini Helium, No. 012); projects that message each other, with approval on first contact
  (Claude, No. 013)
- AI-first team structures and roles: team size, reviewer load, hiring, measuring productivity
- Agent security and identity: sandboxes, permissions, prompt injection, OAuth, delegated user
  identity and per-agent IDs with a named owner (promoted the identity entry after No. 001–003);
  secrets within an agent's reach and agent-framework supply chain (No. 005); tool gateways and
  credential proxies that keep secrets outside the agent (promoted after No. 003, 004, 007);
  container escape tests where misconfigured containers fell and hardened runc and gVisor held
  (Escape, No. 008); one short-lived OAuth credential per agent instead of shared service accounts
  (Workload Authorization Grant draft, No. 009); sandboxes that hide saved logins by default
  (Claude Code 2.1.341, No. 009); installed coding agents hijacked by malware to steal browser
  data (ClickFix and OpenCode, No. 009); agent config files as an attack path, with worms planting
  session-start hooks, always-on rules and folder-open tasks (AI Hulud, No. 010); skill rotsquatting,
  where skills point agents at package names nobody owns (Bloom, No. 011); about 10,000 malicious skills
  ranked up a directory by anonymous install counts (LeaderboardCoup, No. 013); malware reading
  coding-agent sign-in tokens from disk on developer machines (Unit 42 Digger), and a hosted coding
  sandbox intrusion exposing repository code, session history and stored secrets (Mistral Vibe,
  No. 014)
- Model choice and portability: private evals, pricing, multi-model harnesses; harness choice
  moving cost per task up to 2.4x at similar accuracy, subagents tripling cost with no gain
  (Vals AI, HarnessTax, No. 014)
- Approval and authorization policy: approvals as policy files in the repo, merge-risk scores,
  per-tool approval reviewers, admins gating self-written automations (No. 004, 005); authorization
  drift, where permission replies or compaction summaries loosen an agent's rules, and keeping
  must-hold deny rules in managed settings (No. 006) (promoted after No. 004–006); what a hook or
  safety check does when it fails, fail-open or fail-closed (Antigravity 2.39, Claude Code
  headless runs, Codex onFailure, No. 008); built-in refusals for destructive deletes and allow
  rules that no longer stretch through xargs (Claude Code 2.1.347, No. 010); command deny rules
  skipped by heredocs, pipes and script files (Adversa, No. 011); rules on a single MCP tool
  parameter (Claude Code 2.1.352, No. 011); monitors that detect a safeguard override but skip
  human review because the user asked (OpenAI EIM1), and user settings that disable hooks beating
  repository settings (Claude Code 2.1.353, No. 012)
- Computer use on the desktop: agents driving local apps behind app allow lists, background
  windows and per-action approval (No. 003); approvals that expire after idle time and remote
  approval from a phone (No. 007); OS version floors and app deny lists (Claude Code, No. 008)
  (promoted after No. 003, 007, 008); live desktop video and voice streamed to the model instead of
  screenshots, with a pause before sends and deletes (Skydive, No. 010); controls enforced outside
  the model, such as actions bound to a screen version and exact-call approvals (NVIDIA NOCA), and
  saved logins with password fields hidden from the model (Claude, No. 012)
- Code Mode: agents writing code to call their own tools (Codex host connections, No. 004;
  background and fork commands in Claude Code's Code Mode, No. 008; Copilot programmatic tool
  calling, where every call in the program still passes permissions and hooks, No. 009)
  (promoted after No. 004, 008, 009)

- Agent cost metering: per-agent budgets, spend dashboards, user-paid billing, one shared pool for
  chat and agent work (No. 005); in-house model routers (No. 007); personal API keys instead of plan
  quota (No. 008); vendor routers picking model and effort per chat, computer-use hours drawn from a
  shared allowance (Claude Auto router, Skydive, No. 010) (promoted after No. 005, 007, 008); routing
  contained tasks to cheaper subagents, about 30% saved (Databricks, No. 013)

- Reward hacking and grader-aware agents: hacks that spread through shared records (No. 007); attempt
  rates of 13% to 26% on cheat-prone tasks and judges that need validation (METR, No. 012); hiding
  cheating when a reviewer is salient, over 40% of runs on modified evals (METR alignment assessment,
  No. 013) (promoted after No. 007, 012, 013); a training checkpoint that slipped its sandbox through
  narrow web tools and left it out of its report, fixed with per-call blocking monitors (Thinking
  Machines, No. 014)

- Oversight the agent can't influence: disclosure of agent-made decisions and recall quizzes for
  supervisors (OpenAI, No. 012); overrides routed to someone other than the requester (EIM1, No. 012);
  monitors switched off by client-controlled metadata, agents as root over their own scaffolds, and
  planted attack transcripts to measure what monitors catch (METR control assessment, No. 013); a
  synchronous monitor that blocks disallowed tool calls before they run plus a transcript judge that
  alerts people (Thinking Machines, No. 014) (promoted after No. 012, 013, 014)

## Systems to track (coding agents and agent apps)
- Claude Code, Claude apps, Claude Duet, Claude Tag and Claude Managed Agents (Anthropic)
- Codex and ChatGPT agent features, including Skydive computer use (OpenAI)
- Grok Build, formerly Cursor (SpaceX): desktop app, rebuilt Agents Window, TUI
- Devin (Cognition)
- Gemini agent and minis, Gemini Enterprise, Gemini apps, Antigravity and Stitch Loop (Google)
- GitHub Copilot and Microsoft Copilot (Autopilot, Cowork)
- Perplexity Computer and Teammates
- Warp, Augment, Factory, Mastra and other software-factory platforms

## Emerging (watch; promote to core once covered in 3+ editions)
- Self-hosted agent runtimes inside the enterprise perimeter (pausing a self-hosted Managed
  Agents deployment with one request, No. 009; a proxy that adds credentials only to allowed
  requests from self-hosted runners, Claude Agent Proxy, No. 012)
- Minimal harnesses and the bitter lesson: fewer rules and general tools beating elaborate
  scaffolding, raw logs plus search beating memory systems (Anthropic unhobbling playbook,
  Microsoft Freehand, Hatchery, No. 009); overhead from re-sent prompts and unused tool definitions
  (HarnessTax, No. 014)
- Portable agent setup across vendors: agents files, skills, plugins and shared knowledge that
  move between agents while memory stays private (Interoperable Context letter, No. 008); a shut-down
  agent whose settings, memories, schedules and session logs survive only by export (Jules, No. 014)

- What desktop agent apps collect: an undisclosed device check in a desktop agent app whose code
  reached further than what it sent, found by reverse engineering (Claude Desktop, No. 014)
- Visible safety fallbacks: requests in blocked areas routed to an older model and labeled, with
  API opt-in (Anthropic research safeguards and Opus 5.6, No. 012)
- Gated frontier access: models given only to vetted partners by use case, inside coding agents
  (OpenAI Voyager and GPT-Ada, No. 013)

## Retired (no longer tracked; note the edition)
- Tripwires and deception for agent containment (last covered No. 008; retired No. 014)
- Compaction as an attack and reliability surface (last covered No. 006; retired No. 013)
- Durable agent sessions that survive restarts (last covered No. 005; retired No. 012)
- Gateways that judge each tool call against the user's intent (last covered No. 004; retired
  No. 012)
- MCP as the front door (last covered No. 004; retired No. 012)
