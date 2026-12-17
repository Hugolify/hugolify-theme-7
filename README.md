# hugolify-theme-7

Theme 7 for Hugolify: deep wine, raspberry and peach, DM Sans for the text and Manrope for the headings, flat and square surfaces (buttons, cards, dropdowns, FAQ, badges: no radius, no shadow), block headings on two columns (surtitle and title at the start, text and buttons at the end), a dark footer. Suits corporate and B2B sites, companies with a network of local branches.

## Install

Edit `config/_default/module.yaml`.

This module styles **hugolify-theme-design-system** only (CSS + design tokens), it has no SASS layer. Declare it **first**, before the section modules, the core theme and the design system: its mounts have to shadow theirs (the placeholders of the design system, the empty `head/preload.html` of the core).

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-7/v2

  # Section modules, for instance
  - path: github.com/hugolify/hugolify-theme-posts/v2
  - path: github.com/hugolify/hugolify-theme-services/v2

  # Core theme
  - path: github.com/hugolify/hugolify-theme/v2

  # Styling
  - path: github.com/hugolify/hugolify-theme-design-system
```

**Minimum versions:**

- @uncinq/css-components **1.33.0** and @uncinq/component-tokens **1.16.0** or later, in the site's `node_modules`. Run `npm update` in a site that installed older ones
- hugolify-theme-design-system **1.53.0** or later: it loads the palette set by `params.palette` (hugolify-theme-palettes, imported by this module)

Built and checked against hugolify-theme v2.88.1, hugolify-theme-design-system 1.52.5, hugolify-theme-posts v2.9.2 and hugolify-theme-services v2.3.0, with Hugo v0.172.3.

Update with `hugo mod get github.com/hugolify/hugolify-theme/v2@latest` (same for the section modules).

### What the theme sets

Besides the CSS, the module ships:

- `hugo.yml`: imports hugolify-theme-palettes, `palette: wine`, and `css.darkmode: false`. The palette does not follow the visitor's OS, which keeps the dark theme of @uncinq/design-tokens asleep
- `layouts/_partials/head/preload.html`: preloads the upright DM Sans and Manrope faces

Use the `dark` theme on the hero and on some blocks to get the full look: the theme is designed around dark wine sections alternating with pale ones.

## Palette

The colours come from [hugolify-theme-palettes](https://github.com/hugolify/hugolify-theme-palettes), imported by this module: **wine** by default (deep wine, raspberry and peach on a warm stone grey, from [this coolors palette](https://coolors.co/461220-8c2f39-b23a48-fcb9b2-fed0bb)). Another palette of the module in the site's `config/_default/params.yaml`:

```yml
palette: navy
```

The theme reads semantic colours only, plus three of its own:

| Token | Role |
|---|---|
| `--color-accent-on-dark` | surtitles, focus and arrows on dark blocks, dark heroes and the footer (from the palette) |
| `--color-accent-on-light` | the same on highlight, light and white blocks, where the accent can fall under 4.5:1 (from the palette) |
| `--color-accent-context` | the accent of the theme's own rules, remapped per themed block (see below) |

### Accessibility

Checked with axe-core (WCAG 2.2 A and AA, contrast) on the 62 pages of the `v2-demo-theme-7` branch of hugolify-template (home, every block example in every theme, section listings, a place, a person), with each of the 10 palettes of hugolify-theme-palettes: no contrast issue. Hovering the 327 links and buttons of the themed blocks: none either.

- The accent is too dark on dark surfaces: dark blocks, dark heroes and the footer switch surtitles, focus rings and arrows to `--color-accent-on-dark`.
- The accent can fall under 4.5:1 on a tinted ground (wine-600 reads 4.2:1 on peach): highlight, light and white blocks take `--color-accent-on-light` for surtitles and the theme's accents.
- Primary buttons flip to white on dark blocks, dark heroes and in the footer, so they never sit dark on dark.
- The theme's own accents (latest list hover and arrows, CTA arrows, timeline, comparison rule, quote mark, contact card) read `--color-accent-context`: the light accent on dark, the deep one on light, text colour on accent and neutral, so nothing turns accent on accent or vanishes on hover. Checked by hovering the links and buttons of the themed blocks of the demo. `--color-accent` itself is left alone, the design system's accent buttons keep white on the accent.
- Accent and neutral backgrounds are mid tones: their muted text (70% of the text colour in the design system) takes the full text colour; the timeline labels and markers take the text colour there.
- The role of a testimonial's author reads `--color-text-muted`, raised on accent and neutral, instead of 70% of the quote colour.
- In every themed block the FAQ (`details`) and `<pre>` take the card veil of the theme: the design system gives them the theme's text colour on the page background, white on near-white in a dark block.
- Surtitles, footer titles and the footer bottom line are 12px at least.
- Focus ring 2px, in the accent, or its light tint on dark surfaces.
- Form fields get a 3:1 border (`--form-color-border`); the hairline `--color-border` stays for cards and rules.
- No faux italic: quotes are set upright, Manrope has no italic face.
- The arrows of the CTA links and of the latest list are hidden from assistive technologies (`content: '→' / ''`), the link text stays the accessible name. Their motion stops under `prefers-reduced-motion`.

## Components

Hand-written CSS lives in `assets/css/theme/`, imported by `assets/css/theme.css`:

- `layouts/header.css`: white header with a hairline (an inset shadow, no extra height), small bold menu links (accent on hover), a highlighted item (`is_highlighted` in `data/menu/header/primary.yml`) as an outlined square button. Its buttons are compact (0.75rem padding) so the header stays within `--header-height` (84px), the distance the design system slides it up when scrolling down
- `layouts/footer.css`: dark footer, uppercase column titles, solid muted colour. From `--tablet-wide` the brand takes 1.5 share and every other column one share, whatever their number: the information column follows the brand, the navs get the room on the right
- `components/heading.css`: block headings on two columns from `--tablet-wide`, CSS only, on the core markup: surtitle above the title at the start, text above the CTAs at the end, both stacks aligned on their bottom. A grid with named row lines does it (`[a] 1fr [b] auto [c] auto [d] auto [e]`): the text spans the flexible top track, so a long text never opens a gap between the surtitle and the title; `:has()` hands the rows of a missing piece over. The title stays against the surtitle: a one-line title next to buttons ends a few pixels above them. Below `--tablet-wide`, in blocks aligned center or end, in the latest and selected blocks in list layout (heading and list already side by side there) and in the call-to-action block (see below), the stock stacked heading
- `components/comparison.css`: comparison items as cards (white, hairline, flat); the highlighted one gets a darker border and an accent rule on top (an inset shadow, so its content stays level), and a square uppercase badge: deep wine on light, light wine on dark, inverted on accent and neutral
- `components/contact-card.css`: the contact card of a place or a person (hero) as a white square card with a hairline and an accent rule on top, its title as a small uppercase label
- `components/details.css`: FAQ flat and square, the border darkens on hover instead of a shadow
- `components/cta.css`: CTA groups with 20px between buttons (30px when a link sits in the group) instead of 10px; a CTA as a link (`link: true`), bold, underlined by a rule with some air, an accent arrow that moves on hover
- `components/hero.css`: short rule before the hero surtitle
- `components/item.css`: cards, white surface, hairline border, no radius nor shadow, border darkens on hover; the date of a post shares the content inset; the place and category of a job (jobs-places, jobs-categories) at the size of the metas
- `components/quote.css`: upright semi-bold quotes with a large accent opening mark; the quote block aligned to the start; testimonials as square cards (white, or the card veil of a themed block), wider slides in a carousel, carousel buttons kept in the gutter of a full-width block; testimonials in list layout as rows between hairlines, the author at the start and the quote at the end, on the columns of the heading
- `components/themes.css`: themed blocks and heroes. Dark (`dark`, `black`, and the footer): light wine surtitles and focus, white buttons. Light (`highlight`, `light`, `white`): deep wine surtitles back (the design system greys them), white cards, borderless on highlight and light, with their hairline on white. Accent and neutral: stronger muted text. All of them: FAQ and `<pre>` on the card veil
- `components/blocks/block-cta.css`: set apart from a paragraph: a thick accent rule opens the block, the title at page-title size and, from `--tablet-wide`, the heading at the start and the buttons at the end, bottom-aligned, like a hero. Centered or end-aligned blocks stay stacked
- `components/blocks/block-datas.css`: key figures in large Manrope, each one set off by a hairline on its start side
- `components/blocks/block-latest.css`: latest and selected in list layout (`ui.layout: list`), one row per page between hairlines, title in the heading font, an arrow that moves on hover
- `components/blocks/block-paragraph.css`: from `--tablet-wide`, the paragraph on two columns like the headings, the heading at the start and the text, notes and CTAs at the end, both from the top. Only in the default container width, `large` and `full`; `medium`, `small` and blocks aligned center or end keep it stacked
- `components/blocks/block-paragraph-list.css`: each paragraph opens on a hairline
- `layouts/main.css`: a single entry with an empty body (a place with an address only) drops the section padding of `main`, no blank band before the breadcrumb
- `pages/entry.css`: single place and person: the hero follows its content instead of the fixed hero height, the two columns end on the same line from `--tablet`; the address of a place set off by a hairline; the places of a person as a labelled list between hairlines
- `components/blocks/block-timeline.css`: step labels (years) as large Manrope figures and small square markers in the accent on a hairline; horizontal from `--tablet-wide`, one column per step

And among the tokens:

- `semantic/radius.json` and `semantic/shadow.json`: `--radius-control`, `--radius-surface` and `--shadow-surface` at none, so every control and surface is square and flat; `components/badge.json`, `code.json`, `reference.json` (the reference badge of a job, on the muted background instead of the cool grey of the design system), `details.json`, `dropdown.json`, `pagination.json`, `press.json` do the same where the design system sets a radius or a shadow of its own (`base/code.css` for `<pre>`, which reads none)
- `semantic/typography.json`: `--max-width-heading` at 40ch (50ch in the design system), Manrope at heading sizes reads better on short lines
- `components/block-editorial.json`: a full-width editorial (`ui.grid: full`) keeps the vertical padding of the other blocks, where the design system sets it to 0

## Fonts

DM Sans (variable, weights 100 to 1000, normal and italic) and Manrope (variable, weights 200 to 800, normal), latin subset, are self-hosted from `static/assets/fonts/`. They are licensed under the SIL Open Font License 1.1, see `OFL-dm-sans.txt` and `OFL-manrope.txt`.

## Documentation

- [Hugolify documentation](https://www.hugolify.io/docs/)
- [Design modules](https://www.hugolify.io/docs/customization/design/)

## Design tokens

The design-system layer is authored as [DTCG](https://www.designtokens.org/) token files under `assets/tokens/theme/` and compiled to custom properties with [Style Dictionary](https://styledictionary.com/):

```bash
npm install
npm run build
```

This writes `assets/css/tokens/theme/**.css` plus the `assets/css/tokens/theme.css` barrel, both committed: Hugo reads the generated CSS, never the JSON. Run it after touching any token file, and never edit the generated CSS by hand: the next build overwrites it.

These tools only build the tokens here, a site never needs them: `hugo mod npm pack` reads `package.hugo.json`, which lists no dependency, instead of `package.json`.

Values that are design decisions belong in a token file, not in the CSS.

## Releasing

Tags are `v`-prefixed (`v1.0.0`).

```bash
npx release-it
```

## Licensing

Hugolify is free for personal or commercial projects (MIT license)
