---
name: seo-audit
description: >
  对一个或多个公开网站做只读 SEO 健康审计：公开页面脚本检查（PageSpeed/CrUX、robots/sitemap、结构化数据、响应头、AI 爬虫与 agent-readiness），
  加上 GSC、Bing Webmaster、Yandex Webmaster、GA4、Ahrefs、Cloudflare 等后台和 Google Trends；先复核控制台报错再出结论，
  输出去重后的 P0–P3 报告，以及每轮必做的关键词布局（加固 / 防守 / 拓展、内部竞争、GSC 与 Bing 差异，每个关键词指定承接页，依据 GSC + Bing + Ahrefs），
  并在用户明确授权后更新或创建对应 GitHub issues。
  当用户要求全站 SEO 审计/体检、关键词研究/新一轮关键词、关键词布局、AI 可见性、搜索趋势研究、跨站 SEO 报告、复查上一轮审计或把发现同步到 issue 时触发。
---

# SEO Audit

把一次分散在多个后台、浏览器会话和代码仓库里的 SEO 检查，整理成可复查、可执行、不会混淆指标口径的证据链；每轮结束只把运行状态写回本地配置（运行历史、已确认的陈旧报告和有意设置），通用经验另写进报告的“建议的 skill 改进”，下一轮更快、误报更少。

本 skill 适合多站点、跨仓库、需要同时看搜索数据和实现细节的审计。它默认只读：不改源码、不部署、不提交或删除 sitemap、不请求索引、不改 GSC/Bing/Yandex/GA/Ahrefs/Cloudflare 配置、不创建 Ahrefs 项目或启动爬虫。只有用户明确要求“更新/创建 GitHub issue”时，才执行对应的 GitHub 写入；不要把 issue 授权扩大成代码或外部 SEO 设置授权。

如果需求只是仓库内的用户文案或 meta 检查，优先用 `product-content-audit`；如果需求是运行网站的人工业务验收，优先用 `website-operator-qa`；如果只关注加载性能，优先用 `web-perf`。本 skill 可以在完整审计中引用这些边界，但不要把它们的职责混在一起。

## 工作模式

先判断用户要哪一种模式：

- **完整审计**：配置里的全部网站、公开检查、所有已登录后台、Google Trends、线上页面、源码、**关键词布局（必做）**、报告和 CSV。只有技术检查、没有关键词布局的审计不算完成。
- **关键词研究**：相当于一轮关键词 / AI 可见性研究。重点收集 GSC/Bing/Ahrefs query、Google Trends 主题、query-to-page 映射，产出逐站关键词布局；可跳过不影响关键词判断的深度实现检查。步骤见 [references/keyword-research-round.md](references/keyword-research-round.md)，布局方法见第 6b 节。
- **Issue 同步**：先读取既有 issue 和评论，再把新证据追加到正确 issue；只有发现独立工作包才创建新 issue。

用户说“所有网站/全站”时，默认运行完整审计；用户只要求“总结关键词”或“新一轮关键词研究”时，运行关键词研究模式，至少运行 GSC、Bing、Ahrefs 和 Google Trends，并明确其他工具没有参与或数据不可用。开始前把范围和检查项简要告诉用户，按配置里的范围直接开始，只在范围明显有歧义时询问，不要逐项确认。

## 0. 审计配置、范围和网站—账号—源码对应表

### 审计配置文件

站点清单等私有信息不写进本 skill，而是放在一个**本地、不公开**的审计配置文件里（位置由用户或宿主 agent 约定）。每轮开始先读它，结束时更新它。结构见 [references/config-template.md](references/config-template.md)，至少包含：

- 网站清单和 `site → repository` 对应表（共享仓库注明子应用/目录）。
- 排除清单；用户最新指令覆盖配置里的旧清单。
- 各后台的登录/访问说明（只写“在哪登录、用哪个账号”，不写凭据；API key 只写环境变量名）。
- **已知有意设置**：看起来像问题、但是用户有意为之的配置（例如某站在 CDN 里屏蔽 AI 训练爬虫、但允许搜索和 agent）。命中时不要当 bug 上报。
- **已知陈旧的控制台报告**：历史上反复出现但复测多为误报的项目（如 GSC 5xx、sitemap “无法获取”、Yandex DNS 错误）。仍需复测，但默认怀疑。
- 运行历史：日期、各优先级数量、报告位置，用于“与上轮相比”。

没有配置文件时，从下列来源建立一份，并在报告末尾建议用户保存：

- `products.json`、产品目录、部署配置和本地仓库。
- 每个正式域名的真实线上地址、重定向关系和是否为生产入口。
- GSC property、Bing site、Yandex site、GA4 property、Ahrefs project、Cloudflare zone 的可见性。

### 对应表

对每个网站记录：

```text
site → production URL → repository → GSC property → Bing site → Yandex site → GA property → Ahrefs project → CDN zone
```

并标记：正式网站、API、CMS、后台、资源域名、预览域名、重定向/退役域名、静态/客户端壳。共享仓库要去重审计，但保留受影响网站矩阵；共享 SEO bug 只开一个仓库级 issue，正文列出所有受影响站点和回归 URL。

如果源码或账号不可用，写成“源码不可用/属性未发现/数据未稳定读取”，不能写成“没有关键词/没有流量”。用户后来提供的仓库 URL 优先级最高；无法确认 repo 时，不要猜仓库，也不要把 issue 开到相似项目。

被排除的网站不得进入关键词优先级、跨站结论、issue 更新或新 issue；如果历史原始记录中仍有它们，明确标注“历史采集、当前范围外”，不要用它们支撑当前建议。

### 工作目录

每轮新建独立工作目录（如 `seo-audit-YYYYMMDD/`），按来源分 `raw/` 子目录（`raw/psi/`、`raw/gsc/`、`raw/bing/`、`raw/verify/` …），原始数据落盘后再汇总，方便复查和下轮对比。

工作目录必须放在本地私有位置，不能在任何 git 仓库内（尤其是公开仓库或本 skill 所在仓库），也不要同步到公开网盘。原始数据含搜索词、流量、控制台问题和 CDN 配置，只留在本地。对外（issue、PR、分享给他人）只给必要的、脱敏后的报告片段，不附原始导出文件。

不要覆盖其他轮次或并发子任务正在写的文件。开始前盘点已有脚本和近期报告，包括上一轮关键词研究的输出；能复用的采集脚本就复用，但要区分本轮新测量和历史证据。

维护一份 `coverage.csv`：`site, source, collected_at（带时区）, period, status（fresh / historical / blocked / not-applicable / not-attempted）, artifact, reason`。每个配置内网站都要出现；缺失的数据是“未知”，不是 0，也不是“通过”。只完成一部分时如实报告。

## 1. 证据和时间窗口规则

每条数据至少保存：网站、URL/property、工具、指标定义、观察窗口、读取时间、筛选条件、原始证据位置和证据状态。

默认窗口是：

- GSC：最近 28 个完整自然日、前一个 28 天、最近 90 天趋势；记录 GSC 实际可用的最后日期，不自行补齐数据延迟。
- Bing：以界面实际显示的窗口为准；常见是 `3 M`，必须记录页面显示的起止日期。
- GA4：最近 28 天、前一周期和 90 天趋势；同时记录归因模型、维度和 property 名称。
- Google Trends：通常过去 12 个月；记录国家/地区、Web/News/Image 等搜索类型、比较词和实际日期。
- PageSpeed/CrUX：CrUX 是 28 天滚动字段数据，注意是否回退到 origin 级；实验室数据记录设备、网络、测试时间。单次 trace 不是字段数据，也不是 PSI 官方分数。
- Ahrefs：记录页面显示的快照日期；不把 Ahrefs 的数据库关键词/流量与 GSC/Bing 点击展现相加。
- Cloudflare：记录统计窗口（如 24h 缓存命中率）。

统一用 `已验证`、`推断`、`待复核`、`数据不可用` 标注证据边界；复测过的控制台报错另标 `已复现` / `线上正常·控制台待处理` / `陈旧`（定义见第 4 节）。指标时间范围或定义不同，就并列展示，不做伪造的合计或横向排名。

## 2. 公开检查（无需登录，脚本化，可后台运行）

先跑这部分，它不占用浏览器会话，可以和后台检查并行准备。

- **PageSpeed Insights API**：移动 + 桌面，读取 CrUX 字段数据（LCP/INP/CLS/FCP/TTFB p75）和实验室数据。区分 URL 级和 origin 级，写明观察窗口；没有字段数据不等于通过。匿名调用很容易 429（共享日配额），用用户提供的 API key，通过环境变量读取，绝不打印或写入报告。不要在本机并行跑 headless Chromium/Lighthouse，容易把机器拖垮；本地 Lighthouse 只作兜底并注明不可与 PSI 直接比较。
- **robots.txt / sitemap**：读取 sitemap（含 sitemap index），统计 URL 总数，再**有界、限速**地请求其中的 URL，记录非 200、重定向、HTTP/旧主机/私有路由、lastmod 异常。
  - sitemap 文档本身也有上限：每站最多读取 50 个 sitemap 文件，单个响应体不超过 10MB（如 `curl --max-filesize`），sitemap 阶段每站总耗时不超过 2 分钟，同样遵守下面的并发和间隔。超限时按子 sitemap 抽样读取，URL 总数标为“估算”（已读文件的平均 URL 数乘以子 sitemap 数）或“不可用”，不要写成精确值。
  - 请求目标限制（防 SSRF）：只接受 `http`/`https` URL；只请求配置里该站的生产域名和明确登记的别名；sitemap 里指向其他主机、`localhost`、私有/链路本地/保留 IP（RFC1918、`169.254.0.0/16`、`127.0.0.0/8`、`::1`、`fc00::/7` 等）的 URL 一律不请求，只在报告里记为“sitemap 含站外/私有 URL”。请求前先解析 DNS，解析到私有或保留地址也拒绝；不自动跟随跨主机跳转，只记录 `Location`，同主机跳转最多跟 5 次。
  - 默认上限：每站最多请求 500 个 URL（可在配置里按站点调整）。超过上限时按子 sitemap 均匀抽样，并保证重点 URL 和每种模板/语言至少各一个。
  - 默认节奏：同一主机并发不超过 2，请求间隔不少于 250ms，单请求超时 10 秒；优先用 HEAD，不支持时再 GET。遇到 429 或连续 5xx 时遵守 `Retry-After` 并降速，仍失败就停止该站并记录“扫描中断”。
  - 超过上限的全量扫描必须由用户明确要求或在配置里显式开启。报告里写明“已请求 N / 共 M 个 URL，抽样方式”。
- **llms.txt / llms-full.txt 与 agent-readiness**：每个站点都在 https://isitagentready.com/ 跑一次，保存逐项检查结果和扫描时间，不只记综合等级。robots.txt 缺 `Content-Signal` 通常是 Level 2 的缺口；Markdown 内容协商、alternate 链接、MCP 发现等只在相关时检查，普通内容站不要求提供 MCP server。
- **SSR 站点的 Markdown 协商**：评估用中间件实现 Markdown 内容协商，作为付费边缘功能的替代：验证 `Accept: text/markdown` 时返回正确的 Content-Type 和 `Vary: Accept`、默认仍返回 HTML、内容语义一致、缓存按 Accept 分开。只缺可选的 AI-readiness 功能不算 P0/P1 收录问题。
- **模板和语言抽样**：检查代表性的可索引模板和各语言版本，不只看首页；确认语言版本的正文与 title/hreflang 一致、是否在 sitemap 中。
- **结构化数据**：解析 JSON-LD，标记无效 JSON、`@context` 非 schema.org、缺 logo/image/rating 等必填/推荐字段、Schema.org 真正弃用（superseded）的类型或属性。另外单独标注“类型仍有效、但搜索引擎已不再展示富结果”的情况（如 Google 已取消 `HowTo` 富结果，FAQ 富结果只对少数权威站点展示）：这类只记为 P2 提示（富结果收益为零，可保留或精简），不算结构化数据错误。
- **响应头和页面基础**：cache-control、`cf-cache-status`（HTML 是否被边缘缓存）、跳转链、canonical、hreflang 一致性（语言路径是否真的返回对应语言）、H1 是否存在。
- **AI 爬虫 UA 测试**：用 GPTBot、ClaudeBot 等 UA 请求首页，记录 403；再对照配置里的“已知有意设置”判断是否为 bug。
- **透明代理下的 DNS**：盒子可能经过透明代理，DNS 返回的合成地址不能直接当成“站点是私有地址/不可达”。先用正常主机名的 HTTPS 请求确认代理可用，再通过同一代理请求配置里的生产域名；仍要保留主机白名单、私有/保留地址拒绝、跳转检查和扫描上限。不要用裸 IP、`--resolve`、替换 DNS 或绕过代理来规避限制；真实的网络拒绝就是最终结果。出口/代理故障记为“待定”，不要写成站点 bug。
- **外链下限**：没有更好数据源时，用 Common Crawl 网页图谱（域名级）估计引用域下限，并注明覆盖面远小于商业工具、子域名归到父域。

## 3. 已登录后台（只读，一次只开一个浏览器会话）

先实时发现已连接的 connector 及其数据结构，优先用 connector，而不是浏览器。上一轮之后新接入的 connector 要重新测试，以前失败不代表现在不可用；已安装的 connector 要先尝试认证，不要绕过。只有没有 connector、或 connector 给不出所需指标（例如受套餐限制）时才用浏览器，一次只跑一个浏览器子任务，避免会话互相干扰；无界面的子任务由主 agent 协调浏览器导出。

connector 受套餐限制或缺少某项指标，不代表这项采集结束：把来源标为 blocked 之前，先看用户的免费网页账号在浏览器里是否能看到，并在同一轮完成浏览器读取。

**登录过期**：如果浏览器里 Bing Webmaster、Ahrefs 等站点的会话已退出，先用该站点自己的“Sign in with Google”，选择审计配置里写明的 Google 账号（盒子浏览器通常已登录 Google）；只有需要密码、2FA、验证码或新账号时，才把登录交给用户。不要索要、保存或输出凭据、Token、Cookie，不要尝试绕过 2FA。

**凭据预检**：只检查配置指定的密钥能否读取，不打印值；读不到就记为不可用，不要去找其他密钥。某个 API 报告共享日配额为 0 时，全局停止这一类请求，不要对每个站重复尝试。

**导出溯源**：记录页面上可见的 property/范围、采集日期、报告更新日期，以及浏览器下载文件到归档文件的对应关系。文件名、修改时间或新的哈希都不能证明是新采集的；要区分“重新读取了旧报告”和“底层数据是新的”。

记录不可用的来源和实际报错；绝不为了补齐覆盖去点付费升级或购买套餐。

### GSC

- 人工操作（manual actions）、安全问题。
- 网页索引编制：各未编入原因及数量、样例 URL。
- Sitemaps 的提交、抓取、发现 URL 和最后读取时间。
- Core Web Vitals 报告、增强功能（结构化数据）报告。
- Search Analytics 的 query、page、country、device、search appearance；快速机会/高展现低点击页面，以及高位但 CTR 偏低的 query。
- 重点 URL 的 URL Inspection：robots 是否允许、索引状态、Google 选择的 canonical。

保留 GSC 的 clicks、impressions、CTR、average position 原始口径。一个 property 未开放，不代表站点无搜索流量。

### Bing Webmaster

- Search Performance 的 Keywords（单独成表，不用 GSC 表替代）；有权限时再读 pages、countries、devices。
- Site Scan / SEO Reports（重复 title、缺 description 等）、首页 URL Inspection、IndexNow 状态、Crawl 设置/抓取量、sitemaps。
- 保存页面显示的总 clicks、impressions、CTR，以及按展现排序的代表性 query。
- UI 显示“数据准备中/请 48 小时后再来”时标记为“数据不可用”，不是 0；工具层的 API 退役提示不要写成网站 SEO 问题。
- 浏览器里逐站导出时，关键词研究模式和关键词布局需要近 3 个月（`3 M`）的 Keywords 和 Pages，另可导 `30 D` 做对比。
- **日期范围会在页面之间沿用**：每个站、每个页面都要显式选择日期范围，并记录页面显示的起止日期。
- **限流**：Bing Webmaster 连续读取约 15 分钟后会限流；站与站之间停顿约 60 秒。Bing Keyword Research 请求过多会提示 “sent too many requests”，每个种子词之间隔几秒；一旦被拦就停下，过一段时间再补，不要连续重试。
- 下载后立刻把文件移出 `~/Downloads` 并按约定改名，避免被其他任务清理或同名覆盖。

### Yandex Webmaster

读取站点问题（critical / possible）和低价值页面。站点刚添加时数据很薄，要注明；Yandex 的 DNS 错误常在线上已恢复，但仍需复测并按第 4 节区分线上结果和控制台状态。

### GA4

- 按渠道的 sessions、engagement；自然搜索入口页、关键事件/转化。
- 识别类似机器人的 Direct 流量（极低互动、集中来源地/时间）。
- 核对每个站点页面上的 tag ID 是否对应真实 property 和正确的数据流 URL。不要凭一次 HTML 请求就断定标签没装；区分“没有 property/没有访问权限”和“没有安装”。

记录 GA4 的归因和数据范围，不把 session、user、event、key event 与 GSC clicks 混算。property 可见但指标切换不稳定时，标为“属性可见、指标未稳定读取”。key events 为 0 时，区分“真实没有转化”和“关键事件没有配置/无法验证”。

### Ahrefs（Webmaster Tools）

只读取已有 project：Health Score 及变化、已抓取/损坏/重定向/被阻止数量、DR、引荐域及 30 天变化、Organic keywords、Top pages，以及 **AI Discoverability（AI score）** 及其 Bot access、Machine readability 分项和检查。不得新建 project、启动 crawl、改 crawl 设置或点升级/试用。每轮审计都要检查 Health Score 和 AI 可见性。

**免费版的浏览器兜底**：connector 返回套餐不足、或没有 AI score 接口时，改在浏览器里读：
- 免费 Ahrefs Webmaster Tools 的项目列表 `https://app.ahrefs.com/site-audit` 在一屏里显示所有项目的 Health score、AI score（Beta）、上次抓取、已抓取 URL、有错误的内部 URL，以及与上次抓取相比的变化。截图留证。
- 逐项目下钻：`https://app.ahrefs.com/site-audit/<project-id>/issues`（问题名、受影响 URL、变化、样例），以及 `/<project-id>/ai-discoverability` 和 `/ai-discoverability/issues`（Bot access、Machine readability，以及 schema / AI 爬虫速度 / IndexNow 检查）。健康分明显下降或低于约 90 的项目、AI 分最低的项目都要下钻。
- 免费版在浏览器里能看到 Site Explorer 的自然关键词和 Top pages，可用于关键词布局；CSV 导出需要付费，不要点 Upgrade。
- 文本提取不能可靠识别严重度图标和变化箭头；对问题页截图，看不清变化方向时不要断言。
- 各项目的对比日期不同（上次抓取可能早几周），写变化时注明对比日期。
- 免费账号只允许一个活动会话，在盒子上登录可能把用户在别处的会话挤下线（反之亦然）。被重定向到“会话数超限”页面时，把这一点一并告诉用户再交给用户登录。
- 配置内网站没有 Ahrefs 项目时记为“不适用（无项目）”，不是“通过”。

connector 只给出相关报告时，注明是替代指标，不是所要求的分数。引荐域上涨但 DR 不动，不足以证明是垃圾外链；先看样例再下结论，可记为 P2 观察项。Ahrefs 显示 0 keywords 不等于 GSC/Bing 没有 query；最新 Site Audit 不可读时，不能用旧 Health Score 当作当前结论。

### Cloudflare / CDN

按 zone 读取：Bot Fight Mode、AI Crawl Control（搜索 / agent / 训练三类分别是否允许）、托管 robots.txt、缓存规则（有没有规则缓存 HTML？有没有规则把含登录态的动态页面也缓存了？）、24h 缓存命中率。缓存规则的发现要用 `cf-cache-status` 实测几张 HTML 页面交叉验证。把托管 robots.txt 的屏蔽规则和源站规则对照；不要把边缘注入的内容归到仓库文件上。慢 TTFB + HTML 未缓存通常是同一个问题。

### 关键词布局数据

关键词布局是每轮审计的必做交付，不是可选背景；按第 6b 节采集 GSC query × page、Bing Keywords/Pages 与 Keyword Research、Ahrefs 自然关键词。区分本站实际展现、Bing 市场估算、Trends 相对热度和自动补全建议，不要把它们当成可互换的搜索量。

### Google Trends

1. 以 GSC/Bing 已出现的 query 组为起点，补充产品类别词、同义词和用户任务词。
2. 记录时间范围、地区、搜索类型、比较词、平均/最近/峰值相对热度。
3. 读取 related / rising queries，将低量、突发或相关性弱的词标成探索信号。
4. 把 Trends 指数解释为归一化相对热度，不是绝对搜索量、点击预测或市场规模。

Google Trends 只负责扩展选题假设；是否排期以 GSC/Bing 的真实展现、点击、排名、页面承接和 GA 转化为准。

## 4. 上报前复核

控制台报错常常滞后于线上状态，不复核不能进 P0/P1。复核要把**线上复测结果**和**控制台状态**分开记录：

- 对控制台报告的错误样例 URL（5xx、sitemap “无法获取”、DNS 错误、软 404 等）重新 curl：普通浏览器 UA 和 Googlebot UA 各请求 2 次，记录状态码和时间，存到 `raw/verify/`。每类报告最多取 10 个样例，沿用第 2 节的限速规则。
- 伪装 UA 只能说明“当前 Web 端点对这个 UA 字符串的响应”，不能证明报告时刻的状态、搜索引擎真实出口 IP 的可达性、robots 解析或后台 sitemap 处理已经恢复。能用时，再用控制台自带的实时检测（如 GSC URL Inspection 的“测试实际网址”、Bing URL Inspection）确认。
- 按三种状态标记：
  - `已复现`：线上复测仍失败。可以按影响定为 P0/P1；仅在用户明确授权更新/创建 issue 时，才开代码/部署 issue，否则只列入报告中的建议 issue。
  - `线上正常·控制台待处理`：线上复测正常，但控制台仍在报。不开代码 issue，也不进 P0/P1；放进“控制台动作清单”（验证修复、重新提交 sitemap、请求重新抓取），并在下一轮确认结果。若控制台实时检测也失败，改判为 `已复现`。
  - `陈旧`：只有在控制台已重新处理且报告消失（验证通过、重新读取 sitemap 成功、错误样例的最近抓取时间晚于修复且状态正常）之后才能这样标。
- 上报前对照配置里的“已知有意设置”和“已知陈旧报告”。
- **与近期修复去重**：后台数据可能早于已上线的修复。上报前检查目标仓库**打开和近期关闭**的 GitHub issue（含评论）、近期提交/已合并 PR 和线上页面；只读查询即可。另标 `已修复` / `已有 issue` / `有意` / `待调查`。真实的新发现也要先查既有 issue，有覆盖时建议追加评论而不是重复开单。用户保留、要求不要动的 issue 不碰。
- 控制台里提交的是返回 HTML 的首页，属于 sitemap 提交错误，不能证明真正的 sitemap 坏了；先核对实际 XML，控制台侧的纠正动作单独列出。

## 5. 线上页面和源码检查

源码与线上页面要分开记录，不能用源码“应该如此”替代生产验证。对首页和重点 URL 检查：

- HTTP 响应码、响应头、跳转链、最终 URL、缓存/压缩信号。
- raw HTML 和渲染 DOM 中的 `title`、`meta description`、`robots`、canonical、Open Graph/Twitter、`lang`、hreflang。
- H1 和标题层级、正文首屏意图、结构化数据。
- 内链可达性、孤儿页面、图片 alt、分页/筛选/参数 URL、登录/后台/下载结果页是否误暴露。
- SSR/CSR 差异：raw HTML 缺少 canonical 或正文时，注明“原始 HTML 未检测到”，不要绝对断言渲染后也没有。流式 SSR 的第一个 main 元素可能只是加载占位；判断内容单薄前要读完整输出，保留完整 HTML，去掉 script/style/template 后看可见内容。HTTP 200 且 JSON 可解析不等于通过。
- hreflang：在有界的代表性子集上验证目标页状态码、语言和互链，报告检查了多少条边、还有多少未检查；共享的语言簇/模板问题合并成一条，不要每条缺失边各算一个问题。
- 抽样口径要一致：分别报告请求过的 URL 形式、归一化后的唯一入口 URL、抽样的唯一 sitemap 条目、sitemap 总数和额外诊断请求。入口跳转的状态码不是最终响应状态；不同编码路径或斜杠形式在确认等价前不要合并。
- 不要把每个缺失的 Article 推荐字段都当成错误，以当前官方富结果要求为准；绝不为消除 Product 警告编造评分/评论。区分推荐项和必填项，并注明是否实际运行了 Rich Results Test。

源码问题要附路径和行号（如果可定位），并指出共享实现与受影响网站矩阵。对没有本地源码的网站只记录线上证据和“源码不可用”。

### 选择重点 URL

每个网站必查规范首页。其余 URL 按以下顺序选择：

1. GSC 点击量或展现量最高的两个公开 URL。
2. 没有 GSC 时，使用 Bing 的高展现/高点击页面。
3. 再没有 Bing 时，使用 GA 的自然搜索入口页。
4. 完全没有流量数据时，从 sitemap 选择产品主页面、内容/工具页面，以及必要的多语言或模板页面。

PageSpeed 只跑代表性页面，不为每个 URL 机械测速。

## 6. 归纳问题、关键词和内容机会

**跨来源去重**：只有根因已经验证时，才把多个来源的症状合并成一条，并在证据里列出所有来源（例如已确认 HTML 因 `s-maxage=1` 未被边缘缓存、回源才慢，这时 Yandex 报服务器慢、CrUX TTFB 差、Ahrefs 慢页面可以合并）。根因没验证时（HTML 不缓存可能是有意策略，TTFB 慢也可能来自 origin 或数据库），保留为独立问题并互相引用，写明“疑似同一根因，待验证”。

问题类别至少包括：抓取与索引、搜索结果 CTR、元信息、内容质量、内链、结构化数据、多语言、性能、CDN/缓存、AI 爬虫与 agent-readiness、分析归因、外链与权威度。

每条问题必须有唯一 ID，并包含：严重度、网站/URL、证据来源、观察时间、源码位置、业务影响、建议、置信度和证据状态。严重度使用：

- **P0**：有真实展现的页面正在丢失索引/流量，或全站级故障（无法访问、无法收录、全站错误）。
- **P1**：修复方式明确且影响可观，如已有大量展现却明显损失点击、CWV 字段数据未通过、严重影响增长/转化。
- **P2**：卫生类问题：质量、排名、内链、结构化数据、归因、垃圾外链观察等。
- **P3**：低优先级优化、数据缺口或需长期观察的项目。

高优先级问题至少有一个直接证据；如果根因只来自一个来源，写清“单一来源”，能用两个独立来源交叉验证时优先交叉验证。不要把工具缺口、历史记录、陈旧控制台报告或低量趋势猜测包装成已验证问题。

### 关键词总结的最低标准

GSC、Bing、GA 和 Ahrefs 的关键词/入口数据分别成表，绝不合并指标。GSC/Bing 至少保留：

```text
site, source, query, clicks, impressions, ctr, average_position, window,
intent, landing_page, action, evidence_status
```

关键词归为用户任务/意图，而不是只按字符串相似度分组。对每个集群给出唯一主页面、辅助页面、当前证据和建议动作。优先识别三种机会：

- 展现高、排名约在可见区间但 CTR 低：摘要/title/首屏意图匹配机会。
- CTR 已经不错但平均位置在 11–20：内容完整度、内链和页面权威度提升机会。
- GSC/Bing 已有真实 query，且 Trends/第二来源支持同一用户任务：新页面或内容集群机会。

只有 Trends 或只有极少量 query 的主题，标为实验性选题；不要为同义词批量生成薄页面或互相竞争的 canonical。

### 6b. 关键词布局（每轮完整审计和关键词研究都必须交付）

目标：给出逐站的具体指令——加固哪些词、防守哪些词、拓展哪些新词、每个关键词由哪个页面承接。所有来源只读，各自记录日期窗口：

- **GSC** query × page（connector，维度 query、page；近 28 天、前一个 28 天和近 3 个月）。
- **Bing** Search Performance 的 Keywords 和 Pages（浏览器，Download all，显式选 `3 M`），以及 Bing Keyword Research 查种子词（结果是估算展现，会限流）。
- **Ahrefs** 已验证的免费 WMT 项目的 Organic keywords / positions / Site Explorer：优先 connector，否则读免费版浏览器视图；不点 Upgrade。
- 补充 Trends / 自动补全，以及上一轮关键词研究的输出。

逐站计算，结果放在 `raw/keywords/<host>/`：

1. **加固（临界排名）**：GSC 或 Bing 中平均位置约 4–20、且有一定展现的 query。写明当前排名页、当前 title/H1 和具体的页面改动（title / H1 / 开头 / 内链 / FAQ / 结构化数据）；先对照线上页面核实。
2. **防守**：头部点击词中，点击、展现或排名比上一周期下降的。写明原因假设和证据。
3. **拓展（新词）**：有展现但没有专门页面的 query（CTR 约为 0、落地页不对、或排名页与主题无关），只在 Bing/Ahrefs 出现的词，有需求的语言变体，以及来自 Bing Keyword Research / Trends / 自动补全的相关种子词。提议新页面前，先核对实际页面清单和产品能力；给出目标 URL slug、语言、title、H1 和主/次关键词。
4. **内部竞争（cannibalization）**：同一 query 被本站多个 URL 分散承接。指定规范承接页和修法（合并、canonical、内链、区分意图）。
5. **引擎差异**：在一个引擎上表现强、在另一个引擎上缺失的词（GSC 与 Bing 对比），有 AI Performance 引用数据时一并纳入。

输出逐站关键词地图：

```text
keyword | engine(s) | impressions/clicks/position（含窗口） | intent | owner URL（现有或建议） | action（reinforce/defend/expand/merge） | priority | evidence
```

跨站按预期影响排序（展现 × 排名差距），不按数量。数字只能来自导出数据；标注被截断的导出（GSC 每表 1000 行上限、匿名化 query）和估算值。应用排除清单，尊重“已知有意设置”。

关键词动作都是建议：写进报告（和交付页面）。用户挑选之后，才提交自成一体的内容 issue（目标 URL、关键词、当前与建议的 title/H1/文案大纲、内链、验收标准）；提交前先与既有内容 issue 和近期提交去重。

## 7. 生成报告和可交付物

报告用用户的语言，至少包含：简短结论、范围与排除、优先级总表（网站、来源、日期、证据数字、修复建议、仓库、状态/是否已复核）、工具和实际窗口、GSC/Bing 关键词总结、**关键词布局（必做：加固 / 防守 / 拓展 / 内部竞争 / 引擎差异，附逐站关键词地图）**、Google Trends 研究、GA/性能/Ahrefs 证据、CDN 汇总、网站—账号覆盖矩阵、逐站总结、详细问题、**按仓库分组的建议 issue**、**仅需在控制台处理的动作清单**、**与上一轮相比的变化**（新增/已修复/仍存在；同时对比上一轮审计和上一轮关键词研究，保持测量口径可比；关键词机会数量与去重后的技术缺陷数量分开计）、访问缺口与证据边界、只读验收。

默认在工作目录生成：

- `FINAL-REPORT.md`（或 `seo-audit-YYYY-MM-DD.md`）
- `seo-audit-YYYY-MM-DD.csv`
- `seo-keyword-summary-YYYY-MM-DD.csv`
- `seo-bing-keyword-summary-YYYY-MM-DD.csv`
- `seo-google-trends-research-YYYY-MM-DD.csv`

报告模板和字段建议见 [references/report-template.md](references/report-template.md)。如果某工具没有数据，矩阵中仍保留该列并写明原因。覆盖不完整时，不要声称所有来源都已审计。

交付遵循宿主当前的页面/交付规范：用于周期性对比的审计报告可以做成页面，由负责报告的一方创建并返回准确链接，聊天里不再重复正文；用户明确要求某种文件格式时按其要求交付。交付结果之后，再询问用户要把哪些优先级开成 issue（需要决策时用选择控件）。不自动改代码、部署、开/评论/关闭 issue。

## 8. GitHub Issue 闭环（仅在用户明确要求时）

Issue 是外部写入，必须先确认用户明确要求更新/创建；审计本身不自动开单。

1. 逐个确认目标仓库：用户提供的精确 `owner/name` 优先；否则从配置、产品清单、源码和部署配置（如 wrangler 配置里的域名）确认，确认不了就在正文注明“仓库未确认”或记录缺口。
2. 搜索并读取目标仓库的**打开和近期关闭**的 issue、正文、评论、状态和标签；不要只按标题判断重复。已有 issue 覆盖同一工作包时，追加带日期的证据评论，保留原历史；只有需要改变范围/验收标准时才替换正文，并先读取完整正文。近期关闭但问题复现的，评论说明复现证据。
3. 只有当发现独立、可执行、现有 issue 没覆盖的工作包时才创建新 issue。共享代码问题只创建一个 issue，并附受影响站点矩阵。
4. Issue 内容使用 [references/issue-template.md](references/issue-template.md)，至少包含带日期的症状、目标/复现 URL 和命令、带单位和窗口的来源指标、问题、影响、已核实的根因仓库相对路径、具体修复步骤、验收标准、非目标、证据状态和关联的既有 issue。写入前再查一次是否重复。换一个没有上下文的 AI 也要能独立完成。内容类 issue 另写目标 URL、关键词、当前与建议的 title/H1/文案大纲和内链。
5. 优先用 GitHub MCP/connector；无法访问私有仓库或返回权限错误时，才用已登录 `gh` 作为明确记录的 fallback；不要因一次搜索为空就重复创建。
6. 不关闭 issue，不开/不合并 PR。用户保留的 issue 不动。写入后重新读取 issue/评论，确认 URL、编号、正文/评论和排除范围，并把每个 issue 链接回报给用户。

不要仅因为“Bing/GSC/Ahrefs 没有属性”就创建空泛 issue；只有缺口本身有明确的归属和可执行的接入/验证工作时才开单。

## 9. 闭环：更新本地配置

默认闭环只写本地私有配置，不修改本 skill 或任何发布包：

- 在审计配置的运行历史里追加本轮：日期、实际覆盖情况、各优先级去重后的数量、issue 数量、报告位置/链接；追加时不要覆盖别人新增的内容。
- 更新“已知陈旧报告”和“已知有意设置”列表（控制台已确认消失、判定为 `陈旧` 的模式加入；用户确认为有意的加入；已不再出现的移除）。
- 本轮踩到的通用经验（新的误报模式、工具配额、界面变化）写进报告的“建议的 skill 改进”一节，不直接改 skill。
- 只有用户单独明确授权后，才把这些建议作为一次独立变更（例如单独的 PR）提交，并经过审查；提交前去掉所有站点私有信息、路径和凭据。

## 10. 完成前检查

- 每个纳入网站都有源码、线上、GSC、Bing、Yandex、GA、PageSpeed/CrUX、Ahrefs、CDN 的状态，缺失单独记录。
- 每个 P0/P1 有直接证据或两个独立来源交叉验证；控制台报错已复测，线上结果和控制台状态分开标注（已复现 / 线上正常·控制台待处理 / 陈旧）；sitemap 扫描有上限并写明抽样范围；推断和低量样本已标注。
- 已对照“已知有意设置”，没有把有意配置报成 bug。
- 各工具的窗口、定义和延迟没有混淆；Trends 的相对指数没有被写成搜索量；跨来源同根因已合并。
- 重点 query 都有 landing page 判断和可执行内容/技术动作；不重复堆叠同义词页。
- 关键词布局已逐站交付：加固 / 防守 / 拓展 / 内部竞争 / GSC 与 Bing 差异，每个关键词有承接页（现有或建议）、动作、窗口和证据。
- 每个站点都跑了 isitagentready.com；Ahrefs Health Score 和 AI 可见性已检查（connector 不可用时已在浏览器免费版读取）。
- 已对照近期 issue、提交和线上页面去重，已修复项没有重复上报；coverage.csv 覆盖每个配置内网站。
- 最新排除清单已应用，排除网站不出现在当前结论或 issue。
- 若用户要求同步 issue，所有更新/新建均已回读验证；没有重复开单。
- 报告包含“与上一轮相比”和“建议的 skill 改进”，配置的运行历史已更新；未经单独授权没有修改本 skill。
- 没有修改源码、部署、sitemap、robots、索引设置、CDN、工具项目或爬虫配置，除非用户另行明确授权；没有输出任何凭据。
