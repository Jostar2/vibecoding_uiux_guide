# Vibe Coding UI Guide

AI 에이전트가 흔히 만드는 둥근 콜아웃 박스, 파스텔 배너, 좌측 컬러 강조선, pill 배지 범벅을 피하기 위한 UI 가이드다. 목표는 "꾸민 화면"이 아니라 실제 제품처럼 조용하고 읽히는 인터페이스를 만드는 것이다.

## Research Base

이 가이드는 공개 디자인 시스템과 실제 서비스 CSS 샘플에서 반복되는 규칙을 증류했다.

- GitHub Primer: base, functional, component token을 분리하고 `bgColor-danger-emphasis`, `borderColor-accent-emphasis`, `focus-outlineColor` 같은 의미 기반 토큰을 사용한다.
- Shopify Polaris: Shopify Admin은 흑백에 가까운 배경을 유지하고, 색은 상태와 메시지에만 목적 있게 쓴다.
- Atlassian Design System: 색 토큰은 property, role, emphasis, state를 이름에 포함한다. border width도 default, selected, focused처럼 용도별로 나눈다.
- IBM Carbon: 중립 회색 레이어가 대부분을 차지하고, blue는 primary action, 추가 색은 notification/status에 제한한다.
- Microsoft Fluent 2: hover, selected, focus 상태를 명확히 분리한다. keyboard focus는 컨트롤 색을 바꾸기보다 두꺼운 stroke로 표시한다.
- Vercel Geist: color scale을 background, component background, border, high contrast background, text/icon 용도로 나눈다.
- GOV.UK Design System: focus state는 눈에 띄어야 하며, 배경색과 두꺼운 하단/외곽 stroke를 함께 쓴다.
- W3C WCAG 2.2: 색만으로 정보를 전달하지 말고, UI 상태와 그래픽 요소는 3:1 이상의 non-text contrast를 확보해야 한다.
- data.europa.eu / Pearson dataviz: 강조는 대상 data mark를 직접 바꾸거나, 나머지를 de-emphasis 하는 식으로 처리한다.
- 실제 CSS spot check: GitHub 공개 CSS는 semantic color token을 촘촘히 쓰고, Linear 공개 CSS는 `--radius-4`, `--radius-6`, `--radius-8`, `--shadow-none`, `--speed-quickTransition`처럼 절제된 radius, shadow, motion token을 둔다.
- Radix Themes: accent, gray, focus scale을 12단계 토큰으로 나누고, focus/selection 색을 현재 accent에 맞춰 조정한다.
- shadcn/ui: `background`, `foreground`, `card`, `popover`, `primary`, `muted`, `accent`, `destructive`, `border`, `input`, `ring`, `chart-*`, `sidebar-*` 같은 semantic token을 제공하지만, 기본값을 그대로 쓰면 AI 대시보드처럼 보이기 쉽다.
- Ant Design: 색은 정보 전달, 피드백, 주목 유도에 쓰되, 인터페이스 색상 수를 제한하고 중립색을 넓게 깔아 작업 집중도를 높인다.
- Material Design: primary/secondary 색은 selected controls, links, progress, text selection 같은 작은 액센트에 쓰고, 상태 변화는 색만으로 전달하지 않는다.
- USWDS: theme token을 `base`, `primary`, `secondary`, `accent-warm`, `accent-cool` 같은 역할 기반 family로 나누고, base neutral이 텍스트와 배경의 중심이 된다.
- Figma developer guidance: polished output을 위해 색, typography, spacing token의 사용 규칙을 명확히 적어야 하며, brand primary는 primary action, active state, small accent에 제한하는 식으로 명령해야 한다.

## Core Thesis

강조는 장식 컨테이너가 아니라 대상 자체에 적용한다.

좋은 강조:

- 중요한 텍스트, 숫자, 행, 차트 라인, 버튼, 상태 아이콘 자체가 달라진다.
- 주변 요소를 낮춰서 상대적으로 중요도를 만든다.
- 색은 의미가 있을 때만 쓴다.
- 상태는 hover, active, selected, focus, disabled로 분리한다.
- 레이아웃 구조를 유지하면서 한두 지점만 다르게 만든다.

나쁜 강조:

- 중요한 내용을 매번 둥근 박스에 넣는다.
- 왼쪽에 컬러 줄을 붙인다.
- 상태 dot, pill badge, pastel row로 "AI가 만든 대시보드"처럼 만든다.
- 카드 안에 카드, 섹션 안에 떠 있는 카드, 의미 없는 outline을 쌓는다.
- 보라/파랑 gradient, glow, blob, bokeh로 분위기만 만든다.

## Ten-Pass Upgrade Log

이 문서는 10회 개선 패스를 거쳐 다음 기준을 반영한다.

1. Foundation pass: 색, radius, shadow, motion의 기본값을 제품 UI 기준으로 낮췄다.
2. Source pass: Primer, Polaris, Atlassian, Carbon, Fluent, Geist, GOV.UK, W3C, Radix, shadcn, Ant, Material 근거를 합쳤다.
3. Decision pass: "강조해야 한다"를 바로 박스로 번역하지 않도록 의사결정 트리를 추가했다.
4. Replacement pass: 금지 패턴마다 대체 표현을 지정했다.
5. Token pass: primitive, semantic, component token의 경계를 명확히 했다.
6. Component pass: 테이블, 대시보드, 폼, 내비게이션, 알림, 카드 외에 metric, list, command menu, AI/chat UI를 보강했다.
7. Accessibility pass: 색 단독 전달, non-text contrast, focus, motion, target size, truncation을 체크 항목으로 끌어올렸다.
8. Library pass: shadcn/Radix/Tailwind를 쓸 때 기본 look을 벗어나는 규칙을 추가했다.
9. Audit pass: 코드에서 AI UI 냄새를 잡는 `rg` 검사식을 추가했다.
10. Prompt pass: 프로젝트 지침, 한 번짜리 프롬프트, 리뷰 프롬프트를 분리했다.

## Emphasis Decision Tree

무언가를 강조하라는 요청을 받으면 이 순서로 결정한다.

1. 이 강조가 semantic state인가?
   - 예: error, warning, success, info, destructive, permission, loading.
   - 사용: semantic color + icon + text + local placement.
   - 금지: 장식용 accent color, 설명용 callout card.

2. 이 강조가 interaction state인가?
   - 예: hover, active, selected, focused, disabled, dragged, expanded.
   - 사용: state token, focus ring, selected rule, tonal surface shift.
   - 금지: 선택되지 않은 기본 상태에서 영구 highlight.

3. 이 강조가 data emphasis인가?
   - 예: outlier, threshold, selected series, changed value, risk range.
   - 사용: data mark stroke, opacity, direct label, threshold rule, marker.
   - 금지: 차트 밖 pastel insight box로만 설명.

4. 이 강조가 content hierarchy인가?
   - 예: 제목, 주요 숫자, primary action, current section.
   - 사용: 위치, 크기, weight, spacing, alignment, primary action treatment.
   - 금지: 모든 중요한 문장을 둥근 박스로 감싸기.

5. 이 강조가 guidance인가?
   - 예: 처음 보는 기능, 빈 상태, 도움말, next step.
   - 사용: inline helper, tooltip, popover, short empty state action.
   - 금지: 일반 설명을 alert/banner로 만들기.

6. 이 강조가 interruption인가?
   - 예: 저장 실패, 시스템 장애, destructive confirmation, security warning.
   - 사용: alert, toast, modal, banner 중 하나.
   - 허용: 이 경우에만 callout/alert류 컨테이너를 쓴다.

## Emphasis Budget

한 화면에 허용되는 강조의 양을 제한한다.

- Standout elements: 1-2개.
- Semantic colors visible at once: 3개 이하. 단, charts는 별도.
- Card elevations: 0개가 기본, 최대 1개 focal surface.
- Font sizes in product UI: 2-3단계.
- Radius sizes in one screen: 2단계 이하.
- Badge styles in one screen: 1종류.
- Shadow families in one screen: overlay용 1종류.
- Animated elements at rest: 0개.

AI가 만든 화면처럼 보이는 가장 흔한 이유는 강조 수가 너무 많아서다. 강조는 강도를 높이는 문제가 아니라 수량을 줄이는 문제다.

## Callout Exception Gate

콜아웃, 배너, 알림 박스는 기본 금지다. 아래 조건 중 하나를 만족할 때만 허용한다.

- 사용자가 지금 행동하지 않으면 손실, 보안, 결제, 삭제, 데이터 오류가 발생한다.
- 전체 페이지나 시스템 상태를 설명한다.
- 폼 제출/저장/배포 같은 작업 결과를 피드백한다.
- 온보딩이나 기능 발견처럼 일시적이고 dismiss 가능한 안내다.
- 법적/정책/권한/접근 제한 메시지다.

허용되더라도 다음을 지킨다.

- 한 viewport에 하나만 둔다.
- 아이콘 + 짧은 제목 + 필요한 행동만 둔다.
- 좌측 컬러 스트라이프 대신 semantic icon, border, background tone 중 하나만 쓴다.
- 일반 분석 문장, 요약, 인사이트, 팁은 callout으로 만들지 않는다.

## Bad Pattern Replacement Map

| AI가 자주 하는 방식 | 대체 방식 |
| --- | --- |
| 둥근 callout card | 해당 문장/숫자 자체의 weight, color, 위치를 조정 |
| pastel alert row | 행 hover/selected state 또는 특정 cell 강조 |
| 왼쪽 컬러 border | 탭 underline, side nav active rail, focus ring처럼 상태가 있는 곳에만 사용 |
| status dot only | semantic icon + text label |
| pill badge 남발 | 실제 metadata, count, status에만 badge 사용 |
| gradient hero/card | 실제 제품 이미지, 데이터, 작업 화면, 혹은 neutral surface |
| shadow-heavy card grid | flat border + spacing + table/list |
| chart 밖 insight box | chart mark, threshold, direct annotation |
| card inside card | section spacing, divider, table row, disclosure |
| decorative sparkle icon | product action/status에 맞는 familiar icon |

## Before And After Patterns

### Insight Text

Bad:

```html
<div class="rounded-xl border-l-4 border-blue-500 bg-blue-50 p-4">
  <span class="badge">Insight</span>
  Conversion dropped 12% after checkout step 2.
</div>
```

Good:

```html
<p class="analysis-line">
  Checkout step 2 conversion <strong class="is-danger">dropped 12%</strong>.
  <span class="is-muted">Most exits happen after shipping cost appears.</span>
</p>
```

### Table Status

Bad:

```html
<tr class="rounded-lg bg-red-50">
  <td><span class="dot red"></span></td>
  <td>Payment failed</td>
</tr>
```

Good:

```html
<tr>
  <td class="status status--danger">
    <svg aria-hidden="true">...</svg>
    <span>Payment failed</span>
  </td>
  <td class="is-muted">Card declined</td>
</tr>
```

### Chart Emphasis

Bad:

```html
<div class="rounded-xl bg-purple-50 p-4">
  22% 구간에서 entropy가 상승했습니다.
</div>
```

Good:

```html
<svg>
  <path class="series" />
  <path class="series" data-active="true" />
  <line class="threshold" />
  <text class="direct-label">22% entropy rise</text>
</svg>
```

### Navigation

Bad:

```html
<a class="rounded-full bg-blue-100 px-3 py-2 text-blue-700">Analytics</a>
```

Good:

```html
<a aria-current="page" class="nav-item nav-item--current">Analytics</a>
```

```css
.nav-item--current {
  color: var(--text);
  font-weight: 600;
  border-bottom: 2px solid var(--accent);
}
```

## DevTools Distillation Protocol

유명 서비스나 제품 UI를 참고할 때는 픽셀 복제가 아니라 구조를 증류한다.

1. Screenshot: 전체 화면, hover/focus/selected/error 상태를 각각 캡처한다.
2. Token scrape: CSS variables, radius, shadow, color, transition 이름을 수집한다.
3. Count: 한 화면의 unique colors, radius, shadows, font sizes, borders를 센다.
4. Role map: 색을 `background`, `surface`, `text`, `border`, `accent`, `danger`, `success`, `focus`, `chart`로 분류한다.
5. State map: hover, active, selected, focus, disabled가 서로 어떻게 다른지 기록한다.
6. Density map: row height, toolbar height, panel padding, table cell padding을 기록한다.
7. Component map: cards, tables, lists, forms, nav, popovers가 언제 쓰이는지 기록한다.
8. Anti-copy rule: 로고, 브랜드 고유 그래픽, 고유 레이아웃은 복제하지 않는다.
9. Distill: "이 제품은 shadow가 거의 없고, 상태는 text/icon/stroke로 처리한다" 같은 원칙으로 바꾼다.
10. Implement: 원칙만 프로젝트 token과 컴포넌트에 반영한다.

## Default Visual Language

### Palette

기본 UI는 near-monochrome이어야 한다.

```css
:root {
  --bg: #ffffff;
  --bg-subtle: #f6f8fa;
  --surface: #ffffff;
  --surface-subtle: #f8f9fb;
  --surface-hover: #f3f4f6;
  --surface-active: #e9edf2;

  --text: #1f2328;
  --text-muted: #59636e;
  --text-subtle: #6e7781;
  --text-inverse: #ffffff;

  --border: #d1d9e0;
  --border-subtle: #e5e7eb;
  --border-strong: #8c959f;
  --focus: #0969da;

  --accent: #0969da;
  --success: #1a7f37;
  --warning: #9a6700;
  --danger: #cf222e;
  --info: #0969da;

  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;
  --radius-pill: 9999px;

  --shadow-none: none;
  --shadow-raised: 0 8px 24px rgb(140 149 159 / 0.18);

  --duration-fast: 100ms;
  --duration-base: 180ms;
  --duration-slow: 250ms;
}
```

Rules:

- 80-90% of UI must use neutral colors.
- Use exactly one brand accent unless the product already has a design system.
- Use success, warning, danger only for semantic state.
- Do not use color as decoration.
- Do not invent random hex colors inside components.
- If color communicates meaning, also provide text, icon, pattern, stroke, or position.

### Production Color Calibration

실제 프로덕트처럼 보이려면 "예쁜 색"을 고르는 것이 아니라 색의 역할을 분리해야 한다. 대부분의 AI UI가 어색한 이유는 brand, accent, selected, info, chart, focus, decorative color를 모두 같은 파랑/보라 계열로 처리하기 때문이다.

Color roles:

| Role | Purpose | Typical amount | Notes |
| --- | --- | --- | --- |
| Neutral | page, surface, text, border, divider | 80-90% | 제품의 신뢰감과 밀도를 만든다 |
| Brand | product identity, primary action | 5-10% | 큰 배경보다 버튼/현재 위치/링크에 제한 |
| Accent | non-semantic categorization, small emphasis | 0-5% | status와 섞지 않는다 |
| Semantic | success, warning, danger, info | 필요할 때만 | 의미가 없으면 쓰지 않는다 |
| Data | chart series and categorical marks | chart 안에서만 | UI status colors와 분리 |
| Focus | keyboard/assistive focus | 상태 발생 시만 | 장식용으로 쓰지 않는다 |

Rules:

- Brand color is not the default answer to emphasis.
- Accent color is not information, warning, success, or danger.
- Chart colors are not UI semantic colors unless the chart represents those semantics.
- Focus color must remain visually reserved; do not reuse it for decorative outlines.
- Use darker, calmer chroma for product UI than marketing UI.
- Pastel fills are allowed only as low-emphasis semantic backgrounds, never as generic "important" containers.
- If changing the brand hue, keep semantic status hues stable unless the brand conflicts with them.

### Color Adjustment Workflow

When asked to make the UI "more real", "more polished", or "closer to production", adjust colors in this order.

1. Set the neutral base first.
   - Choose warm, cool, or true gray.
   - Warm gray feels editorial/education/consumer.
   - Cool gray feels SaaS/admin/devtool.
   - True gray feels utilitarian/system.

2. Pick one brand hue.
   - Use it for primary action, active navigation, selected controls, links, and rare key marks.
   - Do not spread it across every card, badge, border, and icon.

3. Define semantic colors independently.
   - Danger should remain red.
   - Warning should remain amber/orange/brown-yellow.
   - Success should remain green.
   - Info can be blue/cyan, but only for actual information state.

4. Define data colors separately.
   - Use one active series color plus neutral comparison lines by default.
   - Use categorical palettes only when users need category comparison.

5. Tune interaction states.
   - Hover usually changes neutral surface by one step.
   - Selected can use neutral fill plus brand stroke/text.
   - Focus uses strong visible ring.
   - Active/pressed darkens or compresses one step.

6. Run contrast checks.
   - Text should remain readable on every surface.
   - Non-text indicators such as focus rings, borders, selected markers, and chart marks should be visible against adjacent colors.

7. Remove decorative color.
   - If a color does not encode role, state, data, brand, or focus, remove it.

### Production Palette Recipes

Use these as starting points. They are intentionally restrained.

#### Enterprise LMS / Admin Tool

Good for learning management, teacher dashboards, enrollment, grading, reporting, and operations.

```css
:root {
  --bg: #f7f8fa;
  --bg-subtle: #f1f3f5;
  --surface: #ffffff;
  --surface-subtle: #f8fafc;
  --surface-hover: #f2f4f7;
  --surface-active: #e8edf3;

  --text: #1d232a;
  --text-muted: #56616f;
  --text-subtle: #737f8c;

  --border: #d7dde5;
  --border-subtle: #e6eaf0;
  --border-strong: #98a2b3;

  --brand: #1f5f8b;
  --brand-hover: #184c72;
  --brand-soft: #e9f2f8;
  --focus: #1f5f8b;

  --success: #247a48;
  --warning: #9a6700;
  --danger: #c9342c;
  --info: #256f9c;

  --chart-active: #1f5f8b;
  --chart-compare: #9aa6b2;
  --chart-1: #1f5f8b;
  --chart-2: #2f7d67;
  --chart-3: #8a6f2a;
  --chart-4: #8f4b5f;
}
```

Usage notes:

- Use `--brand` for primary action and active nav.
- Use `--brand-soft` only for selected/active surfaces, not generic callouts.
- Keep cards white; avoid blue-tinted card grids.
- For Japanese LMS dashboards, this reads more institutional and credible than saturated purple/blue gradients.

#### Consumer Learning App

Good for course browsing, learner home, progress, lessons, and mobile-heavy learning.

```css
:root {
  --bg: #fbfaf7;
  --bg-subtle: #f3f0ea;
  --surface: #ffffff;
  --surface-subtle: #faf8f3;
  --surface-hover: #f2efe8;
  --surface-active: #e9e3d8;

  --text: #25221d;
  --text-muted: #625d52;
  --text-subtle: #81796c;

  --border: #ddd6ca;
  --border-subtle: #ebe5dc;
  --border-strong: #a79c8c;

  --brand: #2f6f5e;
  --brand-hover: #245747;
  --brand-soft: #e7f1ed;
  --focus: #2f6f5e;

  --success: #247a48;
  --warning: #9a6700;
  --danger: #c9342c;
  --info: #256f9c;

  --chart-active: #2f6f5e;
  --chart-compare: #a49c90;
  --chart-1: #2f6f5e;
  --chart-2: #9a6700;
  --chart-3: #4f6f9f;
  --chart-4: #8f5c3f;
}
```

Usage notes:

- Warm neutrals can work for learning, but avoid making the whole UI beige.
- Use green as learning/progress brand only if success status remains visually distinguishable.
- Do not use large green-tinted panels for every module.

#### Technical / AI Lab Tool

Good for evaluation labs, prompt experiments, model comparison, logs, traces, and developer workflows.

```css
:root {
  --bg: #f6f7f8;
  --bg-subtle: #eef1f4;
  --surface: #ffffff;
  --surface-subtle: #f8f9fb;
  --surface-hover: #eff2f5;
  --surface-active: #e5eaf0;

  --text: #202428;
  --text-muted: #5c6670;
  --text-subtle: #7a838d;

  --border: #d6dbe1;
  --border-subtle: #e5e8ec;
  --border-strong: #97a1ad;

  --brand: #2b5c8a;
  --brand-hover: #21496f;
  --brand-soft: #e8f0f7;
  --focus: #2b5c8a;

  --success: #1f7a4d;
  --warning: #8a6500;
  --danger: #bd3430;
  --info: #256f9c;

  --code-bg: #f1f3f5;
  --code-text: #1f2328;
  --diff-add: #e6f4ea;
  --diff-remove: #fce8e6;
  --chart-active: #2b5c8a;
  --chart-compare: #9aa4af;
}
```

Usage notes:

- Logs, traces, tables, and diffs should carry the product.
- Avoid "AI = purple sparkle" unless it is explicitly the brand.
- Prefer monochrome tool surfaces with one calm brand color.

### Color Temperature Rules

Color temperature affects product feel.

- Cool gray + blue brand: admin, enterprise, analytics, devtool.
- Warm gray + green/teal brand: education, content, health, productivity.
- True gray + black/blue brand: system, GitHub-like utility, dense workflows.
- Warm gray + amber/brown accents: editorial, marketplace, knowledge base.

Avoid:

- Purple/blue everywhere for AI.
- Beige everywhere for education.
- Slate/dark blue everywhere for SaaS.
- Red/amber/green as decorative categories.
- Categorical colors in nav unless the nav itself is category-based.

### Color Mixing Rules For Agents

Agents often over-color because they treat every UI object as independent. Use these hard limits.

- One brand hue per product screen.
- One neutral scale per product screen.
- One semantic palette shared across product.
- One chart palette per charting context.
- No more than one tinted background family visible outside charts.
- No random per-section colors.
- No gradient backgrounds in operational tools.
- No "category rainbow" unless the user must compare categories at a glance.

If a generated UI feels cheap, first reduce color count before changing colors.

### Product Color QA

Check generated UI with these questions.

- Are brand, accent, semantic, data, and focus colors separate?
- Does the primary action stand out without coloring every surrounding panel?
- Are selected states visible in grayscale?
- Are warning/success/danger used only for actual states?
- Do charts use data colors rather than UI status colors by habit?
- Does the screen still feel like the same product after removing all decorative tints?
- Is the neutral base doing most of the visual work?
- Are tinted backgrounds rare enough to be meaningful?
- Does the product avoid the default AI look: purple, cyan, gradient, glow, rounded pastel cards?

### Color Prompt Block

Add this when asking an agent to adjust visual quality.

```text
Before changing UI colors, define color roles: neutral, brand, accent, semantic, data, and focus. Use one neutral scale and one brand hue. Keep 80-90% of the interface neutral.

Use brand color only for primary actions, active navigation, links, selected controls, focus when appropriate, and rare key marks. Do not use brand color as generic decoration.

Use semantic colors only for actual success, warning, danger, info, validation, destructive, or system states. Do not use red/green/yellow/blue as arbitrary category colors.

Use chart colors only inside charts and data visualizations. Emphasize selected data by changing the data mark itself and muting comparison marks.

Remove decorative tints, pastel cards, gradient backgrounds, colored side borders, and random per-section colors. The final UI should still work in grayscale.
```

### Token Architecture

Do not let agents write one-off CSS values. Force a token hierarchy.

Primitive tokens describe raw scales:

```css
--gray-1: #ffffff;
--gray-2: #f6f8fa;
--gray-3: #eff2f5;
--blue-9: #0969da;
--red-9: #cf222e;
```

Semantic tokens describe purpose:

```css
--color-bg: var(--gray-1);
--color-surface: var(--gray-1);
--color-surface-muted: var(--gray-2);
--color-text: #1f2328;
--color-text-muted: #59636e;
--color-border: #d1d9e0;
--color-action: var(--blue-9);
--color-danger: var(--red-9);
--color-focus: var(--blue-9);
```

Component tokens describe local decisions:

```css
--button-primary-bg: var(--color-action);
--button-primary-fg: #fff;
--input-border: var(--color-border);
--table-row-hover-bg: var(--color-surface-muted);
--chart-series-active: var(--color-action);
```

Rules:

- Components may consume semantic or component tokens, not primitives directly.
- State tokens must exist for hover, active, selected, focus, disabled, loading, error.
- Chart tokens must not reuse status colors unless the data meaning is actually status.
- Accent colors are not status colors.
- Focus color is not decoration. It is reserved for keyboard focus and equivalent accessibility affordances.

### Surface Stack

Use surfaces in a predictable order.

```text
Page background -> section spacing -> flat surface -> bordered surface -> raised overlay
```

Preferred:

- Page: `--bg`
- Secondary region: `--bg-subtle`
- Panel/card/table: `--surface`
- Hover/selected row: `--surface-hover` / `--surface-active`
- Popover/modal: `--surface` + shadow + focus management

Avoid:

- Multiple tinted panels stacked together.
- Cards inside colored cards.
- Shadows on static content.
- Background color as the first answer to every grouping problem.

### Radius

Use radius as structure, not personality.

- Dense product UI: 4px or 6px.
- Cards, menus, popovers: 6px or 8px.
- Pills only for real compact metadata, not general emphasis.
- Avoid 12px+ radius unless the product has a soft consumer aesthetic.

### Shadow And Elevation

Default product UI should be mostly flat.

- `shadow-none` for normal panels, rows, cards.
- Use border or background layer before shadow.
- Use shadow only for overlays, popovers, command menus, dragged items, floating toolbars, and one active focal surface.
- Do not use shadow to make every section "premium".

### Motion

Motion exists to explain state, not decorate.

- Hover: 100-150ms.
- Enter/exit menu/dialog: 150-220ms.
- Layout transition: 180-250ms.
- No bounce, elastic, pulse loop, shimmer except loading skeleton.
- Respect `prefers-reduced-motion`.
- Animate the element in focus only.

### Accessibility Contract

These are non-negotiable implementation requirements.

- Color must not be the only cue for state, action, or meaning.
- Meaningful non-text UI indicators should meet at least 3:1 contrast against adjacent colors.
- Focus must be visible, not hidden behind custom styling.
- Focus indicators should be at least 2px thick or otherwise clearly visible around the control.
- Hover and focus are different states. Do not use hover styling as the only focus styling.
- Selected and focused are different states. A selected tab can also receive keyboard focus.
- Disabled controls remain visible but should not look interactive.
- Motion must respect `prefers-reduced-motion`.
- Interactive targets should remain large enough to operate comfortably; avoid tiny icon-only targets in dense UIs.
- Text must remain readable under zoom and on small screens; do not solve overflow by shrinking text below readable size.

Focus default:

```css
:focus-visible {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}

button:focus:not(:focus-visible) {
  outline: none;
}
```

State separation:

```text
hover = pointer proximity
active = press in progress
selected = chosen/current value
focus = keyboard/assistive navigation location
disabled = unavailable
error = validation/system failure
loading = operation pending
```

### Density

Choose density based on product type.

Operational tools:

- Toolbar height: 40-56px.
- Table row height: 36-44px.
- Panel padding: 12-20px.
- Card radius: 6-8px.
- Copy is short, labels are explicit, controls are close to their objects.

Consumer/product pages:

- More generous spacing is allowed.
- Still avoid nested cards and decorative callouts.
- Use real media or product imagery rather than gradient decoration.

Developer tools:

- Prefer monospace only for code, paths, IDs, metrics, logs.
- Use high contrast for code and status.
- Keep commands, logs, traces, and diffs dense.
- Do not use marketing-style cards for technical output.

## Emphasis Methods

Use these instead of callout boxes.

### Emphasis Channels

Pick the smallest sufficient channel.

| Channel | Good for | Risk |
| --- | --- | --- |
| Weight | labels, values, current item | turns into noisy bold soup |
| Value/lightness | hierarchy, de-emphasis | low contrast |
| Hue | semantic status, links, selected data | color-only meaning |
| Stroke | focus, selected, threshold, active tab | decorative outlines |
| Fill | primary action, selected control, severe state | pastel box habit |
| Opacity | background series, disabled state | unreadable content |
| Position | primary action, pinned item | layout inconsistency |
| Icon | status, action, affordance | ambiguous symbols |
| Motion | transition, state change, attention | distraction/accessibility |
| Elevation | overlay, drag, floating UI | fake depth everywhere |

Default order:

```text
de-emphasize surroundings -> text/value emphasis -> stroke/rule -> semantic icon/color -> motion/elevation only if stateful
```

### 1. Object-Level Color

Apply color directly to the thing that matters.

Good:

- Dangerous button text/icon/border uses danger.
- Selected tab underline uses accent.
- Failed row has danger icon and danger text in the status cell.
- Active chart line is accent, other lines are gray.

Bad:

- Put the whole sentence in a red rounded box.
- Put a random colored strip on the left of every insight.
- Use blue for "important", "selected", "link", "info", and "brand" at the same time.

Prompt:

```text
Apply emphasis directly to the relevant text, icon, control, table cell, or chart mark. Do not wrap important information in a decorative container.
```

### 2. De-Emphasis Of Surroundings

Make the unimportant quieter.

Good:

- Muted secondary labels.
- Lower opacity on unrelated chart series.
- Gray inactive nav items, normal text on active item.
- Dense table rows with one emphasized value.

Bad:

- Add a separate "important" card above the actual data.
- Add glowing outlines to important values.

Prompt:

```text
When something needs emphasis, first reduce competing elements using muted text, lighter strokes, lower opacity, or fewer visual details.
```

### 3. Stroke, Rule, Underline

Use line weight and position for state.

Good:

- Active tab: 2px bottom rule.
- Keyboard focus: 2px outline or ring.
- Selected item: stronger border or left selection rail only inside navigation, not for every content callout.
- Chart threshold: thin horizontal rule with label.

Bad:

- A full rounded bordered box around every important paragraph.
- Thick colored side stripe on every "insight".

Prompt:

```text
Use strokes for state and structure: dividers, focus rings, selected tab rules, chart thresholds. Avoid decorative bordered highlight boxes.
```

### 4. Iconography

Use icons when they add meaning.

Good:

- Warning triangle for risk.
- Check for completed.
- Clock for pending.
- Lock for permission.
- Small icon next to status text.

Bad:

- Decorative sparkles.
- Icons without labels for unfamiliar actions.
- Status dots with no text.
- Multiple different icons for the same concept.

Prompt:

```text
Use a single familiar icon plus text for semantic status. Do not use decorative icons, sparkles, or unlabeled status dots.
```

### 5. Position And Isolation

Use isolation effect sparingly.

Good:

- One primary action aligned to the end of a toolbar.
- One high-priority row pinned above a list.
- One value placed in a stable summary slot.
- One item slightly separated from a group when it truly changes the decision.

Bad:

- Every card has a badge, border, icon, and background.
- Every section competes for attention.

Prompt:

```text
Only 1-2 elements per screen may visually stand out. Everything else must remain quiet and consistent.
```

### 6. Data Mark Emphasis

For charts, emphasize the chart, not a surrounding box.

Good:

- Thicker line for the selected series.
- Accent point marker for the outlier.
- Muted gray for comparison series.
- Threshold line with direct label.
- Hover reveals tooltip and highlights related marks.

Bad:

- Put chart insight in a pastel card while the chart itself stays unchanged.
- Use arbitrary colors for every series.
- Hide axes and labels to look minimal.

Prompt:

```text
For charts, emphasize by changing data marks: stroke width, marker size, opacity, direct labels, threshold lines, or hover state. Keep axes and labels clear.
```

### 7. Interaction State

Emphasis should often appear only when relevant.

Good:

- Hover sharpens text/icon and slightly changes background.
- Active state darkens one step.
- Focus ring is visible and accessible.
- Selected state is persistent and different from hover.

Bad:

- Default screen is already overloaded with permanent highlights.
- Hover uses a large animated glow.

Prompt:

```text
Separate hover, active, selected, focus, disabled, loading, and error states. Do not use one generic highlighted style for all states.
```

## Component Rules

### Tables

Tables should be dense, scannable, and quiet.

- Row height: 36-48px.
- Use border-bottom or subtle row separators.
- Emphasize one cell, not the entire row, unless the row is selected.
- Numeric columns align right.
- Status uses icon + label, not dot alone.
- Hover row background: subtle neutral only.
- Selected row: checkbox/selected rail/focus ring, not pastel banner.

Forbidden:

- Every row as a rounded card.
- Gradient status pills in each row.
- Left accent stripe for row importance.

### Dashboards

Dashboards should compare information, not decorate it.

- Use a consistent grid.
- Summary metrics can be cards, but cards should be flat with 1px border.
- Max one raised/focal panel.
- Use charts and tables as primary emphasis tools.
- Avoid marketing hero sections inside operational tools.
- Do not use huge empty cards with one number unless the number is the product.

### Forms

Forms need state clarity.

- Normal input: 1px border.
- Hover: border or background one step stronger.
- Focus: 2px focus ring/outline, clear but not layout-shifting.
- Error: error text + icon + border/text color.
- Required: label text or explicit marker, not color alone.
- Helper text muted, error text semantic.

Forbidden:

- Error only by red background.
- Focus only by color hue.
- Large alert banner for every field error.

### Navigation

Navigation emphasis should be stable.

- Active item: text weight/color, left rail only in side nav, or bottom rule in tabs.
- Hover: subtle background or text sharpen.
- Focus: visible ring.
- Badges only for counts or real status.

Forbidden:

- Pill-shaped active nav item everywhere.
- Colorful badges for every nav label.

### Alerts And Notifications

Use alerts only for interruption-worthy messages.

- Inline validation belongs near the field.
- Page-level alert only for page-level state.
- Toast only for transient confirmation.
- Modal only for blocking decision.
- Banner only for global/system state.

Use:

- icon + concise text + optional action.
- semantic color role.
- sufficient contrast.

Do not use:

- callout card for ordinary insight.
- pastel banner for regular explanation.
- repeated alert boxes stacked in content.

### Cards

Cards frame repeated items or distinct objects.

Use cards for:

- repeated objects in a grid.
- pricing plans.
- project/repository/work items.
- modals/popovers/contained tools.

Do not use cards for:

- every page section.
- every paragraph.
- nesting panels inside panels.
- making a dashboard look filled.

Card defaults:

```css
.card {
  background: var(--surface);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-lg);
  box-shadow: none;
}

.card:hover {
  border-color: var(--border);
  background: var(--surface-subtle);
}
```

### Metric Blocks

Metrics are common AI failure points because agents inflate them into decorative cards.

Use:

- label, value, delta, context, sparkline if useful.
- value is the visual anchor.
- delta uses semantic color only when positive/negative meaning is domain-correct.
- comparison period is muted text.
- max 3-4 top metrics in a row.

Avoid:

- giant icons beside every metric.
- gradient metric cards.
- confetti colors for every metric.
- arrows without text.
- "AI insight" box below every number.

Metric default:

```css
.metric {
  padding: 16px;
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-lg);
  background: var(--surface);
}

.metric__label {
  color: var(--text-muted);
  font-size: 12px;
}

.metric__value {
  color: var(--text);
  font-size: 24px;
  font-weight: 650;
  line-height: 1.15;
}
```

### Lists And Feeds

Lists are for repeated temporal or object data.

- Use one row surface, not one card per row by default.
- Avatar/icon column should be stable width.
- Timestamp and metadata muted.
- Unread/new state: weight + small marker + count, not full tinted row unless necessary.
- Important item: pin, sort, or add a semantic icon before adding background color.

Forbidden:

- Each feed item as a large rounded card with shadow.
- Left colored stripe for every event type.
- Multiple pill badges per row.

### Command Menus And Popovers

Overlays may use elevation because they are actually layered.

- Use shadow and border together.
- Keep radius 8px or less unless the existing system differs.
- Search input focus must be clear.
- Active option uses neutral selected background plus text/icon shift.
- Destructive actions use danger text/icon, not red row fill by default.

### AI And Chat Interfaces

AI interfaces need clarity more than decoration.

- Distinguish user/assistant/tool messages through alignment, labels, or subtle surface differences.
- Tool output should look like logs, diffs, tables, or code blocks, not marketing cards.
- Citations/sources should be inline or footnote-like, not badge clusters.
- Streaming state should use small progress affordance, not pulsing glow.
- Warnings about uncertainty should be close to the claim they qualify.

Forbidden:

- "Insight" cards between every response.
- Sparkle icons as default AI branding.
- Purple gradients as AI identity unless the product brand demands it.
- Rounded pastel source pills that dominate the answer.

### Empty States

Empty states should lead to action.

- One concise heading.
- One sentence of context.
- One primary action, optional secondary link.
- Illustration only if it conveys domain meaning.
- No decorative abstract blobs.

### Timelines And Activity

Timelines often tempt agents into colored dots and badges.

- Use a single neutral spine or row separators.
- Event type can be icon + label.
- Severity uses semantic icon/color only for actual severity.
- Current/latest event can use weight and position.
- Avoid a unique color per event type unless users must classify by type.

## Forbidden AI Patterns

Add this block to coding agents when visual quality matters.

```text
Do not use AI-dashboard emphasis tropes:
- callout cards
- alert banners for normal content
- rounded bordered highlight boxes
- pastel highlight rows
- left colored accent borders or side stripes
- decorative status dots
- pill badges unless they represent real compact metadata
- gradient blobs, orbs, bokeh, glows, aurora backgrounds
- nested cards
- card-based page sections
- excessive shadows
- purple/blue SaaS gradients
- generic "insight" boxes

Important information must be emphasized through the object itself: text, icon, number, table cell, chart mark, control state, direct label, or spatial position.
```

## Positive Prompt Block

Paste this into a project-level design instruction file.

```text
Design the UI like a mature production tool.

Use a quiet neutral foundation. Reserve color for semantic state, primary actions, links, selected states, focus, and data emphasis. Use design tokens for all colors, spacing, radius, shadows, and motion.

Emphasize by changing the relevant object directly: text weight/color, icon, stroke width, underline/rule, selected state, chart mark, table cell, direct label, or de-emphasis of surrounding elements.

Keep surfaces mostly flat. Use 1px borders, neutral background layers, and whitespace before shadows. Use elevation only for overlays, floating UI, dragged items, or one active focal surface.

Use compact, scannable layouts. Tables should look like tables. Dashboards should prioritize comparison. Forms should show clear hover, focus, error, disabled, and loading states.

Only 1-2 elements per screen may visually stand out. If everything is highlighted, nothing is highlighted.
```

## Prompt Pack

Use different prompts for different moments.

### Project-Level Instruction

```text
Follow the Vibe Coding UI Guide. Build a mature production UI, not a decorative AI dashboard.

Use semantic tokens for all color, spacing, radius, shadow, motion, and state decisions. Keep the interface mostly neutral. Reserve color for semantic states, primary actions, links, selected/focused states, and direct data emphasis.

Do not use callout cards, pastel banners, rounded highlight boxes, left accent borders, decorative status dots, decorative pill badges, nested cards, gradient blobs, glow effects, or heavy shadows as generic emphasis.

When emphasizing information, change the object itself: text, number, icon, table cell, chart mark, selected state, focus ring, direct label, or surrounding de-emphasis.

Tables must remain tables. Forms must have visible hover, focus, disabled, loading, and error states. Charts must emphasize data marks directly. Alerts are only for interruption-worthy system/page/action states.
```

### Single-Task Prompt

```text
Before coding, choose the emphasis method for each important element:
semantic state, interaction state, data emphasis, content hierarchy, guidance, or interruption.

Use the smallest sufficient emphasis channel. Prefer de-emphasis, weight, stroke, direct label, or semantic icon before background fills, cards, banners, shadows, or motion.

After coding, audit for AI-dashboard tropes and remove them.
```

### Review Prompt

```text
Review this UI for AI-generated visual tropes. Find every unnecessary card, callout, pastel row, left accent border, pill badge, status dot, gradient, shadow, and nested panel. For each issue, replace it with object-level emphasis or de-emphasis while preserving function.
```

### Korean Compact Prompt

```text
성숙한 프로덕션 도구처럼 만들어라. 색은 의미가 있을 때만 쓰고, 대부분은 중립색/토큰/상태 변화로 처리한다.

중요 정보는 박스에 감싸지 말고 대상 자체를 바꿔 강조한다: 텍스트, 숫자, 아이콘, 테이블 셀, 차트 마크, 선택 상태, 포커스 링, 직접 라벨, 주변 요소 비강조.

콜아웃 카드, 파스텔 배너, 둥근 강조 박스, 좌측 컬러 강조선, 장식용 상태 점, 장식용 pill 배지, 중첩 카드, 보라/파랑 그라디언트, glow, 과한 shadow를 일반 강조로 쓰지 마라.
```

## CSS Implementation Pattern

### State Classes

```css
.is-muted {
  color: var(--text-muted);
}

.is-emphasis {
  color: var(--text);
  font-weight: 600;
}

.is-danger {
  color: var(--danger);
}

.is-selected {
  background: var(--surface-active);
  color: var(--text);
}

.focus-ring:focus-visible {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}

.row {
  border-bottom: 1px solid var(--border-subtle);
}

.row:hover {
  background: var(--surface-hover);
}

.row[aria-selected="true"] {
  background: var(--surface-active);
}
```

### Direct Data Emphasis

```css
.series {
  stroke: var(--border-strong);
  opacity: 0.35;
}

.series[data-active="true"] {
  stroke: var(--accent);
  stroke-width: 2.5;
  opacity: 1;
}

.threshold {
  stroke: var(--warning);
  stroke-width: 1.5;
  stroke-dasharray: 4 3;
}
```

### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
    scroll-behavior: auto !important;
  }
}
```

## Tailwind Bias

If using Tailwind, prefer this aesthetic:

- `bg-white`, `bg-zinc-50`, `bg-neutral-50`
- `text-zinc-950`, `text-zinc-700`, `text-zinc-500`
- `border-zinc-200`, `border-zinc-300`
- `rounded-md` or `rounded-lg`, not `rounded-2xl`
- `shadow-none` by default
- `shadow-lg` only for popovers/modals
- `ring-2 ring-blue-600 ring-offset-2` for focus-visible
- `transition-colors duration-150`

Avoid:

- `from-purple-... to-blue-...`
- `bg-gradient-to-*`
- `shadow-xl` on cards
- `rounded-2xl` on operational UI
- `border-l-4` for generic emphasis
- `bg-blue-50`/`bg-purple-50` as default highlight containers

## shadcn And Radix Notes

shadcn/ui is a component distribution pattern, not a finished visual identity. Radix is a strong primitive/theme base, but its callout, badge, card, and accent examples should not become the product's default emphasis language.

When using shadcn:

- Keep `background`, `foreground`, `muted`, `border`, `input`, `ring` neutral and high-contrast.
- Treat `primary` as high-emphasis action, not generic decoration.
- Treat `accent` as hover/selected surface, not "important information".
- Treat `destructive` as destructive/error only.
- Reduce default `rounded-xl`/`rounded-2xl` tendencies if building operational UI.
- Do not let every shadcn `Card` become a page section.
- Replace generic `Badge` use with text, table cells, or metadata only.

When using Radix Themes:

- Use 12-step scales semantically: low steps for backgrounds, middle steps for borders/interactive surfaces, high steps for text/solid fills.
- Use focus tokens for focus, not decoration.
- Override brand color at token level, not one component at a time.
- Do not copy Radix callout examples as the default way to emphasize content.

## Existing HTML Color Retrofit

When improving an existing HTML/CSS prototype, do not recolor component by component. First normalize the color system.

Step 1: Inventory colors.

```powershell
rg -o "#[0-9a-fA-F]{3,8}|rgb\\([^)]*\\)|rgba\\([^)]*\\)|hsl\\([^)]*\\)|oklch\\([^)]*\\)" . | Sort-Object | Get-Unique
```

Step 2: Classify every color.

```text
neutral-bg
neutral-surface
neutral-hover
neutral-active
text-primary
text-muted
border-subtle
border-default
brand
brand-hover
brand-soft
focus
success
warning
danger
info
chart
decorative-remove
```

Step 3: Create or replace `:root` tokens.

```css
:root {
  --bg: ...;
  --surface: ...;
  --surface-hover: ...;
  --text: ...;
  --text-muted: ...;
  --border: ...;
  --border-subtle: ...;
  --brand: ...;
  --brand-hover: ...;
  --brand-soft: ...;
  --focus: ...;
  --success: ...;
  --warning: ...;
  --danger: ...;
  --info: ...;
}
```

Step 4: Replace component raw colors with role tokens.

Bad:

```css
.lesson-card {
  background: #eef6ff;
  border: 1px solid #bfdbfe;
}

.teacher-note {
  background: #f5f3ff;
}
```

Good:

```css
.lesson-card {
  background: var(--surface);
  border: 1px solid var(--border-subtle);
}

.lesson-card:hover {
  background: var(--surface-hover);
  border-color: var(--border);
}

.teacher-note {
  color: var(--text-muted);
}
```

Step 5: Remove decorative tinting.

- Change generic blue/purple/green tinted cards to white/neutral surfaces.
- Keep tint only for selected, semantic, or temporary feedback states.
- Replace color-coded sections with headings, dividers, or tab structure.
- Replace colored badges with metadata text unless the badge encodes status/count.

Step 6: Rebuild primary action.

- There should be one obvious primary action per view or form region.
- Use `--brand` solid fill for primary action.
- Secondary actions are neutral outline/text.
- Destructive action is not primary unless the screen is explicitly destructive.

Step 7: Recheck charts/tables.

- Data color belongs inside the chart or table cell.
- Do not place chart conclusions in separate colored insight cards.
- Muted comparison series are more product-like than rainbow series.

Step 8: Final color count target.

- Small static prototype: 12-18 role colors including semantic states.
- Complex dashboard: 18-28 role colors including charts.
- More than 35 raw colors in one HTML file usually means the prototype is drifting.

## Implementation Audit Commands

Run these before accepting an AI-generated UI. They are heuristics, not absolute failures.

Tailwind/shadcn smell scan:

```powershell
rg -n "rounded-(xl|2xl|3xl)|shadow-(lg|xl|2xl)|bg-gradient|from-purple|to-blue|border-l-[3456]|bg-(blue|purple|indigo|pink|emerald|amber|red)-50|Badge|Callout|Alert" .
```

CSS smell scan:

```powershell
rg -n "box-shadow|linear-gradient|radial-gradient|border-left:\\s*[3-9]px|border-radius:\\s*(1[2-9]|[2-9][0-9])px|rgba\\([^)]*,\\s*0\\.[0-9]+\\)" .
```

State coverage scan:

```powershell
rg -n ":focus-visible|aria-selected|aria-current|disabled|data-state|hover:|active:" .
```

Raw color scan:

```powershell
rg -n "#[0-9a-fA-F]{3,8}|rgb\\(|oklch\\(" .
```

Color inventory scan:

```powershell
rg -o "#[0-9a-fA-F]{3,8}|rgb\\([^)]*\\)|rgba\\([^)]*\\)|hsl\\([^)]*\\)|oklch\\([^)]*\\)" . | Sort-Object | Get-Unique
```

Review interpretation:

- Raw colors inside token files are fine.
- Raw colors inside components need justification.
- `Alert` is fine for true interruption, bad for normal insight.
- `Badge` is fine for count/status/metadata, bad for emphasis decoration.
- `shadow-lg` is fine for overlay, bad for static cards.
- `border-l-4` is fine for side nav active rail or code diff, bad for generic callout.

## Visual QA Protocol

For any generated UI, do this manually or with screenshots.

1. Grayscale test: the screen should still communicate structure without hue.
2. Squint test: only the intended 1-2 items should pop.
3. Keyboard test: tab through controls and verify visible focus.
4. Motion test: disable motion and confirm state still makes sense.
5. Mobile test: longest labels must not overlap, buttons must not wrap awkwardly.
6. Density test: table/list data should remain scannable without cardifying rows.
7. Token test: all colors and radii should come from tokens.
8. Semantics test: success/warning/danger/info must map to real meaning.
9. Overlay test: popovers/modals must have focus management and escape behavior.
10. Source test: citations, helper text, and errors should be close to the claim/control they explain.

## Review Checklist

Before finalizing UI, check:

- Does the screen still work in grayscale?
- Are there more than two standout elements?
- Is any color used without semantic meaning?
- Is any important state communicated by color alone?
- Are focus states visible at keyboard navigation time?
- Are there nested cards?
- Are sections framed as cards unnecessarily?
- Are tables converted into card lists without reason?
- Are important data points emphasized in the chart/table itself?
- Are shadows used only for actual layering?
- Are badges used only for real metadata/status/counts?
- Does mobile preserve text without overlap or truncation?

## Scoring Rubric

Use this to review agent output. Any score below 4 needs revision.

| Category | 1 | 3 | 5 |
| --- | --- | --- | --- |
| Emphasis discipline | many competing highlights | some noisy emphasis | 1-2 clear focal points |
| Token usage | raw values in components | mixed tokens/raw values | semantic/component tokens only |
| Color semantics | decorative color | mostly meaningful color | color tied to role/state/data |
| Surface control | nested cards/shadows | some unnecessary panels | flat, structured, purposeful surfaces |
| State clarity | hover/focus/selected confused | common states present | all states separated and accessible |
| Data emphasis | insight boxes outside data | mixed chart/table emphasis | data marks/cells directly emphasized |
| Accessibility | color-only or weak focus | basic contrast | focus, color, motion, text all checked |
| Density | marketing layout for tool | acceptable spacing | dense, scannable, task-oriented |

Revision rule:

```text
If the UI uses a decorative container to emphasize normal content, score cannot exceed 3.
If focus states are missing, score cannot exceed 3.
If semantic colors are used decoratively, score cannot exceed 3.
If tables are cardified without a mobile reason, score cannot exceed 3.
```

## Source Links

- GitHub Primer color usage: https://primer.style/product/getting-started/foundations/color-usage/
- Shopify Polaris color: https://polaris-react.shopify.com/design/colors
- Atlassian color: https://atlassian.design/foundations/color
- Atlassian border: https://atlassian.design/foundations/border
- Atlassian elevation: https://atlassian.design/foundations/elevation
- IBM Carbon color: https://carbondesignsystem.com/elements/color/overview/
- Microsoft Fluent color: https://fluent2.microsoft.design/color
- Microsoft Fluent motion: https://fluent2.microsoft.design/motion
- Vercel Geist colors: https://vercel.com/geist/colors
- GOV.UK focus states: https://design-system.service.gov.uk/get-started/focus-states/
- Radix Themes color: https://www.radix-ui.com/themes/docs/theme/color
- shadcn/ui theming: https://ui.shadcn.com/docs/theming
- Ant Design colors: https://2x.ant.design/docs/spec/colors
- Ant Design feedback: https://ant.design/docs/spec/feedback/
- Material Design color: https://m1.material.io/style/color.html
- Material 3 in Compose: https://developer.android.com/develop/ui/compose/designsystems/material3
- W3C WCAG use of color: https://www.w3.org/WAI/WCAG22/Understanding/use-of-color
- W3C WCAG non-text contrast: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast
- W3C WCAG focus appearance: https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance
- web.dev prefers-reduced-motion: https://web.dev/articles/prefers-reduced-motion
- USWDS color theme tokens: https://designsystem.digital.gov/design-tokens/color/theme-tokens/
- Figma design system guidelines for Make kits: https://developers.figma.com/docs/code/write-design-system-guidelines/
- NN/g visual design principles: https://media.nngroup.com/media/articles/attachments/Principles_Visual_Design-Letter.pdf
- data.europa.eu visual annotation highlights: https://data.europa.eu/apps/data-visualisation-guide/visual-annotations-highlights
- Pearson data visualization style guide: https://dv.accessibility.pearsoncmg.com/resources/dataviz/
- ACS data visualization accessibility: https://www.acs.org/about/inclusion/inclusivity-style-guide/data-visualization.html
