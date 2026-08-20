# How to write a blog post

## 1. Name the file correctly

```
_posts/2026-09-01-my-post-title.md
```

The date in the filename is the publish date, and the rest becomes the URL:
`blog.crii.me/blog/my-post-title/`.

## 2. Add the front matter

Every post starts with a `---` block:

```markdown
---
layout: post
title: "My post title"
description: "One line shown in search results and previews."
date: 2026-09-01 12:00:00 +0000
tags: [dev, music]
image: https://crii.me/og-image.png
---
```

| Field | Required | Notes |
| ----- | -------- | ----- |
| `layout` | ✅ | always `post` |
| `title` | ✅ | shown everywhere |
| `date` | ✅ | publish date |
| `description` | 👍 | helps search engines |
| `tags` | optional | shown as chips on the card |
| `image` | optional | social preview image |

## 3. Write the content

Markdown is all you need:

```markdown
## A heading

Some **bold** text and a [link](https://example.com).

![Alt text](/assets/images/photo.png)

> A quote

- a list
- of things
```

Use `<!--more-->` to cut the excerpt shown on the blog home page:

```markdown
Short intro shown on the index.

<!--more-->

The rest of the post.
```

## 4. Publish

```bash
cd the-blog
git add _posts/
git commit -m "Add post: my post title"
git push
```

Wait ~1 minute and check `blog.crii.me`.
