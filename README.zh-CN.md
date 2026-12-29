# markdown

[English](README.md) | 简体中文

纯 Lin（`[pure]`）、零依赖的 CommonMark 与 GFM Markdown AST 解析器、防 XSS HTML 渲染器与目录提取库，要求 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`。

## 特性

- **类型化 AST（`Block` 与 `Inline`）**：支持 ATX（`#`..`######`）与 Setext（`===` / `---`）标题（自动生成 GitHub 风格去重锚点 slug）、围栏代码块（任意长度 ≥3 的 `` ``` `` / `~~~`）与缩进代码块、嵌套 `>` 引用块、有序/无序列表、分隔线及丰富行内节点。
- **GitHub Flavored Markdown（GFM）**：对齐管道表格（`| :--- | :---: | ---: |` 与 `\|` 转义）、任务列表（`- [ ]` / `- [x]`）、`~~删除线~~` 及词内下划线保留（`snake_case_ident`）。
- **引用链接与自动链接**：全文档 `[id]: url "title"` 引用定义，支持完整、折叠与简写链接/图片，以及 `<https://...>` 与 `<email@domain>` 自动链接。
- **防 XSS HTML 渲染与零分配 `*Into` API**：`ToHtml`、`RenderHtml`、`RenderInto`、`ToHtmlInto`、`ToHtmlWithInto` 与 `EscapeHtmlInto` 通过 `core.simd.U8x16` 批量拷贝并转义原始 HTML（`<`、`>`、`&`、`"`）至单一预分配 `List[U8]` 缓冲，默认拦截危险协议（`javascript:`、`vbscript:`、`data:text/html`、`data:image/svg+xml`），支持 `RenderOptions`（`headingIds`、`xhtml`、`allowUnsafeUrls`）。
- **线性时间强调解析与深度防护**：采用 CommonMark `openersBottom` 算法消除病态未闭合 `*`/`_`/`~~` 的 O(N²) 回溯退化，并对引用块、列表与行内嵌套设置深度上限（`64`）。
- **目录与纯文本提取**：`ExtractToc`（`level`、`slug`、`title`）与 `ToPlainText`。
- **模块化实现**：零外部依赖、零 FFI（所有非测试 `unsafe` 均附带 `// SAFETY:` 证明），按语义拆分为 `markdown` / `simd_scan` / `fence_blocks` / `table_blocks` / `block_parser` / `inline_tokens` / `inline_parser` / `html_escape` / `html_render`。

## 安装

```toml
[dependencies]
"lin-community/markdown" = "0.1.8"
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

## 性能基准（Performance Benchmarks）

使用官方 `Lin 0.22.0-rc.1`（`--opt speed`）在 Apple M6（`aarch64-macos`）实测：

```bash
lin bench --opt speed . --samples 5 --time 200ms
```

| 基准 | `0.1.7` 基线 | `0.1.8` SIMD + `@NoGC` | 加速比 | allocs/op |
|---|---:|---:|---:|---:|
| `BenchMarkdownToHtml` | 307.5 µs (12.4 MB/s, 1,576 allocs) | **176.2 µs (21.6 MB/s)** | **1.75×** | **786** |
| `BenchMarkdownInlineHeavy` | 322.8 µs (15.1 MB/s, 1,492 allocs) | **168.5 µs (28.9 MB/s)** | **1.92×** | **351** |
| `BenchMarkdownNestedBrackets18` | 14.9 µs (5.8 MB/s, 83 allocs) | **10.0 µs (8.7 MB/s)** | **1.49×** | **43** |

1.1 MiB 真实 Markdown 文档（`lin/docs/spec.md` 重复至 1,103,168 字节、14,208 行）对比（Apple M6，`Lin 0.22.0-rc.1 --opt speed` vs `Python 3.15.2`）：

| 1.1 MiB `spec.md` 负载 | Lin `0.1.7` | Lin `0.1.8` | Python `3.15` |
|---|---:|---:|---:|
| 完整 Markdown -> HTML（`ToHtmlInto`） | 57.61 ms (18.2 MB/s) | **31.30 ms (33.6 MB/s, 1.84×)** | 158.91 ms (6.6 MB/s, `markdown-it-py`) |
| AST 解析（`Parse`） | 55.89 ms (18.8 MB/s) | **26.62 ms (39.5 MB/s, 2.10×)** | — |
| SIMD HTML 转义（`EscapeHtmlInto`） | — | **0.34 ms (3,088 MB/s)** | 0.83 ms (1,274 MB/s, C `html.escape`) |

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
