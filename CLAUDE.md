# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static marketing website for Walter's Home Improvement, a home-improvement
contractor in Jarrettsville, Maryland. The site's job is to produce phone calls
and estimate requests from local homeowners; weigh changes against that.

Plain HTML/CSS/JS. No build step, no package manager, no framework, no test
framework in the repo.

## Branches — read this before doing anything

- **`main` is the live branch.** GitHub Pages serves it at
  `https://rhowar7.github.io/dadswebsite/`.
- **`master` is stale and abandoned**, 15 commits behind `main`. It is the
  original single commit. Branching from it, or auditing it, produces work that
  does not apply to the real site. Always confirm with
  `git merge-base --is-ancestor origin/main HEAD` before starting.

The production site is GitHub Pages serving `main` at the custom domain
`https://www.waltershomeimprovement.com` (the `CNAME` file in the repo root is
what binds the domain — do not delete or edit it). With the custom domain the
site serves at the domain root, so `robots.txt` and `sitemap.xml` work as
crawlers expect and the absolute URLs in the pages are correct.
**`.htaccess` is inert on Pages** — it is kept only for a possible move to
GoDaddy cPanel hosting (its https/www canonicalization is handled by Pages
itself; its `/faq.html` 301 does not run, so that URL 404s). DNS lives in the
owner's GoDaddy account: four apex A records to GitHub Pages plus
`CNAME www -> rhowar7.github.io`.

## Running and verifying

```bash
python3 -m http.server 8080          # serve the repo root; open http://127.0.0.1:8080
```

There is no test runner. Verify changes by driving a real browser — Chromium is
under `/opt/pw-browsers/` (the version folder changes between environments;
`find /opt/pw-browsers -name chrome -type f` finds it), and
`playwright-core` can be installed into a scratch directory (not into this
repo — it has no `package.json` and should not gain one).

What is worth asserting, because each has broken here before: no `pageerror` on
any page; no 4xx for any local asset; the gallery lightbox opens on click *and*
on Enter/Space; the estimate form blocks a malformed email and an incomplete
phone; a failed send leaves the form and its contents intact. Also: every page
has an `sms:` link, and at a 375px viewport the sticky "Text a photo" button is
on screen and does not overlap the round call button.

`python3` with Pillow handles image work. Nothing else is installed by default.

## Architecture

### Everything is duplicated per page

There are no includes, partials or templates. The navbar and footer are
hand-copied into all twelve pages, so a nav change is twelve edits. Concretely:

- The phone number appears ~72 times as `tel:+14438295946`, ~28 times as
  `sms:+14438295946` (the "Text us a photo" links and the sticky text button)
  and ~51 times as the display string `(443) 829-5946`. **Changing it means
  searching for all three forms** across every `.html`.
- The footer is now identical on all twelve pages and its layout lives in
  `styles.css` (`.footer-grid`, `.footer-col`, `.footer-bottom`), so a styling
  change is one CSS edit. The *markup* is still hand-copied twelve times — a
  content change (a new link, changed hours) is still six edits. Only
  `index.html` differs: its Services link is `#services`, the others
  `index.html#services`.

Prefer adding a shared class in `styles.css` over another inline copy.

### CSS lives in three places

1. `styles.css` — the shared stylesheet.
2. Page-local `<style>` blocks in the `<head>` of `gallery.html` and
   `reviews.html`. Gallery's lightbox and filter styling lives here, invisible
   from `styles.css`.
3. Inline `style=""` attributes — pervasive, ~222 on `index.html` alone, where
   whole grid layouts are built inline. **Media queries cannot reach inline
   styles**, so a responsive fix applied in `styles.css` will silently fail on
   any element styled inline. Check which of the three governs an element
   before editing.

`.btn-outline` is white-on-transparent and only legible over the dark hero;
`.btn-outline-navy` is its light-background counterpart. Using the wrong one
produces invisible buttons.

### gallery.html

116 hand-maintained `.gallery-item` divs, each one line, categorised by
`data-category` (`bathrooms`, `kitchens`, `decks`, `siding`, `other`) and
filtered client-side by toggling a `.hidden` class. The page and the homepage
call it "100+ photos" so the count does not need editing per photo.

The gallery is presented as Walter's own work, so only his photos belong in it.
Two screenshots watermarked with other companies' sites
(excelfencinganddecking.com, patioenclosures.com) were removed in Dec 2026.
Still open for the owner to decide: `IMG_4400`–`IMG_4404` carry a Bright MLS
watermark (listing photos, likely the listing photographer's copyright) and
`IMG_4410` is a screenshot of a shower-glass company's Facebook post.

**The grid serves thumbnails, the lightbox serves originals.** Photos wider
than 700px have a 500px copy in `images/thumbs/`; the tile's `src` points at
the thumbnail and `data-full` at the original. `showCurrent()` reads
`data-full` first and only falls back to `currentSrc` for the smaller photos
that never got a thumbnail. **If you add a photo, either give it both
attributes or leave it un-thumbnailed — a `src` pointing at a thumbnail with
no `data-full` shows a blurry image in the lightbox.** Regenerate with the
same recipe: Pillow, `ImageOps.exif_transpose`, 500px wide, quality 82,
progressive. Every tile also carries `width`/`height` so the grid does not
shift as photos load.

Two ordering constraints in the inline script, both of which have caused real
breakage:

- **The lightbox markup must precede the script.** The script resolves
  `#lightbox`, `#lightboxClose` etc. at parse time; if the markup comes after,
  every lookup is `null` and the binding throws, killing the rest of the script
  so clicking any photo does nothing.
- **The `?filter=` deep-link handler must run last**, after `let current` is
  initialised. It calls `applyFilter`, which assigns `current`; running it
  earlier hits the temporal dead zone and throws on any `?filter=` URL only —
  so the plain page still looks fine.

Tiles are `div`s with `role="button" tabindex="0"` and hand-wired Enter/Space
handling; they are not real buttons. The lightbox manages focus (moves in,
traps Tab across its three controls, restores on close) and reuses
`img.currentSrc` so opening a photo does not refetch it.

### Service pages

Six pages — `bathroom-remodeling.html`, `kitchen-remodeling.html`,
`decks-and-porches.html`, `siding.html`, `additions-and-sunrooms.html`,
`flooring-and-tile.html` — exist so a search for "bathroom remodel Bel Air"
can land on a page about bathrooms rather than the homepage. Roofing, painting
and basements deliberately have no page: the gallery has no photos of them,
and a thin page ranks worse than none. Add photos first, then a page.

They are generated, not hand-written: the template and per-page copy live in
the session scratchpad (`gen_services.py`), which pulls every photo from the
tiles already in `gallery.html` (thumbnail `src`, real `width`/`height`) so a
service page can never show a photo the gallery doesn't. Their layout is the
`.svc-*` block in `styles.css`. If you edit one page by hand, edit all six the
same way, or regenerate. Each carries `BreadcrumbList` + `Service` JSON-LD;
the homepage service cards link to them via `.service-link`, and they are in
`sitemap.xml`.

Two hand edits were made to all six after generation, and `gen_services.py`
predates both, so regenerating drops them unless the template gets them too:
a third CTA button (`sms:` "Text us a photo") in `.svc-cta-buttons`, and a
per-page share image in `images/og/<page>.jpg` (1200x630, built with Pillow
from that service's gallery photos, with the same navy caption band as
`images/social-share.jpg`) wired into `og:image`, `og:image:alt` and
`twitter:image`. The gallery now also has three roof photos (`IMG_2308`,
`IMG_2309`, `IMG_2330`, filed under `siding`), still too few for a roofing
page.

The copy makes only claims the site already made elsewhere (46 years, MHIC
#16421, free on-site estimate, one-business-day callback, the materials named
on the homepage cards). Do not add specifics — prices, brands, timelines,
guarantees — without the owner supplying them.

### estimate.html

Six fields — name, phone, work type, town/ZIP, email, description — of which
the first four are required. Email is deliberately optional: a contractor calls
back, and demanding an address costs leads. `timeline` and the old
"Online Form / Call Now" tab switcher were removed for the same reason. Keep
the field count down; every field added is a lead lost.

**No third-party script.** The form posts JSON to Formspree
(`https://formspree.io/f/xgawggqe`) with `fetch`. The previous EmailJS
integration failed silently in production for months — its Gmail OAuth token
expired, EmailJS returned `412 Gmail_API: Invalid grant`, and because EmailJS
only relays and never stores, every lead in that window ceased to exist.
Formspree records the submission before emailing it, so a delivery failure is
recoverable from its dashboard. Do not reintroduce a CDN-loaded form library.

The payload uses human-readable keys (`Name`, `Phone`, `Work needed`,
`Town or ZIP`, `Details`) because Formspree prints them verbatim as the labels
in the email. A field literally named `email` sets Reply-To, and is omitted
entirely when the customer leaves it blank. `_subject` sets the subject line;
`_gotcha` is a hidden spam trap Formspree honours.

The form carries a real `action` and `method="POST"`, so it still submits
correctly if the page's JavaScript never runs — that is why the `<noscript>`
block no longer hides it. It is also `novalidate`, so all validation is
hand-rolled: invalid fields are collected into an array, each gets a message
in a `role="alert"` element, and the first is focused. A send failure must keep
the form and its contents and show `#formError` — never hide the form, which
discards the lead.

### Analytics

Cloudflare Web Analytics, added as a `type="module"` beacon before `</body>` on
all twelve pages. The token in the snippet is a site identifier, not a secret. It
sets no cookies, so the site needs no consent banner — do not add anything that
does without revisiting that. Only one beacon snippet may render per page.

The beacon is the site's only third-party script. It is deliberately harmless
if it fails: `type="module"` defers it, and a suite check loads every page with
the beacon blocked to confirm nothing else breaks. Do not let anything
load-bearing move onto a CDN — see the estimate form's history above.

### images/

224 files plus `images/thumbs/` (35 generated gallery thumbnails) and
`images/og/` (6 service-page share images), only ~113 originals referenced. Presence in `images/` does not mean a page
uses it. Check with a grep across the HTML before assuming a file is live or
safe to delete. Roughly 60% of gallery photos are small (~206px) Facebook
downloads displayed larger than their true size; resizing cannot fix that, only
re-exporting from originals can.

## Deploying

The owner has given standing approval to deploy small changes — copy tweaks,
fixes, anything the suites cover — without asking each time, provided the
browser suites pass first. Anything structural (new pages, changed services or
pricing, the form's wiring) still gets confirmed before it goes live.

Deploying is merging to `main` — GitHub Pages publishes it automatically within
a couple of minutes. The repo is built by Jekyll (there is no `.nojekyll`), and
`_config.yml` lists the files kept out of what gets served: the one-off Python
scripts, the `.bat` wrappers, the internal `.md` guides and this file. They
used to be readable at `https://www.waltershomeimprovement.com/<filename>`.
**Add any new script or internal note to that `exclude` list**, and still keep
anything genuinely sensitive off `main` entirely — an exclude is not a secret
store.

If the site ever moves to cPanel-style hosting, the upload package is a curated
subset, not the whole repo: the twelve `.html` files, `styles.css`, `nav.js`,
`robots.txt`, `sitemap.xml`, `.htaccess`, `CNAME` excluded, and only the images
the pages actually reference.

The image scripts themselves are unreliable history: several are duplicates of
each other, and they were run without Pillow installed, which silently produced
byte-identical copies rather than optimised images. Do not trust them as
evidence that any image was processed.
