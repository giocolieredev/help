# How to add files to the CDN

The CDN at **cdn.crii.me** serves static files from the
[`giocolieredev/cdn`](https://github.com/giocolieredev/cdn) repo.

## Folder layout

```
cdn/
├── images/   ← photos, og-images, illustrations
├── css/      ← stylesheets
├── js/       ← scripts
├── fonts/    ← woff2, ttf, otf
└── assets/   ← icons, favicons, misc
```

## Add a file

```bash
cd cdn
cp my-photo.png images/
git add -A
git commit -m "Add photo"
git push
```

The file is live at `https://cdn.crii.me/images/my-photo.png` in about a minute.

> Tip: the CDN file explorer at **cdn.crii.me** lets you browse files and copy
> their CDN URLs with one click.

## Use the file anywhere

```html
<img src="https://cdn.crii.me/images/my-photo.png" loading="lazy">
<link rel="stylesheet" href="https://cdn.crii.me/css/style.css">
```
