# Antigravity Skills

Free skills, prompts and templates for building with AI. Everything here comes from my build-with-me videos.

## Immersive Website Builder

A skill that makes your AI agent build cinematic, scroll-driven websites: a 3D hero object, huge type, smooth scrolling and one consistent art direction. It does this instead of the usual template-looking page.

**Demo (37 sec):** [Watch on YouTube](ADD_YOUR_VIDEO_LINK_HERE) · or open `demo/immersive-website-demo.mp4`

### What's in this repo

```
antigravity-skills/
├── README.md
├── immersive-website-builder.zip          # the skill, ready to unzip
├── immersive-website-builder/
│   ├── SKILL.md                           # instructions the agent follows
│   └── references/
│       └── recipes.md                     # copy-paste code (Lenis, GSAP, Three.js)
└── demo/
    └── immersive-website-demo.mp4
```

The zip and the folder contain the same files. Use whichever is easier.

---

## Install (2 minutes)

You need **Antigravity** and **Node.js 20 or newer**.

### Option A: for one project only
Run this from your project's root folder.

```bash
mkdir -p .agents/skills
unzip immersive-website-builder.zip -d .agents/skills/
```

Windows (PowerShell):

```powershell
mkdir .agents\skills
Expand-Archive immersive-website-builder.zip -DestinationPath .agents\skills
```

### Option B: for every project
Copy the `immersive-website-builder` folder into your global skills folder:

| OS | Path |
|---|---|
| Mac / Linux | `~/.gemini/config/skills/` |
| Windows | `%USERPROFILE%\.gemini\config\skills\` |

### Check it worked
The final structure must look like this, with `SKILL.md` directly inside the skill folder:

```
.agents/skills/immersive-website-builder/SKILL.md
.agents/skills/immersive-website-builder/references/recipes.md
```

If the agent doesn't pick it up, restart Antigravity or open a new chat. Skill paths can change between versions, so check the [Antigravity skills docs](https://antigravity.google/docs/skills) if yours differs.

---

## Use it

The agent sees the skill's name and description and loads it when your request matches. You can also call it by name. Copy-paste this and swap in your own details:

```
Use the immersive-website-builder skill.
Build a website for [business / brand] in [city].
Archetype: [Industrial Light 3D / Editorial Dark Studio / Cinematic Storytelling / Technical Terminal].
Write real copy for the business. No lorem ipsum.
```

If you skip the archetype, the agent picks one and tells you which.

### The 4 archetypes

| Archetype | Look and feel | Good for |
|---|---|---|
| **Industrial Light 3D** | Cool silver/white, ice-blue glow, one orange accent, a floating 3D product that reacts to scroll | Manufacturing, hardware, product sites |
| **Editorial Dark Studio** | Near-black and off-white, giant serif caps, mono body text, parallax image cutouts | Agencies, portfolios, studios |
| **Cinematic Storytelling** | Black and bone white, slow fades, film grain, chapter-by-chapter scroll | Stories, brand films, launches |
| **Technical Terminal** | Black, retro-OS windows, mono type, blue and mint accents, live-looking dashboards | Dev tools, SaaS, AI products |

### Example prompts

```
Use the immersive-website-builder skill. Build a portfolio site for an AI automation engineer in Lucknow. Editorial Dark Studio, chrome 3D hero, real copy about voice agents and n8n workflows.
```

```
Use the immersive-website-builder skill. Landing page for a developer tool that monitors n8n workflows. Technical Terminal archetype, retro-OS windows, pricing as three windowed cards.
```

```
Use the immersive-website-builder skill. Product site for a precision CNC parts maker. Industrial Light 3D, a floating part that rotates and dissolves on scroll.
```

### Run the result

```bash
npm install
npm run dev
```

Then open the local address it prints, usually `http://localhost:5173`.

---

## What the skill does for you

- **Stack:** Vite, GSAP + ScrollTrigger, Lenis smooth scroll, Three.js
- **Order of work:** design tokens first, then sections (Loader → Hero → Statement → Showcase → Services → Proof → CTA → Footer), and motion last
- **Rules it enforces:** two font families only, colours as CSS variables, one dominant hero visual, `prefers-reduced-motion` support, a fallback if WebGL fails, no broken image links
- **QA checklist before it says "done":** readable contrast, no console errors, no layout shift after the loader, 60fps target, keyboard navigation, Lighthouse performance above 80 on desktop

## Recipes (`references/recipes.md`)

Copy-paste code you can use even without the skill:

1. Lenis + GSAP ScrollTrigger sync
2. Masked line reveal for headlines
3. Pinned hero that drives a 3D object
4. Chrome hero object in Three.js
5. Custom cursor pill ("View works →")
6. Loader: counter, then reveal
7. Horizontal scroll carousel with progress bar
8. Film grain + vignette
9. Retro-OS window

---

## Make it yours

Before you publish, swap these:

- **Logo, copy and images.** The skill writes placeholder copy based on your prompt, so replace it with your real content.
- **Colours and fonts.** Change the CSS variables in `:root`.
- **Hero object.** It's built from primitives by default. Replace it with your own 3D model if you have one.

The archetypes are art directions, not templates to copy. Use your own brand, words and assets, and don't clone someone else's site.

## Troubleshooting

| Problem | Fix |
|---|---|
| Custom cursor lags or freezes while scrolling | Tell the agent: "Let GSAP `quickTo` control the cursor position, remove any CSS transform/transition on it, and update it on Lenis's scroll event." |
| Animations start in the wrong place | Refresh ScrollTrigger after fonts load: `document.fonts.ready.then(() => ScrollTrigger.refresh())` |
| Janky on a laptop | Lower the canvas size and particle count, and keep pixel ratio at 2 or less |
| Pinned sections feel bad on phones | Disable pinning under 768px and use swipe for horizontal sections |
| Agent doesn't use the skill | Name it in your prompt, check the folder path, and open a new chat |

## Questions

Drop them in the comments on the video. If something breaks, tell me your Node version and paste the console error.
