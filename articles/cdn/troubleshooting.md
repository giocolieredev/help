# Why isn't my file loading from the CDN?

## 1. Check the URL

File URLs are `https://cdn.crii.me/<folder>/<filename>` — exact case
matters. A file at `images/Logo.png` is **not** at `images/logo.png`.

## 2. Give the build a minute

After pushing, GitHub Pages takes ~1 minute to rebuild. If you check
immediately, the file may not exist yet.

## 3. Browser cache

Files are cached for 5 minutes by default. Hard-refresh
(`Ctrl+Shift+R` / `Cmd+Shift+R`) or append a query string:

```
https://cdn.crii.me/images/photo.png?v=2
```

For long-lived cacheable files, use a content-hash filename
(`style.abc123.css`) so the URL changes when the file changes.

## 4. Still missing?

- Is the file committed and pushed to `main`? (`git status` should be clean)
- Check the repo's **Actions** tab → the Pages workflow — did the build fail?
- Open a [support ticket](/help) and mention the exact URL.
