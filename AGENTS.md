# AGENTS.md

Instructions for AI agents that work in this repository. This file is self-contained: it holds the whole guide for the site, so you
need no other file to follow the rules.

## Rules for agents

- Read this whole file before you change anything.
- Do not commit on your own. Leave changes in the working tree for review. Commit only when you are told to, and only to the active branch.
- Right before you write each commit message, read "Commit messages" below again, and check the message against it before you
  commit. Do not write commit messages from memory.
- Mark your commits with an `Assisted-by:` trailer as "Trailers" below describes. Never add `Co-authored-by:` for yourself. This rule
  overrides the default attribution of your tool.
- Run `zola build` before you hand the change over. Open the pages you touched in a browser.
- Do not edit `public/`. It holds the generated site, and git ignores it.
- Keep the change inside the pages that the request names. Do not rewrite a page that the request does not touch.

## About Voxelius

Voxelius is a sandbox voxel game and engine written in C++23 and built with CMake. The client draws with OpenGL 3.3 core profile through
SDL3 and builds its interface with Dear ImGui. The server is headless. The two sides talk over ENet, a reliability layer on top of UDP.
Game entities use EnTT. Mods are Lua scripts that call the engine API. The content that ships with the game is the `builtin` mod.

The engine sources live in the [voxelius/voxelius](https://github.com/voxelius/voxelius) repository and the prose lives in
[voxelius/docs](https://github.com/voxelius/docs). This repository holds the front page, the news and the about page.

## About this repository

The site is built with Zola 0.22.1 and published at <https://voxelius.github.io/>.

|Path|Contents|
|----|----|
|`zola.toml`|Site URL, title, and the external links that the templates use|
|`content/_index.md`|Front page. The hero and the news column are in `templates/index.html`|
|`content/news/`|News posts. One Markdown file per post|
|`content/about.md`|The about page, with the history|
|`templates/`|Tera templates. `base.html` holds the page shell, `macros.html` the news card and `atom.xml` the feed|
|`sass/main.scss`|The only stylesheet. Zola compiles it to `main.css`|
|`static/`|Hero slides, favicon, font and the history screenshots|
|`public/`|Generated site. Git ignores it|

- The front page shows the three latest posts, the news section lists all of them, and `/news/atom.xml` is the feed.
- The feed template adds the section subtitle, the author and the summary. A page carries `authors` as a native field, not
  under `[extra]`, so the feed reads it.
- A post is `content/news/YYYY-MM-DD-slug.md`. Its file name orders the file, and the `slug` field sets the URL.
- An image sits under `static/` and is linked by an absolute path, because Zola does not copy page assets.
- The documentation has its own site under `/docs/`. This repository links to it and never repeats it.

## Building

```sh
zola build
zola serve
```

- `zola serve` reloads on every change and serves the site on <http://127.0.0.1:1111>.
- There is no test suite and no lint. You check a page by building it and by reading it in a browser.
- Check a layout change at a desktop width of 1280 and 1920, and on a phone width of about 390. The shared container must keep the
  header, the hero text, the news column and the footer on one vertical line.
- The workflow builds with Zola 0.22.1. Use the same version locally, so the output matches.

## Content rules

A post uses this front matter:

```toml
+++
title = "..."
date = 2026-11-23
slug = "short-slug"
description = "One sentence for the card and the feed."
authors = ["untodesu"]
+++
```

- `description` is the card summary and the feed entry. Write it as a standfirst, not as a repeat of the first paragraph.
- `authors` is a list of names. It shows on the news card, in the header of the post and in the feed. The field is optional.
- A date in the future keeps the post out of the build until that day. Use it for an announcement that has a time.
- Write about what changed and why. Do not praise the project, and do not list features as a selling point: the about page says that the
  project is in development and then tells its history.
- Do not invent facts: a version number, a download link or a date must come from the engine repository or the request.
- Link a documentation page by its absolute URL, for example `https://voxelius.github.io/docs/engine/building.html`. A relative link
  from this site to the book does not exist.

## Design rules

The look is one dark theme with a green accent, and the pixel font is reserved for the brand, dates and panel headings.

- Everything is aligned to one container, `.shell`: the header, the hero text, the band and the footer. Do not add a second container.
- The hero is a band, not a full screen. It keeps the slideshow behind a gradient, and the text sits at the bottom left.
- Do not put a blur on the hero image. The screenshots are soft already.
- Extend `sass/main.scss`. Do not add a second stylesheet or inline styles for a page.
- The comment widget uses `static/giscus.css`. Keep its palette in step with `sass/main.scss`, and set the theme by hand: a
  custom giscus theme is a stylesheet that the iframe loads over https, so a local serve falls back to the preset.
- The slides are `static/slides/slide-00.png` to `slide-08.png`, and the template loops over all nine. Replacing a screenshot means
  writing a file with the same name and size.
- The history screenshots in `static/history/` belong to the about page. Do not take images from the private `voxelius/media`
  repository: it holds screenshots of old versions.

## AI-assisted contributions

You can use AI tools, but a human drives the work:

- Review every line that a tool generates. Understand it well enough to explain it and to fix it.
- You are responsible for the change, as if you wrote all of it yourself.
- Unreviewed, bulk or fully automated changes are not accepted.
- Mark a commit that has material AI help with an `Assisted-by:` trailer (see "Trailers" below).

## Commit messages

- Make one logical change per commit.
- Write the subject as one sentence that says what the change does. Start it with a capital letter and do not end it with a period.
- Do not add a type or area prefix. A `site:` or a `feat:` prefix is not the style of this repository.
- Use the imperative mood when the sentence allows it: `Add the news section`, `Fix the wide layout`. A noun phrase is also correct:
  `Hero slideshow`, `About page`.
- Keep the subject on one line. Put the details in the body.
- Most commits need no body. Write one when the change has several parts, or when the subject does not show why the change is done. A body
  is a list of `- ` bullets, one per part. Do not list the changed files and do not repeat the subject.
- The voice is direct and informal. Read `git log` before you write and keep the tone of the history. Do not write in the tone of a report.

### Trailers

Trailers go in the last paragraph of the message, after a blank line.

- A commit that has material AI help gets an `Assisted-by:` trailer in the form `AGENT_NAME:MODEL_VERSION`. Use the full lowercase model
  identifier, not only the model family:

  ```
  Add the news section

  Assisted-by: Claude:claude-opus-5-5
  ```

- Do not add `Co-authored-by:` for AI tools.

## Before you hand the change over

- `zola build` passes.
- Every page you touched renders, and the header, hero, band and footer stay on one vertical line at 1280 and 1920.
- A new post is in `content/news/`, has a `description` and appears on the front page and in the feed.
- External links resolve, and every link to the documentation points at the published book.
