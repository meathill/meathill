# meathill-coding-skills

Agent skills for **Claude Code**, **Gemini CLI**, and other Markdown-based AI
agents — covering everyday software-engineering chores that Meathill keeps
running into across projects.

## What's inside

| Skill | Triggers when you say… |
|---|---|
| **email-campaign** | "发送营销邮件", "发邮件活动", "邮件营销", "邮件分批", "email campaign", "newsletter campaign", "检查退信", "邮件拒收" |
| **code-maintenance** | "maintain", "clean up", "refactor", "tidy up", "DRY up", "address TODOs/FIXMEs", "tech debt markers" |
| **pr-review** | "审一下这个 PR", "帮我 review", "这个 PR 能合吗", "PR review", "review 意见", "处理 review 留言", "review comments" |
| **product-content-audit** | "改文案", "把开发者语言改成人话", "页面跟最近功能不同步", "缺下载/升级链接", "做一次产品内容审查", "SEO/meta 检查" |
| **project-quote** | "报价", "估价", "工时评估", "给客户报价", "竞品分析报价" |
| **seo-audit** | "全站 SEO 审计", "SEO 体检", "关键词研究", "新一轮关键词", "关键词布局", "AI 可见性", "GSC/Bing 关键词", "Google Trends", "SEO issue", "复查上一轮审计" |
| **website-operator-qa** | "网站测试用例", "运营/客户视角验收", "manual QA", "操作录像缺陷" |
| **clarity-behavior-audit** | "巡检", "看回放", "分析用户行为", "找优化点", "看 Clarity", "dead click / rage click 怎么解读" |

Every skill ships as a single `SKILL.md` containing the trigger description in
its frontmatter and the playbook in its body — no JS, no runtime.

## Install

### Claude Code

Skills live in `~/.claude/skills/<name>/SKILL.md`. After `npm install`, link
each skill folder you want into that directory:

```bash
npm install meathill-coding-skills
mkdir -p ~/.claude/skills

# Link all eight
for s in code-maintenance clarity-behavior-audit email-campaign pr-review product-content-audit project-quote seo-audit website-operator-qa; do
  ln -sf "$(pwd)/node_modules/meathill-coding-skills/$s" ~/.claude/skills/$s
done
```

Or copy them in if you'd rather not symlink:

```bash
cp -r node_modules/meathill-coding-skills/code-maintenance ~/.claude/skills/
```

Restart Claude Code (or run `/skills`) so it picks up the new entries.

### Gemini CLI

Same shape — drop the skill folders under `~/.gemini/skills/` (or wherever
your Gemini setup expects them) and the `SKILL.md` frontmatter handles the
rest.

### Other agents

Any agent that loads Markdown skills via folder + `SKILL.md` should work.
The skill bodies are framework-agnostic playbooks; the frontmatter
description is what the host agent uses for routing.

## Update

```bash
npm update meathill-coding-skills
```

If you symlinked the folders, the linked skills update in place. If you
copied them, copy again after updating.

## What's new

- **1.9.0** — Merges the newer multi-site SEO audit and keyword research round playbooks into **seo-audit**. Every full audit now delivers a mandatory keyword layout (reinforce / defend / expand, cannibalization, GSC-vs-Bing gaps, an owner page per keyword, from GSC + Bing + Ahrefs). Adds the Ahrefs free-plan browser fallback for Health Score, AI score and organic keywords, a per-site isitagentready.com check, Bing rate-limit pauses and explicit date ranges, re-login via "Sign in with Google" with the account named in the config, dedup against recent issues/commits/the live site, coverage.csv and export provenance, and extra SSR/hreflang/structured-data checks. The keyword research round becomes the expanded "关键词研究" mode, documented in `seo-audit/references/keyword-research-round.md`.
- **1.8.0** — Sharpens **pr-review** on comments. Adds a dedicated "注释专项" pass to the reviewer half: scan only the newly added comment lines in the diff, classify each one (restating the adjacent code / restating what the name already says / JSDoc duplicating the signature and types → delete; explaining *why* — business constraints, third-party quirks, historical baggage → keep), and use one test: delete the comment, is the code harder to read? If not, delete it. The default action is to delete, not to rewrite. The author half gets the same rule (apply it to comments you added yourself), and "注释冗余" is now a named P2 classification distinct from the SKIP bucket of pure comment wording polish.
- **1.7.0** — Reworks **pr-review** into a two-sided playbook. New "审查者侧" half for producing reviews: take the goal statement (PRD/issue) as the baseline and check five items — whether the goal was actually achieved (every PRD clause turned into a judgeable item with evidence), whether existing behavior regressed (diff against the pre-merge baseline: return values and status codes, persisted fields, exported surface, routes, defaults), whether new logic has test coverage (because A so B and not C, not A=A), whether formatting/static checks are clean (delegated to tooling, human review only looks at the result), and whether the full suite stays green (including a local build, since build failures usually surface only after merge). Adds review intensity scaling by diff size, four anti-degradation checks (no defensive bloat, no comments that restate code, docs that record decisions rather than trivia, tests that assert behavior rather than config/copy), an explicit skip list, a conclusion-first output format, and the rule that a wrong review conclusion must be withdrawn explicitly and re-reviewed issue by issue. The "被审者侧" (processing incoming review comments) half is preserved.
- **1.6.0** — Adds **clarity-behavior-audit**: a Microsoft Clarity-based behavior inspection playbook. Core stance: attribute anomalies before concluding (deploy changes vs traffic mix vs metric semantics), separate self-tests and automated bot/AI-preview traffic first, prefer element-level heatmaps and event timelines over session-level percentages, and emit clear outcomes (actionable item, noise, or watch with criteria). Includes metric interpretation rules (dead clicks, rage clicks including content-site copy selection, SPA quick backs, JS errors, regional CWV and external OAuth baselines, custom Clarity API event funnels), URL contract audits (unreplaced placeholders and lost auth redirect params), a Clarity UI automation cheat sheet (URL filters, batch aria snapshot parsing, virtual-list clicks, Event timeline, AI session insights, stop-loss rules, known pitfalls), and an issue/verification close-the-loop workflow.
- **1.4.0** — Upgrades **seo-audit** to v2: a local audit config (site/repo map, exclusions, known-intentional settings, known-stale console reports, run history) replaces hardcoded site lists; adds script-driven public checks (PSI/CrUX with API key, sitemap URL sweep, JSON-LD validation, cache headers, hreflang, AI-crawler UA and agent-readiness, Common Crawl backlink floor), Yandex Webmaster and Cloudflare checks, mandatory re-verification of console errors before reporting, cross-source dedup, "changes since last run", and a close-the-loop step that records run history in the local private config and lists suggested skill improvements in the report (changing the skill itself needs separate approval and review). Audits stay read-only; GitHub issues are only drafted unless the user explicitly asks to create or update them.
- **1.3.4** — Requires customer quotations to retain itemized work packages, estimated hours, module subtotals, and total effort for credibility and change control, while still hiding AI conversion, internal rates, risk reasoning, and unselected pricing tiers.
- **1.3.3** — Distinguishes customer-visible revision history from internal drafting: quotations may record changes already known to and verifiable by the customer, while internal estimation, restructuring, discarded approaches, and draft evolution stay private.
- **1.3.2** — Keeps customer-facing quotations focused on the final project scope and commercial terms, excluding internal planning rationale, prior-draft commentary, and revision-process language.
- **1.3.1** — Makes **project-quote** product-first: plan roles, end-to-end workflows, states, and shared domain objects before deriving modules and work packages; count shared capabilities once; quote only the single service tier explicitly selected by the user.
- **1.3.0** — Reworks **project-quote** for current AI-assisted delivery: coding baselines use 10% of traditional experience time; auxiliary work is quoted at 20% / 45% / 80%; every quote includes itemized work, non-separately-priced delivery baselines, customer-paid costs, payment/handoff/acceptance/maintenance terms, and budget-aware technology options. The inventory now records proven multi-Worker + Queue + Web architecture experience.
- **1.2.0** — Adds **product-content-audit**: a two-stage skill (audit report
  first, then apply) for reviewing user-facing copy in the repo from a
  non-technical user's perspective. Targets the common case where AI-assisted
  coding moves faster than the page copy can keep up. i18n-aware; never
  auto-translates.
- **1.1.0** — `code-maintenance` adds **Task 7: Resolve TODO/FIXME Comments**.
  After every maintenance round, the skill now sweeps for `TODO`, `FIXME`,
  `HACK`, `XXX`, `BUG` markers and triages each (resolve / convert to issue /
  delete) so tech debt notes don't pile up between rounds.
- **1.0.0** — Initial release with `code-maintenance`, `pr-review`,
  `project-quote`, `website-operator-qa`.

## License

[MIT](../../LICENSE) © Meathill Zhai &lt;meathill@gmail.com&gt;
