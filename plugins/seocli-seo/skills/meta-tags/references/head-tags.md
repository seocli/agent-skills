last_verified: 2026-12-30
volatile: true

# Head tags and structured data

`[G]` Google primary source, `[O]` Open Graph protocol, `[S]` schema.org (ids in Sources); `[H]` default.

## Title

- One `<title>` per page, descriptive and concise, distinct from the other pages; no repeated words, no
  boilerplate; brand it briefly. [G:title]
- Google sets no length limit; the title link is cut to fit the device width. Google may build the title
  link from other sources too: main visual title, headings, `og:title`, link text. So keep title, `h1` and
  `og:title` about the same thing. [G:title]

## Description

- A short, relevant summary of this page, written for a person, not a list of keywords; a different one per
  page. No length limit; the snippet is cut to fit the device. Google writes snippets mainly from the page
  content and uses the description when it describes the page better. [G:snippet]

The server check flags a title under 15 or over 60 characters and a description under 50 or over 160. Those
are the thresholds of the check, not Google limits: stay inside them so the second check is clean.

## Canonical

- One `rel="canonical"` in `<head>` (elsewhere it is not accepted), absolute URL, self-referencing on the
  canonical page. No conflicting canonicals from other techniques, and JavaScript must not change it. [G:canonical]

## Open Graph

Not checked by the server: this is the skill's own check.

- Basic properties: `og:title`, `og:type`, `og:image`, `og:url`, as `<meta property="…" content="…">`. [O]
- `og:url` is the canonical URL of the object. Optional: `og:description` (one or two sentences),
  `og:site_name`, `og:locale` (`language_TERRITORY`, default `en_US`); for the image `og:image:width`,
  `og:image:height`, `og:image:alt`. [O]
- Use absolute URLs; an image that exists in the project or that the user names, never an invented one. [H]

## JSON-LD

The server check only finds invalid JSON and blocks without context or type: completeness is the skill's own
check.

- JSON-LD is the recommended format. Markup must be a true representation of the page: nothing that readers
  cannot see, nothing misleading, no fake reviews. [G:sd]
- Every required property of the chosen feature must be there, or the page is not eligible; use the most
  specific type; put the markup on the page it describes; images in it must be crawlable. Display is never
  guaranteed. [G:sd]
- Mark up only content visible to people. [S]
- Types and required properties change: read the current documentation of the feature, and `technical-seo`
  for retired features. Fix markup that a theme or plugin already generates there; never add a second
  block. [H]

## Coherence

Title, description, canonical, Open Graph and JSON-LD use the same name, subject and URL; `og:url`, the
canonical and the JSON-LD `url` are identical; price, rating, address, author and phone only when the page or
project holds them or the user states them. Leave out what is unknown. [H]

## Sources

- title: https://developers.google.com/search/docs/appearance/title-link, accessed 2026-12-30
- snippet: https://developers.google.com/search/docs/appearance/snippet, accessed 2026-12-30
- canonical: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls, accessed 2026-12-30
- sd: https://developers.google.com/search/docs/appearance/structured-data/sd-policies, accessed 2026-12-30
- O: https://ogp.me/, accessed 2026-12-30
- S: https://schema.org/docs/gs.html, accessed 2026-12-30
