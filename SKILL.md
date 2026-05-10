---
name: ux-review
description: Audit a website's user experience and provide actionable optimization recommendations. Use when the user wants to review a local dev site or a live URL for UX issues covering visual design, accessibility, interaction quality, perceived performance, and product flow.
---

# UX Review

Perform a systematic user experience audit of a website and deliver prioritized, actionable recommendations.

## When to Use This Skill

- User says "review the UX of my site", "check the user experience", "audit this page", "give me UX feedback"
- User provides a URL (live site) or asks to review a local dev server
- User wants to improve conversion, usability, or accessibility

---

## Setup

**For local sites:** Confirm the dev server is running and get the local URL (e.g. `http://localhost:3000`).
**For live sites:** Use the URL provided by the user.

Ask the user which pages or flows to audit if not specified. Default to: homepage → primary CTA flow → one key inner page. If the user requests a full-site audit, cap the session at 5 pages and note which areas were not covered.

**Authentication:** If the target flow requires login, ask the user which method works best for them:

**方式 1 — 注入 Session Cookie（推荐，无需共享密码）**

Ask the user to open DevTools → Application → Cookies, copy the session cookie value, then inject it:

```python
context = browser.new_context()
context.add_cookies([{
    "name": "session",       # ask user for the exact cookie name
    "value": "<user-provided value>",
    "domain": "example.com",
    "path": "/"
}])
page = context.new_page()
page.goto(url)
```

**方式 2 — 录制登录操作（适合复杂登录流程）**

Launch a visible browser, let the user log in manually, then save and reuse the auth state:

```python
# Step 1: let user log in manually
browser = p.chromium.launch(headless=False)
context = browser.new_context()
page = context.new_page()
page.goto("https://example.com/login")
input("Please log in, then press Enter to continue...")
context.storage_state(path="/tmp/ux-auth.json")
browser.close()

# Step 2: reuse saved auth state for the actual audit
context = browser.new_context(storage_state="/tmp/ux-auth.json")
page = context.new_page()
page.goto(url)
```

**方式 3 — 直接填写账号密码（适合有测试账号的情况）**

Ask the user for test credentials, never production ones:

```python
page.goto("https://example.com/login")
page.fill("#email", test_email)
page.fill("#password", test_password)
page.click("button[type=submit]")
page.wait_for_url("**/dashboard")
```

Don't attempt to audit pages you can't reach — note any skipped flows in the report.

**Check Playwright is available** before proceeding:

```bash
python -m playwright install --dry-run 2>/dev/null && echo "ready" || echo "not installed"
```

If Playwright is not installed, offer to install it (`pip install playwright && python -m playwright install chromium`) or fall back to manual analysis: fetch the page HTML with `curl`, read it directly, and skip screenshot-based checks — note the limitation in the report.

---

## Audit Process

Work through each page/flow systematically. For each page:

### 1. Capture Screenshots

Use Playwright to take full-page screenshots and viewport screenshots of key states:

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()

    # Desktop
    page = browser.new_page(viewport={"width": 1440, "height": 900})
    page.goto(url)
    page.wait_for_load_state("networkidle")
    page.screenshot(path="/tmp/ux-desktop.png", full_page=True)

    # Mobile
    mobile_page = browser.new_page(viewport={"width": 390, "height": 844})
    mobile_page.goto(url)
    mobile_page.wait_for_load_state("networkidle")
    mobile_page.screenshot(path="/tmp/ux-mobile.png", full_page=True)

    # Hover states — hover over key interactive elements before screenshotting
    # e.g.: page.hover("button.primary"); page.screenshot(path="/tmp/ux-hover.png")

    browser.close()
```

**After saving, read the screenshots as images before proceeding to analysis.** Use the Read tool on each file path so you can actually see the UI.

### 2. Analyze Each Dimension

Examine the screenshots and page source against these five dimensions:

#### A. Visual Design
- **Hierarchy**: Is there a clear focal point on each page? Does the eye flow naturally to the primary action?
- **Spacing**: Consistent rhythm? Enough whitespace to breathe? Crowded sections?
- **Color**: Sufficient contrast? Color used to guide attention or create confusion?
- **Typography**: Font sizes legible? Heading levels meaningful? Line length comfortable (45–75 chars)?
- **Consistency**: Buttons, icons, spacing — consistent across pages?

#### B. Accessibility (a11y)

Run an automated check alongside manual inspection. Try axe-core CLI first (works without CSP issues), then fall back to CDN injection:

```bash
# Preferred: axe CLI (avoids CSP restrictions)
npx axe@latest <url> --reporter json 2>/dev/null
```

```python
# Fallback: inject via CDN (may be blocked by strict CSP)
try:
    page.add_script_tag(url="https://cdnjs.cloudflare.com/ajax/libs/axe-core/4.9.0/axe.min.js")
    violations = page.evaluate("axe.run().then(r => r.violations)")
except Exception:
    violations = []
    # Note in report: automated a11y scan was skipped due to CSP restrictions
```

Manual checks:
- Keyboard navigation: Can you tab through all interactive elements in a logical order?
- Focus indicators: Are focused elements visibly highlighted?
- Images: Do all meaningful images have descriptive alt text?
- Forms: Are inputs labeled? Are error messages associated with fields?
- Color: Does the UI work for colorblind users (no info conveyed by color alone)?
- Screen reader: Are headings semantic (h1→h2→h3)? Is ARIA used correctly?

#### C. Interaction Experience
- **Buttons & CTAs**: Are clickable elements obvious? Large enough (min 44×44px touch target)?
- **Feedback**: Does the UI respond immediately to user actions (hover, click, submit)?
- **Loading states**: Are there skeleton screens, spinners, or progress indicators?
- **Error handling**: Are errors specific, human-readable, and actionable?
- **Forms**: Is there inline validation? Is the form length appropriate?
- **Empty states**: Are empty lists/dashboards helpful rather than blank?

#### D. Perceived Performance

Check navigation timing (queryable after load, no timing issues):

```python
timing = page.evaluate("""() => {
    const t = performance.getEntriesByType('navigation')[0]
    return {
        domContentLoaded: Math.round(t.domContentLoadedEventEnd - t.startTime),
        load: Math.round(t.loadEventEnd - t.startTime),
        ttfb: Math.round(t.responseStart - t.requestStart)
    }
}""")
```

Also inspect visually:
- **First impression**: Does content appear quickly, or is there a blank screen?
- **Layout shift**: Does content jump around as the page loads?
- **Animation**: Are transitions smooth and purposeful (not distracting)?
- **Images**: Are images appropriately sized and lazy-loaded below the fold?

#### E. Product Structure & Flow
- **Information architecture**: Is navigation intuitive? Can users find what they need in ≤3 clicks?
- **User journey**: Trace the primary flow end-to-end. Where might users get confused or drop off?
- **Calls to action**: Is the next step always obvious? Are there competing CTAs creating decision paralysis?
- **Onboarding**: For first-time users, is there sufficient orientation?
- **Error recovery**: When something goes wrong, can users easily get back on track?
- **Mobile flow**: Does the mobile experience support the same core tasks as desktop?

---

## Report Format

Deliver findings as a structured report. Group issues by severity.

---

**# UX Audit Report — [Site Name]**
Audited: [pages/flows reviewed]
Date: [date]

**## Executive Summary**
[2–3 sentence overview of the site's UX health and the most critical issues]

**## Critical Issues 🔴**
[Issues that block tasks or severely harm usability — fix immediately]

**### [Issue title]**
- **Dimension**: [Visual / a11y / Interaction / Performance / Flow]
- **Where**: [Page + element]
- **Problem**: [What's wrong and why it matters]
- **Recommendation**: [Specific, actionable fix]
- **Effort**: Low / Medium / High

**## Important Issues 🟡**
[Issues that noticeably degrade experience — fix soon — same format]

**## Minor Issues 🟢**
[Polish items and nice-to-haves — same format]

**## Strengths ✅**
[What the site does well — important for morale and avoiding regressions]

**## Quick Wins**
[Top 3 changes that are low-effort but high-impact]

---

## Guidelines

- **Be specific**: Never write "improve the contrast". Write "the gray body text (#9CA3AF) on white fails WCAG AA — change to #6B7280 or darker."
- **Be actionable**: Every issue should have a concrete fix the developer can implement.
- **Prioritize ruthlessly**: Surface the 3–5 issues that matter most. Don't bury them in a list of 40.
- **Show evidence**: Reference screenshots, note exact element selectors, quote axe violations.
- **Think like a user**: Frame issues from the user's perspective, not the developer's.
- **Separate UX from aesthetics**: "The button color doesn't match the brand" is a style opinion. "The button is invisible on mobile because its color has 1.8:1 contrast ratio" is a UX problem.
- **Acknowledge trade-offs**: Some fixes have costs. Note them honestly.

---

## Wrap Up

After delivering the report, ask: "Which of these issues would you like to tackle first, or would you like me to start implementing any fixes directly?"

If they want to fix something, transition directly into implementation — read the relevant code, make the change, and verify with a new screenshot.
