---
name: gpt-image-ui-assets
description: Use this skill when a frontend task asks for premium, artistic, boutique-tech, Japanese cute, Chinese-style, luxury, editorial, atmospheric, or highly designed UI/background/decorative assets generated with gpt-images-2 and then implemented in a real web UI. It is for turning generated image assets into shared frontend theme assets, CSS tokens, and React/HTML usage, not merely producing a mockup.
---

# GPT Image UI Assets

## Purpose

Use this workflow to generate production-usable UI imagery first, then wire it into the actual frontend. The preview, selector, and main UI must share the same assets and tokens so the implemented screen matches the generated visual direction.

## When To Trigger

Use this skill when the user asks for frontend UI assets or visual themes with phrases such as:

- high-end design, premium, luxury, boutique technology, editorial, artistic, cinematic
- Japanese cute, kawaii, soft toy-like, anime-inspired without character IP
- Chinese style, ink wash, jade, lacquer, porcelain, guochao, festival atmosphere
- generated backgrounds, hero skins, decorative image layers, preview cards, theme thumbnails
- "use GPT image 2/gpt-images-2 to generate assets and apply them to the frontend"

Do not use it for ordinary CSS-only styling unless generated bitmap assets are part of the requested outcome.

## Core Rule

Generate assets meant for the real frontend, not a screenshot-like mockup. Most assets should contain no text, fake data, charts, buttons, inputs, logos, or UI controls. The exception is a preview card or selector thumbnail whose purpose is to show a composed miniature theme.

Preview images must not live only in a theme selector. The actual main UI must use the same source assets, palette tokens, shadows, overlays, and surface treatment.

## Workflow

1. Inspect the current frontend
   - Identify the real screens, layout constraints, component hierarchy, chart/canvas areas, and existing theme/token system.
   - Find the gap between any existing preview image and the actual rendered UI.
   - Decide what image types are needed: background, decorative layer, hero/section skin, preview card, pattern, texture, or empty-state illustration.

2. Generate frontend-ready assets with `gpt-images-2`
   - Prompt for the exact asset role and aspect ratio needed by the UI.
   - Request no text, no fake data, no controls, no device frames, and no finished website mockup unless generating a preview card.
   - Prefer layered, crop-safe compositions with usable negative space where UI content will sit.
   - Generate separate assets when background, ornaments, and preview cards have different constraints.

3. Store assets in the project
   - Use `public/theme-assets/<theme-or-feature>/` for web apps unless the project has an established asset convention.
   - Use descriptive, stable filenames such as `hero-bg.webp`, `surface-texture.webp`, `ornament-top-right.png`, `preview-card.webp`.
   - Optimize format and dimensions for the intended use. Use WebP/JPEG for photographic or painterly backgrounds, PNG/SVG only when transparency or vector precision is needed.

4. Wire assets into shared frontend tokens
   - Add or update CSS variables/theme tokens for image URLs, dominant colors, gradients/overlays, surface colors, borders, shadows, and chart colors.
   - Point both preview UI and main UI at the same token values.
   - In React/HTML, reference tokens or a single theme config object rather than duplicating asset paths in isolated components.

5. Implement the UI
   - Apply background and decorative assets to the real screen or section, not only to thumbnails.
   - Preserve readability with overlays, scrims, blur layers, or surface tokens.
   - Keep chart and canvas containers explicitly sized so they do not render blank.
   - Ensure image assets do not create layout shifts; set dimensions, aspect ratios, object-fit, and responsive crop rules.

6. Verify in browser
   - Run the project build/test commands used by the repo, commonly `npm run build`, `npm test`, or targeted checks.
   - Open the app in a browser and screenshot the actual main screen, not only the selector.
   - Test theme switching if themes exist.
   - Check desktop and mobile viewports.
   - Confirm preview, selected theme, and main UI visually match.
   - Confirm charts/canvases are visible and nonblank.

## Prompt Patterns

### Background

Ask for a crop-safe environmental or abstract background with the product's mood, no text, no interface controls, and clear negative space for foreground UI. Include aspect ratio and safe zones, for example "wide 16:9 dashboard background, darker quiet center-left for cards, ornamental detail along outer edges."

### Decorative Layer

Ask for isolated ornaments, transparent background when needed, and a position target such as top-right corner, bottom edge, divider, halo, motif cluster, paper grain, textile pattern, porcelain edge, neon glass accent, or soft kawaii sticker-like shape. Avoid text and fake buttons.

### Preview Card

Only preview cards may show a miniature composed UI impression. Ask for a thumbnail that communicates the theme's colors, materials, and mood, but avoid readable labels, fake metrics, and misleading controls. The preview card should be a representation of the same assets/tokens used by the real UI.

### Hero Or Section Skin

Ask for imagery that frames real content rather than replacing it: strong visual identity around edges, intentional empty areas, compatible contrast, and no embedded copy. Mention the section's actual purpose, such as finance dashboard hero, onboarding panel, analytics section, product card band, or settings page header.

## Implementation Checklist

- Assets live under `public/theme-assets/...` or the repo's existing public asset path.
- CSS/theme tokens include image URLs and the visual palette derived from the generated assets.
- Selector preview and main UI share the same theme config/tokens.
- No generated background/ornament contains text, fake data, fake controls, or screenshots of UI.
- Preview cards are clearly thumbnails and do not become the only place where the generated art appears.
- Desktop and mobile crops are intentional.
- Charts/canvases remain visible, sized, and nonblank after theming.
- Build/test and browser screenshot verification are completed or explicitly reported if blocked.
