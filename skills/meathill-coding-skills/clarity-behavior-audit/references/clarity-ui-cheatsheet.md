# Clarity UI 自动化速查

## URL 参数与时间窗

列表路由一律用 `/projects/view/{id}/impressions`——`/recordings` 会被 SPA 重定向回 dashboard。

日期参数（dashboard / impressions / heatmaps 通用）：

```
?date=Today
?date=Yesterday
?date=Last%203%20days
?date=Custom&start={epochMs}&end={epochMs}
```

- **日界滞后与处理延迟**：Clarity 日界比本地时区滞后数小时到十余小时，今日数据与今日热力图常有延迟（`Today` 热力图可能报 `couldn't access the click data`）。完整日读数统一用 `date=Yesterday`；同一 `Yesterday` 连续两轮会话量增长属收盘正常现象。
- **跨日与超量切片**：`Custom` 的 `start`/`end` 取本地时区边界毫秒时间戳（如 `Asia/Shanghai` 的 00:00–23:59:59.999），跨日趋势对比固定用 `Custom` 避开滚动窗口漂移。列表单次查询上限 100 条（滚动只收集已渲染卡片，**不会加载更多**），超量时按天或半天拆窗。
- **顶栏时间窗核对坑**：`impressions` 页偶发将 `date` 参数重置为 `Last 24 days`（这也是 Rage 列表看似「历史累计」的常见原因）。拼完过滤 URL 打开后，**务必先确认页面顶栏实际显示的时间窗再读数**。

直达某访客详情页（省去列表滚动找卡）：

```
impressions?date=Yesterday&UserId=is%3B<uid>
```

会话过滤参数（拼在 `impressions?` 后，可叠加）：

| 目的 | 参数 |
|---|---|
| 有死点击的会话 | `deadClickCount=1` |
| 有 rage 的会话 | `rageClickCount=1` |
| 有 JS 错误的会话 | `ScriptErrorText=scriptErrorEventCount` |
| 有快速返回点击的会话（会话级，与仪表盘一致） | `QuickbackClickPresent=1` |
| LCP 慢于 N ms 的会话 | `WebVitalsLCP=custom,<N>;`（如 `custom,3040;`） |
| INP 慢于 N ms 的会话 | `WebVitalsINP=custom,<N>;`（如 `custom,546;`） |

- `quickBackCount=1` 为事件级口径（数量级远大于仪表盘），勿与仪表盘百分比混用。
- 列表 `Clicks` 列是**总点击数**（含有效点击），`deadClickCount=1` 只保证 ≥1 次死点，不能拿 `Clicks` 直接当死点数预筛连点。

## 死点击热力图

```
heatmaps?URL=2%3B4%3B<encodeURIComponent(page)>&date=Yesterday&heatmapDeviceType=0&heatmapType=3
```

- `heatmapType=3` 为 Dead clicks（`0` 为全部点击）。打开后读 `Ranked by most clicks`（元素选择器 + 点击数 + 百分比），每项自带 `Copy Element` 复制完整 DOM 路径。
- **空排行不可单凭它判「页面干净」**：`0 element / We couldn't find any clicks` 有四种可能——① 真零死点击；② 低流量稀疏或处理延迟；③ **URL 精确匹配未命中**（带 `utm_*`、`?f_link_type=` 等参数的落地页与无参 URL 是不同条目）；④ **窄视口紧凑布局无排行面板**。需用桌面全屏浏览器查看，并与会话级读数 + 1–2 条事件流交叉验证。
- **URL 前缀与设备参数不要硬编码**：前缀数字随项目不同（常见 `2;4;` / `2;6;`），`heatmapDeviceType=0` 常默认选中 Mobile、切 PC 后变 `=2`。均以 UI 实际点开并切换后的 URL 与选中态为准。
- 顶部工具栏可切设备（PC / 平板 / 手机）与点击类型下拉（`Click ▾`，展开后 Dead clicks 约在 `(300, 213)`）。
- 选中热力图页面卡片：选择器 `div[role="button"][class*="heatmapPageCard"]`，用 `evaluate` 对包含目标 URL 文本的卡片派发 `MouseEvent('click')`。

## 会话列表读取与批量解析

### 批量 aria 快照解析（日巡检首选，50–150 会话）

1. 对 `impressions` 页取 `domSnapshot()`（aria 快照会包含虚拟列表全部已渲染卡片，而 `dom_cua` 仅见视口内元素）。
2. 按 `- article:` 分块提取结构化字段，在内存中过滤入口/出口、剔除自测 UID 后，再决定抽看哪几条回放：

```js
const articles = snap.split("- article:").slice(1);
for (const a of articles) {
  const urls = [...a.matchAll(/generic "(https:\/\/[^"]+)"/g)].map(m => m[1]);
  const uid = (a.match(/User ID: ([a-z0-9]+)/) || [])[1];
  const dur = (a.match(/"Duration:"\s*\n\s*- generic:\s+"?([\d:]+)"?/) || [])[1];
  const clicks = (a.match(/"Clicks:"\s*\n\s*- generic:\s+"?(\d+)"?/) || [])[1];
  const pages = (a.match(/"Pages:"\s*\n\s*- generic:\s+"?(\d+)"?/) || [])[1];
}
// urls[0]=Entry, urls[1]=Exit（含 Referrer 时注意区分）
```

- 快照有长度上限：解析条数比仪表盘 Sessions 少 1–3 条属末尾截断，不影响统计；差得多时需分步滚动再取。
- **分步滚动防空白**：单次滚动 >3000px 会让虚拟列表短暂空白，改用每次 `scrollTop += 700~900`，间隔 1–2s 再采集并用前 200 字符去重。

### 逐卡收集与点击（虚拟列表）

```js
// 收集已渲染卡片：文本含 Duration 与 User ID，长度 < 620
const container =
  document.querySelector('.impressionList') ||
  [...document.querySelectorAll('div')].find(
    el => ['auto', 'scroll'].includes(getComputedStyle(el).overflowY) && el.scrollHeight > el.clientHeight + 100
  );
const cards = [...container.querySelectorAll('div')]
  .filter(el => el.textContent.includes('Duration') && el.textContent.includes('User ID') && el.textContent.length < 620)
  .map(el => el.textContent.replace(/\s+/g, ' '));
```

- 部分宽屏卡片布局不存在 `.impressionList`，用上述 `overflowY` 通用找法设 `scrollTop`（`window.scrollBy` 无效）。
- **点选卡片**：Playwright `locator.click` 对卡片经常 actionability 超时，改用：
  ```js
  card.dispatchEvent(new MouseEvent('click', { bubbles: true, cancelable: true, view: window }));
  ```
  宽屏布局需点中部/左侧 `Entry:` 文本区（点底部图标行会跳 visitor profile）。需要坐标点击时，找 `children.length === 0` 且文本等于目标 User ID / 国家的叶子节点 → `closest('article, li, div[class*="card"]')` → `scrollIntoView({ block: 'center' })` → `getBoundingClientRect()`。
- **打开 `More details`**：页面上有 N+1 个（每卡一个 + 播放器一个），先选中目标卡片再在**同一张卡片内**查找。部分项目该控件不是 `<button>` 而是文本链接，需遍历 `a, span, button` 按文本匹配，找不到再退回坐标点击。

## 详情视图、Filters 与 Smart Events

- **标准详情视图**：`tabpanel "Events"` 事件行含 `Click`、`Click: "<文本>"`、`Dead click`、`Rage`、`Smart event: ...`、`JavaScript error: "<消息>"`、`Page hidden`、`Page visible`、`Quick back click`。
- **紧凑回放视图（无 `Events` tab）**：点 `Event timeline` 查看按页面分组的摘要（`Visited <url>` + 各类点击/输入/死点击计数），是最快的会话轮廓抽样方式。注意：点空白处会关闭底部弹层；**点击某个页面分组行 = seek 播放器并收起面板**，并非展开/折叠，需反复查看时重新点 `Event timeline`。
- **访客详情页（`UserId` 过滤后）**：布局有变体（会话网格在 Visitor info 首屏下方或自动选中 Sessions tab），Play 按钮位置易漂移且 `dom_cua` 常返回 null。
- **Filters 面板**：入口按钮首点常被重渲染吞掉，**点两次**；面板内 `Jump to` 是锚点滚动而非折叠项，用 `evaluate` `scrollIntoView` 更稳；`Custom tags` 下拉若整体 `[disabled]` 表示站点未启用或无近期标签；关闭面板点底部 `Cancel` 比找 `X` 稳。
- **Smart events（含自建 API 事件）不在 Filters 面板**：Filters 里的 Smart events 区块常显示 `No data available`；实际读数在 **dashboard 下滚的 Smart events 卡片区**，自建 API 事件排在自动事件（Outbound click / Login / Submit form…）之后。卡片事件名与 `N sessions` 成对出现，快照窗口需拉到 3–4KB 或向下滚动后再快照以防截断；可用 `Show percentage of sessions` 切换百分比口径。
- **慢 CWV 会话筛选**：dashboard 滚到 Performance 卡片 → 点 LCP / INP / CLS 各自的 `Set as filter and go to recordings` → 在 impressions 页按国家 / 设备 / 入口页统计慢会话构成。

## 已知坑与止损线

- **播放器自动化止损线**：在列表页（reload + `dispatchEvent` + 坐标点击）或访客详情页（Play 按钮）累计尝试 **2 次**仍打不开播放器 / `Event timeline` → **立即停手**，改为读列表元数据 + 已生成 AI insights，记录会话元信息标「待人工查看」。部分项目存在平台侧 SPA 跳转问题，勿死磕。
- **AI insights 的 `Generate session Insights` 按钮**：按需生成且点击成功率约半数，生成需数秒；结果归属「当前选中会话」，引用前务必核对左栏卡片的 Entry / Duration；生成失败直接用回放进度条 `▼/▲` 标记与关键帧定性。
- **回放 iframe 的读法与边界**：
  - **尺寸/可见性不可信**：iframe 内元素显示 `0×0` 不代表线上坏了，定性前必须在线上同 viewport 实测；
  - **内容可读**：`document.querySelector('iframe').contentDocument.body.innerText` 可取当时页面文本（敏感文本以 `▫` 掩码），`querySelectorAll('a')` 可枚举可点击元素，用于辨认「点了没反应的区域是什么」。
- **Smart events 的 `Login` 不可信**：它绑定在点击登录元素而非鉴权成功（`Submit form N / Login 0` 不代表无人登录），以登录后业务路由（如 `/my/dashboard`、`/app`）出现带交互会话为准。
- **标签页会被随机重置**：Clarity SPA 偶发跳回 dashboard，甚至整页变 `about:blank`。每次取数后立即把解析结果输出到上下文（不依赖浏览器状态）；tab 失效直接新开标签页重试。
- **白屏 / 超时 / 样式注入**：遇白屏或 `ERR_FAILED` 等 3–5s 重试或 reload；播放器灰屏/`00:00` 不动时等 3–5s 先点播放再拖进度条；`tab.cua.scroll` / `tab.screenshot` 间歇 30s 超时时改用 `evaluate` 与 `domSnapshot`；Clarity 前端会动态注入 CDK 样式，坐标与脚本点击一律基于最新 `domSnapshot`。
