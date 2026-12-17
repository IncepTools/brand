<div align="center">
  <img src="logo/lockup-2000.png#gh-light-mode-only" alt="IncepTools" width="440">
  <img src="logo/lockup-dark-2000.png#gh-dark-mode-only" alt="IncepTools" width="440">
</div>

# Brand

Logo, colour and usage guidelines for [IncepTools](https://github.com/IncepTools) — an
open-source community sponsored by **DataDack**.

Everything here is released under [CC BY 4.0](LICENSE) **except the IncepTools name and
logo themselves**, which are trademarks. See [Trademark](#trademark).

## The mark

An open-end wrench head gripping a hex nut. The ring's mouth opens to the right, echoing
the `[` of a code block — tools, and the code that builds them.

| | |
|---|---|
| Primary | [`logo/mark.svg`](logo/mark.svg) — ink ring, amber nut. Use on light backgrounds. |
| Dark | [`logo/mark-dark.svg`](logo/mark-dark.svg) — white ring, amber nut. Use on dark backgrounds. |
| Mono | [`logo/mark-mono.svg`](logo/mark-mono.svg) — inherits `currentColor`. For single-colour contexts: embroidery, etching, favicons under 16px. |

## Lockups

| File | Use |
|---|---|
| [`logo/lockup.svg`](logo/lockup.svg) · [`-dark`](logo/lockup-dark.svg) | Default. Mark + wordmark + "BUILD IN THE OPEN". |
| [`logo/lockup-sponsored.svg`](logo/lockup-sponsored.svg) · [`-dark`](logo/lockup-sponsored-dark.svg) | Co-branded. Mark + wordmark + "by DataDack". Use wherever the sponsorship should be explicit: conference slides, sponsor walls, the org profile header. |

PNG renders at 2000px wide sit beside each SVG.

## Colour

| Token | Hex | Use |
|---|---|---|
| Ink | `#0F141A` | The ring, body text, dark surfaces |
| Amber | `#E8871E` | The nut, accents, rules |
| Paper | `#FFFFFF` | Light surface |
| Surface | `#F4F5F7` | Light panels, code blocks |
| Muted | `#5A6472` | Secondary text on light |
| Dim | `#9AA4B2` | Secondary text on dark |

**Amber is not a text colour.** `#E8871E` on white is ~2.6:1 — below the WCAG AA 4.5:1
threshold for body text. Use it for the mark, fills, rules and large display type only;
use Ink or Muted for anything a person has to read.

## Clear space and minimum size

- **Clear space:** one nut-width (⅕ of the mark's height) on every side. Nothing else in it.
- **Minimum size:** 16px for the mark, 120px wide for a lockup. Below 16px, use
  [`favicon/favicon-16.png`](favicon/favicon-16.png) rather than scaling the SVG — it is
  pixel-hinted.

## Don't

- Don't recolour the nut. Amber is the only accent.
- Don't rotate the mark — the mouth always opens right.
- Don't add effects: no gradients, shadows, bevels, outlines.
- Don't stretch, condense, or re-space the wordmark.
- Don't set the wordmark in another typeface and call it the logo.
- Don't put the mark on a busy photograph without a solid plate behind it.

## Assets

```
logo/      mark, lockups (SVG + 2000px PNG), avatars (500px)
favicon/   16, 32, 48, 64, 180, 512 px PNG
social/    1280×640 repository social preview card
```

### Typeface

The lockup SVGs reference a system sans stack (`-apple-system`, `Segoe UI`, Helvetica,
Arial). Text is **not** converted to outlines, so a machine without those fonts will
substitute. For anything going to print or to a third party, **ship the PNG**, not the SVG.

### Inlining the SVGs

The mark uses an SVG `<mask>` to cut the wrench mouth. The mask `id` is unique per file,
but if you inline more than one of these into a single HTML document, rename the ids so
they don't collide.

## Trademark

The IncepTools name and logo are trademarks. You may use them to refer to the project —
in a blog post, a talk, a "built with IncepTools" badge. You may not use them to imply
endorsement of your product, as part of your own product's name or logo, or in a way that
suggests you are IncepTools.

If you aren't sure, [open an issue](https://github.com/IncepTools/brand/issues) and ask.

---

<sub>IncepTools is sponsored by <b>DataDack</b>.</sub>
