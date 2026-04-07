---
name: landing-from-template-codex
description: |
  Builds or iterates on a static landing page from an existing proven draft or bundled template. Use it when the user wants to continue a live landing, clone a working landing into a similar variant for another niche, or retarget copy, CTAs, demo blocks, colors, and pricing while preserving the existing conversion flow. Good triggers include: "допили лендинг", "сделай похожий лендинг", "создай второй лендинг на основе этого", "пересобери текущий HTML под другую нишу", "landing from template", "clone this landing", "continue this landing draft".
---

# Landing From Template Codex

Use this skill when there is already a landing draft, a live URL, or a known-good HTML template, and the goal is to keep its strong structure while adapting it for a new audience or offer.

This skill is optimized for:

- plain HTML/CSS/JS landing pages
- Netlify-style static deployments
- editing an existing landing without redesigning everything
- creating a sibling landing variant from a proven draft

## Source Priority

Use sources in this order:

1. The actual project files the user points to
2. A provided live URL or published draft
3. `assets/template.html` bundled with this skill

Use `assets/privacy.html` as the starting point when a matching privacy page is needed.

## Default Mode Choice

Choose the working mode early:

- `refine-current`: edit the current landing in place when the user clearly wants to improve the existing page
- `create-variant`: copy the working landing and adapt the copy for a related niche or offer

If the user wants "похожий, но другой" and does not explicitly permit overwriting, default to `create-variant`.

## First Pass

Before editing:

1. Inspect the current landing HTML and map the real sections.
2. Identify what must stay stable:
   - layout rhythm
   - typography pairing
   - motion patterns
   - CTA structure
   - pricing logic
3. Identify what changes per client:
   - brand name
   - niche and offer
   - accent color
   - hero copy
   - pains and proof
   - dialogs
   - demo cards
   - pricing details
   - legal/operator details

Ask only for inputs that are truly missing and risky to invent. Prefer inferring from the existing landing, user context, demo bot, or linked draft before interrupting.

## Execution Workflow

### 1. Build a section map

Use [sections.md](references/sections.md) to map the current page into reusable blocks.

Do not rewrite the whole page if only a few sections need retargeting.

### 2. Lock the visual system

Use [design-system.md](references/design-system.md) to set or preserve:

- accent color
- neutral background and dark sections
- heading/body font pairing
- CTA emphasis

Keep the visual DNA unless the user explicitly asks for a new design direction.

### 3. Decide the template source

- If the current draft is already strong, duplicate that file and adapt it.
- If the current draft is broken or off-direction, start from `assets/template.html`.

When creating a variant, preserve the best parts of the working draft rather than falling back to a more generic template.

### 4. Retarget content carefully

Update in this order:

1. `<title>`, logo, nav CTA
2. hero label, headline, subheadline, primary/secondary CTA
3. pain section and stat block
4. solution section
5. how-it-works steps
6. dialogs JS and bot identity
7. demo cards
8. pricing
9. footer and privacy data

Founders can stay unchanged only if the landing still represents the same team. If the variant is for a different operator or white-label client, replace or hide that section instead of silently keeping stale identities.

## Content Rules

- Keep copy concrete and sales-relevant. Avoid generic AI claims.
- Reuse the conversion logic of the original page, not just its visuals.
- Preserve responsive behavior and existing animations unless they hurt clarity.
- Keep dialogs believable: imperfect human input, precise bot responses.
- Search for stale niche terms in both HTML and JS before finishing.
- Do not leave broken or mismatched Telegram handles, domains, demo links, or privacy details.

## Verification

Before finishing:

- verify there are no leftover placeholders or stale business names
- verify CTA targets are consistent across nav, hero, demo, pricing, and footer
- verify dialogs match the new niche and offer
- verify the pricing section matches the promise in hero and pain blocks
- verify the mobile layout still works
- verify privacy/legal text is either updated or clearly marked as pending

## Output

Deliver:

- the edited landing file or the new variant file
- any privacy file created or updated
- a short list of remaining manual replacements, only if something could not be inferred safely

## Resources

- [design-system.md](references/design-system.md)
- [sections.md](references/sections.md)
- `assets/template.html`
- `assets/privacy.html`
