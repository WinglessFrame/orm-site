# ORM Network — marketing site

Marketing website for **ORM Network Technologies Limited**, an online reputation
management (ORM) company. The site explains what ORM is, builds trust and turns
visitors into enquiries. Every section carries one idea:

> We manage what people find, read and think about your brand online.

## Stack

Plain HTML and CSS. No build step, no JavaScript, no third-party requests.

The visual language follows the
[apple-design skill](https://github.com/dickwu/apple-design-skill) (MIT): its
web-build track, its token sheet and Apple's Human Interface Guidelines.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Structure

```
index.html            single page, all sections
css/tokens.css        colours, type scale, spacing, radii, motion (light + dark)
css/base.css          reset, typography, focus ring, skip link, reduced motion
css/layout.css        container, sections, glass header, footer
css/components.css    buttons, sentiment chips, grouped list, form fields
css/sections.css      hero, services, ORM cycle, metrics, contact
assets/favicon.svg    brand mark (search lens with a check)
```

## Page outline (from the brief)

1. **First screen** — "We shape what the internet says about your brand.",
   one line of directions (monitoring · reviews · search results · crisis
   response) and a Contact Us button. A before/after brand search card is the
   signature element.
2. **Services** — eight services, from monitoring and sentiment analysis to
   reputation in AI search.
3. **How online reputation management works** — the cycle monitoring →
   analysis → response → strengthening, then what we manage: brand,
   product, company.
4. **What we measure** — five indicators, plus a plain "what we don't
   promise" note (no "we delete 100% of negative content").
5. **Contact** — "Find out what the internet says about your brand." and an
   enquiry form.
6. **Footer** — legal name, company registration number, registered address.

## Design decisions

- **System font stack**, iOS type scale and semantic colour names from the
  skill's token sheet. No embedded system fonts (`typography.md › Using
  system fonts`).
- **Accent stays system blue**: it is the colour of a link in search results,
  the material the company works with.
- **Glass only on the header**, the navigation layer; content stays on solid
  backgrounds (`materials.md › Liquid Glass`). Reduced transparency gets a
  solid header.
- **Sentiment is never colour alone**: every chip has a symbol and a word
  (`accessibility.md › Vision`).
- **Light and dark follow the system**, with no switch on the page
  (`dark-mode.md › Best practices`).
- **No JavaScript**: the compact menu is `<details>`, and the Before/After
  segmented control is two radio inputs.
- **Touch targets are at least 44 × 44 px**, focus is always visible, and
  motion stops under `prefers-reduced-motion`.

### Contrast (WCAG, skill rule: 4.5:1 for all text)

Checked with the skill's `scripts/contrast.mjs` against `css/tokens.css`:
all 14 standard pairs pass in light and dark mode (lowest 4.58:1). Extra
pairs added for this site:

| Pair | Light | Dark |
| --- | --- | --- |
| Positive text on positive chip | 4.61:1 | 7.20:1 |
| Negative text on negative chip | 5.01:1 | 5.63:1 |
| White on prominent button, hover | 5.87:1 | 5.86:1 |

## Contact form

The site is static, so the form posts to `/api/contact`. Before launch, point
the form's `action` in `index.html` at your form handler (your backend, or a
form service).

## Wording

These terms appear across the site: reputation, trust, mentions, reviews,
sentiment, search results, crisis, monitoring, brand perception, AI search.

## Design variants

Four designs with the same approved copy. The bar at the bottom switches
between them; it is plain links, so each design has its own shareable URL.

| Switcher | Path | Design skill | Idea |
| --- | --- | --- | --- |
| Apple | `/` | apple-design | The original |
| Impeccable | `/variants/impeccable/` | impeccable | Press-cuttings bureau: mentions clipped and pasted on slips |
| Pro Max | `/variants/ui-ux-pro-max/` | ui-ux-pro-max | Trust & Authority: navy, bento grid, before and after side by side |
| Frontend | `/variants/frontend-design/` | frontend-design | Search rank shown as type size and width |

Each variant is one `index.html` and one `style.css`, so a rejected design can
be deleted as a folder. Until one is chosen, a copy change must be made in all
four pages. The three new pages are `noindex`. To remove the switcher, delete
`css/switcher.css`, its `<link>` and the `<nav class="switcher">` block.

Variant fonts are self-hosted from Google Fonts under the SIL Open Font
License: Besley, Libre Franklin, Lexend, Source Sans 3, Mona Sans.
