# HTML Previewer

A minimal GitHub Pages site that renders any publicly-hosted HTML file in the browser.

## Usage

```
https://valentinvergez.github.io/html-viewer/?url=<raw-html-url>
```

For example, to preview a raw HTML file hosted on GitHub:

```
https://valentinvergez.github.io/html-viewer/?url=https://raw.githubusercontent.com/user/repo/main/page.html
```

## How it works

1. The page reads the `url` query parameter from the current URL.
2. It fetches the HTML content at that URL using a client-side CORS fetch.
3. It renders the content inside a full-page sandboxed iframe via a blob URL, which avoids `X-Frame-Options` restrictions and safely executes any inlined JS and CSS.

## Important

- **No content is stored on this site.** It is purely a client-side renderer.
- The target URL must be publicly accessible and allow CORS requests.
- Self-contained HTML files with inlined JavaScript and CSS are fully supported.
