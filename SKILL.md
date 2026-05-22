---
name: brand-kit-capture
description: Capture reusable brand identity inputs for AI visuals, product photography, ad images, video ads, campaign systems, and creative briefs. Use when Codex needs to turn a website, product page, brand deck, logo, screenshots, references, or client notes into a compact visual brand kit for repeatable generation or design work.
---

# Brand Kit Capture

## Core Rule

Capture the brand once, then reuse it across all creative outputs. A brand kit should be compact enough to paste into a prompt and specific enough to prevent generic visuals.

## Inputs To Gather

Prefer real sources:

- Website or product page.
- Logo.
- Product photos or hero images.
- Social feed examples.
- Brand deck or style guide.
- Existing ads.
- Founder/client notes.

If sources are missing, ask for the smallest missing asset that affects visual fidelity.

## Brand Kit Fields

Use this structure:

```text
Brand name:
Category:
Audience:
Offer or product:
Logo usage:
Primary colors:
Secondary colors:
Typography direction:
Photo style:
Composition patterns:
Tone of voice:
Materials/textures:
Do:
Do not:
Reusable visual phrases:
```

Keep fields short. Avoid generic phrases like "modern and clean" unless grounded in observed details.

## Extraction Guidance

From a website, extract:

- Brand name and tagline.
- Product category and top benefits.
- Dominant colors and accent colors.
- Logo placement and lockup style.
- Photography style: studio, lifestyle, editorial, clinical, playful, premium, raw UGC.
- Type feel: geometric, serif, condensed, rounded, editorial, technical, luxury.
- Recurring layouts: centered packshot, large headline, split product/use case, testimonials, ingredient callouts.

From social or ads, extract:

- Hook style.
- Framing.
- Creator/presenter vibe.
- Text overlay style.
- Pace and density.
- Proof types.

## Use In Creative Work

Before generating or briefing assets, prepend the compact brand kit and state which parts are fixed:

```text
Use this brand kit as fixed context. Preserve product fidelity, brand colors, and tone. Vary only the hook and scene.
```

When outputs drift, revise the brand kit with stricter `Do not` constraints instead of adding a longer prompt.
