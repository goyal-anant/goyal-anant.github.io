# goyal-anant.github.io

Anant Goyal's personal site, built with Jekyll. Every push to `main` deploys it.
Step-by-step how-tos for every kind of edit are in `docs/MANUAL.md`.

## Running locally

```
bundle install
bin/jekyll serve
```

Always use `bin/jekyll`, never `bundle exec jekyll`: this machine's Ruby needs
the shim in `lib/taint_compat.rb`, and `bin/jekyll` loads it first.

The `.command` files do the same with a double-click: `serve` opens the site,
`serve_drafts` adds drafts and future posts, and the `_over_wifi` versions serve
it to a phone on the same network.

## Content

- `_posts/`: blog posts; `_drafts/`: unpublished pieces
- `_soliloquy/`: short personal pieces, linked from the top of the blog page
- `_research/`: research entries
- `_readalong/`: the Balanis read-along
- `_data/`: bookshelf, music, picks, publications and other lists

`bin/add-books` and `bin/add-songs` sync `books.yml` and `music.yml` with the
Obsidian notes. Run them with `--dry-run` first; `--refresh` rechecks every link
and removes entries no longer in the note.

## Checks

- `bin/check-readtime`: builds with future posts and fails if a post's read time
  differs from its "Keep reading" card.
- `bin/check-alignment`: catches text arrows and `font-variant-numeric` rules
  without `lining-nums`, which put marks off-centre.

## Post reactions

The reaction buttons under each post talk to a Cloudflare Worker in `worker/`,
which keeps the counts in a D1 database; `reactions_url` in `_config.yml` points
to it. Only the sites in `ORIGINS` at the top of `worker/index.js` may react, so
local previews never change the real counts. Counts are keyed by the post's URL,
so changing a post's date or slug starts it from zero. To redeploy after editing
the Worker: `cd worker && npx wrangler deploy`.
