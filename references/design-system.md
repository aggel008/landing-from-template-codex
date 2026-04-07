# Design System

Use this reference to preserve the visual DNA of the base landing while changing only what should vary by client or niche.

## Core Tokens

```css
:root {
  --bg:     #EDEBE7;
  --dark:   #141414;
  --orange: #D14B1E;
  --text:   #111111;
  --muted:  #6B6B6B;
  --border: #D4D0CA;
}
```

## What Usually Changes

### `--orange`

This is the main brand accent and the first token to adapt.

Guidelines:

- prefer a saturated accent, not a washed-out pastel
- check readability on `--dark`
- keep the accent strong enough for buttons, tags, counters, and highlights

Safe niche examples:

| Niche | Direction | HEX |
|------|------|-----|
| Medicine, dentistry | Blue | `#1E6BD1` |
| Barbershop, men's care | Green / khaki | `#3A7D44` |
| Beauty, nail | Rose | `#C14B8A` |
| Legal services | Deep blue | `#1B3A6B` |
| Fitness | Yellow-orange | `#E8A020` |
| Food delivery | Red | `#C42020` |

### `--bg` and `--dark`

Change these only when the whole art direction needs to move.

Defaults work well because:

- the warm neutral background supports editorial spacing
- the dark sections create contrast for pain, dialogs, demo, founders, and footer

## Typography

The base template relies on:

- `Bebas Neue` for headlines, logo, large numbers
- `Inter` for body, buttons, UI copy

Keep this pairing unless the user explicitly wants a different typographic system.

## Accent Usage

When you change `--orange`, check all places that inherit it:

- headline accents
- nav CTA and major buttons
- pain numbers
- step numbers
- demo tags
- pricing bullets and guarantee border
- founder avatars and founder CTA accents
- dialogs carousel active dot

## Background Grid

The warm dot-grid background is part of the template feel:

```css
background-image: radial-gradient(#C2BDB5 1px, transparent 1px);
background-size: 16px 16px;
```

If you materially shift `--bg`, re-check the dot color so it still reads as subtle structure rather than noise.
