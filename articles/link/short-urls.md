# Using and adding short links

The shortener at **link.crii.me** turns long URLs into short ones.

## Short URL format

```
https://link.crii.me/#<code>
```

Examples:

```
https://link.crii.me/#blog      → https://blog.crii.me
https://link.crii.me/#github    → https://github.com/giocoliere
```

## Add or edit a link

Links live in `urls.json` in the
[`giocolieredev/link`](https://github.com/giocolieredev/link) repo:

```json
{
  "code": "myproject",
  "url": "https://example.com/project",
  "title": "My Project",
  "created": "2026-09-01"
}
```

Then push:

```bash
cd link
git add urls.json
git commit -m "Add link: myproject"
git push
```

## Rules

- Codes are case-sensitive and should be short (`blog`, `gh`, `x`)
- The main page lists every link with a copy button
- Editing or deleting a link takes effect after the rebuild (~1 minute)
