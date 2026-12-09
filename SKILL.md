---
name: 3d-website-architect
description: Build, design, and surgically upgrade interactive 3D websites, Apple-style scrollytelling product launches, and 3D developer or brand portfolios using Three.js, WebGL shaders, GSAP ScrollTrigger, Lenis, and battery-safe HTML5 Canvas frame sequences. Strictly scoped to 3D websites and portfolios only.
license: MIT
metadata:
  scope: 3d-websites-only
  stack: react-typescript-threejs-gsap-lenis-canvas
  version: "2.0.0"
---

# 3D Website Architect Skill

Design, engineer, and surgically upgrade cinematic, 60fps interactive **3D Websites** and **3D Portfolios** optimized across desktop and mobile viewports (`360px+`).

---

## 1. Strict Scope Boundary (3D Websites Only)

- **Use this skill ONLY for:**
  - Apple-style scroll-linked 3D product landing pages (`0% -> 100%` scrollytelling).
  - Interactive 3D developer, creative agency, and business showcase portfolios (with Three.js scenes, 3D portrait cards, and conversion CTAs).
  - Surgical, non-destructive 3D animation upgrades inside existing React, Next.js, or Vite websites.
- **Do NOT use this skill for:**
  - 2D/3D video games, game physics engines, multi-screen video editors, or generic CRUD dashboards.

### Trigger Phrases ("When to Activate")
- *"Build an Apple-style 3D scrollytelling product website"*
- *"Create an interactive 3D developer portfolio with my photo and mobile contact buttons"*
- *"Upgrade only the 3D hero animation in this existing website without changing phone numbers, branding, or analytics"*
- *"Convert my 3D disassembly video frames into a smooth scroll canvas"*

---

## 2. Recommended Stack & Vite Bundling

Use `pnpm` for dependency management and isolate heavy 3D/motion libraries from the initial landing chunk:

```bash
pnpm add three gsap lenis lucide-react
pnpm add -D @types/three
```

In `vite.config.ts`, split `three` and `gsap` into manual chunks (or lazy-load 3D components with `React.lazy` + `Suspense`) so the hero text and CTAs paint immediately:

```ts
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        three: ['three'],
        motion: ['gsap', 'lenis'],
      },
    },
  },
}
```

---

## 3. Core Workflows

### Workflow A: Universal Surgical 3D Animation Upgrade (Non-Destructive)
Use when upgrading **only the 3D visual layer** inside an existing website or portfolio (ZIP/Repo):

1. **Absolute Immutability Lock:**
   - **NEVER modify or remove** Google Search Console verification meta tags, GA4/GTM analytics, pixels, OpenGraph metadata, or JSON-LD schemas.
   - **NEVER alter** brand/developer names, taglines, favicons, SVG/PNG logos, or typography fonts.
   - **NEVER touch** phone numbers (`tel:`), WhatsApp URLs (`wa.me`), email links (`mailto:`), or social handles.
   - **NEVER delete or break** existing uploaded galleries, audio engines, routing, booking forms, or CSS color tokens.
2. **Target Isolation:**
   - Restrict modifications strictly to the 3D hero/scrollytelling canvas component and its supporting utilities (`WebGLErrorBoundary`, `webglSupport`).
3. **Seamless Edge Blending:**
   - Match the `<canvas>` clear color and container background strictly to the host section CSS background hex (e.g., `#050505`). Apply a soft radial edge-feathering mask if frame backgrounds differ slightly from CSS.
4. **Leak-Free Cleanup:**
   - Wrap the scene in `WebGLErrorBoundary`, handle `webglcontextlost`, cancel `requestAnimationFrame`, disconnect observers, and call `dispose()` on all GPU resources.

> Copy-paste prompt: Section 1 of [prompts.md](references/prompts.md)

---

### Workflow B: Apple-Style `#050505` Scrollytelling Website (Two Engines)

| Engine | Best For | Reference Guide |
| :--- | :--- | :--- |
| **Path 1: Battery-Safe Canvas Frame Scrubber** | Photorealistic AI/Blender renders exported as a 30 FPS JPG sequence (120–240 frames) | [canvas-frame-scrubber.md](references/canvas-frame-scrubber.md) |
| **Path 2: Real-Time Three.js / WebGL** | Zero heavy video downloads, instant load, interactive parallax/touch, procedural & GLB scenes | [threejs-patterns.md](references/threejs-patterns.md) |

#### Scroll Storytelling Beats (`0% -> 100%`)
Structure sticky scroll containers (`~280vh–400vh`) around five synchronized narrative beats:
1. **`0% – 15%` Hero Entrance:** Assembled product silhouette or interactive 3D core over `#050505` with dramatic rim lighting and immediate CTAs.
2. **`15% – 40%` Engineering Reveal:** Outer layers/panels drift smoothly apart to expose internal structure or system layers (left-aligned editorial copy).
3. **`40% – 65%` Deep Craft & Core Tech:** Peak exploded diagram highlighting key engineering specs or mobile/performance craftsmanship (right-aligned copy).
4. **`65% – 85%` Feature & Work Showcase:** Glassmorphism specification cards or flagship portfolio case studies (`#0A0A0C`, `rgba(255,255,255,0.08)` border).
5. **`85% – 100%` Reassembly & Conversion CTA:** Components glide cleanly back into alignment above the final 1-tap conversion footer.

---

### Workflow C: 3D Developer & Brand Portfolio Architecture

1. **Centralized Config (`src/data/siteConfig.ts`):** Keep developer name, role, bio, `public/images/profile.webp`, `tel:`, WhatsApp `wa.me`, email, and case studies in one data module—never hardcode personal info in components or public templates.
2. **Apple-Style Sticky Glass Navbar:** Transparent at scroll `0`; transitions smoothly to `rgba(5, 5, 5, 0.75)` with `backdrop-filter: blur(16px)` after scroll.
3. **3D Hero + `ProfileTiltCard3D` + Mobile CTAs:** Combine a procedural `Hero3DCanvas` (`PMREMGenerator` studio reflections) with an accessible, GPU-accelerated `ProfileTiltCard3D` and immediate 1-tap `tel:` + pre-filled WhatsApp CTAs.
4. **Scroll-Linked Exploded Architecture (`ExplodedStack3D`):** Use Three.js + GSAP `ScrollTrigger` to separate UI, WebGL Motion, Backend/API, and SEO layers on scroll, paired with lazy-loaded `CaseStudyModal` breakdowns.

---

## 4. Visual Design Tokens

Default **Apple-Style Dark Studio** palette (retain existing theme palette under Workflow A):
- **Primary Void Background:** `#050505` (must match canvas/frame backdrop)
- **Elevated Glass Card:** `#0A0A0C` (`border: 1px solid rgba(255, 255, 255, 0.08)`)
- **Primary Ink:** `#F5F5F7` (`rgba(255, 255, 255, 0.92)`)
- **Muted Body Ink:** `rgba(255, 255, 255, 0.62)`
- **Accent Gradient:** `#0050FF` (Deep Electric Blue) → `#00D6FF` (Cyan Glow)
- **Typography:** Display (`Space Grotesk` / `Inter`, tight tracking), Body (`Plus Jakarta Sans`), Technical Metrics (`JetBrains Mono`)

---

## 5. Mandatory Pre-Delivery QA Checklist

Before reporting any 3D website or upgrade complete, verify every item below:

1. **Typecheck & Build:** `pnpm run typecheck` (`tsc --noEmit`) and `pnpm run build` exit with code `0`; `three` sits in an isolated chunk.
2. **DPR & Offscreen Pause:** Device pixel ratio clamped (`<= 2` desktop, `<= 1.5` mobile); `IntersectionObserver` pauses offscreen animation loops.
3. **Dirty-Frame Canvas Discipline:** Frame scrubber skips redundant `drawImage()` calls when eased frame index has not changed.
4. **Resilience & Disposal:** `WebGLErrorBoundary` wraps every canvas, `webglcontextlost` is handled, and geometries/materials/textures/renderers call `dispose()` on unmount.
5. **Accessibility & Reduced Motion:** `prefers-reduced-motion: reduce` displays a clean static hero state without scroll-trapping; non-WebGL static fallback preserves all copy, imagery, and CTAs.
6. **Mobile (`360px+`) Ergonomics:** Zero horizontal overflow (`overflow-x-clip`), touch/scroll interaction works without hover dependency, and `tel:` / `wa.me` / `mailto:` actions work cleanly.
7. **Immutability Audit (Workflow A):** Confirmed zero unintended edits to analytics/Search Console tags, brand names, logos, contact numbers, or existing media files.

---

## 6. Bundled Reference Guides

- **[Prompt Library](references/prompts.md)** — Surgical 3D Website Upgrade Prompt, Apple Scrollytelling Prompt, 3D Developer Portfolio Master Prompt, and AI Image/Video Prompts.
- **[Canvas Frame Scrubber Guide](references/canvas-frame-scrubber.md)** — FFmpeg extraction, AI background color-matching & edge feathering, keyframe-first preloader, and dirty-frame `ScrollFrameCanvas.tsx`.
- **[Three.js & Portfolio Patterns](references/threejs-patterns.md)** — `WebGLErrorBoundary`, `PMREMGenerator` studio Hero, `ExplodedStack3D` (GSAP ScrollTrigger + Three.js), GLB/Draco loader + `InstancedMesh`, custom GLSL backdrop, `StickyGlassNavbar`, and `ProfileTiltCard3D`.
