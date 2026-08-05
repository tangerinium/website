# Tangerinium website build out

Date: 2026-08-06

## Goal

Replace the single holding page at tangerinium.nz with a small site that presents
Tangerinium as a software and services company, and makes it obvious that we are
available for work. Three specialisms: digital platforms, mobile app design, and AI.

Small is deliberate. The site needs enough substance to be credible to a prospective
client, and no more.

## Constraints

- Static HTML on GitHub Pages. No build step, no framework, no JavaScript required
  for the site to work.
- Deployment is the existing `.github/workflows/static.yml`, which uploads the whole
  repository. Nothing about the pipeline changes.
- Copy is written in New Zealand business English.
- No em dashes anywhere in the copy.
- No invented clients, metrics, team members, or credentials. The only verifiable
  proof we hold is the shipped BTHome Monitor iOS app.

## Structure

| Path | File | Purpose |
| --- | --- | --- |
| `/` | `index.html` | Hero and positioning, three capability teasers, BTHome case study card, contact call to action |
| `/services/` | `services/index.html` | The three specialisms in depth, plus how we engage |
| `/contact/` | `contact/index.html` | Email link, location, current availability |
| `/bthome/` | unchanged | Existing app support and FAQ site |

`/bthome/` keeps its own inline stylesheet. Refactoring it onto the shared stylesheet
is out of scope for this work.

## Shared stylesheet

New file `assets/site.css`, linked by the three new pages. One stylesheet, CSS custom
properties for the palette, light and dark handled by `prefers-color-scheme`.

Palette:

```
--bg      #fffdfb   warm off white     dark: #14100d
--fg      #1a1512   warm near black    dark: #f2ece6
--muted   #6b6058                      dark: #a89e94
--accent  #f7955d   existing brand orange
--border  #ece3da                      dark: #2c241d
```

Type: IM Fell Great Primer is retained for the wordmark only, carried over from the
current holding page. Body and headings use a system sans stack so no additional web
font is loaded.

The circle motif from the holding page recurs as a subtle decorative element so the
new site reads as the same brand.

## Voice

First person plural. Tangerinium is a boutique studio in Wellington. Copy is
confident and concrete without implying a large bench of staff. It describes the kinds
of problems we solve and how we work, rather than listing clients we cannot name.

## Copy production

Three subagents write in parallel against a shared brief covering voice, palette of
claims we are allowed to make, and the language rules above:

1. Home page: hero, positioning paragraph, three capability teasers, case study card
   framing, closing call to action.
2. Services page: platforms, mobile, and AI sections, plus an engagement section.
3. Contact page, plus the title and meta description for all three pages.

Their output is edited for consistency, assembled into the pages, then a dedicated
proofreading agent reviews the finished pages for New Zealand business English,
em dashes, voice consistency, and factual invention.

## Other changes

- `sitemap.xml` gains `/services/` and `/contact/`, with the root entry's `lastmod`
  and `changefreq` updated to reflect a real page.
- Each page carries its own title, meta description, canonical link, and Open Graph
  tags, following the pattern already established in `bthome/index.html`.
- Favicons reuse the existing `/favicon-16.png` and `/favicon-32.png`.

## Out of scope

- Contact form. GitHub Pages is static, so a form needs a third party endpoint. An
  email link avoids the dependency.
- Blog, CMS, analytics, JavaScript framework.
- Any change to `/bthome/`.

## Success criteria

- The three pages render correctly in light and dark colour schemes, and at mobile
  and desktop widths.
- Every internal link resolves. No link points at a page that does not exist.
- No em dash appears in any page.
- Spelling follows New Zealand convention, for example "specialise", "organisation".
- Nothing on the site asserts a fact that cannot be verified.
