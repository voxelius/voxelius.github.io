# Voxelius landing page

The project page for [Voxelius](https://github.com/voxelius/voxelius), published at <https://voxelius.github.io/>.
It carries the front page, the news and the about pages. The documentation has its own repository and its own site
under `/docs/`.

## Building

```sh
zola serve
```

Zola serves the site on <http://127.0.0.1:1111> and reloads on every change. To write the static site into `public/`:

```sh
zola build
```

## Structure

|Path|Contents|
|----|----|
|`zola.toml`|Site URL, title and the external links used by the templates|
|`content/_index.md`|Front page. The template holds the hero and the news column|
|`content/news/`|News posts. One Markdown file per post, with `date` in the front matter|
|`content/about.md`|About the project, with the history|
|`templates/`|Tera templates: `base.html`, `index.html`, `news.html`, `news-page.html`, `page.html`, `section.html`|
|`sass/main.scss`|The only stylesheet. Zola compiles it to `main.css`|
|`static/`|Hero slides, favicon, font, the history screenshots and the giscus theme|

## Adding a post

Create `content/news/YYYY-MM-DD-slug.md` with this front matter:

```toml
+++
title = "..."
date = 2026-11-23
slug = "short-slug"
description = "One sentence for the card and the feed."
authors = ["untodesu"]
+++
```

The `authors` list is optional. It shows on the news card, in the header of the post and in the feed. Add a second name and the
card reads `untodesu, someone`.

The post appears on the front page as one of the three latest entries, in the news section, and in `/news/atom.xml`.
A date in the future keeps the post out of the build until that day.

## Deployment

`.github/workflows/pages.yml` builds the site with Zola 0.22.1 and publishes `public/` through GitHub Pages. The
repository needs Pages enabled once, with the source set to GitHub Actions.
