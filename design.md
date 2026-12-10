# Takoform site design

Specification site for `takoform.com/v1` styled after W3C Technical Reports and
IETF RFCs, targeting protocol implementers, contract authors, and operators.

## Visual system

- **Palette:** Monochrome dark theme (`appearance: "force-dark"` in
  `website/.vitepress/config.mts`, tokens in `website/.vitepress/theme/custom.css`):
  `#0a0a0a` canvas, `#111111` code blocks, `#ffffff` headings/links, `#f5f5f5`
  primary ink, `#a3a3a3` secondary ink, `#262626` hairline rules.
- **Typography & layout:** Local VitePress sans/monospace stacks, upright
  headings with tabular numerals, ~68-72ch reading measure, hairline-bordered
  tables, square blockquotes, hanging-indent code wrapping (`code-wrap.mjs`),
  and responsive table code wrapping (`breakTableCode`) down to 320px. No
  external fonts, decorative animations, or marketing chrome.
- **Navigation:** Flat top bar (`Specification`, `Parts`, `Conformance`), left
  sidebar TOC, right page outline, `overflow-x: clip`, >=44px touch targets,
  and visible `:focus-visible` outlines.

## Routes

The site is English-only:

- `/` (`HomePage.vue`): title, `takoform.com/v1` summary, metadata `<dl>`,
  specification table (single-page edition + six parts with `target="_blank"`
  raw Markdown links), short `POST /v1/resources` example, and links to
  `/conformance/` and `/site`.
- `/spec/v1/all`: single-page concatenation of all six parts for continuous
  reading and in-page search.
- `/spec/v1/`: multi-part specification mirrors; raw Markdown is served at
  `/_source/v1/*.md` with `target="_blank" rel="noopener"` (enforced by
  `checkDistLinks()`).
- `/conformance/`: black-box HTTP probe, reference Host, and coverage usage.
- `/site`: canonical source links and license colophon.

Retired routes (`/start/`, `/model/`, `/client/`, `/host/`, `/authoring/`,
`/glossary`, and `/en/*` aliases) 301-redirect in `website/public/_redirects`
to `/spec/v1/*`. Generated mirrors under `website/spec/v1/` and
`website/public/_source/v1/` are built deterministically by `scripts/site.mjs`.
