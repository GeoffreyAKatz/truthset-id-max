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

Repo: `github.com/GeoffreyAKatz/truthset-id-max`
Site: `app.netlify.com/projects/truthset-id-max-gtm` → `https://truthset-id-max-gtm.netlify.app`

1. Netlify → the `truthset-id-max-gtm` project → **Site configuration → Build &
   deploy → Link repository** → pick `GeoffreyAKatz/truthset-id-max`.
2. **Build command:** leave empty. **Publish directory:** `.`
3. Branch to deploy: `main`.

After that a push to `main` is the deploy. Push to any other branch for a deploy
preview on its own URL, which is the review gate before the live site moves.

After that, every push to `main` redeploys. Push to any other branch and Netlify
builds a deploy preview on its own URL, which is the review gate before the live
site moves.

## Adding a version

The static deck is the authoring source; the builder is generated from it.

1. Edit `v/<newdate>/deck-source.html` (or the previous snapshot's source).
2. Re-run the acceptance tests before anything else — `document.fonts.check`
   **and** a width comparison against `serif`, then `scrollHeight - 1080 === 0`
   on every slide, then the `.pg` sequence. Fonts that failed to load make every
   other measurement meaningless. The same run also asserts that every slide has
   speaker notes, that each ends with a `Sources:` line, that no note references
   a slide by position or number, and that no em dash has crept back in.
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

## House rules that the tests enforce

- **Notes travel with the slide.** `data-speaker-notes` is an attribute on the
  `<section>`, so reordering, hiding or deleting a slide moves or removes its
  notes and its attribution with it. Nothing needs re-syncing by hand.
- **Never write a note that names a position** ("the slide before", "slide 12").
  A note that references position breaks silently the first time the deck is
  reordered, which is the one thing the builder makes easy.
- **A duplicated slide inherits its source line.** Duplicating for a new purpose
  means rewriting both the notes and the `Sources:` line.
- **No em dashes.** Colon where what follows explains what precedes, comma for a
  parenthetical, `|` for a label and its value.
- **Typographic apostrophes and quote marks only.** `’` and `“ ”`, never the
  straight ASCII forms, in slide copy and in speaker notes. The test run fails
  the deck if a straight one appears.
- **The notes drawer opens by default in preview.** The transform strips
  `tb-nc` from `<body>` and starts the toggle on "Done editing". The drawer is
  hidden on the sort screen either way, and `--tb-band-bot` already accounts for
  its 168px, so nothing is occluded.

## Note on visibility

The site is public and unlisted: `robots.txt` disallows everything and
`netlify.toml` sends `X-Robots-Tag: noindex`. It is not password-protected —
anyone with the URL can read it, including the slides that footnote Truthset's
internal ID Max documents.
