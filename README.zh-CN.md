# markdown

[English](README.md) | 简体中文

纯 Lin（`[pure]`）、零依赖、零 `unsafe` 的 CommonMark 与 GFM Markdown AST 解析器、防 XSS HTML 渲染器与目录提取库，要求 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`。

## 特性

- **类型化 AST（`Block` 与 `Inline`）**：支持 ATX（`#`..`######`）与 Setext（`===` / `---`）标题（自动生成 GitHub 风格去重锚点 slug）、围栏代码块（任意长度 ≥3 的 `` ``` `` / `~~~`）与缩进代码块、嵌套 `>` 引用块、有序/无序列表、分隔线及丰富行内节点。
- **GitHub Flavored Markdown（GFM）**：对齐管道表格（`| :--- | :---: | ---: |` 与 `\|` 转义）、任务列表（`- [ ]` / `- [x]`）、`~~删除线~~` 及词内下划线保留（`snake_case_ident`）。
- **引用链接与自动链接**：全文档 `[id]: url "title"` 引用定义，支持完整、折叠与简写链接/图片，以及 `<https://...>` 与 `<email@domain>` 自动链接。
- **防 XSS HTML 渲染**：`ToHtml` 与 `RenderHtml` 默认转义原始 HTML（`<`、`>`、`&`、`"`）并拦截危险协议（`javascript:`、`vbscript:`、`data:text/html`、`data:image/svg+xml`），可通过 `RenderOptions`（`headingIds`、`xhtml`、`allowUnsafeUrls`）配置；`EscapeHtmlTo` 流式直写减少中间缓冲分配。
- **目录与纯文本提取**：`ExtractToc`（`level`、`slug`、`title`）与 `ToPlainText`。
- **模块化实现**：零外部依赖、零 `unsafe`、零 FFI，按语义拆分为 `markdown` / `fence_blocks` / `table_blocks` / `block_parser` / `inline_tokens` / `inline_parser` / `html_escape` / `html_render`。

## 安装

```toml
[dependencies]
"lin-community/markdown" = "0.1.7"
```

```bash
lin fetch
```

## 使用示例

```lin
import markdown

pub fun Main() -> I64 {
	let doc = "# Lin Markdown\n\nSupports **CommonMark**, `GFM` tables, and `snake_case_ident`!\n\n- [x] Typed AST\n- [x] XSS-safe HTML\n"
	let blocks = markdown.Parse(doc)

	for entry in markdown.ExtractToc(blocks) {
		Println(entry.level.ToString() + ": " + entry.title + " (#" + entry.slug + ")")
	}

	let html = markdown.RenderHtml(blocks, markdown.RenderOptions{ headingIds: true })
	Println(html)
	0
}
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
