# 3D Website & Portfolio Prompt Library

Copy-paste ready prompts strictly designed for **3D websites, Apple-style scrollytelling launches, and 3D developer/brand portfolios**.

> **Placeholder Legend:** Replace tokens in angle brackets (`<YOUR_NAME>`, `<PRODUCT_NAME>`, `<BRAND_NAME>`, `<PHONE_E164>`, `<PHONE_DIGITS>`, `<YOUR_EMAIL>`, `<FLAGSHIP_PROJECT_NAME>`) with your own public project details before running.

---

## 1. Universal Surgical 3D Website Upgrade Prompt (Non-Destructive)

Use this prompt when providing an existing 3D website or portfolio (ZIP/Repository) and you want to upgrade **ONLY the 3D animation layer** without touching analytics, branding, contacts, or uploaded galleries:

```markdown
ACT AS: Principal Creative Technologist & WebGL / Canvas Systems Architect.

PROJECT CONTEXT:
I have provided an existing 3D website or portfolio codebase (ZIP/Repository). Your task is to ONLY replace or upgrade the 3D visual animation layer with the new 3D asset, frame sequence, or procedural WebGL scene. All underlying business logic, SEO tracking, branding, and uploaded content must remain strictly immutable.

SCOPE: 3D WEBSITES & 3D PORTFOLIOS ONLY. ZERO DESTRUCTIVE REWRITES.

IMMUTABILITY & PRESERVATION RULES:
1. ZERO CHANGES to Search Console & Analytics:
   - Do NOT modify or remove Google Search Console verification meta tags, GA4/GTM scripts, tracking pixels, OpenGraph tags, or JSON-LD structured data.
2. ZERO CHANGES to Brand Identity:
   - Do NOT alter Brand/Developer Name, Taglines, Typography fonts, Favicons, or SVG/PNG Logos.
3. ZERO CHANGES to Contact & Conversion Channels:
   - Do NOT modify Phone numbers (`tel:`), WhatsApp links (`wa.me`), Email links (`mailto:`), or Social links.
4. ZERO CHANGES to Uploaded Media & Core Logic:
   - Do NOT delete, rename, or break existing uploaded images, gallery lightboxes, audio engines, routing, or booking forms.
5. STRICT COLOR & EDGE BLENDING FIDELITY:
   - Retain all existing CSS variables and background colors.
   - Match the 3D `<canvas>` clear color and container background strictly to the host section CSS background hex; apply a soft radial edge-feathering mask if frame edges differ slightly.

TARGET MODIFICATION (3D ANIMATION LAYER ONLY):
1. Restrict edits purely to the 3D Hero / Scrollytelling / Animation controller component(s) and WebGL fallback utilities.
2. Wrap WebGL canvases in a `WebGLErrorBoundary` and listen for `webglcontextlost`.
3. Enforce battery-safe mobile rendering (`360px+`):
   - Cap DPR (`Math.min(window.devicePixelRatio, 2)`; `<= 1.5` under `768px`).
   - Pause offscreen rendering via `IntersectionObserver`.
   - Use dirty-frame skipping (Canvas scrubber) and full GPU `dispose()` on unmount.
   - Respect `prefers-reduced-motion: reduce` with a static hero keyframe fallback.

OUTPUT:
Apply only surgical modifications to the 3D layer and run typecheck + production build checks to verify zero regressions.
```

---

## 2. Apple-Style `#050505` Scrollytelling 3D Product Website Prompt

Use this prompt after extracting 30 FPS image sequence frames (`public/frames/frame_0001.jpg`, etc.) or pairing with a Three.js disassembly showcase:

```markdown
ACT AS: Awwwards-Level Creative Developer & Brand Experience Director specializing in React, TypeScript, Vite, Tailwind CSS, GSAP/Lenis, and hardware-accelerated 3D scroll storytelling.

THE TASK:
Build an Apple-level scrollytelling 3D product website for <PRODUCT_NAME> by <BRAND_NAME>. As the user scrolls from 0% to 100%, a sticky full-viewport HTML5 `<canvas>` scrubs seamlessly through a 3D disassembly and reassembly sequence synchronized with editorial storytelling beats.

VISUAL DIRECTION:
- Primary Background: #050505 (identically matched with frame backgrounds + radial edge feathering)
- Elevated Glass Surface: #0A0A0C (`rgba(255,255,255,0.08)` borders)
- Accent Gradient: #0050FF (Electric Blue) -> #00D6FF (Cyan)
- Typography: Space Grotesk / Inter display headings + readable body ink (`rgba(255,255,255,0.62)`)

NAVIGATION (APPLE-STYLE):
- Ultra-minimal fixed navbar: transparent at scroll `0`, transitions smoothly to dark frosted glass (`rgba(5,5,5,0.75)` + `backdrop-blur-md`) on scroll.
- Left: <BRAND_NAME> wordmark; Center: Overview, Engineering, Specs, Gallery; Right: Gradient CTA button.

SCROLL STORYTELLING BEATS (~320vh–400vh Sticky Canvas):
- 0%–15% (Hero Intro): Assembled hero beauty shot, rim-lit silhouette, centered headline + primary CTA.
- 15%–40% (Engineering Reveal): Outer shell begins separating to expose precision internal engineering (left-aligned copy).
- 40%–65% (Core Technology): Peak exploded technical diagram highlighting key specs (right-aligned copy).
- 65%–85% (Materials & Craft): Lighting accents and performance specs breakdown.
- 85%–100% (Reassembly & CTA): Components glide cleanly back into iconic hero pose + final conversion CTA.

PERFORMANCE & ENGINEERING GUARDRAILS:
- Manage packages with `pnpm`; split heavy motion/3D bundles in `vite.config.ts`.
- Preload frames keyframe-first (frame 1 + every 8th keyframe first, bounded batching with `onerror` fallback).
- Implement dirty-frame skipping and `IntersectionObserver` pausing so idle frames do not burn mobile battery.
- Support `prefers-reduced-motion: reduce` (static frame 1) and `360px+` mobile touch scrolling.
```

---

## 3. 3D Interactive Developer Portfolio Prompt (With Portrait Image & Mobile CTA)

Use this prompt to generate a complete **3D Developer / Creative Technologist Portfolio** with your profile image and instant mobile lead routing:

```markdown
ACT AS: Awwwards-Level Creative Developer & Three.js UI Architect.

TASK:
Build an interactive, Apple-style 3D Developer Portfolio in React + TypeScript + Vite + Tailwind CSS + Three.js + GSAP ScrollTrigger + Lenis (managed with `pnpm`, with manual Vite chunk splitting for `three` and `gsap`/`lenis`).

CENTRALIZED IDENTITY & CONTACT (`src/data/siteConfig.ts`):
- Developer Name: "<YOUR_NAME>" (Monogram: "<INITIALS>")
- Role: "<YOUR_ROLE>"
- Location & Availability: "<CITY_COUNTRY> • Available for Remote & Freelance"
- Profile Image: "public/images/profile.webp" inside a GPU-accelerated `ProfileTiltCard3D` component in the Hero (clean `object-cover` framing + initials fallback on error)
- Direct Mobile & Lead Conversion:
  * Clickable Phone CTA (`tel:<PHONE_E164>`)
  * Pre-filled 1-Tap WhatsApp CTA (`https://wa.me/<PHONE_DIGITS>?text=...`)
  * Direct Email (`mailto:<YOUR_EMAIL>`) and GitHub/LinkedIn links

3D & SCROLL ARCHITECTURE:
1. Sticky Apple Glassmorphism Navbar (`StickyGlassNavbar`): Transparent at top, frosted `#050505` glass after scroll.
2. Hero 3D Canvas (`Hero3DCanvas` wrapped in `WebGLErrorBoundary`): Studio `PMREMGenerator` (`RoomEnvironment`) metallic-glass centerpiece + single-draw-call `InstancedMesh` starfield seamlessly blended on `#050505` with desktop pointer, mobile touch, and scroll-tilt response.
3. Scroll-Linked Exploded Engineering Showcase (`ExplodedStack3D`, ~240vh): Four translucent 3D architectural layers separating smoothly on scroll (UI Surface -> WebGL Motion -> Backend/API -> SEO/Performance Core) synchronized with developer metrics.
4. Featured 3D & Web Case Studies: Showcase <FLAGSHIP_PROJECT_NAME> and supporting builds with desktop/mobile previews and a lazy-loaded Case Study Modal (Problem -> Solution -> Tech Stack -> Outcomes).
5. Resilience & QA: Clamp DPR <= 2 (`<= 1.5` mobile), pause offscreen WebGL via `IntersectionObserver`, handle `webglcontextlost`, dispose all Three.js resources cleanly, respect `prefers-reduced-motion`, and run `pnpm run typecheck && pnpm run build` cleanly.
```

---

## 4. AI Image & Video Generation Prompts (For Frame-Scrubbing 3D Sites)

Use these paired prompts in your preferred image generator (keeping camera angle and lighting locked), then interpolate Frame A -> Frame B with an image-to-video model:

### Frame A: Hero Assembled Shot
```text
Ultra-premium flagship product photography of <PRODUCT_NAME>, suspended in a three-quarter hero angle over a pure deep black #050505 seamless studio void. Subtle electric blue and cool white rim lighting tracing sleek metallic and matte textures. Shot on 85mm f/1.8 lens, shallow depth of field, studio reflections, 8K photorealistic commercial render, zero text, zero clutter, generous dark margins.
```

### Frame B: Exploded Technical View
```text
Exploded technical diagram view of the exact same <PRODUCT_NAME> at the identical camera angle and deep black #050505 seamless studio background. Every internal component cleanly separated and floating in precise axial alignment—precision drivers, copper coils, circuit boards, structural aluminum frames, and glass optics. Matching studio rim lighting, hyper-realistic 8K industrial design render, zero text labels, zero annotations.
```

### Video Transition Prompt (Frame A -> Frame B)
```text
Smooth slow-motion 3D disassembly animation transitioning seamlessly from the assembled product hero shot into the aligned exploded technical view. Precision mechanical buoyancy, zero camera shake, subtle rim light reflections, pure #050505 black background, 30fps Apple-style product reveal.
```
