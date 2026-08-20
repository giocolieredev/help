# help.crii.me — Knowledge Base & Support

Help center for the crii.me ecosystem: knowledge base articles, FAQ, support
tickets and discussions.

## How it works

- **Knowledge base** — markdown articles in `articles/<project>/`, indexed by
  `kb.json` (title, project, category, tags, excerpt)
- **FAQ** — pre-made questions in the `faq` array of `kb.json`
- **Support tickets** — GitHub Issues in this repo, opened via the issue
  form (`issues/new/choose`); open tickets are shown on the home page
- **Discussions** — GitHub Discussions (enabled) + [giscus](https://giscus.app)
  embedded under every article

## Adding an article

1. Write the markdown file: `articles/<project>/my-article.md`
2. Add an entry to `kb.json`:

```json
{
  "id": "cdn-cache",
  "title": "How caching works on the CDN",
  "project": "cdn",
  "category": "Guides",
  "excerpt": "Why files are cached and how to bust the cache.",
  "path": "articles/cdn/caching.md",
  "tags": ["cdn", "cache"]
}
```

3. Push — the site rebuilds automatically.

> The home page, article pages and search are all client-side; they load
> `kb.json` and the markdown from this repo. No build step.

## Adding a FAQ entry

Add to the `faq` array in `kb.json`:

```json
{ "q": "Question?", "a": "Answer with **markdown**." }
```

## Support tickets

The issue form is at `.github/ISSUE_TEMPLATE/ticket.yml`. Tickets appear
automatically on the home page (via the GitHub API) and are tracked in the
Issues tab.
