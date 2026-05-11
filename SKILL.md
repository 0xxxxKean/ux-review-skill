---
name: ux-review
description: Audit a website's user experience and provide actionable optimization recommendations. Use when the user wants to review a local dev site or a live URL for UX issues. Analyzes through the lens of the Five Elements of User Experience (strategy, scope, structure, skeleton, surface) to find both local problems and cross-layer inconsistencies.
---

# UX Review

Perform a deep, systematic user experience audit through the **Five Elements of User Experience** (Jesse James Garrett). The goal is not just to find broken things, but to understand whether each layer serves the layer beneath it — and where they contradict.

```
Surface   ← 视觉设计：色彩、字体、图形、视觉一致性
Skeleton  ← 框架设计：页面布局、导航设计、信息呈现方式
Structure ← 交互设计：菜单结构、功能入口、用户流程、信息架构
Scope     ← 功能范围：已构建的功能集、内容完整性
Strategy  ← 产品战略：用户需求、产品目标、目标用户
```

**核心原则：最高价值的问题往往是跨层矛盾，而非单层缺陷。** 一个表现层问题可能根因在结构层；一个框架层的混乱可能是范围层定义不清造成的。每层分析完之后，必须明确检查它是否与下一层一致。

## When to Use This Skill

- 用户说"审查 UX"、"检查用户体验"、"给我 UX 反馈"
- 用户提供 URL（线上站）或要求审查本地开发服务器
- 用户想改善转化率、可用性或产品清晰度

---

## Setup

**本地站点:** 确认开发服务器已启动并获取本地 URL（如 `http://localhost:3000`）。
**线上站点:** 使用用户提供的 URL。

询问用户审查哪些页面或流程，若未指定则默认：首页 → 主要 CTA 流程 → 一个核心内功能页（如 Dashboard）。全站审查上限 5 个页面，超出部分在报告中注明未覆盖。

**身份验证:** 如目标页面需要登录，询问用户选择哪种方式：

**方式 1 — 注入 Session Cookie（推荐）**
```python
context = browser.new_context()
context.add_cookies([{
    "name": "session",  # 让用户从 DevTools → Application → Cookies 复制
    "value": "<user-provided>",
    "domain": "example.com",
    "path": "/"
}])
page = context.new_page()
page.goto(url)
```

**方式 2 — 录制登录操作（适合 OAuth/2FA）**
```python
browser = p.chromium.launch(headless=False)
context = browser.new_context()
page = context.new_page()
page.goto("https://example.com/login")
input("请在浏览器中完成登录，然后按 Enter...")
context.storage_state(path="/tmp/ux-auth.json")
browser.close()
# 复用登录态
context = browser.new_context(storage_state="/tmp/ux-auth.json")
```

**方式 3 — 填写测试账号（仅限测试账号，禁用生产凭据）**
```python
page.fill("#email", test_email)
page.fill("#password", test_password)
page.click("button[type=submit]")
page.wait_for_url("**/dashboard")
```

**检查 Playwright:**
```bash
python -m playwright install --dry-run 2>/dev/null && echo "ready" || echo "not installed"
```
若未安装：`pip install playwright && python -m playwright install chromium`。若无法安装，降级为 curl + HTML 分析，在报告中注明限制。

---

## Step 1 — 数据采集

对每个待审查页面执行以下数据采集。截图保存后必须用 Read 工具读回，才能实际看到 UI。

```python
from playwright.sync_api import sync_playwright
import os, json

url = "YOUR_URL"
slug = url.replace("https://","").replace("http://","").split("/")[0].replace(".","_")
out = f"/tmp/ux-{slug}"
os.makedirs(out, exist_ok=True)

with sync_playwright() as p:
    browser = p.chromium.launch()

    # ── 1. 截图 ──────────────────────────────────────────
    page = browser.new_page(viewport={"width": 1440, "height": 900})
    page.goto(url, wait_until="networkidle", timeout=30000)
    page.screenshot(path=f"{out}/desktop.png", full_page=True)

    mobile = browser.new_page(viewport={"width": 390, "height": 844})
    mobile.goto(url, wait_until="networkidle", timeout=30000)
    mobile.screenshot(path=f"{out}/mobile.png", full_page=True)

    # ── 2. 性能计时（3次取均值）──────────────────────────
    timings = []
    for _ in range(3):
        p2 = browser.new_page(viewport={"width": 1440, "height": 900})
        p2.goto(url, wait_until="networkidle", timeout=30000)
        t = p2.evaluate("""() => {
            const n = performance.getEntriesByType('navigation')[0]
            return {
                ttfb: Math.round(n.responseStart - n.requestStart),
                dcl:  Math.round(n.domContentLoadedEventEnd - n.startTime),
                load: Math.round(n.loadEventEnd - n.startTime)
            }
        }""")
        timings.append(t)
        p2.close()
    avg = {k: sum(t[k] for t in timings)//3 for k in timings[0]}
    print("Performance avg:", avg)

    # ── 3. 导航结构分析 ───────────────────────────────────
    nav_data = page.evaluate("""() => {
        // 主导航
        const navItems = Array.from(document.querySelectorAll(
            'nav a, header a, [role=navigation] a, [aria-label*=nav] a'
        )).map(a => ({
            text: a.innerText.trim(),
            href: a.href,
            hasDropdown: !!a.closest('[class*=dropdown],[class*=menu],[class*=submenu]'),
            depth: (() => {
                let d = 0, el = a.parentElement
                while (el && el !== document.body) {
                    if (el.tagName === 'UL' || el.tagName === 'NAV') d++
                    el = el.parentElement
                }
                return d
            })()
        }))

        // 侧边栏 / 应用导航
        const sidebarItems = Array.from(document.querySelectorAll(
            'aside a, [class*=sidebar] a, [class*=sidenav] a, [role=complementary] a'
        )).map(a => ({
            text: a.innerText.trim(),
            href: a.href,
            isActive: a.classList.contains('active') ||
                      a.getAttribute('aria-current') === 'page'
        }))

        // 面包屑
        const breadcrumbs = Array.from(document.querySelectorAll(
            '[class*=breadcrumb] a, [aria-label*=breadcrumb] a, nav[aria-label*=breadcrumb] a'
        )).map(a => a.innerText.trim())

        return { navItems, sidebarItems, breadcrumbs }
    }""")
    print("Navigation:", json.dumps(nav_data, ensure_ascii=False, indent=2))

    # ── 4. 功能入口分析 ───────────────────────────────────
    entry_points = page.evaluate("""() => {
        const interactive = Array.from(document.querySelectorAll(
            'button, a[href], input, select, [role=button], [role=tab], [role=menuitem]'
        ))

        // CTA 按钮（排除纯导航链接）
        const ctas = interactive
            .filter(el => el.tagName === 'BUTTON' ||
                         (el.tagName === 'A' && el.innerText?.trim().length > 0))
            .map(el => {
                const rect = el.getBoundingClientRect()
                return {
                    text: el.innerText?.trim().slice(0, 60),
                    tag: el.tagName,
                    href: el.href || '',
                    width: Math.round(rect.width),
                    height: Math.round(rect.height),
                    tooSmall: rect.width < 44 || rect.height < 44,
                    visible: rect.width > 0 && rect.height > 0,
                    ariaLabel: el.getAttribute('aria-label') || ''
                }
            })
            .filter(el => el.visible)

        // 表单
        const forms = Array.from(document.querySelectorAll('form')).map(form => ({
            id: form.id || form.className.split(' ')[0],
            fields: Array.from(form.querySelectorAll('input,select,textarea')).map(f => ({
                type: f.type || f.tagName,
                name: f.name || f.placeholder,
                hasLabel: !!document.querySelector(`label[for="${f.id}"]`) ||
                          !!f.closest('label') ||
                          !!f.getAttribute('aria-label'),
                required: f.required
            })),
            hasSubmit: !!form.querySelector('[type=submit], button')
        }))

        return { ctas, forms, totalInteractive: interactive.length }
    }""")
    print("Entry points:", json.dumps(entry_points, ensure_ascii=False, indent=2))

    # ── 5. Dashboard / 信息呈现分析 ───────────────────────
    dashboard_data = page.evaluate("""() => {
        // 数据可视化元素
        const charts = Array.from(document.querySelectorAll(
            'canvas, svg[class*=chart], [class*=chart], [class*=graph],\
             [class*=visualization], [data-chart-type]'
        )).map(el => ({
            type: el.tagName,
            className: el.className?.toString().slice(0, 60),
            hasTitle: !!el.closest('[class*=card],[class*=widget],[class*=panel]')
                        ?.querySelector('h2,h3,h4,[class*=title],[class*=heading]'),
            hasLegend: !!el.closest('[class*=card],[class*=widget]')
                         ?.querySelector('[class*=legend]'),
            ariaLabel: el.getAttribute('aria-label') || el.getAttribute('role') || ''
        }))

        // 数据卡片 / 指标
        const metricCards = Array.from(document.querySelectorAll(
            '[class*=card], [class*=metric], [class*=stat], [class*=widget], [class*=kpi]'
        )).slice(0, 20).map(card => ({
            title: card.querySelector('h2,h3,h4,[class*=title],[class*=label]')
                       ?.innerText?.trim().slice(0, 50) || '',
            hasValue: !!card.querySelector('[class*=value],[class*=number],[class*=amount]'),
            hasAction: !!card.querySelector('button, a[href]'),
            hasContext: !!card.querySelector('[class*=trend],[class*=change],[class*=delta],[class*=percent]')
        }))

        // 表格
        const tables = Array.from(document.querySelectorAll('table')).map(table => ({
            rows: table.querySelectorAll('tr').length,
            cols: table.querySelector('tr')?.querySelectorAll('th,td').length || 0,
            hasHeader: !!table.querySelector('thead'),
            hasSortable: !!table.querySelector('[class*=sort],[aria-sort]'),
            hasEmptyState: table.querySelectorAll('tr').length <= 1
        }))

        // 空状态
        const emptyStates = Array.from(document.querySelectorAll(
            '[class*=empty], [class*=no-data], [class*=placeholder]'
        )).map(el => ({
            text: el.innerText?.trim().slice(0, 80),
            hasAction: !!el.querySelector('button, a')
        }))

        return { charts, metricCards, tables, emptyStates }
    }""")
    print("Dashboard:", json.dumps(dashboard_data, ensure_ascii=False, indent=2))

    # ── 6. 页面元信息 ─────────────────────────────────────
    page_meta = page.evaluate("""() => ({
        title: document.title,
        metaDesc: document.querySelector('meta[name=description]')?.content || '',
        lang: document.documentElement.lang,
        headings: Array.from(document.querySelectorAll('h1,h2,h3,h4')).map(h =>
            ({tag: h.tagName, text: h.innerText.trim().slice(0, 80)})),
        imgIssues: Array.from(document.querySelectorAll('img'))
            .filter(img => !img.alt || img.alt === img.src)
            .map(img => ({src: img.src.split('/').pop().slice(0,40), alt: img.alt})),
        deadLinks: Array.from(document.querySelectorAll('a[href="#"], a[href=""]'))
            .map(a => a.innerText.trim().slice(0, 40))
    })""")
    print("Page meta:", json.dumps(page_meta, ensure_ascii=False, indent=2))

    browser.close()
```

**读取截图:** 采集完成后，用 Read 工具读取 `desktop.png` 和 `mobile.png`，仔细观察。

**a11y 扫描:**
```bash
npx axe@latest <url> --reporter json 2>/dev/null
```
```python
# CDN 回退
try:
    page.add_script_tag(url="https://cdnjs.cloudflare.com/ajax/libs/axe-core/4.9.0/axe.min.js")
    page.wait_for_timeout(1000)
    violations = page.evaluate("axe.run().then(r => r.violations)")
    for v in violations:
        print(f"[{v['impact']}] {v['id']}: {v['description']} ({len(v['nodes'])} nodes)")
except Exception as e:
    print("a11y scan skipped:", e)
```

---

## Step 2 — 五要素深度分析

从战略层开始，自下而上逐层分析。每层分析完后，必须明确检查：**这一层是否与下一层一致？**

---

### 战略层 Strategy
*"产品清楚地知道它在为谁服务、要实现什么目标吗？"*

**目标用户分析:**
- 推断主要用户类型（角色）：他们是谁？技术背景如何？决策权限？
- 每类用户的核心任务是什么（Top 3）？
- 网站是否在第一屏就清楚地回答了"这是什么、为谁服务、能解决什么问题"？

**产品目标分析:**
- 业务期望用户完成什么动作？（注册/购买/预约/下载）
- 是否有明确的转化漏斗？漏斗各步骤是否清晰？
- 用户目标与业务目标是否一致，还是互相博弈？

**一致性检查（战略 → 范围）:** 战略定义的用户场景，是否都能在范围层找到对应的功能或内容？

---

### 范围层 Scope
*"已构建的功能和内容，是否完整覆盖了战略所承诺的用户场景？"*

**功能完整性:**
- 列出页面上承诺存在但实际不可访问的功能（导航中有入口但点击无效）
- 对照战略层的用户场景，找出明显缺失的功能
- 是否存在功能过剩（用户不需要的功能占据了主要入口）？

**内容完整性:**
- 每个关键页面是否包含用户做决策所需的全部信息？
- 是否存在内容占位符（"即将推出"、假数据、lorem ipsum）？
- 对于 B2B/企业产品：定价、安全、SLA、集成文档、案例研究是否齐备？
- 对于 B2C 产品：定价透明度、隐私政策、用户评价、FAQ 是否齐备？

**一致性检查（范围 → 战略）:** 范围中是否有功能或内容与战略定位不符，造成定位混乱？

---

### 结构层 Structure
*"用户能高效找到需要的功能，并理解自己在产品中的位置吗？"*

**导航结构分析（重点）:**

基于采集到的 `nav_data`，深入分析：

- **导航分类合理性:** 菜单项的标签是否准确反映了其内容？用户能否在不点击的情况下预判标签后面是什么？
- **层级深度:** 是否存在超过 3 级的导航嵌套？嵌套是否有必要，还是可以扁平化？
- **互斥性:** 导航项之间是否存在概念重叠（用户不确定某功能在哪个类目下）？
- **覆盖完整性:** 所有核心功能是否都能从主导航到达？有没有功能入口只隐藏在次级页面里？
- **移动端导航:** 折叠菜单是否保留了完整的功能入口？关键操作是否因层级折叠而变得难以发现？

**功能入口分析（重点）:**

基于采集到的 `entry_points`，分析：

- **点击深度:** 核心功能的入口在第几层？超过 3 次点击才能到达的功能需要重新评估入口位置
- **入口一致性:** 同一功能是否在不同页面都有一致的入口位置和标签？
- **高频功能优先级:** 最常用的功能（由战略层推断）是否放在最显眼的位置？
- **CTA 尺寸:** 结合 `tooSmall` 字段，检查触摸目标 < 44×44px 的交互元素
- **按钮文案清晰度:** 每个 CTA 是否清楚地描述了点击后会发生什么？（"提交"vs"开始免费试用"）

**用户流程分析:**
- 逐步追踪主要流程（注册、完成核心任务、升级/付费）：每一步的入口是否清晰？
- 是否存在流程死路（没有明确的下一步）？
- 错误发生时（表单验证失败、网络错误），用户是否有明确的恢复路径？
- 用户是否始终知道自己在整个流程中的位置（进度指示、面包屑、页面标题）？

**信息架构评估:**
- 相关内容是否被合理归组？不相关内容是否被意外放在一起？
- 是否使用了用户熟悉的心智模型来组织内容，还是按内部团队逻辑组织？

**一致性检查（结构 → 范围）:** 范围层定义的所有功能，在结构层都有合理的入口吗？有没有功能"存在但找不到"？

---

### 框架层 Skeleton
*"页面布局、交互模式和信息呈现方式，是否让结构层的意图清晰可操作？"*

**页面布局分析:**
- 每个页面的视觉权重分配，是否与信息重要性一致？
- 首屏（Above the fold）是否包含了足够的信息帮助用户判断是否继续？
- 内容分组是否通过空白、边框、背景色得到了视觉强化？
- 响应式布局：从桌面端到移动端，信息层级是否被保留，还是被破坏？

**导航框架设计:**
- 导航元素（顶栏、侧边栏、标签页）是否放在用户预期的位置？
- 当前激活状态是否清晰可见？
- 导航在滚动时是否保持可见（Sticky）？如果不是，是否对体验造成影响？

**Dashboard 信息呈现（若页面包含 Dashboard，重点分析）:**

基于采集到的 `dashboard_data`，深入分析：

- **信息密度:** 页面是否包含了过多指标卡片，导致用户不知道看哪里？关键 KPI 是否从视觉上得到了突出？
- **数据可视化合理性:**
  - 图表类型是否匹配数据的语义？（趋势 → 折线图；占比 → 饼图/环图；对比 → 柱状图；分布 → 散点图）
  - 每个图表是否有清晰的标题、坐标轴标签、图例？
  - 图表的 `hasTitle`/`hasLegend` 字段是否为 true？
- **指标卡片质量:**
  - 每个卡片是否都有清晰的标题 + 数值 + 上下文（趋势、与基准的对比）？
  - `hasContext: false` 的卡片意味着只有数字，没有告诉用户这个数字意味着什么
  - 用户看到一个指标后，是否可以从当前位置采取行动（`hasAction`）？
- **数据时效性:** 数据是实时的还是延迟的？时间范围是否清晰标注？是否可以切换时间维度？
- **空状态设计:** 当没有数据时（`emptyStates`），是否有引导性的说明和操作入口，而不是空白或错误状态？
- **表格设计:**
  - 列数是否合理（过多列会在移动端造成横向滚动）？
  - 是否支持排序、筛选？是否有分页或虚拟滚动？
  - 行操作（编辑、删除）是否放在合理的位置？

**表单设计:**
- 字段数量是否是完成任务所必需的最少数量？
- 每个字段是否有清晰的标签（基于 `hasLabel` 字段）？
- 是否有内联验证（填写时实时提示）？
- 错误信息是否具体说明如何修复（而不是"无效输入"）？
- 多步骤表单是否有进度指示？

**交互一致性:**
- 相同的操作在不同页面是否有相同的触发方式（按钮位置、标签、行为）？
- 加载状态是否有明确的视觉反馈（骨架屏、进度条、spinner）？

**一致性检查（框架 → 结构）:** 框架层的布局决策，是否使结构层定义的导航和功能入口更清晰，还是更隐蔽？

---

### 表现层 Surface
*"视觉设计是否传递了正确的品牌信号，并强化了框架层的信息层次？"*

**视觉层次:**
- 用户的视线是否自然地从最重要的元素流向次重要的元素？
- 主要 CTA 是否在视觉上最突出？还是被次要元素喧宾夺主？
- 图标是否与标签配合使用？单独的图标在没有标签时是否足够直觉？

**色彩系统:**
- 色彩是否有语义（主色=主要操作，红色=危险/错误，绿色=成功）？
- 是否存在对比度不足的情况（参考 axe-core 结果中的 `color-contrast` violations）？
- 色彩对色盲用户是否友好（关键信息不只靠颜色区分）？

**字体排版:**
- 正文字号 ≥ 14px？行高 ≥ 1.5？
- 标题层级（H1→H2→H3）在视觉上是否清晰区分？
- 单行文字长度是否舒适（45–75 字符）？
- 品牌字体选择是否匹配战略定位（企业/消费/专业/休闲）？

**视觉一致性:**
- 按钮、卡片、表单、图标是否使用统一的设计语言？
- 同一类组件（如"操作按钮"）是否在不同页面有相同的视觉表现？
- 间距系统是否一致（是否使用了固定的间距规范，还是随意排列）？

**品牌信号匹配度:**
- 视觉风格是否与战略层定义的目标用户相匹配？
  - 企业 B2B：克制、专业、信息密度高
  - 消费者产品：温暖、直觉、低认知负担
  - 开发者工具：简洁、高密度、代码友好
- 当前表现层传递的品牌信号，是否与产品想要建立的市场定位一致？

**一致性检查（表现 → 框架）:** 表现层是否强化了框架层的视觉层次？还是在通过错误的视觉权重误导用户（如让非交互元素看起来可点击，或让主 CTA 视觉优先级低于次要操作）？

---

## Step 3 — 跨层矛盾识别

完成五层分析后，明确列出层间矛盾。每个矛盾需要：
1. 明确说明是哪两层之间的矛盾
2. 解释矛盾的具体表现
3. 指出为什么这个矛盾比单层问题更严重（修表面解决不了结构问题）

常见矛盾模式参考：

| 矛盾 | 典型表现 |
|---|---|
| 表现层 ≠ 战略层 | 企业级产品用消费级视觉风格，或表现层建立不了企业买家需要的信任感 |
| 框架层 ≠ 结构层 | 导航标签存在但布局上被折叠/隐藏，功能有入口但视觉权重接近零 |
| 结构层 ≠ 范围层 | 功能存在但没有可发现的入口，或导航承诺了不存在的页面 |
| 范围层 ≠ 战略层 | 战略打企业市场但没有安全文档/SLA，或战略做效率工具但功能需要大量学习成本 |
| 框架层内部矛盾 | Dashboard 指标卡片没有趋势上下文，图表没有标题，表格无法筛选排序 |

---

## Step 4 — 输出报告

将报告保存至 `~/Downloads/ux-{site-slug}-report.md`（优先保存到 Downloads，避免 /tmp 被清除）。

---

**# UX Audit Report — [Site Name]**
审查页面: [列出页面] | 日期: [日期] | 性能: TTFB [x]ms / Load [x]ms（3次均值）

**## 五要素评估总览**

| 层 | 评级 | 核心发现 |
|---|---|---|
| 战略层 | ✅/🟡/🔴 | [一句话] |
| 范围层 | ✅/🟡/🔴 | [一句话] |
| 结构层 | ✅/🟡/🔴 | [一句话] |
| 框架层 | ✅/🟡/🔴 | [一句话] |
| 表现层 | ✅/🟡/🔴 | [一句话] |

**## 跨层矛盾 🔗**
[最高杠杆的问题 —— 每个矛盾说明是哪两层、具体表现、为什么根因在更深的层]

**## Critical Issues 🔴**
[阻塞任务完成或严重损伤可用性 —— 立即修复]

**### [问题标题]**
- **所属层:** [五层之一]
- **位置:** [页面 + 具体元素]
- **问题:** [是什么，为什么影响用户]
- **建议:** [具体可执行的修复方案]
- **工时:** Low / Medium / High

**## Important Issues 🟡**
[明显降低体验质量 —— 近期修复，格式同上]

**## Minor Issues 🟢**
[细节打磨 —— 迭代优化，格式同上]

**## Strengths ✅**
[做得好的地方 —— 避免在修复中破坏]

**## Quick Wins**
[3–5 个低工时高收益的改进，优先执行]

---

## 分析原则

- **从跨层矛盾入手:** 一个范围层的缺失可能解释多个表现层的症状，先找根因
- **结构层和框架层要具体:** 不要泛泛说"导航不清晰"——要说哪个标签让用户困惑、为什么、改成什么
- **Dashboard 分析要落地:** 不要说"信息太多"——要说哪个指标缺少上下文、哪个图表类型用错了、哪个操作入口缺失
- **归层要准确:** 找不到价格页是结构问题，不是表现层问题；CTA 颜色对比不够是表现层问题，不是结构问题
- **必须有截图依据:** 每个视觉类问题引用截图中的具体位置
- **要有数字:** "41 个颜色对比违规"比"颜色对比有问题"有价值 10 倍

---

## Wrap Up

报告交付后询问: "这些问题里你想先从哪里开始修？或者需要我直接开始实现某项修复？"

如果用户选择修复，直接进入实现：读相关代码 → 修改 → 用新截图验证效果。
