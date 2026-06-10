# High Taste

High Taste 是一个前端风格学习 Agent。它的目标不是单纯复刻某个页面，也不是盲目微调一个模型，而是把真实前端页面转成一套可复用的设计知识库：组件、设计 token、布局模式、交互状态、风格画像和偏好数据。

这个 Agent 的学习对象不是截图本身，而是页面运行后的浏览器证据。截图适合做最终验收，但核心学习信号来自浏览器可见的运行时结构：DOM、CSSOM、computed style、布局盒、无障碍树、网络资源、动画和交互状态。

## 核心思路

AI 写出来的前端经常很丑，根本原因通常不是“不会写 CSS”，而是模型被迫从一句提示词里即兴发挥审美。High Taste 的做法是把审美拆成可执行系统：

1. 收集真实页面。
2. 在浏览器里运行页面。
3. 提取结构和视觉证据。
4. 把页面切分成组件。
5. 分类风格和布局模式。
6. 提取设计 token。
7. 存储可复用的组件配方和风格画像。
8. 生成新界面时先检索这些画像，再组合生成。
9. 在浏览器里验证结果。
10. 记录人工偏好，持续优化排序和选择。

## 系统架构

```text
URL / 本地页面 / 项目入口
  |
  v
采集层
  - wget 镜像
  - 浏览器加载
  - 资源抓取
  |
  v
证据层
  - DOM 树
  - CSS 规则和 CSS 变量
  - computed styles
  - layout boxes
  - accessibility tree
  - network resources
  - animations
  - interaction states
  |
  v
组件分析层
  - 区域切分
  - 组件分类
  - 重复模式识别
  - 状态提取
  |
  v
风格学习层
  - design token 提取
  - 布局语法归纳
  - 风格分类
  - 组件配方抽象
  - do / avoid 规则
  |
  v
风格库
  - pages
  - styles
  - components
  - tokens
  - preferences
  |
  v
生成 Agent
  - 检索风格画像
  - 规划界面
  - 生成代码
  - 浏览器验证
  - 迭代修正
```

## 目录结构建议

```text
high-taste/
  README.md
  scripts/
    learn-url.mjs
    fetch-page.mjs
    collect-evidence.mjs
    analyze-style.mjs
    segment-components.mjs
    classify-components.mjs
    extract-tokens.mjs
    generate-ui.mjs
    validate-ui.mjs
  agents/
    page-analyzer.md
    component-classifier.md
    style-summarizer.md
    ui-generator.md
    ui-critic.md
  style-library/
    pages/
      <page-hash>/
        raw/
        evidence/
        profile.json
        components.json
        tokens.json
    styles/
      compact-saas-dashboard.json
      editorial-commerce.json
      ai-chat-tool.json
    components/
      sidebar.compact-saas.json
      data-table.compact-saas.json
      metric-card.compact-saas.json
    preferences/
      user-preferences.json
      pairwise-rankings.json
```

## 学习流程

### 1. 页面采集

输入示例：

```bash
node scripts/learn-url.mjs --url https://example.com --style compact-saas
```

采集阶段应完成这些事情：

- 用 `wget` 镜像页面资源。
- 在本地启动镜像站点。
- 用 Playwright 或 Chrome DevTools MCP 打开页面。
- 等待 DOM、字体、图片和关键网络请求稳定。
- 为桌面端和移动端采集运行时证据。

建议视口：

```text
desktop = 1440x900
mobile  = 390x844
```

### 2. 运行时证据采集

证据结构至少应包含：

```json
{
  "url": "https://example.com",
  "viewport": {
    "width": 1440,
    "height": 900
  },
  "domTree": {},
  "accessibilityTree": {},
  "computedStyles": [],
  "layoutBoxes": [],
  "cssVariables": {},
  "mediaQueries": [],
  "keyframes": [],
  "animations": [],
  "networkResources": [],
  "interactionStates": []
}
```

截图可以保留，但它只是次级产物。真正的学习主干应该是结构化的浏览器证据。

### 3. 组件切分

组件切分应该由规则和 LLM 判断共同完成。

规则示例：

```text
role="navigation"                        -> navbar 或 sidebar
table / role="grid"                      -> data table
form + input + button cluster            -> form 或 control panel
重复同结构节点                           -> cards、list items、grid items
position: sticky/fixed + top area        -> topbar
fixed 或 sticky 左侧列                   -> sidebar
大 H1 + CTA + 首屏主要区域               -> hero
```

组件输出格式示例：

```json
{
  "componentType": "metric-card",
  "selector": "main > section:nth-of-type(2) > div:nth-of-type(1)",
  "role": "summary",
  "box": {
    "x": 280,
    "y": 128,
    "width": 260,
    "height": 132
  },
  "structure": ["label", "primary-value", "trend", "sparkline"],
  "style": {
    "padding": "16px",
    "radius": "8px",
    "border": "1px solid #e5e7eb",
    "shadow": "none"
  }
}
```

### 4. 设计 Token 提取

Token 不应该只是把原始 CSS 值原封不动抄下来，而应该根据频率、视觉重要性和组件使用场景做归纳。

建议提取的 token 类型：

- 颜色：背景、表面、正文、弱化文字、边框、强调色、状态色。
- 字体：字体族、字号、字重、行高。
- 间距：常见 gap、padding、section 节奏。
- 圆角：small、medium、large、pill。
- 阴影：none、subtle、elevated。
- 布局：最大宽度、侧栏宽度、工具栏高度、断点。

示例：

```json
{
  "colors": {
    "background": "#f8fafc",
    "surface": "#ffffff",
    "border": "#e5e7eb",
    "text": "#111827",
    "muted": "#6b7280",
    "accent": "#2563eb"
  },
  "radius": ["4px", "6px", "8px"],
  "fontSizes": ["12px", "14px", "16px", "20px", "24px"],
  "spacing": ["4px", "8px", "12px", "16px", "24px", "32px"]
}
```

### 5. 风格分类

风格学习器不应该只给页面打一个模糊标签，而应该从多个维度描述它。

建议标签维度：

```text
product_type
style_family
layout_pattern
density
visual_energy
color_strategy
typography_style
radius_scale
shadow_strategy
decoration_level
component_language
interaction_language
```

风格画像示例：

```json
{
  "name": "compact-saas-dashboard",
  "useCases": ["admin", "analytics", "developer tool"],
  "density": "high",
  "layout": "sidebar + toolbar + dense workspace",
  "visualEnergy": "low",
  "surfaceStrategy": "flat surfaces with subtle borders",
  "typography": "compact sans-serif with restrained headings",
  "components": ["sidebar", "toolbar", "data-table", "metric-card", "status-pill"],
  "avoid": [
    "oversized hero",
    "purple gradient",
    "heavy shadows",
    "floating glass cards",
    "marketing copy inside product UI"
  ]
}
```

## 生成流程

当用户要生成一个新前端时，生成器不应该从空白提示词开始，而应该先检索相关风格和组件配方。

```text
user prompt
  -> design brief
  -> style retrieval
  -> component retrieval
  -> UI plan
  -> code generation
  -> browser run
  -> evidence capture
  -> critic / ranking
  -> revision
```

生成时应复用风格库里的抽象知识：

- design tokens
- layout grammar
- component recipes
- interaction behavior
- information hierarchy
- do / avoid rules

除非用户拥有版权或明确授权，否则不应直接复制源站代码、品牌资源、私有内容或完整页面结构。

## 模型训练策略

不要一开始就微调一个“大而全”的代码生成模型。更现实的路线是先训练几个专用小模型，再由 Agent 统一编排。

### 阶段一：先不训练

第一阶段先用：

- 规则抽取
- LLM 辅助标注
- JSON 风格库
- 向量检索
- 浏览器验证
- 人工偏好记录

这已经足够支撑第一个可用版本。

### 阶段二：组件分类器

目标：把 DOM 和布局区域分类成组件类型。

输入示例：

```json
{
  "tag": "section",
  "role": "region",
  "text": "...",
  "box": {
    "x": 280,
    "y": 120,
    "width": 320,
    "height": 180
  },
  "style": {
    "display": "flex",
    "padding": "16px",
    "borderRadius": "8px",
    "fontSize": "14px"
  },
  "children": []
}
```

输出示例：

```json
{
  "componentType": "metric-card",
  "confidence": 0.91
}
```

训练数据可以先由规则产生弱标签，再逐步人工修正。

### 阶段三：风格分类器

目标：判断页面的风格维度。

输出示例：

```json
{
  "styleFamily": "compact-saas-dashboard",
  "density": "high",
  "layout": "sidebar-workspace",
  "visualEnergy": "low",
  "radius": "small",
  "decoration": "minimal"
}
```

这个模型可以做成多标签分类，再辅以对 density、spacing、visual energy 的简单回归。

### 阶段四：审美排序模型

这是最关键的训练对象。

不要先训练“绝对美感分数”，而是先做 pairwise preference：

```json
{
  "brief": "Build an AI analytics dashboard",
  "styleTarget": "compact-saas-dashboard",
  "candidateA": "evidence/a.json",
  "candidateB": "evidence/b.json",
  "chosen": "B",
  "reason": "B has better hierarchy and density. A feels like a generic template."
}
```

训练目标：

```text
P(B > A) = sigmoid(score(B) - score(A))
```

排序模型可以用于候选选择，也可以用于驱动自动修正。

### 阶段五：生成模型微调

只有在风格库、实现样本和偏好数据足够多之后，才考虑做 SFT、LoRA 或 DPO。

训练数据格式示例：

```json
{
  "input": {
    "brief": "...",
    "styleProfile": {},
    "componentRecipes": []
  },
  "output": {
    "files": [
      {
        "path": "src/App.tsx",
        "content": "..."
      },
      {
        "path": "src/styles.css",
        "content": "..."
      }
    ]
  }
}
```

训练目标不是复制页面，而是根据 design brief、style profile 和 component recipes 生成符合风格的代码。

## 数据规模建议

粗略起步规模：

```text
100-300 个页面
  - 足够做规则驱动的风格库
  - LLM 辅助标签

500-1000 个页面
  - 初版组件分类器
  - 初版风格分类器

2000+ 组 pairwise preference
  - 可用的审美排序模型

1000+ 组高质量生成实现
  - 可以开始考虑生成模型微调
```

## MVP 范围

第一版建议只提供 4 个命令：

```bash
# 学习一个页面
node scripts/learn-url.mjs --url https://example.com --style compact-saas

# 分析证据
node scripts/analyze-style.mjs --evidence style-library/pages/<hash>/evidence

# 查看已知风格
node scripts/list-styles.mjs

# 基于已学习风格生成界面
node scripts/generate-ui.mjs --prompt "Build a CRM dashboard" --style compact-saas
```

MVP 交付物：

- 资源镜像
- 浏览器运行时证据采集
- 基础组件切分
- token 提取
- 风格画像生成
- 本地风格库
- 基于检索的 UI 生成
- 浏览器验证循环
- 偏好记录

## 成功标准

High Taste 达标时，应该能做到：

- 学习多个同风格家族的页面。
- 从这些页面中提取稳定的 token 和组件模式。
- 给新页面打出有用的风格标签。
- 基于指定风格生成一个新的前端界面。
- 避开常见的低质量 AI UI 模式。
- 通过用户偏好数据持续改善候选选择。

最终衡量标准不是像不像某个源站，而是这个 Agent 能不能产出符合任务语境、具有一致设计系统感的前端结果。
