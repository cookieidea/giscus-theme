# Shirone theme for giscus

A [giscus](https://giscus.app) comment theme matched to the **Shirone** blog
theme — Material 3 Expressive surfaces, the `hue 345` tonal palette, tonal
reaction pills, pill-shaped buttons, and flat M3E elevation instead of Primer's
hairline borders.

| File | What it does |
| --- | --- |
| [`shirone-light.css`](./shirone-light.css) | Light scheme only. Pair it with `shirone-dark.css`. |
| [`shirone-dark.css`](./shirone-dark.css) | Dark scheme only. |
| [`shirone.css`](./shirone.css) | Both, switched by `@media (prefers-color-scheme: dark)`. |

## Which file should I use?

**If your site has its own dark-mode switch, use the two separate files.** A site
that toggles a `dark` class (Shirone does) can disagree with the visitor's OS
preference, and `prefers-color-scheme` inside the giscus iframe follows the OS,
not your site. Feeding giscus both URLs and swapping them on theme change keeps
them in sync.

**If your site just follows the OS, use `shirone.css`.** One file, no swapping.

## Usage

Serve the CSS from a CDN. jsDelivr works out of the box and sends the CORS
headers giscus needs (`<link crossorigin="anonymous">`).

**Pin a tag, not `@main`.** jsDelivr caches branch URLs for 12 hours
(`s-maxage=43200`), so an update pushed to `main` can take half a day to appear —
and you will spend that time debugging a stylesheet the browser never fetched.
Tag URLs are immutable, so what you test is what visitors get.

```
https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@v1.2.0/shirone-light.css
https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@v1.2.0/shirone-dark.css
https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@v1.2.0/shirone.css
```

Pin a commit SHA instead of a tag if you want to track a single unreleased fix:

```
https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@237085c/shirone-light.css
```

Using `@main` is fine for quick experiments, just expect the 12-hour lag on
updates. Bump the tag after changing the CSS so the URL changes with it.

### Plain `<script>` embed

```html
<script src="https://giscus.app/client.js"
        data-repo="cookieidea/Shirone"
        data-repo-id="R_kgDOWAAxjA"
        data-category="Announcements"
        data-category-id="DIC_kwDOWAAxjM4DMPJM"
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="top"
        data-theme="https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@v1.2.0/shirone-light.css"
        data-lang="zh-CN"
        crossorigin="anonymous"
        async>
</script>
```

For dark mode, swap `data-theme` on the fly:

```js
const theme = document.documentElement.classList.contains('dark')
  ? 'https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@v1.2.0/shirone-dark.css'
  : 'https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@v1.2.0/shirone-light.css';

document.querySelector('iframe.giscus-frame')?.contentWindow?.postMessage(
  { giscus: { setConfig: { theme } } },
  'https://giscus.app',
);
```

### Shirone's own config

Shirone reads giscus settings from `config/comment.yaml`, and its `theme.light` /
`theme.dark` keys accept either a giscus theme name or a full CSS URL — so no
code change is needed:

```yaml
provider: "giscus"

giscus:
  repo: "cookieidea/Shirone"
  repoId: "R_kgDOWAAxjA"
  category: "Announcements"
  categoryId: "DIC_kwDOWAAxjM4DMPJM"
  mapping: "pathname"
  theme:
    light: "https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@v1.2.0/shirone-light.css"
    dark: "https://cdn.jsdelivr.net/gh/cookieidea/giscus-theme@v1.2.0/shirone-dark.css"
```

## Preview

[giscus.app](https://giscus.app) has a theme picker in its configuration panel —
paste a raw URL under **Theme → Custom** to preview it against a live thread.

## What the palette is derived from

The colours are the Material 3 tonal tokens that Shirone generates from its
default seed, `hue 345` (`tonalSpot`, spec `2025`), for both schemes:

| Token | Light | Dark |
| --- | --- | --- |
| surface | `#fff8f9` | `#120d0f` |
| surface-container-low | `#fff0f5` | `#181115` |
| surface-container | `#faeaf0` | `#1f171c` |
| on-surface | `#3b2f35` | `#f4e1e8` |
| on-surface-variant | `#695b62` | `#b7a7ae` |
| outline-variant | `#bfadb5` | `#51444b` |
| primary | `#824f6e` | `#ecb8d4` |
| primary-container | `#fdbce1` | `#6e465e` |

### Using a different hue

Shirone's theme colour is generated at runtime by HCT, so this CSS cannot follow
it automatically — giscus only accepts a static stylesheet URL. If you changed
`themeColor.hue` in `site.yaml`, regenerate the two seed colours (primary and
primary-container for each scheme) and replace them in the files. Everything else
is a neutral tone ramp and does not need to change.

## Notes

- **Fonts**: iframe documents cannot inherit the host page's `@font-face`, so the
  theme loads Outfit (Shirone's Latin face) from the fontsource CDN, one ~10 KB
  `woff2` per weight. Chinese text falls back to the visitor's system stack —
  shipping a full CJK webfont for a comment widget is not worth several MB. If
  you self-host a CJK face and want the widget to match exactly, add your own
  `@font-face` before the rules and put its family first in the `body`
  `font-family` list. giscus allows `@font-face`, but not `@import`.
- giscus's `gsc-*` class names and DOM structure are not a stable API. This theme
  only uses them for corner radius, borders, and chip shapes, so an upstream
  refactor degrades gracefully instead of breaking the comment box.
- Loading an external stylesheet has the usual trust caveat: whoever controls the
  CSS controls the look of your comment widget. Self-host the file if that
  matters to you.

## License

MIT — see [LICENSE](./LICENSE).
