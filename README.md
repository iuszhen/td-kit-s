# td-kit-s

**TDesign 移动端设计规范包 · v0.2**

把页面（截图或代码）变成符合 TDesign 规范的移动端页面。

> 主打方向：**识图出页面**。给一张 PC 后台截图，产出移动端 HTML / Vue。

---

## 这是什么

不是组件库，是**给 AI 读的规范包**。

| 对比 | 组件库 | 这个包 |
|---|---|---|
| 面向 | 开发者手动调用 | AI 自动读取 |
| 包含 | 组件代码 | 设计约束 + 组件清单 + 缺口声明 |
| 作用 | 提供积木 | 告诉 AI「哪些积木能用、怎么用、不能怎么用」 |

核心价值是**约束**：让 AI 不发明设计值、不用库里没有的组件、不糊弄。

---

## 里面有什么

```
td-kit-s/
├── PROMPT.md              入口提示词（先看这个）
├── README.md              本文
├── PAGE-ANALYZER.md       截图/页面 → 移动端的转换规则
├── INTERFACE.md           程序接口约定
├── DEPENDENCIES.md        版本依赖
├── CHANGELOG.md           变更记录
├── 01-rules/RULES.md      12 条硬约束
├── 02-tokens/
│   ├── tokens.css         115 个设计变量
│   └── tokens.json        同一份数据，程序读取用
├── 03-components/
│   ├── components.json    54 个组件 + 变体维度
│   ├── classnames.json    官方 t-* 类名
│   ├── VUE-MAPPING.md     Figma 变体名 → Vue prop
│   ├── ICONS.md           图标用法
│   └── icons/
│       ├── ALL-ICONS.json     2362 个图标索引
│       └── official-paths.json 44 个常用图标的 SVG path
├── 04-patterns/PATTERNS.md  11 种页面模式
├── 05-gaps/GAPS.md         11 类组件缺口
└── 06-contract/prompt-builder.js  拼提示词的实现
```

---

## 数据规模

| 项 | 数量 |
|---|---|
| 设计变量 | 115 |
| 组件 | 54（Button 有 2280 种变体组合） |
| 图标 | 2362（outline 1332 + filled 1030） |
| 页面模式 | 11 |
| 组件缺口 | 11 类 |
| 硬约束 | 12 条 |

---

## 怎么用

### 方式一：丢给 AI 聊天

把整个文件夹上传，配 `PROMPT.md` 里的话。

### 方式二：程序调用

```js
const { buildPrompt } = require('./06-contract/prompt-builder.js');

// 从截图做
const r = buildPrompt({
  kitRoot: __dirname,
  mode: 'image-to-page',
  images: ['data:image/png;base64,...'],
  pageMeta: { title: '付款单列表' },
  output: ['html', 'vue']
});

// 组装多模态请求
const content = [
  { type: 'text', text: r.user },
  ...images.map(url => ({ type: 'image_url', image_url: { url } }))
];
```

详见 `INTERFACE.md`。

---

## 12 条硬约束是什么

违反任何一条，产出即不合格。

| 编号 | 约束 | 防的是 |
|---|---|---|
| R1 | 不许发明设计值 | AI 自己编颜色、字号、间距 |
| R2 | 颜色必须走语义层 | 硬写 `#0052d9` 而不是 `--td-brand-color` |
| R3 | 组件必须用库里的 | 自己用 div 拼一个假的按钮 |
| R4 | 组件变体必须显式声明 | 只写 `t-button`，不写 variant/theme/size |
| R5 | 缺组件 → 标记 + 阻塞 | 悄悄换个差不多的组件糊弄过去 |
| R6 | 禁止糊弄行为 | 「差不多就行」「这次特殊」 |
| R7 | 移动端硬性规格 | 375px 基线、触控区 44px |
| R8 | 中文排版 | 中英文间空格、标点规范 |
| R9 | 产出结构 | 必须交付 html + vue + uirequest |
| R10 | 交付前自检 | 逐条核对 |

完整内容见 `01-rules/RULES.md`。

---

## 识图出页面的关键

AI 看图时最容易犯的三个错：

### 错 1：把 PC 布局缩小

```
PC: 12 列表格
 ❌ 缩小 → 375px 里每列 31px，看不清点不中
 ✅ 重排 → 转成卡片，每张卡放 3-4 个关键字段
```

### 错 2：抓错主体

```
截图：列表页 + 点「新增」弹出的表单
 ❌ 按背景列表设计 → 用户要的是那个表单
 ✅ 按弹窗表单设计 → 整屏表单 + 底部操作栏
```

### 错 3：把全局功能当内容

```
顶栏：下载 / 消息 / 待办 / AI助手
 ❌ 设计出一个「下载记录」页面
 ✅ 这些是系统框架，不属于当前页面
```

`PAGE-ANALYZER.md` 里第一节就是「看图先做什么」，专门防这三个错。

---

## 缺组件怎么办

**不要自己造。** 在产出的 `uirequest` 里标记：

```
- DateRangePicker | 付款单列表的日期筛选 | 现有 DatePicker 只能选单日
```

这份清单会汇总成设计需求，推动组件库补全。

---

## 版本

当前 `v0.2`。变更见 `CHANGELOG.md`。

0.2 相对 0.1 的主要变化：**去掉浏览器插件，聚焦规范包本身；新增识图模式**。
