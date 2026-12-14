# INTERFACE — kit 对外接口约定

**这份文件定义「外部程序怎么用 kit」。**

CLI 工具、WorkBuddy、任何自动化流程，全部按这个约定读 kit。这样你改 kit，所有调用方同时生效。

---

## 核心原则

> **调用方不许自己写设计逻辑。**
>
> 颜色、组件、规则、模式，全部从 kit 读。调用方只负责「取数据 → 拼 prompt → 调 AI → 存结果」。

违反这条，就会出现「改了 kit 但下游没变」的问题。

---

## 一、kit 的文件契约

调用方需要读这些文件（路径相对于 kit 根目录）：

| 文件 | 必读 | 用途 |
|---|---|---|
| `01-rules/RULES.md` | ✅ | 拼进 system prompt，定义硬约束 |
| `02-tokens/tokens.json` | ✅ | 颜色字号圆角，拼进 prompt |
| `03-components/classnames.json` | ✅ | 官方类名（`allClasses` 数组） |
| `03-components/components.json` | ✅ | 组件变体维度 |
| `05-gaps/GAPS.md` | ✅ | 缺口清单，让 AI 知道什么不该做 |
| `04-patterns/PATTERNS.md` | 建议 | 页面模式组合 |
| `06-contract/PAGE-ANALYZER.md` | ✅ | 页面重组规则（含识图要点） |
| `03-components/icons/official-paths.json` | 按需 | 图标 SVG path |

---

## 二、统一入口：prompt-builder

**不要自己手拼 prompt。** 用 `06-contract/prompt-builder.js`。

### Node 环境（CLI / WorkBuddy）

```js
const { buildPrompt } = require('./06-contract/prompt-builder.js');

const result = buildPrompt({
  kitRoot: __dirname,
  mode: 'image-to-page',       // 'blank' | 'image-to-page' | 'pc-to-mobile'
  images: [dataUrl1, dataUrl2], // 截图（base64 data URL 或公网 URL）
  pageMeta: { title: '付款单管理' },
  requirement: '做一个移动端付款单列表',  // 可选
  output: ['html', 'vue']       // 产出类型
});

// result.system   → 系统提示词（含 RULES.md 全文）
// result.user     → 用户提示词（含图片占位 + tokens + 类名 + 需求）
// result.meta     → 元信息（用了哪些文件、token 数、类名数）
```

`result.user` 里图片是占位符，调用方需要按 OpenAI 多模态格式自己组装：

```js
const content = [
  { type: 'text', text: result.user },
  ...images.map(url => ({ type: 'image_url', image_url: { url } }))
];
```

### 三个模式

| 模式 | 输入 | 适用 |
|---|---|---|
| `blank` | 只有需求文字 | 从零做一个页面 |
| **`image-to-page`** | **截图 + 可选需求** | **主打方向：看设计稿/PC页截图出移动端** |
| `pc-to-mobile` | 页面 HTML + 可选截图 | 有 DOM 数据时，比纯识图更准 |

---

## 三、kit 数据对象的形状

```js
// buildKit() 的返回
{
  rules: { text, chars },
  tokens: { css, json, flat },      // flat 是扁平化的变量表
  classnames: { allClasses: [] },
  components: { sets: {} },
  gaps: { text, chars },
  patterns: { text, chars },
  analyzer: { text, chars },
  icons: { names: [], paths: {} }
}
```

---

## 四、产出契约

AI 必须返回三个代码块：

| 标记 | 内容 | 用途 |
|---|---|---|
| ` ```html ` | 完整可运行的 HTML | 预览 |
| ` ```vue ` | Vue 3 SFC | 落地 |
| ` ```uirequest ` | 缺失组件清单 | 反馈给设计 |

`uirequest` 格式：

```
- 组件名 | 用在哪 | 为什么现有组件不行
```

没有任何缺口时写 `无`。

---

## 五、校验

`analyzeResult()` 会检查产出是否合格：

```js
const check = analyzeResult(result.raw);
// check.html / check.vue / check.uirequest
// check.issues  → 违规项（发明色值、用了非库组件等）
```

---

## 六、版本兼容

kit 版本在 `PROMPT.md` 头部声明。调用方应：
- 读取版本，低于要求就提示升级
- 不要假设文件路径不变（新增文件是常态，删改会写 CHANGELOG）

---

## 七、调用方清单

| 调用方 | 模式 | 说明 |
|---|---|---|
| WorkBuddy | 全部 | 直接读本地 kit 目录 |
| 自建 CLI | 全部 | 同上 |
| 其他自动化 | 全部 | 按本文约定 |
