# Three.js & 3D Portfolio Production Patterns

Leak-free, mobile-friendly (`360px+`) TypeScript & React patterns for real-time 3D websites and portfolios.

---

## 1. WebGL & Mobile DPR Guard (`src/utils/webglSupport.ts`)

```ts
export function isWebGLAvailable(): boolean {
  if (typeof window === 'undefined') return false;
  try {
    const canvas = document.createElement('canvas');
    return Boolean(
      window.WebGLRenderingContext &&
        (canvas.getContext('webgl2') || canvas.getContext('webgl'))
    );
  } catch {
    return false;
  }
}

export function prefersReducedMotion(): boolean {
  if (typeof window === 'undefined') return false;
  return window.matchMedia('(prefers-reduced-motion: reduce)').matches;
}

export function getOptimalDpr(): number {
  if (typeof window === 'undefined') return 1;
  const cap = window.innerWidth < 768 ? 1.5 : 2;
  return Math.min(window.devicePixelRatio || 1, cap);
}
```

---

## 2. React WebGL ErrorBoundary (`src/components/WebGLErrorBoundary.tsx`)

Always wrap WebGL canvases so driver crashes or unsupported contexts fall back gracefully without breaking headlines or contact CTAs.

```tsx
import React, { Component, type ErrorInfo, type ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
}

export class WebGLErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.warn('WebGL fallback triggered:', error.message, info.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback ?? (
          <div
            aria-hidden="true"
            className="pointer-events-none absolute inset-0"
            style={{
              background:
                'radial-gradient(circle at 50% 38%, rgba(0, 80, 255, 0.16), #050505 72%)',
            }}
          />
        )
      );
    }
    return this.props.children;
  }
}
```

---

## 3. Studio `Hero3DCanvas.tsx` (`PMREMGenerator` + `InstancedMesh` + Touch + Context-Loss)

Includes Apple-grade metallic reflections using `RoomEnvironment`, a single-draw-call `InstancedMesh` particle field, mobile scroll/touch support, offscreen `IntersectionObserver` pause, and `webglcontextlost` safety:

```tsx
import React, { useEffect, useRef, useState } from 'react';
import * as THREE from 'three';
import { RoomEnvironment } from 'three/examples/jsm/environments/RoomEnvironment.js';
import { getOptimalDpr, isWebGLAvailable, prefersReducedMotion } from '../utils/webglSupport';

interface Hero3DCanvasProps {
  backgroundColor?: string;
}

export const Hero3DCanvas: React.FC<Hero3DCanvasProps> = ({
  backgroundColor = '#050505',
}) => {
  const containerRef = useRef<HTMLDivElement | null>(null);
  const [fallbackActive, setFallbackActive] = useState(false);

  useEffect(() => {
    const container = containerRef.current;
    if (!container || !isWebGLAvailable()) {
      setFallbackActive(true);
      return;
    }

    const reducedMotion = prefersReducedMotion();
    const width = container.clientWidth || window.innerWidth;
    const height = container.clientHeight || window.innerHeight;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(backgroundColor);

    const camera = new THREE.PerspectiveCamera(42, width / height, 0.1, 100);
    camera.position.set(0, 0, 5.8);

    const renderer = new THREE.WebGLRenderer({
      antialias: true,
      powerPreference: 'high-performance',
    });
    renderer.setPixelRatio(getOptimalDpr());
    renderer.setSize(width, height);
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.15;
    container.appendChild(renderer.domElement);

    // Procedural Studio Environment Map (zero external HDR download)
    const pmremGenerator = new THREE.PMREMGenerator(renderer);
    const roomEnv = new RoomEnvironment();
    const envTarget = pmremGenerator.fromScene(roomEnv, 0.04);
    scene.environment = envTarget.texture;
    roomEnv.dispose();

    // Main Metallic Glass-Core Geometry
    const coreGeo = new THREE.TorusKnotGeometry(1.05, 0.34, 140, 24);
    const coreMat = new THREE.MeshPhysicalMaterial({
      color: new THREE.Color('#0B1426'),
      metalness: 0.9,
      roughness: 0.14,
      clearcoat: 1.0,
      clearcoatRoughness: 0.1,
    });
    const coreMesh = new THREE.Mesh(coreGeo, coreMat);
    scene.add(coreMesh);

    // Subtle Electric Rim Accents
    const rimBlue = new THREE.PointLight('#0050FF', 22, 24);
    rimBlue.position.set(-4, 2.8, 3.2);
    const rimCyan = new THREE.PointLight('#00D6FF', 16, 24);
    rimCyan.position.set(4, -2.5, 2.8);
    scene.add(rimBlue, rimCyan);

    // InstancedMesh Starfield (1 Draw Call)
    const particleCount = window.innerWidth < 768 ? 70 : 140;
    const pGeo = new THREE.SphereGeometry(0.022, 6, 6);
    const pMat = new THREE.MeshBasicMaterial({
      color: '#00D6FF',
      transparent: true,
      opacity: 0.45,
    });
    const particles = new THREE.InstancedMesh(pGeo, pMat, particleCount);
    const dummy = new THREE.Object3D();

    for (let i = 0; i < particleCount; i++) {
      dummy.position.set(
        (Math.random() - 0.5) * 11,
        (Math.random() - 0.5) * 7,
        (Math.random() - 0.5) * 5 - 1.5
      );
      const s = 0.5 + Math.random() * 1.1;
      dummy.scale.set(s, s, s);
      dummy.updateMatrix();
      particles.setMatrixAt(i, dummy.matrix);
    }
    particles.instanceMatrix.needsUpdate = true;
    scene.add(particles);

    // Desktop pointer + Mobile touch/scroll input
    let targetX = 0;
    let targetY = 0;
    let scrollTilt = 0;

    const onPointerMove = (e: PointerEvent) => {
      if (reducedMotion) return;
      targetX = (e.clientX / window.innerWidth - 0.5) * 0.65;
      targetY = (e.clientY / window.innerHeight - 0.5) * 0.45;
    };
    const onTouchMove = (e: TouchEvent) => {
      if (reducedMotion || !e.touches[0]) return;
      targetX = (e.touches[0].clientX / window.innerWidth - 0.5) * 0.5;
      targetY = (e.touches[0].clientY / window.innerHeight - 0.5) * 0.35;
    };
    const onScroll = () => {
      if (reducedMotion) return;
      scrollTilt = Math.min(1, window.scrollY / Math.max(1, window.innerHeight)) * 0.6;
    };

    window.addEventListener('pointermove', onPointerMove, { passive: true });
    window.addEventListener('touchmove', onTouchMove, { passive: true });
    window.addEventListener('scroll', onScroll, { passive: true });

    const resizeObserver = new ResizeObserver(() => {
      const w = container.clientWidth || window.innerWidth;
      const h = container.clientHeight || window.innerHeight;
      camera.aspect = w / h;
      camera.updateProjectionMatrix();
      renderer.setPixelRatio(getOptimalDpr());
      renderer.setSize(w, h);
      if (reducedMotion) renderer.render(scene, camera);
    });
    resizeObserver.observe(container);

    // Handle WebGL Context Loss gracefully
    const onContextLost = (e: Event) => {
      e.preventDefault();
      setFallbackActive(true);
    };
    renderer.domElement.addEventListener('webglcontextlost', onContextLost, false);

    let isVisible = true;
    const visObserver = new IntersectionObserver(
      ([entry]) => {
        isVisible = entry.isIntersecting;
      },
      { threshold: 0.05 }
    );
    visObserver.observe(container);

    let rafId = 0;
    const animate = () => {
      rafId = window.requestAnimationFrame(animate);
      if (!isVisible) return;

      if (!reducedMotion) {
        coreMesh.rotation.y += 0.004;
        coreMesh.rotation.x = 0.2 + scrollTilt;
        particles.rotation.y -= 0.0008;

        camera.position.x += (targetX - camera.position.x) * 0.05;
        camera.position.y += (-targetY - camera.position.y) * 0.05;
        camera.lookAt(0, 0, 0);
      }

      renderer.render(scene, camera);
    };

    if (reducedMotion) {
      renderer.render(scene, camera);
    } else {
      animate();
    }

    return () => {
      window.cancelAnimationFrame(rafId);
      resizeObserver.disconnect();
      visObserver.disconnect();
      window.removeEventListener('pointermove', onPointerMove);
      window.removeEventListener('touchmove', onTouchMove);
      window.removeEventListener('scroll', onScroll);
      renderer.domElement.removeEventListener('webglcontextlost', onContextLost);

      coreGeo.dispose();
      coreMat.dispose();
      pGeo.dispose();
      pMat.dispose();
      envTarget.dispose();
      pmremGenerator.dispose();
      renderer.dispose();

      if (renderer.domElement.parentNode === container) {
        container.removeChild(renderer.domElement);
      }
    };
  }, [backgroundColor]);

  if (fallbackActive) {
    return (
      <div
        aria-hidden="true"
        className="pointer-events-none absolute inset-0"
        style={{
          background:
            'radial-gradient(circle at 50% 38%, rgba(0, 80, 255, 0.18), #050505 72%)',
        }}
      />
    );
  }

  return (
    <div
      ref={containerRef}
      aria-hidden="true"
      className="pointer-events-none absolute inset-0 overflow-hidden"
      style={{ backgroundColor }}
    />
  );
};
```

---

## 4. Scroll-Linked Exploded 3D Architecture (`ExplodedStack3D.tsx`)

Implements a pinned `~240vh` scroll stage using **GSAP ScrollTrigger + Three.js**, smoothly separating 4 translucent architectural layers as the user scrolls, then gliding back into unified alignment:

```tsx
import React, { useEffect, useRef, useState } from 'react';
import * as THREE from 'three';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import { getOptimalDpr, isWebGLAvailable, prefersReducedMotion } from '../utils/webglSupport';

gsap.registerPlugin(ScrollTrigger);

const LAYERS = [
  { label: '01 / Interface Layer', color: '#00D6FF', baseY: 0.45 },
  { label: '02 / WebGL & Motion Engine', color: '#0050FF', baseY: 0.15 },
  { label: '03 / API & Conversion Funnel', color: '#3B82F6', baseY: -0.15 },
  { label: '04 / Local SEO & Performance Core', color: '#E5E7EB', baseY: -0.45 },
];

export const ExplodedStack3D: React.FC = () => {
  const sectionRef = useRef<HTMLElement | null>(null);
  const canvasHostRef = useRef<HTMLDivElement | null>(null);
  const [contextLost, setContextLost] = useState(false);
  const interactive = !contextLost && isWebGLAvailable() && !prefersReducedMotion();

  useEffect(() => {
    const section = sectionRef.current;
    const host = canvasHostRef.current;
    if (!section || !host || !interactive) return;

    const w = host.clientWidth || 600;
    const h = host.clientHeight || 500;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color('#050505');

    const camera = new THREE.PerspectiveCamera(40, w / h, 0.1, 100);
    camera.position.set(2.8, 1.8, 4.6);
    camera.lookAt(0, 0, 0);

    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setPixelRatio(getOptimalDpr());
    renderer.setSize(w, h);
    host.appendChild(renderer.domElement);

    const onContextLost = (e: Event) => {
      e.preventDefault();
      setContextLost(true);
    };
    renderer.domElement.addEventListener('webglcontextlost', onContextLost, false);

    scene.add(new THREE.AmbientLight('#ffffff', 0.65));
    const keyLight = new THREE.DirectionalLight('#ffffff', 1.4);
    keyLight.position.set(3, 5, 4);
    scene.add(keyLight);

    const stackGroup = new THREE.Group();
    scene.add(stackGroup);

    const geometries: THREE.BufferGeometry[] = [];
    const materials: THREE.Material[] = [];
    const plates: THREE.Mesh[] = [];

    LAYERS.forEach((layer, idx) => {
      const geo = new THREE.BoxGeometry(2.1, 0.08, 1.4);
      const mat = new THREE.MeshStandardMaterial({
        color: new THREE.Color(layer.color),
        metalness: 0.7,
        roughness: 0.22,
        transparent: true,
        opacity: 0.88 - idx * 0.06,
      });
      const mesh = new THREE.Mesh(geo, mat);
      mesh.position.y = layer.baseY;
      geometries.push(geo);
      materials.push(mat);
      plates.push(mesh);
      stackGroup.add(mesh);
    });

    const state = { explosion: 0 };
    const renderScene = () => renderer.render(scene, camera);

    const ctx = gsap.context(() => {
      gsap.to(state, {
        explosion: 1,
        ease: 'none',
        scrollTrigger: {
          trigger: section,
          start: 'top top',
          end: 'bottom bottom',
          scrub: 0.5,
          onUpdate: () => {
            // Peak disassembly at 0.5 scroll, reassemble toward 1.0
            const factor = Math.sin(state.explosion * Math.PI);
            plates.forEach((mesh, i) => {
              const offset = (1.5 - i) * 0.72 * factor;
              mesh.position.y = LAYERS[i].baseY * (1 - factor) + offset;
            });
            stackGroup.rotation.y = state.explosion * Math.PI * 0.6;
            renderScene();
          },
        },
      });
    }, section);

    const resizeObserver = new ResizeObserver(() => {
      const nw = host.clientWidth || 600;
      const nh = host.clientHeight || 500;
      camera.aspect = nw / nh;
      camera.updateProjectionMatrix();
      renderer.setPixelRatio(getOptimalDpr());
      renderer.setSize(nw, nh);
      renderScene();
    });
    resizeObserver.observe(host);
    renderScene();

    return () => {
      ctx.revert();
      resizeObserver.disconnect();
      renderer.domElement.removeEventListener('webglcontextlost', onContextLost);
      geometries.forEach((g) => g.dispose());
      materials.forEach((m) => m.dispose());
      renderer.dispose();
      if (renderer.domElement.parentNode === host) host.removeChild(renderer.domElement);
    };
  }, [interactive]);

  return (
    <section
      ref={sectionRef}
      className={`relative bg-[#050505] ${interactive ? 'min-h-[240vh]' : 'py-20'}`}
    >
      <div
        className={`${
          interactive ? 'sticky top-0 flex h-screen' : 'mx-auto flex max-w-6xl'
        } w-full flex-col items-center justify-center gap-8 px-6 md:flex-row`}
      >
        <div className="w-full max-w-md space-y-4 md:w-1/2">
          <p className="font-mono text-xs tracking-widest text-[#00D6FF] uppercase">
            Exploded System Architecture
          </p>
          <h2 className="text-3xl font-bold tracking-tight text-white/90 md:text-5xl">
            Engineered layer by layer.
          </h2>
          <p className="text-sm leading-relaxed text-white/60 md:text-base">
            Scroll to inspect how sub-second UI surfaces, WebGL shaders, API routes,
            and structured SEO fit together without mobile frame drops.
          </p>
        </div>

        {interactive ? (
          <div ref={canvasHostRef} className="h-[46vh] w-full max-w-xl md:h-[65vh] md:w-1/2" />
        ) : (
          <ul className="w-full max-w-md space-y-3 md:w-1/2">
            {LAYERS.map((layer) => (
              <li
                key={layer.label}
                className="rounded-xl border border-white/10 bg-[#0A0A0C] px-4 py-3 font-mono text-xs text-white/80"
              >
                {layer.label}
              </li>
            ))}
          </ul>
        )}
      </div>
    </section>
  );
};
```

---

## 5. GLTF / GLB + Draco Model Loader & Recursive Disposal

When loading compressed `.glb` product models (via `gltf-transform optimize --compress draco`):

```ts
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/examples/jsm/loaders/DRACOLoader.js';

export function createDracoGltfLoader(): GLTFLoader {
  const dracoLoader = new DRACOLoader();
  // Host decoder files locally in /public/draco/ or verify exact version CDN
  dracoLoader.setDecoderPath('/draco/');

  const loader = new GLTFLoader();
  loader.setDRACOLoader(dracoLoader);
  return loader;
}

export function disposeObject3D(root: THREE.Object3D): void {
  root.traverse((obj) => {
    if (obj instanceof THREE.Mesh) {
      obj.geometry?.dispose();
      const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
      mats.forEach((mat) => {
        if (!mat) return;
        Object.values(mat).forEach((val) => {
          if (val && typeof val === 'object' && 'isTexture' in val) {
            (val as THREE.Texture).dispose();
          }
        });
        mat.dispose();
      });
    }
  });
}
```

### Custom GLSL Radial Glow Backdrop Shader
```ts
export function createAmbientShaderMaterial(): THREE.ShaderMaterial {
  return new THREE.ShaderMaterial({
    uniforms: {
      uTime: { value: 0 },
      uColorA: { value: new THREE.Color('#050505') },
      uColorB: { value: new THREE.Color('#0050FF') },
    },
    vertexShader: `
      varying vec2 vUv;
      void main() {
        vUv = uv;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `,
    fragmentShader: `
      varying vec2 vUv;
      uniform float uTime;
      uniform vec3 uColorA;
      uniform vec3 uColorB;
      void main() {
        float dist = distance(vUv, vec2(0.5, 0.45));
        float wave = 0.04 * sin(uTime * 0.8 + dist * 6.0);
        float glow = smoothstep(0.65, 0.0, dist + wave);
        gl_FragColor = vec4(mix(uColorA, uColorB, glow * 0.25), 1.0);
      }
    `,
  });
}
```

---

## 6. Apple Sticky Glass Navbar & 3D-Tilt Profile Card (`ProfileTiltCard3D.tsx`)

### `src/data/siteConfig.ts` (Centralized Public Config)
```ts
export const SITE_CONFIG = {
  name: 'Your Name',
  initials: 'YN',
  role: 'Creative 3D & Full-Stack Developer',
  location: 'Your City • Remote Worldwide',
  profileImage: '/images/profile.webp',
  phoneHref: 'tel:+15550100000',
  displayPhone: '+1 555 010 0000',
  whatsappHref: 'https://wa.me/15550100000?text=Hi!%20I%20saw%20your%203D%20portfolio.',
  email: 'hello@example.com',
} as const;
```

### `src/components/StickyGlassNavbar.tsx`
```tsx
import React, { useEffect, useState } from 'react';
import { SITE_CONFIG } from '../data/siteConfig';

export const StickyGlassNavbar: React.FC = () => {
  const [scrolled, setScrolled] = useState(false);

  useEffect(() => {
    const onScroll = () => setScrolled(window.scrollY > 24);
    onScroll();
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  }, []);

  return (
    <header
      className={`fixed inset-x-0 top-0 z-50 transition-all duration-300 ${
        scrolled
          ? 'border-b border-white/10 bg-[#050505]/75 backdrop-blur-md'
          : 'bg-transparent'
      }`}
    >
      <nav className="mx-auto flex max-w-6xl items-center justify-between px-5 py-3.5">
        <a href="#top" className="font-semibold tracking-tight text-white">
          {SITE_CONFIG.name}
        </a>
        <div className="hidden items-center gap-6 text-sm text-white/65 md:flex">
          <a href="#architecture" className="hover:text-white">Architecture</a>
          <a href="#work" className="hover:text-white">3D Work</a>
          <a href="#contact" className="hover:text-white">Contact</a>
        </div>
        <a
          href={SITE_CONFIG.whatsappHref}
          target="_blank"
          rel="noopener noreferrer"
          className="rounded-full bg-gradient-to-r from-[#0050FF] to-[#00D6FF] px-4 py-1.5 text-xs font-semibold text-white shadow-lg shadow-[#0050FF]/25"
        >
          Let&apos;s Talk
        </a>
      </nav>
    </header>
  );
};
```

### `src/components/ProfileTiltCard3D.tsx`
```tsx
import React, { useRef, useState } from 'react';
import { Phone, MessageCircle } from 'lucide-react';
import { SITE_CONFIG } from '../data/siteConfig';
import { prefersReducedMotion } from '../utils/webglSupport';

export const ProfileTiltCard3D: React.FC = () => {
  const cardRef = useRef<HTMLDivElement | null>(null);
  const [imgError, setImgError] = useState(false);

  const handlePointerMove = (e: React.PointerEvent<HTMLDivElement>) => {
    if (prefersReducedMotion() || e.pointerType !== 'mouse' || !cardRef.current) return;
    const rect = cardRef.current.getBoundingClientRect();
    const x = (e.clientX - rect.left) / rect.width - 0.5;
    const y = (e.clientY - rect.top) / rect.height - 0.5;
    cardRef.current.style.transform = `perspective(900px) rotateY(${x * 10}deg) rotateX(${-y * 10}deg)`;
  };

  const resetTilt = () => {
    if (cardRef.current) {
      cardRef.current.style.transform = 'perspective(900px) rotateY(0deg) rotateX(0deg)';
    }
  };

  return (
    <div
      ref={cardRef}
      onPointerMove={handlePointerMove}
      onPointerLeave={resetTilt}
      className="relative w-full max-w-sm rounded-3xl border border-white/10 bg-[#0A0A0C]/85 p-4 backdrop-blur-xl transition-transform duration-200 will-change-transform"
    >
      <div className="relative aspect-[4/5] w-full overflow-hidden rounded-2xl bg-[#050505]">
        {!imgError ? (
          <img
            src={SITE_CONFIG.profileImage}
            alt={SITE_CONFIG.name}
            onError={() => setImgError(true)}
            className="h-full w-full object-cover"
          />
        ) : (
          <div className="flex h-full w-full items-center justify-center bg-gradient-to-br from-[#0050FF]/20 to-[#00D6FF]/10 text-4xl font-bold text-white/80">
            {SITE_CONFIG.initials}
          </div>
        )}
      </div>

      <div className="mt-4 space-y-3">
        <div>
          <h3 className="text-lg font-semibold text-white/95">{SITE_CONFIG.name}</h3>
          <p className="text-xs text-white/60">{SITE_CONFIG.location}</p>
        </div>

        <div className="grid grid-cols-2 gap-2">
          <a
            href={SITE_CONFIG.phoneHref}
            className="flex items-center justify-center gap-1.5 rounded-xl border border-white/15 bg-white/5 px-3 py-2.5 text-xs font-medium text-white hover:bg-white/10"
          >
            <Phone className="h-3.5 w-3.5 text-[#00D6FF]" />
            Call Now
          </a>
          <a
            href={SITE_CONFIG.whatsappHref}
            target="_blank"
            rel="noopener noreferrer"
            className="flex items-center justify-center gap-1.5 rounded-xl bg-gradient-to-r from-[#0050FF] to-[#00D6FF] px-3 py-2.5 text-xs font-semibold text-white"
          >
            <MessageCircle className="h-3.5 w-3.5" />
            WhatsApp
          </a>
        </div>
      </div>
    </div>
  );
};
```
