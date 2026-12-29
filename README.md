# markdown

English | [简体中文](README.zh-CN.md)

Pure-Lin CommonMark and GFM Markdown AST parser, safe HTML renderer, and heading/TOC extractor for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **Typed AST (`Block` & `Inline`)**: ATX (`#`..`######`) and Setext (`===` / `---`) headings with automatic GitHub-style deduplicated anchor slugs, fenced code blocks (`` ``` `` / `~~~` of arbitrary length $\ge 3$) and indented code blocks, nested `>` blockquotes, ordered & unordered lists, thematic breaks, and rich inline nodes.
- **GitHub Flavored Markdown (GFM)**: aligned pipe tables (`| :--- | :---: | ---: |` with `\|` cell escaping), task list items (`- [ ]` / `- [x]`), `~~strikethrough~~`, and intraword underscore preservation (`snake_case_ident`).
- **Reference Links & Autolinks**: document-wide `[id]: url "title"` link reference definitions resolved across full `[text][id]`, collapsed `[text][]`, and shortcut `[id]` links and images, plus `<https://...>` and `<email@domain>` autolinks.
- **XSS-Safe HTML Rendering & Zero-Alloc `*Into` APIs**: `ToHtml`, `RenderHtml`, `RenderInto`, `ToHtmlInto`, `ToHtmlWithInto`, and `EscapeHtmlInto` escape raw HTML (`<`, `>`, `&`, `"`) with `core.simd.U8x16` vectorized bulk copying directly into a pre-sized `List[U8]` buffer and sanitize dangerous URL schemes (`javascript:`, `vbscript:`, `data:text/html`, `data:image/svg+xml`) by default, with configurable `RenderOptions` (`headingIds`, `xhtml`, `allowUnsafeUrls`).
- **Linear-Time Emphasis & Depth Guards**: CommonMark `openersBottom` delimiter resolution guarantees O(N) performance on pathological unmatched emphasis runs, with bounded recursion depth (`64`) on blockquotes, lists, and inline nesting.
- **TOC & Plain-Text Extraction**: `ExtractToc` (`level`, `slug`, `title`) and `ToPlainText`.

## Installation

```toml
[dependencies]
"lin-community/markdown" = "0.1.8"
```

```bash
lin fetch
```

## Usage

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

## Performance Benchmarks

Measured with official `Lin 0.22.0-rc.1` (`--opt speed`) on Apple M6 (`aarch64-macos`):

```bash
lin bench --opt speed . --samples 5 --time 200ms
```

| Benchmark | `0.1.7` Baseline | `0.1.8` SIMD + `@NoGC` | Speedup | allocs/op |
|---|---:|---:|---:|---:|
| `BenchMarkdownToHtml` | 307.5 µs (12.4 MB/s, 1,576 allocs) | **176.2 µs (21.6 MB/s)** | **1.75×** | **786** |
| `BenchMarkdownInlineHeavy` | 322.8 µs (15.1 MB/s, 1,492 allocs) | **168.5 µs (28.9 MB/s)** | **1.92×** | **351** |
| `BenchMarkdownNestedBrackets18` | 14.9 µs (5.8 MB/s, 83 allocs) | **10.0 µs (8.7 MB/s)** | **1.49×** | **43** |

1.1 MiB real Markdown document (`lin/docs/spec.md` repeated to 1,103,168 B, 14,208 lines) on Apple M6 (`Lin 0.22.0-rc.1 --opt speed` vs `Python 3.15.2`):

| Workload (1.1 MiB `spec.md`) | Lin `0.1.7` | Lin `0.1.8` | Python `3.15` |
|---|---:|---:|---:|
| Full Markdown -> HTML (`ToHtmlInto` / `ToHtml`) | 57.61 ms (18.2 MB/s) | **31.30 ms (33.6 MB/s, 1.84×)** | 158.91 ms (6.6 MB/s, `markdown-it-py`) |
| AST Parse (`Parse`) | 55.89 ms (18.8 MB/s) | **26.62 ms (39.5 MB/s, 2.10×)** | — |
| SIMD HTML Escape (`EscapeHtmlInto`) | — | **0.34 ms (3,088 MB/s)** | 0.83 ms (1,274 MB/s, C `html.escape`) |

## License

Apache-2.0
