# Site manual (no-Claude edition)

How to edit this site by hand — no AI assistant needed. This is a Jekyll
site, hosted at `anantnug.com` (GitHub Pages repo `goyal-anant.github.io`). GitHub Pages builds and deploys it
automatically on every push to `main`; there's no build step to run yourself.

## 1. Prerequisites

- Git installed, repo cloned locally.
- A terminal, and basic comfort running commands in it (`cd`, running a
  script, reading output).
- A text editor (anything — VS Code, TextEdit, vim).

## 2. Preview your changes locally

From the repo root:

```
bin/jekyll serve
```

Then open `http://localhost:4000` in a browser. Leave it running — it
rebuilds automatically when you save a file. Press `Ctrl+C` to stop it.

Do **not** run `bundle exec jekyll serve` directly — see the README for why.

## 3. Add / edit / remove a blog post

Posts live in `_posts/`.

**Add:** create a file named `_posts/YYYY-MM-DD-your-title.md` (the date
prefix is required — Jekyll uses it for the post's date and URL). Content:

```markdown
---
title: "Your Title"
---
Your post body in Markdown.
```

**Edit:** open the existing file in `_posts/`, change the front matter or
body, save.

**Remove:** delete the file.

## 4. Add / edit / remove a soliloquy

Soliloquy entries live in `_soliloquy/` (create the folder for the first one).

**Add:** create a file in `_soliloquy/` — **the filename must NOT be
date-prefixed** (unlike posts). Put the date in the front matter instead:

```markdown
---
title: "Your Soliloquy Title"
date: 2026-09-10
---
Your soliloquy body in Markdown.
```

**Edit:** open the file, change front matter or body, save.

**Remove:** delete the file.

## 5. Add / edit / remove a research entry

Research entries live in `_research/`.

**Add:** create a file in `_research/`:

```markdown
---
title: "Research Title"
summary: "One-line description."
link: "https://github.com/you/repo"
---
Longer write-up in Markdown (optional — shown on the entry's own page,
not on the research listing).
```

`summary` and `link` are both optional but recommended — `summary` shows up
on the research listing page, `link` makes the entry title clickable.

**Edit:** open the file, change front matter or body, save.

**Remove:** delete the file.

## 6. Add / edit / remove a bookshelf entry

Books are data, not pages — they live in `_data/books.yml` as a flat list.

**Add:** append an entry:

```yaml
- title: "Book Title"
  author: "Author Name"
  genre: fiction
  status: completed   # reading | completed | half-done | want-to-read
  thumbnail: "/assets/images/books/book-title.jpg"
  summary: "Your takeaway, shown over the cover on hover or tap."
```

Drop the cover image (portrait, about 2:3) in `assets/images/books/` first.
Leave `thumbnail` out and the card shows a plain block with the title instead.
`genre` isn't displayed; it only feeds site search.

**Edit:** change the relevant fields on that entry.

**Remove:** delete the entry (the `-`-prefixed block) from the list.

## 6b. Add / edit / remove a music entry

Music entries are data, in `_data/music.yml` as a flat list.

**Add:** append an entry:

```yaml
- title: "Album or Track Title"
  artist: "Artist Name"
  thumbnail: "/assets/images/music/filename.jpg"
  note: "Why you like it."
```

Drop the cover image file in `assets/images/music/` first, then point
`thumbnail` at its path.

**Edit:** change the relevant fields on that entry.

**Remove:** delete the entry (the `-`-prefixed block) from the list.

## 6c. Add / edit / remove a pick

Picks are data, in `_data/picks.yml` as a flat list. Each entry has a
`section`: `watch`, `research`, `apps`, `gadgets` or `ditched`. The page shows
sections in that fixed order (set in `picks.md`), and entries within a section
in the order they appear in the file, so put favourites first. A section with no
entries is hidden.

**Add:** append an entry under its section:

```yaml
- title: "Title of the thing"
  section: apps
  link: "https://example.com"    # optional
  note: "Why you picked it."
```

Watch entries also need a poster: save a ~500 px tall JPEG to
`assets/images/picks/<slug>.jpg` and add `thumbnail: "/assets/images/picks/<slug>.jpg"`.
Ditched entries are written as `title: "Old → New"` with the reason as `note`.

**Edit:** change the relevant fields on that entry.

**Remove:** delete the entry (the `-`-prefixed block) from the list.

## 7. Edit a static page

`about.md`, `index.md`, `blog.md`, `bookshelf.md`, `music.md`, `picks.md`, `research.md`, `soliloquy.md`
at the repo root are the site's fixed pages. Open the one you want, edit the
content below the `---` front matter block, save. Don't touch the front
matter (`layout`, `title`, `permalink`) unless you mean to change the page's
URL or template.

## 8. Add a new static page

1. Create `pagename.md` at the repo root:

   ```markdown
   ---
   layout: page
   title: Page Name
   permalink: /pagename/
   ---
   Your content in Markdown.
   ```

2. Add it to the nav menu — edit `_includes/nav.html` and add a line like:

   ```html
   <li><a href="{{ '/pagename/' | relative_url }}" {% if page.url contains '/pagename' %}class="active"{% endif %}>Page Name</a></li>
   ```

## 9. Add a new content-type section (like soliloquy or research)

This mirrors how the soliloquy and research sections were set up.

1. **Create the collection folder**: `_pagename/` (e.g. `_talks/`).

2. **Register the collection** in `_config.yml`, under `collections:`:

   ```yaml
   collections:
     pagename:
       output: true
       permalink: /pagename/:path/
   ```

3. **Set a default layout** for items in the collection, under `defaults:`:

   ```yaml
   defaults:
     - scope:
         path: ""
         type: pagename
       values:
         layout: post
   ```

   (Use `layout: post` if each item is a post-like write-up, like soliloquy; use
   a different layout if it needs its own template.)

4. **Create items** in `_pagename/*.md` with whatever front matter fields
   you need (follow the soliloquy/research examples above).

5. **Create a landing page** at the repo root, `pagename.md`, that lists
   the items — reuse the `post-list.html` include if it's a simple
   date+title list:

   ```markdown
   ---
   layout: page
   title: Page Name
   permalink: /pagename/
   ---
   {% include post-list.html posts=site.pagename %}
   ```

   Or write a custom loop (see `research.md` or `bookshelf.md` for examples
   with extra fields).

6. **Add a nav link** — same as step 2 in section 8.

Restart `bin/jekyll serve` after changing `_config.yml` (config changes
aren't picked up by the watcher).

## 9b. Arrows, icons and alignment

The site font (Sorts Mill Goudy) has no arrow characters, so a typed `→`
borrows another font and sits too high. Use the drawn arrow instead:
`{% include arrow.html %}` in pages and layouts (`dir="left"` or `dir="down"`
to turn it), and `window.arrow()` (or `arrow('left')`) in scripts. Numbers
are full height across the site; a CSS rule that sets `font-variant-numeric`
must include `lining-nums`, or its digits go old-style and sit low.

`bin/check-alignment` checks both, and runs on every commit through
`.githooks/pre-commit`. It can't see everything, so after any visual change
zoom in on arrows, icons, pills and buttons in the browser, in English and
Hindi, light and dark.

## 10. Commit and deploy

```
git add <files you changed>
git commit -m "describe what you changed"
git push
```

That's it — no separate deploy command. GitHub Pages rebuilds the site
automatically whenever `main` is pushed.

## 11. Verify it's live

1. Go to the repo on GitHub → **Actions** tab (or **Settings → Pages**) and
   check the latest Pages build succeeded (usually takes under a minute).
2. Visit `https://anantnug.com` and hard-refresh
   (`Cmd+Shift+R` / `Ctrl+Shift+R`) to bypass any cached version.

If the build fails, the Actions tab shows the error log — check for YAML
syntax errors in front matter or `_config.yml` first, since those are the
most common break.
