# somesh.sasalatti.com

My personal site: a short bio, writing and projects. Built with [Zola](https://www.getzola.org)
and published to GitHub Pages by `.github/workflows/deploy.yml` on every push to `master`.

## Write a post

Add a Markdown file to `content/writing/`, named with the date and a short slug:

```
content/writing/2027-01-15-my-post.md
```

```toml
+++
title = "My post"

[taxonomies]
tags = ["software"]
+++

Text in Markdown.
```

The date comes from the file name. Add `draft = true` to keep a post off the site.

Images with a caption:

```
{{ <figure src="/images/photo.jpg" alt="What it shows" caption="Optional caption" /> }}
```

Put images in `static/images/`. Code blocks are highlighted at build time; give them a language
(```` ```rust ````). Wide code, tables and images scroll sideways on phones.

## Edit the other pages

- Bio and home page: `content/_index.md`
- Projects: `content/projects.md` (one line per project)
- Look and colors: `static/style.css` (every text color pair is at least 7:1 contrast)
- Code colors: `highlight/slate-light.json`, `highlight/slate-dark.json`

## Preview locally

Use the same Zola version as the workflow (0.23.6):

```
zola serve
```

Then open http://127.0.0.1:1111.

## Upgrade Zola

Change `ZOLA_IMAGE` in `.github/workflows/deploy.yml` to the new tag and its digest from
`ghcr.io/getzola/zola`, upgrade your local Zola to match, and check the build before merging.
