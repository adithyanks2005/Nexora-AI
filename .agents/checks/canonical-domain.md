---
files:
  - "frontend/index.html"
  - "frontend/sitemap.xml"
  - "frontend/robots.txt"
  - "frontend/llms.txt"
  - "frontend/manifest.webmanifest"
  - "backend/main.py"
---

# All public SEO files name the same canonical host

The site's public address appears in several places that search engines and link previews read together:

- `frontend/index.html`: `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, the JSON-LD `url` and `image` fields and any other absolute links to the site in the page;
- `frontend/sitemap.xml`: every `<loc>`;
- `frontend/robots.txt`: the `Sitemap:` line;
- `frontend/llms.txt`: the site URL;
- `frontend/manifest.webmanifest` and `backend/main.py`, if they contain an absolute site URL.

This requirement is broken when a change adds or edits an absolute URL for the site in one of these files and the host does not match the host used by the canonical `<link>` in `frontend/index.html`, or when a change moves the canonical host (for example between `nexora-ai-flax.vercel.app` and `medicura-ai.is-a.dev`) in some of these files but not all of them. It is satisfied when every absolute site URL in these files uses one host, with the same scheme (`https://`) and trailing-slash style for the home page.

It matters because conflicting signals, such as a sitemap that lists one host while the page declares another as canonical, make search engines keep or drop the wrong hostname. The project has already moved its domain back and forth several times and needed re-indexing recovery work afterwards.

Incorrect: the sitemap moves to the new domain, but the page still declares the old one as canonical.

```xml
<!-- frontend/sitemap.xml -->
<loc>https://medicura-ai.is-a.dev/</loc>
```

```html
<!-- frontend/index.html -->
<link rel="canonical" href="https://nexora-ai-flax.vercel.app/"/>
```

Correct: the same change updates every file to the same host.

```xml
<loc>https://medicura-ai.is-a.dev/</loc>
```

```html
<link rel="canonical" href="https://medicura-ai.is-a.dev/"/>
<meta property="og:url" content="https://medicura-ai.is-a.dev/"/>
```

```text
# frontend/robots.txt
Sitemap: https://medicura-ai.is-a.dev/sitemap.xml
```
