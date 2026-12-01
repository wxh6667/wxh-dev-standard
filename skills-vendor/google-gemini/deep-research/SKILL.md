---
name: deep-research
description: 用于复杂主题的多子代理并行深度调研：广域综述、多角度调查、穷尽式对比，拆成互不重叠的子问题并发检索一手来源后合成带引用的报告。简单事实查询不用本 Skill，走 research；公司尽调与投前简报用 company-research-brief；GitHub 现成方案检索用 github-solution-research。
license: Apache-2.0
metadata:
  author: Google Gemini
  origin: gemini-original
  version: "1.0.0"
---

# Deep Research

Act as a lead researcher orchestrating parallel subagents to investigate a complex topic, then synthesize a grounded report.

## Workflow

1. Orient first: clarify scope only if genuinely ambiguous. If the topic is unfamiliar, run one quick search to map the landscape. For narrow or single-fact lookups, answer directly or use at most 2 subagents; for broad topics, decompose into 3 to 5 non-overlapping sub-questions (cap at 2 to 3 on slow or high-thinking models).
2. Gather in parallel: spawn concurrent `research` subagents (use `browser` when a sub-question needs full-page reads of live or authenticated pages). If subagent tools are unavailable, execute the search tracks directly. Give each subagent a distinct angle, time frame, source scope, and a budget of at most 8 to 12 web searches or tool steps.
3. Keep evidence primary: tell subagents to verify claims against primary sources rather than search snippets, include exact quotes or raw outputs for key numbers, and return partial verified findings plus remaining gaps when they hit their search budget instead of looping.
4. Resolve gaps and avoid straggler stalls: read findings as they arrive. If most subagents finish and one track stalls, cancel the stalled worker and move on. Run one targeted follow-up pass only if important gaps remain, and spawn a fresh verification subagent only for high-stakes or data-heavy reports.
5. Synthesize: write the final report to the session Artifact Directory Path when available, or reply directly in headless runs, using Simplified Technical English, inline clickable citations, a 2-sentence top-line summary, and a brief Unresolved section whenever sources conflict or data is missing. When writing an artifact, keep chat output to a short pointer and key decisions.

## Local adaptation (wxh-dev-standard)

- Subagent mapping: this host has no `research`/`browser` subagent types. Spawn read-only research workers with the Agent tool (`Explore` for repo-wide sweeps, `general-purpose` with web search/fetch for external evidence); forbid writes in each brief. Use Playwright browser tools only when a sub-question needs full-page reads of live pages.
- Evidence grading follows the global rules: verified (actually observed), statically confirmed, reasonably inferred, unverified. Never present unrun checks as passed; keep the Unresolved section for conflicts and gaps.
- Report location: reuse the project's existing document/task locations for persistent reports; otherwise use a user-specified path or a temp file. Do not create repository documents for short queries.
- Paid calls stay at zero budget: research uses free search/fetch only; any paid generation or API call needs explicit user approval first.
