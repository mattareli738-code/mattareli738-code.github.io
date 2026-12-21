# mattareli738-code.github.io

Source for https://mattareli738-code.github.io/ — a static personal site.

## Structure

- `index.html` — the whole site. Inline CSS and JS, no build step, no dependencies, no trackers,
  no external fonts. Open the file directly and it works.
- `404.html` — served by GitHub Pages for unknown paths.
- `.nojekyll` — disables Jekyll processing so the files ship byte-for-byte.

## Editing

Change `index.html`, commit, push. GitHub Pages publishes from the default branch automatically.

The palette lives in the `:root` block at the top of `index.html` and is shared across all of the
projects on this account, so a colour change there should be mirrored in `table-kit.css` if the
theme is meant to stay consistent.

## Notes

- Motion is gated behind `prefers-reduced-motion`.
- Layout is tested down to 360px width; below that the stack list collapses to one column.
- All sample figures on the page are illustrative.

## License

The written content is copyright Eli Mattar. The HTML, CSS and JavaScript are MIT — see `LICENSE`.
