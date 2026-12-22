---
name: immersive-website-builder
description: Builds award-style, cinematic, scroll-driven websites with WebGL/3D hero objects, huge editorial typography, smooth scrolling, and dark or monochrome art direction. Use this skill whenever the user asks for a premium, Awwwards-style, immersive, cinematic, 3D, scroll-animated, or "wow" website, landing page, agency site, portfolio, product site, or developer-tool site, or says "make it look like [Fine System / Studio Finity / Holodomor Hall / indx]". Use it even if they only say "make a cool modern website" and quality matters.
---

# Immersive Website Builder

Build websites that feel like interactive films, not templates. Every site made with this skill has: one dominant hero visual, oversized type, scroll-driven choreography, and one consistent art direction.

## Workflow

1. **Pick an archetype** (see below) from the user's brand/industry. If the user didn't specify, choose and state it in one line. Do not ask more than one question.
2. **Define the Design Tokens** first (palette, 2 fonts, spacing scale, easing). Put them in CSS variables in `:root`. Never hardcode colors later.
3. **Scaffold** with the default stack (below).
4. **Build sections in order**: Loader, Hero, Statement, Showcase, Services/Features, Proof, CTA, Footer.
5. **Add motion last**, using the motion rules below.
6. **Run the QA checklist** before saying done. Fix failures, don't report them.

## Default stack

- Vite + vanilla JS/TS (or Next.js if the user already uses it)
- `gsap` + `ScrollTrigger` for scroll choreography
- `lenis` for smooth scroll, synced to GSAP ticker
- `three` for the hero object (or `ogl` for lighter shaders)
- `splitting` or manual span-splitting for text reveals
- Fonts via Fontshare / Google Fonts, self-host if possible

See `references/recipes.md` for copy-paste code for Lenis+GSAP sync, text reveals, pinned sections, the 3D hero, the custom cursor, and the loader.

## The four archetypes (derived from reference sites)

### A. Industrial Light 3D (ref: Fine System)
- **Palette**: cool white/silver gradients `#e9eef2 → #b8c4cc`, ice-blue glow `#4cc9ff`, one warm accent (orange `#ff7a1a`) for buttons and step numbers.
- **Type**: wide grotesk (Plus Jakarta / Manrope / Inter Tight) for the headline, mixing roman with *italic* on the key phrase ("Innovation Begins *with Deburring.*"). Small secondary line in a second script/language if relevant.
- **Hero**: single floating hero object (cube/part/product) with rim-light glow and a soft floor reflection. Object reacts to scroll: rotates, dissolves to particle noise, then the page transitions to white geometric (low-poly triangle) texture.
- **Sections**: sticky text left, large product render right; numbered process steps in a circular orbit/arc with orange numbered nodes; photo cards with rounded top corners; horizontal-scroll article carousel with a progress bar; "Company / FAQ" as big half-width split tiles with circular arrow buttons.
- **Nav**: logo left, language pill + "MENU" + circular hamburger button right.

### B. Editorial Dark Studio (ref: Studio Finity)
- **Palette**: near-black `#0a0a0a`, off-white `#e8e6e1`, pure white sections for contrast flips. Mostly monochrome.
- **Type**: high-contrast serif display, ALL CAPS, very large and centered (Canela / PP Editorial / Cormorant / Instrument Serif) plus a mono font (JetBrains Mono / Geist Mono) for body and labels.
- **Hero**: grayscale WebGL (particle tunnel, ribbon, chrome 3D logo-star). Headline is one sentence, centered.
- **Sections**: black to white flip for "Selected Work" with floating, parallaxed, blurred image cutouts that drift behind the giant title and sharpen on hover; services as a numbered list (`01/06`) with title left, description and tag pills right; footer CTA with a rotating chrome 3D object and a small "Human / AI" toggle.
- **Nav**: only a small round grey menu button, top center. Menu opens a full-screen overlay with an ASCII or particle-text visual.
- **Cursor**: pill that says "View works →" on project hover.

### C. Cinematic Storytelling (ref: Holodomor Hall)
- **Palette**: black, charcoal, bone white, desaturated cool grays. No accent color.
- **Type**: elegant serif (Cormorant / Newsreader) for chapter titles, centered; tiny uppercase sans for chrome (chapter numbers in roman numerals, dates, captions).
- **Experience**: a single continuous 3D/2.5D space (e.g. a dark hall) the camera moves through as the user scrolls. Each scroll step is a "scene" with one line of text fading in over a photo/video plate. Chapter counter at bottom (1 · 13 · 14 · 15 · 16). Hold-to-interact moments ("press and hold to light the candle").
- **Details**: film grain, vignette, slow fades (900 to 1400 ms), optional ambient audio toggle ("SOUND" in nav), top nav in tiny caps: `LANG · SOUND · CONTENTS · SOURCES · TEXT`.
- **Tone**: restraint. No bouncy easing, no bright colors, no gimmicks.

### D. Technical Terminal (ref: indx)
- **Palette**: black `#050505`, light gray text `#b8b8b8`, retro-OS grays `#c0c0b8`, one strong blue `#1a22ff` and a mint status green `#5cffb0`.
- **Type**: large neutral grotesk for headlines ("Search. Ask. Observe."), monospace for UI and labels, all-caps micro labels.
- **Hero**: dotted/ASCII wireframe sphere or particle globe, with a floating "news" window in retro-OS chrome (title bar, border, drop shadow).
- **Sections**: live-looking product UI as the content: dashboards with radial charts, heatmaps, radar charts and status chips (`READY`, `PINNED`); draggable retro windows over black; a marquee strip of feature chips (".NET and C#", "MCP server", "Self-hosted") under the hero; pricing as three windowed cards (gray / blue / blue).
- **Details**: `Pause motion` toggle bottom-left, section labels in brackets `[■] The engine`, thin 1px frame lines.

## Universal rules (apply to every archetype)

**Typography**
- Headline `clamp(3.5rem, 11vw, 12rem)`, line-height 0.9 to 1.0, letter-spacing -0.02em to -0.04em.
- Exactly two font families. Pair display + mono, or display + neutral sans.
- Mix one emphasized word per headline (italic, or different font weight), never more.
- Body text max 62ch, 16 to 18px, lots of whitespace.

**Layout**
- 12-column grid, generous margins (`clamp(20px, 4vw, 64px)`).
- Sections are full viewport (`100svh`) at least for hero and statements.
- Alternate dark and light sections only once or twice for dramatic contrast (e.g. dark hero to white work section).

**Motion**
- Smooth scroll with Lenis (`lerp: 0.08`).
- Easing: `power3.out` for entrances, `power2.inOut` for transitions. Never default linear.
- Text reveal: split to lines or chars, animate `yPercent: 110 → 0` inside an `overflow:hidden` mask, stagger 0.04 to 0.08s.
- Pin the hero for 1 to 2 viewport heights and drive the 3D object's rotation/scale/dissolve from scroll progress.
- Parallax images at different speeds (`yPercent: -15` to `15`).
- Page loader: counter or logo reveal under 2.5s, then the hero text animates in.
- Hover: magnetic buttons, cursor morph, image distortion on project cards.
- Respect `prefers-reduced-motion`: disable pinning, parallax and WebGL animation; show static layout.

**3D / WebGL**
- One canvas, fixed, behind the content (`position: fixed; inset: 0; z-index: 0`), page content on top.
- Cap `devicePixelRatio` at 2. Pause rendering when the tab is hidden.
- Use `MeshPhysicalMaterial` with env map (RoomEnvironment or HDRI) for chrome/glass; add a bloom or rim light for glow.
- If no 3D model is provided, build the hero from primitives (cube, torus, icosahedron, particles) plus shader material. Never leave a placeholder box with default material.
- Provide a static image/CSS-gradient fallback if WebGL fails.

**Assets**
- Never use broken external image URLs. Use generated images, inline SVG, CSS gradients, or procedural canvas textures.
- Videos: `muted playsinline loop`, poster image, under 4 MB.

**Content**
- Write real, specific copy for the user's business. No lorem ipsum, no "Your Company Here".
- Headline is a short promise or statement (5 to 9 words). Subline explains in one sentence.

## Responsive
- Mobile: disable pinning on screens under 768px if it hurts usability, replace horizontal scroll with swipe, keep the hero object but reduce particle counts by 50%.
- Test at 390, 768, 1440 and 1920 widths.

## QA checklist (must pass)
- [ ] Hero is striking in the first screenshot, with one clear focal visual
- [ ] Only two font families, tokens in CSS variables
- [ ] Smooth scroll works, no scroll-jank, ScrollTriggers refreshed after fonts load
- [ ] No layout shift when the loader exits
- [ ] 60fps on a mid laptop (check canvas size, particle count, shadow maps)
- [ ] All text readable (contrast 4.5:1 on body)
- [ ] Keyboard nav and visible focus states; menu overlay closes with Esc
- [ ] `prefers-reduced-motion` handled
- [ ] No console errors, no 404 assets
- [ ] Lighthouse performance > 80 on desktop

## Output
Deliver a runnable project: `npm install && npm run dev` works with no extra steps. Finish with a 3-line summary: archetype used, what to swap (logo, copy, images), how to run.
