Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-toggle
```

Then put the text between the tags of `toggle`:

```go-html-template
{{< toggle summary="What does it cost?" >}}

Nothing, it is **free**.

{{< /toggle >}}
```

`summary` can hold Markdown, a heading too: `summary="## Prices"`. With `open=true`, the text shows from the start.

Its style goes into the bundle of [module-css-bundler](https://github.com/faetools/module-css-bundler), so each page needs `{{ partial "head/css" . }}` in its head.
