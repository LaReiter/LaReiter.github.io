# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal bilingual (English/Danish) homepage and blog, served at https://lareiter.github.io. It is a Jekyll 4 site built on a heavily customised fork of the Contrast theme (`README.md` is the theme's original README, not docs for this site).

## Build, preview, deploy

- GitHub Pages builds the site when you push to `master`. There is no CI, test suite or linter.
- The usual `bundle exec jekyll serve` (Gemfile: jekyll ~4.2, jekyll-feed) **cannot be run on this machine**, which has no Ruby. Broken Liquid or YAML only shows up after a push, so check changes statically before committing:
  - Python is available only as `py`. Bare `python` hits the Windows Store stub. PyYAML is not installed, so parse YAML by hand.
  - Check the invariants below: every nav `ref` has exactly one `en` and one `da` page, permalinks are unique, and every `site.data.ui[...]` key used resolves in both languages.
  - Then ask Lars to confirm in the browser after pushing.

## Bilingual architecture

English lives at `/`, Danish at `/da/`. The pieces that hold this together:

- **Pages come in pairs** linked by front matter `ref:` + `lang:`. For example, `about.md` (`permalink: /`) and `da/about.md` (`permalink: /da/`) both have `ref: about`. The two files share a filename, so nothing may look pages up by filename.
- **Navigation is keyed by `ref`**, not file. `_config.yml` `navigation:` lists `{ref, icon}`. `_includes/menu.html` resolves each entry to the page with that `ref` and the current page's `lang`. `site.external` uses literal `{title, url, icon}` links instead.
- **Thin page shells, shared bodies.** `cv.html`, `media.html`, `projects.md` and `blog.md`, plus their `da/` twins, contain only front matter and an include (`cv-body.html`, `media-body.html`, `projects-body.html`, `archive.html`). Content such as a publication or media entry is added **once**, in the include, and appears in both languages.
- **UI strings** are in `_data/ui.yml`, keyed `en:`/`da:`, with a `languages:` registry that sets the order of the switcher. Each include resolves `cur_lang = page.lang | default: site.lang` itself, then reads `site.data.ui[cur_lang].<section>`. A new UI string must be added under both languages. `_data/quotes.yml` (the rotating quote on the About page) uses the same `en`/`da` shape.
- **Language switching and SEO.** `_includes/lang-switch.html` is rendered twice, once in the sidebar (≥70em) and once in the header (<70em), because only one of the two is visible at a time. `_layouts/default.html` emits `hreflang` alternates only when a page has a translated sibling.
- **Includes share their caller's scope.** Prefix the variables in a reusable include so they don't overwrite the caller's (see the `badge_` prefix in `lang-badge.html`).

### Editorial rules (deliberate; don't "fix" them)

- **Blog posts (`_posts/`) and project write-ups (`_projects/`) are never translated.** Each is a single file with `lang: en|da`, listed on both language versions with a DA/EN badge. The blog archive has a JS language filter that works as progressive enhancement.
- **Published titles are never translated**: article, paper, journal and newspaper titles stay as published.
- Where a reference is Danish in origin, the Danish text is the original and the English is the adaptation.
- Adding a page means adding both language versions. Lars writes and translates the site's prose himself, so draft copy only when he asks.

## Content conventions

- Posts: `permalink: /:title/`, so the URL is the filename slug. Front matter typically has `layout: post`, `lang:`, `mathjax: true` (loads the KaTeX bundled in `assets/katex/`) and `categories:`. A post with `external_url:` links straight to that target (e.g. a PDF in `assets/pdfs/`) from the archive.
- Projects are a collection (`/projects/:name/`). The grid in `projects-body.html` uses `image:` (thumbnail), `excerpt:` and `date:`. One collection feeds two nav sections: write-ups with `ai: true` appear under **AI Projects** (`ai-projects.md`, included with `kind="ai"`), and all others under **Projects**. Moving a project between sections is a one-line front-matter change, and its URL stays the same.
- `excerpt_separator` is three newlines.
- Link-preview cards: `default.html` builds the og/twitter tags. The site-wide image is `assets/og-image.jpg` (1200×630, derived from `grubler.png`). A page can override it with `image:`, `description:` and `image_alt:`. If `grubler.png` changes, regenerate the og image as described in the comment in `default.html`.

## Styling

- `show_frame: true` means `default.html` loads **`assets/css/frame.css`**. `assets/css/index.sass` (the `else` branch) is **never served**, so editing it changes nothing on the live site.
- `assets/css/sidebar.sass` loads in addition to frame.css at ≥70em (desktop sidebar).
- `_sass/*.sass` partials (including `_sass/index.sass`, which holds the variables and is imported by both entry points) are the place for global rules.
- Much component styling is page-scoped: it sits in `<style>` blocks inside the includes (`archive.html`, `projects-body.html`, `_includes/styles/*.html`), not in Sass.
- The palette is a dark theme with sky-blue accents (`#38bdf8`), using Inter and JetBrains Mono from Google Fonts.
