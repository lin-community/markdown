# markdown

纯 Lin（`[pure]`）、零依赖、零 `unsafe` 的 CommonMark / GFM Markdown 解析器与安全 HTML 渲染器。

## 特性

- **零外部依赖、零 `unsafe`、零 FFI、全文件 `<= 530L`**（按语义拆分为 `markdown` / `fence_blocks` / `table_blocks` / `block_parser` / `inline_tokens` / `inline_parser` / `html_escape` / `html_render`）。

## 安装与验证

```bash
lin add lin-community/markdown
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
