# 第三方 Skill 快照来源

本目录是第三方 skill 的 vendored 快照，一并入仓以便其他主机离线一键安装。
保留上游快照的来源与日期。本仓库允许有记录的本地策略修订；更新上游时逐项合并，不能整目录覆盖本地修订。当前修订记录见 ../migration/SKILL-OPTIMIZATION-2026-10-08.md。

2026-10-26 的逐文件核验结果见 `vendor-lock.json`：记录精确基线 commit、当前上游 HEAD、路径映射、本地修改和无法确认来源的 Skill。`mixed` 表示快照包含本地修订，不表示来源不完整；`local_only_unresolved_skills` 仍明确保留来源未知状态。基线用于比较和恢复，不表示要把本地文件重置成该版本。

| 目录 | 上游 | 同步日期 | 说明 |
|------|------|----------|------|
| `cloudflare/` | https://github.com/cloudflare/skills | 2026-09-17 | 全量 14 个，含本地此前缺失的 `nextjs-on-cloudflare` |
| `mattpocock/` | https://github.com/mattpocock/skills | 2026-09-17 | engineering / productivity / misc 全量（有意排除上游 `grill-me`，与 `grilling` 重复；排除上游 `code-review`，自研版替代；排除不稳定目录 `implement-spec` / `pr` / `retro`）；`in-progress` 中仅收录本地已启用的 6 个；另有 3 个上游已不存在的本地快照（`edit-article`、`qa`、`request-refactor-plan`），来源不明、按本地版本保留。2026-11-01 本地合并：`claude-handoff`→`handoff`，`ubiquitous-language`→`domain-modeling`，`grill-with-docs`→`grilling`+`domain-modeling`，`design-an-interface`→`codebase-design/DESIGN-IT-TWICE.md`，`writing-great-skills`→`writing-for-agents`；删除 `obsidian-vault`（依赖作者个人路径）、`scaffold-exercises`（课程专用）。同步上游时不要把这些目录重新带回。2026-11-03 本地修订：`grilling` 每轮问题改为经交互选择器（Claude Code `AskUserQuestion`）呈现选项，文本格式仅作回退；2026-11-14 本地修订：`grilling` description 补 `grillme`/`grill me`/中文触发词与需求不明确场景，`app-shell-ui` description 补页面优化/重设计触发词，均只改 frontmatter 发现入口 |
| `app-shell-ui/` | https://github.com/yg2224/app-shell-ui | 2026-09-17 | Apache-2.0，需整目录安装（含 assets / references）。2026-12-02 本地新增 `references/anti-generic-web.md`：吸收 google-gemini/demolab `gemini-frontend-design` 的反 AI 味视觉纪律（字号/首屏/装饰禁令与交付审计），由 SKILL.md Website Mode 按需引用；同步上游时保留该文件与引用 |
| `google-gemini/` | https://github.com/google-gemini/demolab | 2026-12-02 | Apache-2.0（LICENSE 随目录保留）。仅收录 `deep-research`（多子代理并行深度调研），description 本地化为中文并补路由边界，正文附 Local adaptation 节映射本宿主子代理与证据分级；上游 `gemini-frontend-design` 不整包安装，增量已吸收进 `app-shell-ui/references/anti-generic-web.md`，同步上游时不要把它作为第二个设计入口带回 |

同步方法：

```bash
git clone --depth 1 <上游地址> /tmp/<name>
# 先按 vendor-lock.json 的 base_commit 获取旧基线并比较本地修订
# 再获取选定的新上游版本，逐文件合并，不能整目录覆盖
# 保留本地触发、授权、引用及各端元数据差异，运行 validate-skills.py 和 test-sync.py
# 最后更新 lock 的基线、上游 HEAD、路径映射与本地修订，以及本表同步日期
```
