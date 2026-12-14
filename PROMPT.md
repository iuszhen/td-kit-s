# 入口提示词

把下面这段话 + `td-kit-s` 文件夹一起交给 AI。

> **v0.2 主打方向：识图出页面。** 截图 → 移动端页面。

---

## 复制这段

```
请先读完 td-kit-s 文件夹，然后按里面的规范帮我做页面。

必读文件（顺序不能变）：
1. td-kit-s/README.md
2. td-kit-s/01-rules/RULES.md
3. td-kit-s/02-tokens/tokens.json
4. td-kit-s/03-components/components.json
5. td-kit-s/03-components/classnames.json
6. td-kit-s/05-gaps/GAPS.md

从截图做页面时额外必读：
- td-kit-s/PAGE-ANALYZER.md

写 Vue 代码时额外必读：
- td-kit-s/03-components/VUE-MAPPING.md
  （Figma 变体名和 Vue prop 是两套，照着 Figma 写会错）

写 HTML 时必查：
- td-kit-s/03-components/classnames.json 的 allClasses
  （官方 t-* 类名，组件必须用这些，不许自己起名）

用到图标时必查：
- td-kit-s/03-components/icons/ALL-ICONS.json（按名字找）
- td-kit-s/03-components/icons/official-paths.json（拿 SVG path）
  找不到就在 UI-REQUEST 里标记，不许用 emoji 或自己画
```

---

## 传图时怎么说

```
这是 [页面名称] 的截图，帮我做成移动端页面（375px）。

要求：
1. 按 td-kit-s 的规范做
2. 截图里的文字原样使用，特别是字段名
3. 顶栏的下载/消息/待办不属于页面内容，不要做成主体
4. 做完在结尾说明你判断这是什么类型的页面、依据是什么
```

---

## 怎么判断 AI 做对了

| 检查项 | 合格标准 |
|---|---|
| 字段完整 | 截图里有几个字段，页面里就有几个 |
| 文字一致 | 字段名一字不差，没有改写 |
| 颜色合法 | 只用 tokens.css 里的变量 |
| 组件合法 | 只用 components.json 里的组件 |
| 没有编造 | 缺组件时标记在 UI-REQUEST，不是自己造 |
