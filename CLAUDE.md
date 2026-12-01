# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Bengali-language collection of Islamic duas, prayers, and rituals (Kalima, Salah, Adhan, Hajj, Umrah, Janaza, etc.), published as a Jekyll site (GitHub Pages style). The content is the product: each topic is one Markdown file at the repo root. There is no build tooling, test suite, or Gemfile in the repo — the Gemfile and `.gitignore` were deliberately removed, so the site is built by the hosting platform (GitHub Pages) from `_config.yml`.

If a local preview is needed: `jekyll serve` (requires a locally installed Jekyll with the `jekyll-relative-links` plugin; do not add a Gemfile to the repo unless asked).

## Structure

- `README.md` is the site's home page and table of contents (there is no `index.md` — it was removed). **When adding a new topic file, add a link to it in `README.md`.** Links point to `.md` files; `jekyll-relative-links` rewrites them to the generated pages.
- Topic `.md` files have **no front matter** — `_config.yml` defaults apply `layout: default` to all pages. Don't add `layout`/`title` front matter.
- `_layouts/default.html` — single layout (header with site title, content, footer with site description).
- `assets/css/style.css` — all styling. Key mechanism: a `DuaText` font family with `unicode-range` dispatch, so Arabic characters render in `assets/fonts/noorehuda.ttf` and Bengali characters fall through to Noto Sans Bengali, with no per-span markup. Also contains a print (A4) stylesheet.

## Content conventions

These conventions are tied to the CSS, so follow them when editing or adding content:

- **Arabic text is wrapped in bold** (`**...**`). The CSS scales `strong` to 1.5em so bold = enlarged Arabic. Don't bold Bengali/English text for emphasis outside headings (bold inside headings is reset to inherit size).
- A dua entry typically follows: Arabic in bold → `উচ্চারণ:` (Bengali transliteration) → `অর্থ:` (Bengali meaning) → optionally a word-by-word table.
- Word-by-word tables use three columns — Arabic (bold) | transliteration | Bengali meaning — with `| :--- | :--- | :--- |` alignment. The CSS sets fixed column widths (38% / 27% / 35%) for the first three columns, so keep that column order.
- Sources are cited in Bengali, e.g. `(বুখারী ৬৩০৬, শাদ্দাদ ইবনে আওস রা.)` or a `সূত্র:` line.
- Numbers in Bengali prose use Bengali digits (১, ২, ৩).
- Longer pages start with a bulleted in-page table of contents linking to section anchors declared as `# <a id="kebab-case-id"></a>Bengali Heading (English Heading)` (see `Adhan.md`). Use stable English kebab-case IDs.
- Headings are bilingual: Bengali first, English in parentheses.

Accuracy of Arabic text (including diacritics), transliteration, and translation matters most — many commits are corrections to individual phrases. Preserve existing harakat exactly when editing nearby text.
