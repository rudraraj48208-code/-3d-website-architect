# Canvas Frame Scrubber Guide (Apple-Style 3D Scrollytelling)

Production pipeline for converting AI or Blender 3D disassembly videos into a battery-safe, zero-seam HTML5 `<canvas>` scroll experience.

---

## 1. Extract 30 FPS Frames & Fix Near-Black AI Backgrounds

AI video tools often render backgrounds as `#08080C` or slightly lifted dark gray instead of pure `#050505`, causing a visible rectangular seam against `#050505` pages.

### Standard 30 FPS Extraction (FFmpeg)
```bash
mkdir -p public/frames
ffmpeg -i hero-animation.mp4 -vf "fps=30,scale=1920:-2" -q:v 2 public/frames/frame_%04d.jpg
```

### Crush Near-Black Noise Toward `#050505` (If Seams Appear)
```bash
mkdir -p public/frames
ffmpeg -i hero-animation.mp4 \
  -vf "fps=30,scale=1920:-2,eq=brightness=-0.02:contrast=1.06" \
  -q:v 2 public/frames/frame_%04d.jpg
```

> **Also combine with CSS edge feathering** inside `ScrollFrameCanvas` below (`radial-gradient` overlay) so edges dissolve invisibly on any screen brightness or gamma profile.

---

## 2. Battery-Safe Dirty-Frame `ScrollFrameCanvas.tsx`

Key production upgrades over naive loops:
- **Keyframe-first preloading:** Loads frame `1` and coarse stride (`step = 8`) immediately for instant visual readiness, then streams the remaining frames in bounded concurrent batches with `onerror` resilience.
- **Dirty-frame skip:** Skips `ctx.drawImage()` completely when eased frame index matches the last drawn frame (`Math.abs(target - current) < 0.01`).
- **Offscreen pause:** Uses `IntersectionObserver` so `requestAnimationFrame` sleeps when the sticky canvas is scrolled out of view.
- **Edge-feathering vignette:** Softly blends outer edges into `#050505` with zero rectangular borders.

```tsx
import React, { useEffect, useRef, useState } from 'react';
import { getOptimalDpr, prefersReducedMotion } from '../utils/webglSupport';

interface ScrollFrameCanvasProps {
  frameCount: number;
  framePath: (index: number) => string; // e.g., (i) => `/frames/frame_${String(i).padStart(4, '0')}.jpg`
  scrollProgress: number; // Normalized 0 -> 1 from sticky parent container
  backgroundColor?: string;
  fit?: 'contain' | 'cover';
  featherEdges?: boolean;
}

export const ScrollFrameCanvas: React.FC<ScrollFrameCanvasProps> = ({
  frameCount,
  framePath,
  scrollProgress,
  backgroundColor = '#050505',
  fit = 'contain',
  featherEdges = true,
}) => {
  const wrapperRef = useRef<HTMLDivElement | null>(null);
  const canvasRef = useRef<HTMLCanvasElement | null>(null);
  const imagesRef = useRef<(HTMLImageElement | null)[]>([]);
  const targetFrameRef = useRef(0);
  const currentFrameRef = useRef(0);
  const lastDrawnFrameRef = useRef(-1);
  const needsRedrawRef = useRef(true);
  const isVisibleRef = useRef(true);
  const wakeLoopRef = useRef<() => void>(() => {});
  const [loadedCount, setLoadedCount] = useState(0);

  // 1. Keyframe-first progressive batched loader
  useEffect(() => {
    let active = true;
    const loaded: (HTMLImageElement | null)[] = new Array(frameCount).fill(null);
    imagesRef.current = loaded;
    lastDrawnFrameRef.current = -1;
    needsRedrawRef.current = true;
    setLoadedCount(0);

    // Order: Frame 1, every 8th keyframe, then all remaining frames
    const priorityOrder: number[] = [1];
    const seen = new Set<number>([1]);
    for (let i = 9; i <= frameCount; i += 8) {
      priorityOrder.push(i);
      seen.add(i);
    }
    for (let i = 2; i <= frameCount; i++) {
      if (!seen.has(i)) priorityOrder.push(i);
    }

    let cursor = 0;
    const MAX_CONCURRENT = 6;

    const loadNext = () => {
      if (!active || cursor >= priorityOrder.length) return;
      const frameNum = priorityOrder[cursor++];
      const img = new Image();
      img.decoding = 'async';

      const finish = () => {
        if (!active) return;
        setLoadedCount((prev) => prev + 1);
        loadNext();
      };

      img.onload = () => {
        loaded[frameNum - 1] = img;
        if (frameNum === 1 || Math.round(currentFrameRef.current) === frameNum - 1) {
          needsRedrawRef.current = true;
          wakeLoopRef.current();
        }
        finish();
      };

      img.onerror = finish; // Skip broken frame gracefully; renderer uses nearest loaded frame
      img.src = framePath(frameNum);
    };

    const workers = Math.min(MAX_CONCURRENT, priorityOrder.length);
    for (let w = 0; w < workers; w++) loadNext();

    return () => {
      active = false;
    };
  }, [frameCount, framePath]);

  // 2. Sync normalized scroll progress -> target frame index
  useEffect(() => {
    const clamped = Math.max(0, Math.min(1, scrollProgress));
    const nextTarget = prefersReducedMotion()
      ? 0
      : Math.round(clamped * Math.max(0, frameCount - 1));

    if (nextTarget !== targetFrameRef.current) {
      targetFrameRef.current = nextTarget;
      needsRedrawRef.current = true;
      wakeLoopRef.current();
    }
  }, [scrollProgress, frameCount]);

  // 3. Battery-safe dirty-frame render loop + ResizeObserver + IntersectionObserver
  useEffect(() => {
    const wrapper = wrapperRef.current;
    const canvas = canvasRef.current;
    if (!wrapper || !canvas) return;
    const ctx = canvas.getContext('2d', { alpha: false });
    if (!ctx) return;

    let rafId = 0;
    let isRunning = false;

    const findBestImage = (index: number): HTMLImageElement | null => {
      const exact = imagesRef.current[index];
      if (exact && exact.complete && exact.naturalWidth > 0) return exact;
      // Fallback to nearest loaded frame
      for (let offset = 1; offset < frameCount; offset++) {
        const left = imagesRef.current[index - offset];
        if (left && left.complete && left.naturalWidth > 0) return left;
        const right = imagesRef.current[index + offset];
        if (right && right.complete && right.naturalWidth > 0) return right;
      }
      return null;
    };

    const drawFrame = (index: number) => {
      const width = canvas.clientWidth;
      const height = canvas.clientHeight;
      if (width === 0 || height === 0) return;

      ctx.fillStyle = backgroundColor;
      ctx.fillRect(0, 0, width, height);

      const img = findBestImage(index);
      if (!img) return;

      const scale =
        fit === 'cover'
          ? Math.max(width / img.naturalWidth, height / img.naturalHeight)
          : Math.min(width / img.naturalWidth, height / img.naturalHeight);

      const drawW = img.naturalWidth * scale;
      const drawH = img.naturalHeight * scale;
      const offsetX = (width - drawW) / 2;
      const offsetY = (height - drawH) / 2;

      ctx.drawImage(img, offsetX, offsetY, drawW, drawH);
      lastDrawnFrameRef.current = index;
      needsRedrawRef.current = false;
    };

    const tick = () => {
      rafId = 0;
      if (!isVisibleRef.current) {
        isRunning = false;
        return;
      }

      const diff = targetFrameRef.current - currentFrameRef.current;
      if (Math.abs(diff) < 0.02) {
        currentFrameRef.current = targetFrameRef.current;
      } else {
        currentFrameRef.current += diff * 0.16;
      }

      const frameIdx = Math.min(
        Math.max(0, frameCount - 1),
        Math.max(0, Math.round(currentFrameRef.current))
      );

      if (needsRedrawRef.current || frameIdx !== lastDrawnFrameRef.current) {
        drawFrame(frameIdx);
      }

      if (
        Math.abs(targetFrameRef.current - currentFrameRef.current) >= 0.02 ||
        needsRedrawRef.current
      ) {
        rafId = window.requestAnimationFrame(tick);
      } else {
        isRunning = false;
      }
    };

    const startLoopIfNeeded = () => {
      if (!isRunning && isVisibleRef.current) {
        isRunning = true;
        rafId = window.requestAnimationFrame(tick);
      }
    };
    wakeLoopRef.current = startLoopIfNeeded;

    const resize = () => {
      const dpr = getOptimalDpr();
      const width = canvas.clientWidth;
      const height = canvas.clientHeight;
      canvas.width = Math.max(1, Math.floor(width * dpr));
      canvas.height = Math.max(1, Math.floor(height * dpr));
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      needsRedrawRef.current = true;
      startLoopIfNeeded();
    };

    const resizeObserver = new ResizeObserver(resize);
    resizeObserver.observe(wrapper);

    const visibilityObserver = new IntersectionObserver(
      ([entry]) => {
        isVisibleRef.current = entry.isIntersecting;
        if (entry.isIntersecting) {
          needsRedrawRef.current = true;
          startLoopIfNeeded();
        }
      },
      { threshold: 0.01 }
    );
    visibilityObserver.observe(wrapper);

    resize();

    return () => {
      wakeLoopRef.current = () => {};
      if (rafId) window.cancelAnimationFrame(rafId);
      resizeObserver.disconnect();
      visibilityObserver.disconnect();
    };
  }, [frameCount, backgroundColor, fit]);

  const progressPct = frameCount > 0 ? Math.min(100, Math.round((loadedCount / frameCount) * 100)) : 100;

  return (
    <div
      ref={wrapperRef}
      className="relative h-full w-full overflow-hidden"
      style={{ backgroundColor }}
    >
      <canvas ref={canvasRef} className="block h-full w-full" />

      {/* Seamless edge feathering to prevent visible canvas/frame borders */}
      {featherEdges && (
        <div
          aria-hidden="true"
          className="pointer-events-none absolute inset-0"
          style={{
            background: `radial-gradient(ellipse 80% 76% at 50% 50%, transparent 56%, ${backgroundColor} 100%)`,
          }}
        />
      )}

      {loadedCount < Math.min(frameCount, 6) && (
        <div className="pointer-events-none absolute inset-0 flex items-center justify-center">
          <span className="rounded-full border border-white/10 bg-[#0A0A0C]/80 px-4 py-1.5 font-mono text-xs tracking-widest text-white/60 uppercase backdrop-blur-md">
            Loading 3D Frames {progressPct}%
          </span>
        </div>
      )}
    </div>
  );
};
```
