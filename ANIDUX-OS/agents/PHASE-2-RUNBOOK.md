# Phase 2 — AI Agent Operating Setup

## What this phase establishes
Six reusable specialist subagents plus shared operating instructions for Claude Code. These are configuration files and prompts; they do not run continuously or independently in the background.

## Installed configuration
- `.claude/agents/chief-of-staff.md`
- `.claude/agents/product-research.md`
- `.claude/agents/engineering-planner.md`
- `.claude/agents/quality-reviewer.md`
- `.claude/agents/growth-communications.md`
- `.claude/agents/finance-operations.md`
- Root `CLAUDE.md` for company-wide context and approval rules.

## How to activate in Claude Code
1. Open the local clone of this repository in Claude Code.
2. Start or restart the Claude Code session so it loads the project configuration.
3. Use `/agents` to inspect the six project agents.
4. Ask the main Claude session to delegate a bounded task, e.g. "Use anidux-product-research to define the Talent Platform MVP, then have anidux-quality-reviewer challenge the acceptance criteria."
5. Review the output and approve any implementation or external action yourself.

## Recommended first workflow
1. Chief of Staff: turn the March 2027 target into a realistic 4-week plan.
2. Product Research: define the smallest Talent Platform MVP and user journeys.
3. Engineering Planner: inspect the actual app repository and produce a build plan.
4. Quality Reviewer: independently challenge the MVP and test criteria.
5. Growth & Communications: prepare an organic validation plan; do not publish.
6. Finance & Operations: cost the proposed MVP and identify free-tier constraints.

## Guardrails
Agents may research, draft, inspect, plan, and perform explicitly authorized local code tasks. Founder approval remains mandatory for spending, subscriptions, deployments, production changes, public posts, customer contact, hiring, contracts, and legal commitments.

## Important limitation
Creating these files in GitHub does not install them on a computer or start agents. Claude Code reads project agents from the local repository after it is cloned/opened. Agent usage is subject to the connected Claude account's access and usage limits.
