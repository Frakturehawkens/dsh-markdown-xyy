# 统一变量契约（Unified Variable Contract）

> 盘点对象：四个内置主题（`plugin/assets/themes/*.css`，同一契约 100% 对齐、仅配色不同，`strawberry-mocha` 为参考实现）+ 面板样式（`plugin/assets/panel.css`，仅消费、不定义）。v1.17.0 起独立参考资产 `plugin/assets/template.css` 已删除，参考职责由内置主题承担。
> 结论一句话：**DSH 平台 token 使用双级契约：14 个必需的 `inspectTokens` 包含于 68 个 `themeTokens`（当前完整 P0/P1 调色板）；L1 身份色核心契约（15 个）、L1 扩展、L2 排版/形状常量与 L3 旋钮仍沿用现有分层，四个内置主题均全量提供。**
> 主题文件的元素级消费方式见 `docs/themes.md`，整体架构见 `docs/architecture.md`。

---

## 一、变量分层总览（5 层）

| 层 | 内容 | 单值 / 浅深成对 | 是否全主题统一 | 现状 |
|---|---|---|---|---|
| **DSH 平台 token** | `inspectTokens` 14 个必需 token，含于 `themeTokens` 68 个（67 `--dsw-alias-*`/`--dsw-specific-*` + `--dsw-menu-surface-fill`） | ✅ 成对（body / body[data-ds-dark-theme]） | ✅ 四个内置主题全量定义且与 `package.json` 同步 | 已统一 |
| **L1 身份色 · 核心** | accent 系 5 + link/highlight 系 4 + quote/code/table 系 5 + `--mdvr-mm` = **15 个**（v2.2.0 起字体不再属契约，见 §2.1） | ✅ 色彩成对；mm 单值 | ✅ 四个内置主题全定义（插件私有核心强制集） | 已统一 |
| **L1 身份色 · 扩展** | 标题梯度 h1~h6（6）、文本排印 strong/italic/bold-italic/subsup/del（5）、列表 bullet-l1/2/3 + checkbox-checked（4）、派生色 accent-rgb + inline-code×2 + selection×2 + check-mark + shadow×3（9，拆浅深两档或单值） | 色彩成对；check-mark 单值 | ❌ 仅四个内置主题定义（可选扩展；历史 template.css 亦不定义） | 已统一 |
| **L1 语法高亮** | `--hl-keyword/string/number/property/function/comment`（6） | ✅ 成对 | ❌ 仅四个内置主题定义 | 已统一 |
| **L2 排版/形状常量** | 行高/段距/字号/圆角/边框/内距/滚动条/焦点（38 个，`--mdvr-*` 单值；阴影 3 项拆浅深两档移入 ① ②） | ❌ 单值（`:root` 一次） | ❌ 仅四个内置主题定义 | 已统一 |
| **L3 功能旋钮** | `--mdvr-mm`（间距倍率） | ❌ 单值 | ⚠️ 四个内置主题均定义但 **0 处消费**（休眠旋钮） | 待激活 |

> v2.3.0 契约：四个内置主题的 68 个 DSH 颜色 token 在浅色与深色块中同名、同集；`--shiki-foreground/background` 另在两档显式映射。旧的 v2.2.0 变量总数为历史记录，不代表当前调色板。

---

## 二、DSH 平台 token（14 inspect / 68 theme，浅深成对）——四个内置主题统一

下表仅列出 14 个 `inspectTokens`；完整 68 个 `themeTokens` 名单以 `package.json` 的 `dshCompatibility.themeTokens` 为准，并包含这 14 个 token。

| 变量 | 语义 |
|---|---|
| `--dsw-alias-bg-base` / `bg-layer-1` / `bg-layer-2` / `bg-overlay` | 应用底色 / 抬升面 / 嵌套面 / 浮层面板 |
| `--dsw-alias-border-l1` / `border-l2` | 主边框 / 次边框 |
| `--dsw-alias-brand-primary` | 品牌主色 |
| `--dsw-alias-label-primary` / `label-secondary` | 主文字 / 次文字 |
| `--dsw-alias-state-error-primary` / `state-idle-primary` / `success-primary` / `warn-primary` | 错误 / 非激活 / 成功 / 警告语义色（v2.1.0 起 DSH 新增 idle） |
| `--dsw-specific-sidebar-fill` | 侧栏底 |

14 个 `inspectTokens` 与 DSH `BUILTIN_INSPECT_TOKENS` 精确一致，必须全部保留；`themeTokens` 则是主题有意识重写的完整调色板。四个内置主题当前各为 **68 个**，其中包含这 14 个旧 token 和新增的 54 个：67 个 `--dsw-alias-*`/`--dsw-specific-*` 加独立的 `--dsw-menu-surface-fill`。DSH 0.3.0-rc.4 的色板全集为 **164** 个已声明色 token（163 个 alias/specific + `menu-surface-fill`），且 `inspectTokens ⊆ themeTokens ⊆ DSH 色板全集`。逐值来源为第二会话研究 `research/dsh-0.3-tokens.md` §5.2（研究文件在仓库外）。

新增组包括：`bg-layer-3` / `bg-module-platform` / `card-fill*`、`specific-bubble*`、`label-tertiary` / `caption` / `foreground` / `inverted`、`link`、`border-l3/l4/selected`、`interactive-bg-*`、`button-*`、`state-*`、`markdown-*`、`tooltip-*` 与 `scrollbar-*` 等（以上为四个内置主题的当前 P0/P1 调色板）。

- **两级契约，而不是“只能 14 个”**：`inspectTokens` 精确等于 DSH 的 `BUILTIN_INSPECT_TOKENS`（14 个），并是 `themeTokens` 的子集；`themeTokens` 是四个内置主题实际声明的 68 个色 token。**禁止声明 `--dsw-static-*`**。用户主题可按需选择 DSH 颜色 token，但同样禁止 static token。
- **当前基线**：DSH **0.3.0-rc.4**。`package.json` 的 `dshCompatibility.inspectTokens/themeTokens` 与发布门禁第 11.1/11.1b/11.3 项同步校验四个内置主题：主题声明必须等于 `themeTokens`、两档齐全、无 static、14 个 inspect 必须被包含、`themeTokens` 必须属于 164 token 的 DSH 色板全集，且声明的 inspect 数组必须与运行时数组完全一致。增删或重命名内置主题 token 时，要同时修改主题 CSS、`package.json` 和门禁契约，不能只改一处。
- 深色档挂载依赖产品属性 `body[data-ds-dark-theme]`（同一门禁的第 11.5 项核对产品是否仍按该属性切档），**不要**改用 `prefers-color-scheme` 写主题。
- v2.3.0 已按研究 §5.3 修正品牌色、状态色、`border-l2`、`--mdvr-link` 及 `label-primary-foreground` 的对比度；不要沿用早期 v2.x 的 AA 数值作为当前基线。

### 2.1 产品 token 覆盖清单（主题写入产品的**全部**变量）——当前 v2.3.0 契约
四套内置主题对产品的写入面就下面这些组，除此之外不碰任何产品变量（门禁逐项防护）。**字体（v2.2.0 起）不在写入面内**——主题不定义、不覆盖任何字体，全部交还产品与用户的字体设置（见下方说明）；**对话流间距（v2.2.1 起）也不在写入面内**——产品自带自洽的间距模型，主题整体让位（见下方说明）：

| 组 | 变量 | 写在哪 | 门禁 |
|---|---|---|---|
| 内置主题 DSH 平台 token（14 inspect / 68 theme） | 67 `--dsw-alias-*`/`--dsw-specific-*` + `--dsw-menu-surface-fill`（含 14 inspect） | `body{}` / `body[data-ds-dark-theme]{}` | 11.1 / 11.1b / 11.3 |
| 语法高亮（9） | `--shiki-token-*` | `body{}` / `body[data-ds-dark-theme]{}` | 12.2 |
| Shiki 基色（2，非 `themeTokens`） | `--shiki-foreground` / `--shiki-background` | 内置主题同两档，显式映射到 alias | 内置主题约定（门禁 12.2 仅覆盖 9 个 `--shiki-token-*`） |

> **字体沿用产品设置（v2.2.0 起）**：主题不定义、不覆盖任何字体，也不声明 `--mdvr-sans` / `--mdvr-mono` / `--mdvr-math-font` 或产品字体 token；代码块、行内代码、表格、上下标与数学公式均跟随产品字体栈和用户在「设置 → 外观」中选择的字体。门禁 12.4 禁止引入 `font-family:`、字体变量或产品字体 token 声明。

> **对话流间距为什么不能用 `gap`（历史说明）**：早期产品列没有 `gap`，间距由兄弟元素的 `margin-top` 实现，flex `gap` 会与外边距叠加。v2.2.1 已整体删除该覆盖。
>   ⚠️ **间距旋钮的档位模型一直在动，v2.2.1 起主题不再覆盖**：早期 DSH 0.2.x 版本曾使用五档模型；当前内置主题不声明 `--dsh-chat-flow-gap`，也不引用已删除的 `data-turn-process-answer`。门禁 12.3 保留为**反向契约**。
> **文件引用与 Markdown scope（DSH 0.3）**：编译后的 CSS Modules 类名采用 `<hash>_<local>`，例如 `GRA1Wq_fileMention` / `GRA1Wq_markdown`。主题保留子串匹配 `[class*="fileMention"]`，Markdown 容器使用 `:is([class$="_markdown"], [class*="_markdown "])`；不要把旧的 `_markdown_<hash>` 或 `[class*="_markdown_"]` 当作当前稳定锚点。

> **ReadBlock / DiffBlock（DSH 0.3）**：这两个视图现在渲染 `div/span` 及 CSS Module `*_line` / `*_content` 类，不再依赖 `pre/code`。主题应针对 `[data-read]` / `[data-diff]` 的行与内容设置 `white-space: pre !important`；DiffBlock 在 `data-code-wrap="true"` 时需恢复 `grid-template-columns: minmax(max-content, 1fr)`。`--dsl-code-block-line-white-space: pre` 仅保留给 `.md-code-block` 的行号（lineNumbers）场景。

> **CodeBanner / CodeToolbar**：实际聊天的语言标签在 `CodeToolbar` 的 `span` 中；fallback `CodeBanner` 的语言在 `div[class$="_infostring"]` / `div[class*="_infostring "]` 中。两类结构都需要显式选择器。

---

## 三、L1 身份色 · 核心契约（15 个）——全主题统一

> 四个内置主题的完整契约 = **68 个 DSH theme token（其中 14 个为 inspect token）+ 15 个 L1 核心变量**；其中「面板最低兼容」只需 6 个 `--mdvr-*`（见 §八）。下表 15 个 = 14 身份色 + 1 旋钮（字体已于 v2.2.0 移出契约）。

| 组 | 变量 | 消费方 |
|---|---|---|
| accent 系 5 | `accent` / `accent-text` / `accent-soft` / `accent-faint` / `accent-fainter` | panel.css（accent×11、accent-faint×6、accent-text×2、accent-fainter×1，均带回退）；主题 ③ 元素段 |
| link 系 2 | `link` / `link-hover` | panel.css（link×1，带回退）；主题 ③ 元素段 |
| highlight 系 2 | `highlight` / `highlight-soft` | `highlight`：panel.css（编辑器高亮层 `hl-str/hl-col/hl-num`×3，带回退）；⚠️ `highlight-soft` **暂无任何 `var()` 消费者**（四套主题均定义，属预留；v2.0.2 核实） |
| quote 系 2 | `quote-border` / `quote-bg` | 主题 ③ 元素段 |
| code/table 系 3 | `code-border` / `table-head-bg` / `table-head-text` | 主题 ③ 元素段 |
| 旋钮 1 | `mm` | ⚠️ 暂无消费（休眠旋钮，见 §七） |

```css
/* 核心契约的最小定义（色彩浅深成对在 body / body[data-ds-dark-theme]）；mm 单值在 :root；v2.2.0 起无字体变量 */
--mdvr-mm: 2;
--mdvr-link: …;  --mdvr-link-hover: …;
--mdvr-highlight: …;  --mdvr-highlight-soft: …;
--mdvr-accent: …;  --mdvr-accent-text: …;  --mdvr-accent-soft: …;
--mdvr-accent-faint: …;  --mdvr-accent-fainter: …;
--mdvr-quote-border: …;  --mdvr-quote-bg: …;
--mdvr-code-border: …;  --mdvr-table-head-bg: …;  --mdvr-table-head-text: …;
```

---

## 四、L1 身份色 · 扩展（四个内置主题全量定义，可选）

### 4.1 标题梯度（6，浅深成对）——区分 H1~H6 个性色

`--mdvr-h1` ～ `--mdvr-h6`：浅档 `#BE185D` / `#9D174D` / `#6D28D9` / `#B45309` / `#047857` / `#6B5E65`；深档 `#FB7185` / `#F472B6` / `#CBA6F7` / `#FAB387` / `#94E2D5` / `#9399B2`。

### 4.2 文本排印（5，浅深成对）

`--mdvr-strong`（粗体）/ `--mdvr-italic`（斜体）/ `--mdvr-bold-italic`（粗斜体）/ `--mdvr-subsup`（上下标与公式符号）/ `--mdvr-del`（删除线）。

### 4.3 列表与复选框（4，浅深成对）

`--mdvr-bullet-l1/l2/l3`（1/2/3 级符号色，**同步 h1/h3/h5**）、`--mdvr-checkbox-checked`（勾选色，同步 accent）。

### 4.4 派生/杂项（9；色彩成对写 ① ② 两档，check-mark 留 `:root` 单值）

| 变量 | 浅 | 深 | 说明 |
|---|---|---|---|
| `--mdvr-accent-rgb` | 217, 59, 104 | 251, 113, 133 | 真成对，rgba() 光晕派生用 |
| `--mdvr-inline-code-bg` | #F4E8EE | #14121E | 行内代码底（浅=燕麦粉底、深=墨夜紫签名） |
| `--mdvr-inline-code-text` | #9F1239 | #F472B6 | 行内代码字（浅=深草莓字配浅底） |
| `--mdvr-selection-bg` | rgba(203,166,247,.35) | 同 bg | 选区底（半透明丁香紫） |
| `--mdvr-selection-text` | #6D28D9 | #F5E0DC | 选区字（浅=深丁香紫 AA≈4.6:1） |
| `--mdvr-check-mark` | #FFFFFF 单值 | 同 | 复选框对勾（两档成立，留 `:root` 单值） |
| `--mdvr-shadow-code-inline` | 0 1px 2px rgba(203,166,247,.35) | 0 1px 2px rgba(0,0,0,.45) | 行内代码阴影（浅=紫 tint / 深=黑 0.45） |
| `--mdvr-shadow-kbd` | 0 2px 4px rgba(203,166,247,.3) | 0 2px 4px rgba(0,0,0,.45) | kbd 阴影 |
| `--mdvr-shadow-img-drop` | 0 8px 20px rgba(203,166,247,.25) | 0 8px 20px rgba(0,0,0,.45) | 图片投影（深档加深） |

> inline-code / selection / shadow 三类光影变量以成对声明形式拆入 ① ② 两档（浅档观感/对比度要求与深档不同），变量名不变、消费方零改动。

---

## 五、L1 语法高亮 `--hl-*`（6 个，浅深成对）——内置主题全量定义

`keyword` / `string` / `number` / `property` / `function` / `comment`。

**DSH 的实际机制（DSH 0.3）**：DSH 使用 **Shiki 的 css-variables 主题**，代码着色通过内联 style 与 `var(--shiki-token-keyword)` 等变量落地，不使用 Prism / Highlight.js 的 `.token` / `.hljs-*` 选择器。9 个 `--shiki-token-*` 在主题的浅色与深色块中分别声明；`background` / `foreground` 由主题显式映射（见下文）。

所以主题的消费路径是**变量映射**，不是选择器：

```css
/* 浅/深两档各写一份；token 映射引用上面的 --hl-*，保持调色单一真源 */
--shiki-token-keyword: var(--hl-keyword);
--shiki-token-string: var(--hl-string);
--shiki-token-string-expression: var(--hl-string);
--shiki-token-constant: var(--hl-number);
--shiki-token-function: var(--hl-function);
--shiki-token-comment: var(--hl-comment);
--shiki-token-parameter: var(--hl-property);
--shiki-token-punctuation: var(--dsw-alias-label-secondary);
--shiki-token-link: var(--mdvr-link);
```

`--shiki-background` / `--shiki-foreground` **在四个内置主题的两个主题块中显式声明**，分别映射到 `var(--dsw-alias-markdown-code-block)` / `var(--dsw-alias-label-primary)`。它们不属于 68 个 `themeTokens`；同时保留 9 个 `--shiki-token-*` 映射，并修正相关 `--hl-*` 对比度。

```css
--shiki-foreground: var(--dsw-alias-label-primary);
--shiki-background: var(--dsw-alias-markdown-code-block);
```

> ⚠️ **`.token.*` / `.hljs-*` 选择器在 DSH 永不命中**（v1.10.0–v2.0.2 的整段规则均为死代码，v2.0.2 已删除）；门禁第 12.1 项禁止其回归。
> ⚠️ **已知取舍**：Shiki 的 token 没有 per-token 选择器、只有颜色可经变量控制，故旧规则里的「关键字加粗」无法保留；注释斜体由产品的 Shiki `fontStyle` 设置提供。
> ⚠️ 易混：panel.css 编辑器高亮层的 `.hl-com/.hl-str/.hl-num` 等是**类名**（消费 `--mdvr-highlight` / `--mdvr-accent` 等契约变量带回退），与 `--hl-*` 变量完全无关。

---

## 六、L2 排版/形状常量（38 个，`:root` 单值）——内置主题全量定义

> `:root` 单值区共声明 **40 个变量**（v2.2.0 起；此前 43，差额 3 = 已删的字体栈）：其中纯 L2 排版/形状常量 38 个；其余 2 个为 L3 旋钮 `--mdvr-mm`、两档同值纯色 `check-mark`。阴影 3 项（code-inline/kbd/img-drop）因深浅取值不同已拆入 ① ② 两档（见 §4.4），不再属于 `:root` 单值。

| 子组 | 变量（默认值） |
|---|---|
| 文本节奏 9 | `lineheight-body` 1.6 / `lineheight-list` 1.65 / `lineheight-heading` 1.25 / `lineheight-code` 1.45 / `para-gap` 0.45em / `para-letterspacing` 0.01em / `heading-gap-top` 1.7em / `heading-gap-bottom` 0.55em / `heading-letterspacing` -0.01em |
| 标题字号 6 | `h1-size` 1.9em / `h2-size` 1.45em / `h3-size` 1.25em / `h4-size` 1.1em / `h5-size` 1.0em / `h6-size` 0.88em |
| 列表 5 | `list-gap` 0.8em / `li-gap` 0.35em / `mark-font-size` 0.95em / `list-pad` 1.6em / `list-pad-nested` 1.2em |
| 圆角 4 | `radius-card` 8px / `radius-chip` 4.5px / `radius-table` 10px / `radius-check` 4px |
| 边框/内距/字号 10 | `border-code` 1px / `ribbon-code` 3.5px / `border-quote` 4px / `gap-block` 0.8em / `pad-pre` 8px 12px / `pad-code-inline` 0.15em 0.38em / `pad-cell` 0.68em 1em / `pad-quote` 0.6em 1.1em / `code-size` 0.85em / `table-size` 0.9em |
| 滚动条/焦点/上下标 4 | `scrollbar-size` 6px / `focus-width` 2px / `focus-offset` 3px / `supsub-size` 0.76em |

> 设计意图：L2 全部进 `:root` 单值，供 `calc(var(--mdvr-mm) * …)` 之类派生；用户只调 L3 旋钮即可整体调密度/圆角（当前 mm 尚未被引用，属「休眠旋钮」）。

---

## 七、L3 功能旋钮（字体已交还产品）

| 变量 | 值 | 状态 |
|---|---|---|
| `--mdvr-mm` | 2 | 四个内置主题均定义，**0 消费**——已规划为全局间距倍率（如 `margin: calc(0.45em * var(--mdvr-mm))`），待激活 |

> **字体栈 v2.2.0 已删除**：`--mdvr-sans` / `--mdvr-mono` / `--mdvr-math-font` 不再存在于任何主题。正文/代码/数学字体全部由产品提供（`--dsw-font-family` / `--ds-font-family-code` 派生），用户在设置→外观里选的字体直接生效；面板的等宽处改为消费 `var(--ds-font-family-code, ui-monospace, Menlo, Consolas, monospace)`。

---

## 八、panel.css 消费面（跨主题最低兼容契约）

- **消费的 `--mdvr-*`（6 个，全部带默认回退，铁律）**：`accent`（11 处，回退 `#5856d6`）、`accent-faint`（6，回退 `#b4b3ed`）、`accent-fainter`（1，回退 `#cdccf3`）、`accent-text`（2，回退 `#3a3a4e`）、`highlight`（3，回退 `#b3541e`）、`link`（1，回退 `#005ae0`）。等宽处（badge / tag / 编辑器）消费产品的 `--ds-font-family-code`（带回退，v2.2.0）。
- **消费的 `--dsw-alias-*`**：`bg-layer-1/2`、`border-l1`、`label-primary/secondary`、`state-error-primary`。
- **推论**：① 面板最低兼容 = 6 个 `--mdvr-*`——主题只要定义这 6 个，插件面板就自带该主题配色；② DSH theme token 与 L1 核心契约全量提供时，从配色到排版与面板全链路统一。`strawberry-mocha` 浅档 accent=`#D93B68`、深档=`#FB7185`，面板自动换粉——panel 无需任何改动。

---

## 九、「能否统一」的判断规则（盘点方法论，供后续主题复用）

1. **DSH 双级名单**：14 个 inspect token 必须保留并包含于 68 个 theme token 中；68 个 theme token 在四个内置主题中必须浅深成对、同集，并与 `package.json` 同步。
2. **核心 15 个 = 统一变量**：accent/highlight/link/quote/code/table 系 + mm——同名同义同消费方，任何主题缺一个都会造成面板/元素回退不一致。
3. **扩展变量不强制统一**：`--mdvr-h1..h6`、`--hl-*`、L2 常量只属于「带 ③ 元素段的全量主题」；纯色主题可完全不定义（四个内置主题均带全量 ③ 段，因此实际全量提供）。
4. **同值不重排档**：两档同值的纯色派生色（如 check-mark）放 `:root` 单值即可；一旦某档需要不同值（inline-code/selection/shadow 即此类：浅档观感/对比度要求迫使拆档）→ 移入 body 两档定义，变量名不变、引用零改动。
5. **命名冲突检查**：全仓 grep `--mdvr-*` / `--hl-*` / `--dsw-alias-*` 应无同名不同义；四个内置主题之间未发现同名不同值。

---

## 十、维护引用（改变量名/值要动的地方）

- 改核心 15 个变量之一：`panel.css` 回退值 → 四个内置主题（参考实现 `strawberry-mocha`）→ 主题 ③ 元素段。
- 改内置主题专属变量：仅 `plugin/assets/themes/*.css` + 本文档 §四~§六。
- 增删/重命名 DSH 颜色 token：必须同步修改四个内置主题、`package.json` 的 `dshCompatibility.themeTokens` / `inspectTokens` 和发布门禁；禁止引入 `--dsw-static-*`。
- 版本台账：`manifest/versions.json` 按版本登记契约演变；新增主题需过 `scripts/check-release.js` 门禁（CSS 结构 + 浅深双档挂载 + panel fallback）。

### 与代码核对后的出入说明（以代码为准）

1. **L2 数量**：早期文档称「43 个 L2 常量」；按代码核对，`:root` 单值区共 40 个**声明**（v2.2.0 前 43，差额为已删的字体栈），其中纯 L2 排版/形状常量实为 **38 个**（其余为 L3 旋钮 mm、两档同值 check-mark），阴影 3 项已拆入浅深两档。本文按代码口径。
2. **浅档语义色（历史说明）**：早期 v2.x 文档记录的 AA 参考值与 `strawberry-mocha` 原值已被 v2.3.0 的 DSH 0.3 对比度修正取代。当前应以四个 CSS 文件和研究 §5.3 为准，不再把旧 hex 当作当前基线。
3. **变量总数（历史）**：v2.2.0 的「107 个同名变量名 / 175 条声明」是旧基线记录。v2.3.0 的 DSH 颜色 token 已扩为每档 68 个，并新增两档 Shiki 基色声明；L1/L2/L3 的插件私有变量结构不变。

> 关联文档：`docs/themes.md`（能力边界 / 主题文件格式 / 新增主题步骤）、`docs/architecture.md`（整体架构与职责边界）。
