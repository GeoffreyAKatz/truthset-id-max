# Truthset · ID Max — 2026 GTM Strategy

Static site. Every page is a self-contained HTML file: no build step, no
dependencies, no framework. Fabric Media, August 2026.

    /                        landing — deck, builder, PDF
    /deck/                   the deck, 27 slides
    /builder/                the deck builder (sort, edit, export PDF)
    /ID-Max-GTM-Strategy.pdf 27-page leave-behind
    /v/<date>/               frozen snapshot of each version
    /ds/truthset-mark.js     the truth{set} wordmark web component
    netlify.toml             headers + redirects, no build command

## Wiring it to Netlify (once)

1. Push this repo to GitHub (private).
2. Netlify → **Add new site → Import an existing project** → pick the repo.
3. **Build command:** leave empty. **Publish directory:** `.`
4. Deploy, then **Site configuration → Change site name** →
   `truthset-id-max-gtm` — the site lands at
   `https://truthset-id-max-gtm.netlify.app`.

After that, every push to `main` redeploys. Push to any other branch and Netlify
builds a deploy preview on its own URL, which is the review gate before the live
site moves.

## Adding a version

The static deck is the authoring source; the builder is generated from it.

1. Edit `v/<newdate>/deck-source.html` (or the previous snapshot's source).
2. Re-run the acceptance tests before anything else — `document.fonts.check`
   **and** a width comparison against `serif`, then `scrollHeight - 1080 === 0`
   on every slide, then the `.pg` sequence. Fonts that failed to load make every
   other measurement meaningless.
3. Regenerate the single-file deck, the builder and the PDF.
4. Copy the three into `/deck/`, `/builder/`, the PDF at root, and freeze a copy
   under `/v/<newdate>/`.
5. Update the version and archive links on `index.html`.
6. Commit as `deck: <date> — <what changed>` and push.

Two traps that have already cost hours, both written up in the project's
`ID-MAX-GTM-DECK-2026-08-13.md`:

- A literal `$$` in inlined JS collapses to `$` when the replacement is a string
  rather than a function. It kills the builder with one cryptic console line.
- Verify over `http://`, never `file://`. On a file origin Chromium withholds
  `localStorage` and the engine swallows the error, so edits appear to save and
  never do — and a `file://` webfont is blocked from an http page, which silently
  puts every geometry measurement on fallback metrics.

## Note on visibility

The site is public and unlisted: `robots.txt` disallows everything and
`netlify.toml` sends `X-Robots-Tag: noindex`. It is not password-protected —
anyone with the URL can read it, including the slides that footnote Truthset's
internal ID Max documents.
