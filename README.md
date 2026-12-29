# markdown

English | [简体中文](README.zh-CN.md)

Pure-Lin CommonMark and GFM Markdown AST parser, safe HTML renderer, and heading/TOC extractor for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **Typed AST (`Block` & `Inline`)**: ATX (`#`..`######`) and Setext (`===` / `---`) headings with automatic GitHub-style deduplicated anchor slugs, fenced code blocks (`` ``` `` / `~~~` of arbitrary length $\ge 3$) and indented code blocks, nested `>` blockquotes, ordered & unordered lists, thematic breaks, and rich inline nodes.
- **GitHub Flavored Markdown (GFM)**: aligned pipe tables (`| :--- | :---: | ---: |` with `\|` cell escaping), task list items (`- [ ]` / `- [x]`), `~~strikethrough~~`, and intraword underscore preservation (`snake_case_ident`).
- **Reference Links & Autolinks**: document-wide `[id]: url "title"` link reference definitions resolved across full `[text][id]`, collapsed `[text][]`, and shortcut `[id]` links and images, plus `<https://...>` and `<email@domain>` autolinks.
- **XSS-Safe HTML Rendering**: `ToHtml` and `RenderHtml` escape raw HTML (`<`, `>`, `&`, `"`) and sanitize dangerous URL schemes (`javascript:`, `vbscript:`, `data:text/html`, `data:image/svg+xml`) by default, with configurable `RenderOptions` (`headingIds`, `xhtml`, `allowUnsafeUrls`).
- **TOC & Plain-Text Extraction**: `ExtractToc` (`level`, `slug`, `title`) and `ToPlainText`.

## Installation

```toml
[dependencies]
"lin-community/markdown" = "0.1.7"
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

## License

Apache-2.0
