# Mr Deeper Studio — Site Specification v1.1

> **v1.1 — revisions made during implementation.** Everything below is the built state.
> Five values changed from v1 after rendering the page and reading the result:
>
> 1. **Camera radius inverted** (§4.2). v1 pulled *closest* (3.45) at mid-page, which put
>    the Core at maximum size directly behind the densest text. It now *recedes*
>    (5.60 → 7.20 → 5.60) through the reading sections.
> 2. **Reading scrim + Core attenuation added** (§4.6). New — v1 had no mechanism to stop
>    the particle field competing with body copy, and it badly did.
> 3. **`lookAt` x-bias dropped.** v1 had no such term; an attempt to add one during the
>    build was removed — a world-space `lookAt` offset maps to an unpredictable screen
>    direction as the camera orbits, so it pushed the Core left as often as right.
> 4. **`--ink-3` lightened** `#6b6660` → `#837d75`. The v1 value measured 3.5:1 on `--bg`,
>    failing AA for 11px meta text. Now 4.8:1.
> 5. **Concept plate composition rebuilt** (§7.4). The v1 conic-gradient produced a visible
>    seam at its centre point and a muddy brown wash; replaced with angled scanlines.
>
> Smaller build-time additions: mobile header scale steps ≤560px, a mobile hero copy
> scrim, `CORE_Y` lift on mobile, and a stronger blurred header backdrop — all §7.1 / §5.1.

**Deliverable:** one self-contained `index.html`. No build step, no framework, no bundler.
Three.js r0.160 via unpkg importmap. Fonts via Google Fonts CSS import. **No external
image, texture, or model files** — every visual asset is procedural (canvas-generated
textures, shader math, CSS gradients).

Every number in this document is a hardcoded constant. Nothing is left to judgement at
implementation time.

---

## 0. Concept

A single glowing form — **the Core** — sits on a near-black stage. It is a shell of
warm-white particles wrapped in a faint amber wireframe cage, ringed by two thin
aperture rings. As you scroll, the camera **descends**: it starts above the Core looking
slightly down, arcs 279° around it, drops below the equator, and pulls back out at the
contact section. The Core itself **disperses** through the middle of the page — the
particle shell loosens and blooms outward, then re-gathers as you reach Contact. That is
the whole idea of the brand made literal: you go under the surface, it opens up, then it
resolves.

Everything else is editorial: fixed header, mono eyebrows, a serif display face, thin
rules, and per-letter blur-up reveals.

---

## 1. Fixed brand constants

### 1.1 Palette (the only colors in the file)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#0a0a0a` | page background, `scene.background`, fog |
| `--bg-well` | `#050505` | shader gradient floor, card wells |
| `--ink` | `#f2ede4` | primary warm-white text, particles |
| `--ink-2` | `#a8a29a` | body copy, secondary |
| `--ink-3` | `#837d75` | eyebrows, meta, indices (4.8:1 on `--bg`) |
| `--rule` | `rgba(242, 237, 228, 0.10)` | hairlines |
| `--rule-strong` | `rgba(242, 237, 228, 0.22)` | active hairlines |
| `--amber` | `#e8a657` | THE accent. Single hue. |
| `--amber-dim` | `#a9773a` | amber at rest / borders |
| `--amber-glow` | `rgba(232, 166, 87, 0.28)` | glows, hover washes |

GLSL equivalents (bake these literals into shaders):

```
warm  = vec3(0.949, 0.929, 0.894)   // #f2ede4
amber = vec3(0.910, 0.651, 0.341)   // #e8a657
bgTop = vec3(0.0431, 0.0431, 0.0431) // #0b0b0b
bgBot = vec3(0.0196, 0.0196, 0.0196) // #050505
```

**Rule: no other hue appears anywhere.** Particles, lights, glows, hovers, focus rings —
all are warm-white or amber. No blues, no bronze, no gradients between two hues.

### 1.2 Typography

```css
@import url('https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter+Tight:wght@300;400;500&family=JetBrains+Mono:wght@300;400&display=swap');
```

| Role | Family / weight | Size | Tracking | Line-height | Color |
|---|---|---|---|---|---|
| Hero title | Instrument Serif 400 | `clamp(56px, 11.5vw, 168px)` | `-0.02em` | `0.92` | `--ink` |
| Hero title accent line | Instrument Serif 400 *italic* | same | `-0.01em` | `0.92` | `--amber` |
| Section title | Instrument Serif 400 | `clamp(38px, 6.2vw, 92px)` | `-0.015em` | `0.98` | `--ink` |
| Work row client | Instrument Serif 400 | `clamp(26px, 3.6vw, 54px)` | `-0.01em` | `1.15` | `--ink` |
| Eyebrow | JetBrains Mono 300 | `11px` | `0.28em` uppercase | `1` | `--ink-3` |
| Nav / button | JetBrains Mono 400 | `11px` | `0.16em` uppercase | `1` | `--ink-2` |
| Index numerals | JetBrains Mono 300 | `12px` | `0.12em` | `1` | `--ink-3` |
| Body | Inter Tight 300 | `16px` (`15px` ≤720px) | `0.005em` | `1.75` | `--ink-2` |
| Lead paragraph | Inter Tight 300 | `clamp(17px, 2vw, 22px)` | `0` | `1.6` | `--ink-2` |

Body copy max-width: `46ch`. Lead paragraph max-width: `34ch`.

### 1.3 Easing tokens

```css
--e-expo:  cubic-bezier(0.16, 1, 0.30, 1);   /* reveals, wipes, big moves */
--e-quart: cubic-bezier(0.25, 1, 0.50, 1);   /* text, opacity */
--e-soft:  cubic-bezier(0.65, 0, 0.35, 1);   /* symmetric hovers */
```

### 1.4 Layout grid

- Page gutter: `clamp(20px, 5vw, 72px)` (`--gut`).
- Content max-width: `1440px`, centered.
- Header height: `72px`, hairline at its baseline.
- Section vertical padding: `clamp(96px, 16vh, 200px)` top and bottom.
- Column grid: 12 columns, `gap: clamp(16px, 2.2vw, 32px)`. Collapses to 1 column ≤ 860px.

---

## 2. Page structure

`<body>` order:

1. `.cursor-dot`, `.cursor-ring` (desktop only)
2. `<canvas id="stage">` — `position: fixed; inset: 0; z-index: 0;`
3. `.grain` — full-viewport fixed CSS noise overlay, `z-index: 1`, `opacity: 0.035`, `pointer-events:none`
4. `<header class="hdr">` — fixed, `z-index: 40`
5. `<div class="rail">` — fixed right progress rail, `z-index: 30`
6. `<main>` — normal document flow, `z-index: 10`, `position: relative`
7. `<footer>`

**Scroll model:** unlike the reference, this page uses **normal document flow**, not a
900vh fixed overlay. Reason: Client Work and Concepts are real content lists that must
reflow and stay readable/accessible on mobile. The canvas is `position: fixed` behind
everything and reads global scroll progress:

```js
const maxScroll = document.documentElement.scrollHeight - window.innerHeight;
const targetScroll = maxScroll > 0 ? window.scrollY / maxScroll : 0;   // 0 → 1
```

Total natural page height lands at ≈ 520vh desktop / ≈ 640vh mobile. Do **not** force a
`min-height`.

Scrollbars are hidden (`scrollbar-width: none`, `::-webkit-scrollbar { display:none }`)
but scrolling stays native — no scroll-hijacking library.

### 2.1 Sections and their scroll anchors

| # | Section | id | Approx. scroll `s` at center |
|---|---|---|---|
| 0 | Hero | `#hero` | 0.00 |
| 1 | Approach | `#studio` | 0.18 |
| 2 | Client Work | `#work` | 0.42 |
| 3 | Concepts | `#concepts` | 0.68 |
| 4 | Contact | `#contact` | 0.93 |

Nav clicks use `element.scrollIntoView({ behavior:'smooth', block:'start' })` — not
hardcoded scroll fractions — so it stays correct as copy changes.

---

## 3. The WebGL stage

### 3.1 Device tier

```js
const IS_TOUCH = window.matchMedia('(hover: none), (pointer: coarse)').matches;
const IS_SMALL = window.innerWidth < 860;
const LOW      = IS_TOUCH || IS_SMALL;              // "mobile tier"
const REDUCED  = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
```

| Parameter | Desktop | Mobile (`LOW`) |
|---|---|---|
| Shell particle count | `6000` | `2400` |
| Dust mote count | `320` | `120` |
| Cage subdivision | `2` | `1` |
| Aperture rings | `2` | `1` |
| `antialias` | `true` | `false` |
| Pixel ratio cap | `min(dpr, 2)` | `min(dpr, 1.5)` |
| Camera FOV | `42` | `52` |
| Orbit radius factor | `1.0` | `1.32` |
| Point size uniform | `34.0` | `26.0` |

### 3.2 Renderer / scene / camera — verbatim

```js
const scene = new THREE.Scene();
scene.background = new THREE.Color('#0a0a0a');
scene.fog = new THREE.FogExp2('#0a0a0a', 0.085);

const camera = new THREE.PerspectiveCamera(LOW ? 52 : 42, W / H, 0.1, 60);
camera.position.set(0.35 * 5.6, 1.10, 0.94 * 5.6);   // matches s = 0 orbit pose
scene.add(camera);

const renderer = new THREE.WebGLRenderer({
  canvas,
  antialias: !LOW,
  alpha: false,
  powerPreference: 'high-performance'
});
renderer.setSize(W, H);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, LOW ? 1.5 : 2));
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;
renderer.shadowMap.enabled = false;   // nothing casts shadows; saves a full pass
```

### 3.3 Lighting

**There are no `THREE.Light` objects in this scene, and that is deliberate.** Every
object is unlit — `ShaderMaterial`, `PointsMaterial`, `LineBasicMaterial`, `SpriteMaterial`.
Shading is done analytically in the shaders with these exact virtual-light constants, so
the whole scene costs one unlit pass and runs at 60fps on a mid-range phone:

```glsl
const vec3  L_KEY_DIR = normalize(vec3( 0.45, 0.72,  0.52));
const float L_KEY_INT = 1.00;
const vec3  L_RIM_DIR = normalize(vec3(-0.62, 0.18, -0.76));
const float L_RIM_INT = 0.55;
const float L_AMB     = 0.28;
```

These feed the cage's `lambert + rim` term (§3.6). The particle shell uses a pure
view-dependent fresnel instead (§3.5) — its "light" is the camera.

### 3.4 Object hierarchy

```
scene
├── camera
│   └── bgMesh            (haze plane, camera-local z = -14, renderOrder -10)
├── core (THREE.Group)    (position 0,0,0)
│   ├── shell             (Points,      6000 / 2400)
│   ├── cage              (LineSegments, wireframe icosahedron)
│   ├── ring1             (LineLoop, r = 2.15)
│   ├── ring2             (LineLoop, r = 2.62)   — desktop only
│   └── glow              (Sprite, additive)
└── dust                  (Points, 320 / 120)
```

### 3.5 Shell — the particle Core

**Geometry:** Fibonacci sphere, base radius `1.28`.

```js
const N = LOW ? 2400 : 6000;
const GOLDEN = Math.PI * (3 - Math.sqrt(5));  // 2.399963229728653
const pos = new Float32Array(N * 3);
const dir = new Float32Array(N * 3);   // aDir  — unit direction
const sed = new Float32Array(N);       // aSeed — 0..1
const scl = new Float32Array(N);       // aScale
for (let i = 0; i < N; i++) {
  const y   = 1 - (i / (N - 1)) * 2;
  const rad = Math.sqrt(Math.max(0, 1 - y * y));
  const th  = GOLDEN * i;
  const x = Math.cos(th) * rad, z = Math.sin(th) * rad;
  dir[i*3] = x; dir[i*3+1] = y; dir[i*3+2] = z;
  pos[i*3] = x * 1.28; pos[i*3+1] = y * 1.28; pos[i*3+2] = z * 1.28;
  sed[i] = Math.random();
  scl[i] = 0.60 + Math.random() * 0.90;
}
```

**Uniforms:**

```js
{
  uTime:       { value: 0 },
  uDisperse:   { value: 0 },
  uPixelRatio: { value: renderer.getPixelRatio() },
  uSize:       { value: LOW ? 26.0 : 34.0 },
  uOpacity:    { value: 0.92 },
  uPointer:    { value: new THREE.Vector2(0, 0) },
  uWarm:       { value: new THREE.Color(0.949, 0.929, 0.894) },
  uAmber:      { value: new THREE.Color(0.910, 0.651, 0.341) }
}
```

**Material:** `ShaderMaterial({ transparent:true, depthWrite:false, blending:
THREE.AdditiveBlending, uniforms, vertexShader, fragmentShader })`

**Shared noise chunk** (prepended to every custom shader in the file):

```glsl
float hash(float n){ return fract(sin(n) * 43758.5453123); }
float noise(vec3 x){
  vec3 p = floor(x), f = fract(x);
  f = f * f * (3.0 - 2.0 * f);
  float n = p.x + p.y * 57.0 + 113.0 * p.z;
  return mix(mix(mix(hash(n +   0.0), hash(n +   1.0), f.x),
                 mix(hash(n +  57.0), hash(n +  58.0), f.x), f.y),
             mix(mix(hash(n + 113.0), hash(n + 114.0), f.x),
                 mix(hash(n + 170.0), hash(n + 171.0), f.x), f.y), f.z);
}
```

**Vertex shader — verbatim:**

```glsl
uniform float uTime;
uniform float uDisperse;
uniform float uSize;
uniform float uPixelRatio;
uniform vec2  uPointer;

attribute vec3  aDir;
attribute float aSeed;
attribute float aScale;

varying float vAmber;
varying float vGlow;

// [shared noise chunk here]

void main() {
  float t = uTime * 0.16;

  float n1 = noise(aDir * 2.10 + vec3( t,  t * 0.70, -t * 0.50));
  float n2 = noise(aDir * 5.30 - vec3( t * 1.30, -t,  t * 0.90));
  float breathe = sin(uTime * 0.45 + aSeed * 6.28318) * 0.5 + 0.5;

  float radial = (n1 - 0.5) * (0.22 + uDisperse * 1.35)
               + (n2 - 0.5) * (0.06 + uDisperse * 0.30)
               + breathe * 0.035;

  vec3 p = position + aDir * radial;

  vec3 tang = normalize(cross(vec3(0.0, 1.0, 0.0), aDir) + vec3(1e-5));
  p += tang * ((n1 - 0.5) * (0.10 + uDisperse * 0.55));

  p.x +=  uPointer.x * 0.12;
  p.y += -uPointer.y * 0.09;

  vec4 mv = modelViewMatrix * vec4(p, 1.0);
  gl_Position = projectionMatrix * mv;
  gl_PointSize = uSize * aScale * uPixelRatio * (1.0 / max(0.001, -mv.z));

  vec3 vDir = normalize(-mv.xyz);
  vec3 nV   = normalize(normalMatrix * aDir);
  float fres = 1.0 - abs(dot(nV, vDir));

  vAmber = clamp(smoothstep(0.25, 0.95, fres) * 0.85 + uDisperse * 0.25, 0.0, 1.0);
  vGlow  = 0.35 + 0.65 * pow(fres, 1.6) + breathe * 0.12;
}
```

**Fragment shader — verbatim:**

```glsl
uniform vec3  uWarm;
uniform vec3  uAmber;
uniform float uOpacity;
varying float vAmber;
varying float vGlow;

void main() {
  float d = length(gl_PointCoord - 0.5);
  float a = smoothstep(0.50, 0.04, d);
  a *= a;
  vec3 col = mix(uWarm, uAmber, vAmber);
  gl_FragColor = vec4(col * (0.60 + vGlow * 0.90),
                      a * uOpacity * (0.45 + vGlow * 0.55));
}
```

### 3.6 Cage — the wireframe skin

```js
const cageGeo = new THREE.WireframeGeometry(
  new THREE.IcosahedronGeometry(1.62, LOW ? 1 : 2)
);
```

Same `uTime` / `uDisperse` / `uPointer` uniforms plus `uOpacity: { value: 0.26 }`.

Vertex shader: identical noise displacement to the shell but with amplitudes
`radial = (n1-0.5) * (0.10 + uDisperse*0.42)`, no tangential swirl, `aDir` replaced by
`normalize(position)`. It passes `vShade` computed with the §3.3 virtual lights:

```glsl
vec3 nrm = normalize(normalMatrix * normalize(position));
float key = max(0.0, dot(nrm, L_KEY_DIR)) * L_KEY_INT;
float rim = pow(max(0.0, dot(nrm, L_RIM_DIR)), 2.0) * L_RIM_INT;
vShade = L_AMB + key * 0.55 + rim;
```

Fragment: `vec3 col = mix(uWarm, uAmber, 0.45); gl_FragColor = vec4(col * vShade,
uOpacity * (0.35 + vShade * 0.65));`

Material flags: `transparent:true, depthWrite:false, blending: THREE.AdditiveBlending`.

### 3.7 Aperture rings

```js
function makeRing(radius, opacity) {
  const SEG = 256;
  const pts = [];
  for (let i = 0; i <= SEG; i++) {
    const a = (i / SEG) * Math.PI * 2;
    pts.push(Math.cos(a) * radius, 0, Math.sin(a) * radius);
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(pts, 3));
  return new THREE.LineLoop(g, new THREE.LineBasicMaterial({
    color: new THREE.Color('#e8a657'),
    transparent: true, opacity, depthWrite: false,
    blending: THREE.AdditiveBlending
  }));
}
const ring1 = makeRing(2.15, 0.20);            // always
const ring2 = LOW ? null : makeRing(2.62, 0.12);
ring1.rotation.set(Math.PI * 0.5, 0, 0);
if (ring2) ring2.rotation.set(Math.PI * 0.5, 0, 0.42);
```

Per frame: `ring1.rotation.z += dt * 0.060`, `ring2.rotation.z -= dt * 0.040`, and
`ring1.rotation.x = Math.PI * 0.5 + s * 0.55` (rings tilt open as you descend).

### 3.8 Core glow sprite

Procedural 128×128 canvas texture:

```js
const c = document.createElement('canvas'); c.width = c.height = 128;
const g = c.getContext('2d').createRadialGradient(64, 64, 0, 64, 64, 64);
g.addColorStop(0.00, 'rgba(255, 224, 178, 0.95)');
g.addColorStop(0.18, 'rgba(232, 166,  87, 0.55)');
g.addColorStop(0.45, 'rgba(232, 166,  87, 0.16)');
g.addColorStop(1.00, 'rgba(0, 0, 0, 0)');
```

`SpriteMaterial({ map, blending: THREE.AdditiveBlending, depthWrite:false,
transparent:true, opacity: 0.85 })`. Base scale `4.60`; per frame
`k = 4.60 + Math.sin(t * 0.60) * 0.22 + disperse * 1.10; glow.scale.set(k, k, 1)`.

### 3.9 Dust motes

Count `320` / `120`. Distribution: `x ∈ ±7`, `y ∈ ±4.5`, `z ∈ ±7`, uniform random.
Texture: 32×32 radial gradient, white → transparent (stops `0 → rgba(255,255,255,1)`,
`0.35 → rgba(255,255,255,0.5)`, `1 → rgba(255,255,255,0)`).

```js
new THREE.PointsMaterial({
  size: 0.028, color: new THREE.Color('#f2ede4'),
  transparent: true, opacity: 0.42, depthWrite: false,
  blending: THREE.AdditiveBlending, sizeAttenuation: true, map: dotTex
});
```

Per-mote data: `{ vy: 0.035 + Math.random() * 0.050, sway: 0.4 + Math.random() * 1.1,
phase: Math.random() * Math.PI * 2 }`.

Per frame:
```js
y += vy * dt * (1.0 + scrollVel * 6.0);
x += Math.sin(t * sway + phase) * 0.045 * dt;
if (y > 4.5) { y = -4.5; x = (Math.random() - 0.5) * 10; z = (Math.random() - 0.5) * 10; }
```

### 3.10 Background haze plane

`PlaneGeometry(40, 40)`, child of `camera`, `position.set(0, 0, -14)`,
`renderOrder = -10`, material `depthTest:false, depthWrite:false`.

Uniforms: `uTime`, `uResolution` (Vector2), `uScroll`.

**Fragment shader — verbatim:**

```glsl
uniform float uTime;
uniform vec2  uResolution;
uniform float uScroll;

float hash21(vec2 p){ return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453); }

void main() {
  vec2 uv = gl_FragCoord.xy / uResolution.xy;
  vec2 p  = (gl_FragCoord.xy - 0.5 * uResolution.xy) / uResolution.y;

  vec3 col = mix(vec3(0.0196), vec3(0.0431), smoothstep(0.0, 1.0, uv.y));

  float breathe = 0.5 + 0.5 * sin(uTime * 0.22);
  vec2  gc = vec2(0.0, 0.10 - uScroll * 0.35);
  float r  = length(p - gc);
  col += vec3(0.910, 0.651, 0.341) * exp(-r * r * (2.60 - breathe * 0.50))
         * (0.055 + breathe * 0.022);

  col *= 1.0 - dot(p, p) * 0.28;
  col += (hash21(gl_FragCoord.xy + fract(uTime) * 97.13) - 0.5) * 0.016;

  gl_FragColor = vec4(col, 1.0);
}
```

Vertex shader is the trivial pass-through (`projectionMatrix * modelViewMatrix *
vec4(position, 1.0)`).

---

## 4. Scroll-driven camera & composition

### 4.1 Smoothing (exact lerp factors)

```js
scroll:      s      += (targetScroll - s)       * 0.055;
pointer:     px     += (targetPx - px)          * 0.060;
             py     += (targetPy - py)          * 0.060;
cursor ring: rx     += (mouseX - rx)            * 0.160;
camera:      camera.position.lerp(targetPos, 0.045);
scrollVel = Math.abs(targetScroll - s);   // 0 at rest, ~0.05 on a fast flick
```

### 4.2 Camera path — verbatim

```js
const FIT   = LOW ? 1.32 : 1.0;
const phi   = s * Math.PI * 1.55 + 0.35;            // 20° → 299°, a 279° arc
const rad   = (5.60 + Math.sin(s * Math.PI) * 1.60) * FIT;   // 5.60 → 7.20 → 5.60
const yPos  = 1.15 * Math.cos(s * Math.PI) - 0.05;           // +1.10 → -0.05 → -1.20

targetPos.set(
  Math.sin(phi) * rad + px * 0.35,
  yPos + py * 0.22,
  Math.cos(phi) * rad
);
camera.position.lerp(targetPos, 0.045);
camera.lookAt(0, -0.05 + s * 0.30, 0);
```

Read as composition: **hero** = above, close, looking down onto the Core. **Work /
Concepts** = level with it and pulled furthest back (radius 7.20), so it reads as depth
behind the type rather than an object in front of it. **Contact** = below it, back in
close, looking up — the Core re-gathers and sits centre-frame beside the links.

`lookAt` takes **no** horizontal bias. A world-space x-offset does not map to a stable
screen direction while the camera orbits — it swings the Core left or right depending on
azimuth — so framing is handled by §4.6 instead.

On mobile the Core is lifted in world space, `CORE_Y = 1.15` (added to
`core.position.y`), because copy is full-width and bottom-aligned there. World Y maps to
screen Y regardless of azimuth, so this offset is stable through the whole orbit.

### 4.3 The disperse curve

```js
const bloom  = smoothstep(0.10, 0.48, s) * (1.0 - smoothstep(0.70, 0.96, s));
const kick   = Math.min(0.35, scrollVel * 7.0);
uDisperse.value += ((bloom + kick) - uDisperse.value) * 0.08;   // extra smoothing
```

So: tight sphere in the hero → fully bloomed across Work/Concepts → re-gathered by
Contact, plus a momentary loosening whenever you scroll fast.

### 4.4 Core group motion

```js
core.rotation.y += dt * 0.045;          // constant slow spin, independent of scroll
core.rotation.x  = py * 0.10;
core.rotation.z  = px * 0.03;
core.position.y  = Math.sin(t * 0.35) * 0.06;
```

### 4.6 Reading bias — scrim + Core attenuation

The Core must never compete with body copy. One driver, `bias`, ramps up across the
text-heavy middle of the page and back down at Contact:

```js
const bias = smoothstep(0.06, 0.26, targetScroll)
           * (1.0 - smoothstep(0.84, 0.98, targetScroll));
```

It is computed from **raw** scroll, not the smoothed `s`, so it still tracks the page
when `REDUCED` has frozen the camera.

`bias` drives six things, every frame:

| Target | At rest (`bias = 0`) | Fully inside content (`bias = 1`) |
|---|---|---|
| `.scrim` opacity | `0` | `0.46` |
| shell `uOpacity` | `0.92` | `0.53` |
| cage `uOpacity` | `0.26` | `0.17` |
| glow sprite opacity | `0.85` | `0.34` |
| dust opacity | `0.42` | `0.27` |
| ring opacity | `0.20` / `0.12` | `0.12` / `0.072` |
| bg halo `uAtten` | `1.0` | `0.45` |

`.scrim` is `position:fixed; inset:0; z-index:5; background:var(--bg)` — it sits above
the canvas (z 0) and below `main` (z 10). Hero and Contact keep the Core at full
strength; the middle of the page dims it to roughly a third of its presence.

### 4.5 Reduced motion

If `REDUCED`: freeze `s` at `0`, skip `core.rotation.y` accumulation, set
`uDisperse` to a constant `0.12`, hold dust static, and keep the camera at its `s = 0`
pose. Text reveals become plain 0.4s opacity fades with no blur, no stagger, no translate.

---

## 5. Overlay UI

### 5.1 Header

```
[ MR DEEPER ]        Studio  Work  Concepts  Contact        [ WhatsApp ↗ ]
```

- `position: fixed; top:0; height:72px; z-index:40;` padding `0 var(--gut)`.
- Backdrop: `background: linear-gradient(#0a0a0a 30%, rgba(10,10,10,0))`, plus a
  1px bottom hairline `rgba(242,237,228,0.10)`.
- Brand: JetBrains Mono 400, `12px`, `letter-spacing: 0.30em`, uppercase, `--ink`.
  A `6px` amber dot with `box-shadow: 0 0 10px var(--amber-glow)` sits `10px` to its left
  and pulses: `@keyframes pulse { 0%,100% {opacity:.45} 50% {opacity:1} }`, `3.2s` infinite.
- Nav links: `11px` mono, `--ink-2`. Hover → `--ink` plus a 1px amber underline that
  grows from left: pseudo-element `width:0 → 100%`, `0.45s var(--e-expo)`.
- WhatsApp pill: `padding: 9px 18px; border:1px solid var(--amber-dim);
  border-radius:999px; color: var(--amber); font: 11px mono; letter-spacing:0.16em`.
  Hover → `background: rgba(232,166,87,0.10); border-color: var(--amber);
  transform: translateY(-1px)`, `0.35s var(--e-soft)`.
- ≤ 860px: nav collapses to `Work · Concepts` only; the pill shrinks to an icon-free
  `WA ↗` at `padding: 8px 12px`.

### 5.2 Progress rail

Fixed, `right: calc(var(--gut) * 0.55)`, vertically centered, `height: 180px`, `width:1px`,
`background: rgba(242,237,228,0.10)`. Inside, `.rail-fill` — `width:1px`,
`background: linear-gradient(var(--amber), rgba(232,166,87,0))`, `height: {s*100}%`,
set directly each frame (no CSS transition — the 0.055 scroll lerp already smooths it).
Above the rail, a mono `12px` counter shows the active section index `01 – 05` in
`--ink-3`, active one in `--amber`. Hidden ≤ 860px.

### 5.3 Custom cursor

Enabled **only** when `window.matchMedia('(hover: hover) and (pointer: fine)').matches`.
Otherwise both nodes get `display:none` and the native cursor is untouched (no
`cursor:none` on touch — that would be a bug on iPad trackpads).

```css
.cursor-dot  { width:5px;  height:5px;  background: var(--ink); border-radius:50%; }
.cursor-ring { width:30px; height:30px; border:1px solid rgba(242,237,228,0.35);
               border-radius:50%;
               transition: width .35s var(--e-expo), height .35s var(--e-expo),
                           border-color .35s var(--e-soft), background .35s var(--e-soft); }
```

Both `position:fixed; top:0; left:0; transform:translate(-50%,-50%);
pointer-events:none; z-index:9999/9998; mix-blend-mode: difference` on the dot only.

- Dot snaps to the pointer on `mousemove`.
- Ring lerps at `0.16` inside the RAF loop.
- Hovering `a, button, .work-row, .concept-card` → ring becomes `62px × 62px`,
  `border-color: var(--amber)`, `background: rgba(232,166,87,0.06)`.
- `body { cursor: none }` applies **only** under the fine-pointer media query.

This is the one interactive flourish. No magnetic buttons, no trailing particles.

### 5.4 Grain overlay

`position:fixed; inset:0; z-index:1; pointer-events:none; opacity:0.035;` with a
repeating background generated once at load from a 128×128 canvas of random grey noise
(`ctx.putImageData`, value `= Math.random()*255`, alpha 255) converted to a data URL.
Animated with `@keyframes grain` that steps `background-position` across 8 offsets at
`0.6s steps(1)` infinite — cheap, no per-frame JS.

---

## 6. Reveal system

One `IntersectionObserver`, `{ threshold: 0.25, rootMargin: '0px 0px -12% 0px' }`,
unobserving after first fire. It adds `.is-in` to any `[data-reveal]` element.

### 6.1 Per-letter title reveal

Split at load: every `.split` element's text becomes
`<span class="ch" style="transition-delay:{i * 0.028}s">…</span>`, preserving `<br>` and
rendering spaces as `&nbsp;` in a non-animated span. Spaces do not increment the counter.

```css
.ch { display:inline-block; opacity:0; transform: translateY(0.42em); filter: blur(10px);
      transition: opacity .95s var(--e-expo), transform .95s var(--e-expo),
                  filter .95s var(--e-expo); }
.is-in .ch { opacity:1; transform: translateY(0); filter: blur(0); }
```

### 6.2 Copy reveal

```css
[data-reveal] .rv { opacity:0; transform: translateY(24px); filter: blur(6px);
      transition: opacity .90s var(--e-quart), transform .90s var(--e-quart),
                  filter .90s var(--e-quart); transition-delay: .22s; }
```

Additional `.rv` siblings get `+0.08s` per index via inline `transition-delay`.

### 6.3 Rule wipe

```css
.rule { height:1px; background: var(--rule); transform: scaleX(0); transform-origin: left;
        transition: transform 1.2s var(--e-expo); }
.is-in .rule { transform: scaleX(1); }
```

### 6.4 Card clip-path wipe (Concepts)

```css
.concept-card { clip-path: inset(0 0 100% 0);
     transition: clip-path 1.25s var(--e-expo); }
.concept-card .plate { transform: scale(1.08);
     transition: transform 1.25s var(--e-expo); }
.is-in .concept-card { clip-path: inset(0 0 0 0); }
.is-in .concept-card .plate { transform: scale(1); }
```

Stagger: `transition-delay: {index * 0.12}s` on both card and plate.

### 6.5 Work-row reveal

```css
.work-row { opacity:0; transform: translateY(28px);
     transition: opacity .80s var(--e-quart), transform .80s var(--e-quart); }
```
Stagger `{index * 0.07}s`.

---

## 7. Section content & behaviour

> **Copy marked (PLACEHOLDER) is invented and should be swapped for real project data
> before launch. Contact details are real and must stay exactly as written.**

### 7.1 Hero — `#hero`, `min-height: 100svh`

- Eyebrow (top-left of the content block): `INDEPENDENT CREATIVE STUDIO`
- H1, `.split`:
  ```
  Mr Deeper
  <em>Studio</em>          ← italic line, color var(--amber)
  ```
- Lead paragraph `.rv`: *"A creative studio for brands that would rather be felt than
  skimmed. Direction, motion and identity — built one layer deeper."* (PLACEHOLDER)
- Bottom-left status line: a `6px` amber pulsing dot + `AVAILABLE FOR NEW WORK — 2026`
- Bottom-right scroll cue: vertical `SCROLL` in mono `10px`, `writing-mode: vertical-rl`,
  above a `1px × 56px` line whose `::after` (a `1px × 18px` amber segment) travels
  top→bottom on a `2.4s` `var(--e-soft)` infinite loop.
- Hero content sits in columns 1–7 of the grid, bottom-aligned at `12vh` from the
  section floor, so the Core stays visible in the right two-thirds. ≤ 860px it becomes
  full width and the Core sits behind the type (that is fine — the type is warm-white
  on additive amber, contrast holds).

### 7.2 Approach — `#studio`

Eyebrow `01 — APPROACH`. Section title `.split`: `We work below the obvious.`
Then a 3-column row (`grid-template-columns: repeat(3, 1fr)`, 1 col ≤860px), each:

| Index | Title | Body (PLACEHOLDER) |
|---|---|---|
| `01` | Direction | Concept, art direction and the thinking that holds a campaign together. |
| `02` | Motion | Animation, edit and sound-led storytelling for screens of every size. |
| `03` | Identity | Marks, systems and type that stay recognisable at any depth. |

Each column: mono index in `--ink-3`, a `.rule` above it, Instrument Serif `28px` title,
body copy. Rules wipe in left-to-right, staggered `0.12s`.

### 7.3 Client Work — `#work`

Eyebrow `02 — CLIENT WORK`. Title `.split`: `Selected client work.`
Editorial **row list**, not an image grid (no image assets exist):

```
01   Nordhavn Atelier        Brand Film              2025   ↗
02   Kestrel Audio           Identity & Motion       2025   ↗
03   Halden Coffee Roasters  Campaign Direction      2024   ↗
04   Vela Interiors          Launch Film             2024   ↗
05   Prism Athletic          Social Systems          2023   ↗
```
(all PLACEHOLDER)

Row: `display:grid; grid-template-columns: 56px 1fr 220px 80px 24px;` `padding: 28px 0;`
top hairline `var(--rule)`.

Hover (desktop only): row `background` sweeps in via a `::before` absolute layer
`transform: scaleX(0) → 1` from left, `0.6s var(--e-expo)`,
`background: linear-gradient(90deg, rgba(232,166,87,0.07), rgba(232,166,87,0))`; the
client name shifts `translateX(12px)` `0.5s var(--e-expo)`; the `↗` glyph fades
`opacity 0.25 → 1` and rotates `-45deg → 0`; the top hairline goes
`var(--rule) → var(--rule-strong)`.

≤ 860px: columns collapse to `40px 1fr`, discipline/year stack under the client name at
`12px --ink-3`, and hover effects are dropped.

### 7.4 Concepts — `#concepts`

Eyebrow `03 — CONCEPTS`. Title `.split`: `Self-initiated.`
Sub-line `.rv`: *"Work made for no one but us. Where the studio tests what it believes."*

4 cards, `grid-template-columns: repeat(2, 1fr)` (1 col ≤ 860px), `gap: clamp(16px,2.4vw,32px)`.

Each card = a `.plate` (aspect-ratio `4 / 3`) + caption. The plate carries **no image** —
it is a layered CSS composition, unique per card via a `--a` angle variable:

```css
.plate {
  background:
    radial-gradient(78% 62% at 26% 20%, rgba(232,166,87,0.20), transparent 64%),
    radial-gradient(52% 44% at 76% 82%, rgba(242,237,228,0.055), transparent 72%),
    repeating-linear-gradient(var(--a),
        rgba(242,237,228,0.045) 0 1px, rgba(242,237,228,0) 1px 8px),
    linear-gradient(168deg, #111111 0%, #060606 72%);
  border: 1px solid var(--rule);
  overflow: hidden;
}
```
Card scanline angles: `--a: 0deg / 90deg / 24deg / -24deg`.

`.concept-card` itself carries `background: var(--bg)` so the caption sits on a solid
tile rather than open canvas. The gap between cards still shows the WebGL stage.
Hover: plate `transform: scale(1.02)` `0.7s var(--e-expo)` and its border →
`var(--amber-dim)`.

| # | Title (PLACEHOLDER) | Meta |
|---|---|---|
| 01 | Undertow | Generative type study |
| 02 | Low Light | Motion sketch |
| 03 | Sediment | Poster series |
| 04 | Nocturne | Sound-reactive study |

### 7.5 Contact — `#contact`, `min-height: 90svh`

Eyebrow `04 — CONTACT`. Title `.split`: `Let's go <em>deeper</em>.` (italic amber word).
Sub-line `.rv`: *"Tell us what you're making. We'll tell you where the depth is."*
(PLACEHOLDER)

Three link rows, `padding: 22px 0`, top hairline, each `display:flex; justify-content:
space-between`, label in mono `--ink-3`, value in Instrument Serif `clamp(20px,2.6vw,34px)`
`--ink`:

| Label | Value | href |
|---|---|---|
| `EMAIL` | `denizzirig@gmail.com` | `mailto:denizzirig@gmail.com` |
| `INSTAGRAM` | `@mrdeeperstudio` | `https://instagram.com/mrdeeperstudio` (`target="_blank" rel="noopener"`) |
| `WHATSAPP` | `+49 177 795 5946` | `https://wa.me/491777955946` (`target="_blank" rel="noopener"`) |

Hover: value → `var(--amber)`, `translateX(10px)`, `0.5s var(--e-expo)`; hairline →
`var(--rule-strong)`.

### 7.6 Footer

Single row, `padding: 40px 0 56px`, top hairline: left `© 2026 MR DEEPER STUDIO`,
right `ALL RIGHTS RESERVED`. Mono `10px`, `--ink-3`.

---

## 8. Animation loop — exact order

```js
function tick() {
  requestAnimationFrame(tick);
  const dt = Math.min(clock.getDelta(), 0.05);   // clamp after tab-switch
  const t  = clock.getElapsedTime();

  // 1. read + smooth scroll
  // 2. smooth pointer
  // 3. cursor ring lerp + DOM write
  // 4. uDisperse curve (§4.3)
  // 5. core rotation / bob (§4.4)
  // 6. ring rotations (§3.7)
  // 7. glow sprite scale (§3.8)
  // 8. dust integration (§3.9) → positions.needsUpdate = true
  // 9. camera path + lookAt (§4.2)
  // 10. uniform writes: uTime, uPointer, uScroll, uDisperse
  // 11. rail fill height + active section index
  // 12. renderer.render(scene, camera)
}
```

Only **three** DOM writes happen per frame (cursor ring transform, rail fill height,
scrim opacity); all are on `position:fixed` elements and touch only compositor
properties, so no layout is triggered. Everything else is driven by CSS classes set by the IntersectionObserver.

### 8.1 Resize

Debounced `150ms`. Recomputes `W/H`, `camera.aspect`, `updateProjectionMatrix()`,
`renderer.setSize`, `setPixelRatio(min(dpr, LOW ? 1.5 : 2))`, and
`bgUniforms.uResolution.set(W, H)`. It does **not** rebuild geometry — the `LOW` tier is
decided once at load, so rotating a phone never causes a stutter.

### 8.2 Visibility

`document.addEventListener('visibilitychange', …)` — when hidden, skip
`renderer.render` (keep the RAF alive so `clock` stays sane, but the `dt` clamp handles
the return).

---

## 9. Performance budget

- Draw calls: **6** desktop (bg, shell, cage, ring1, ring2, glow, dust = 7) / **5** mobile.
- Vertices: 6000 points + ~1280 cage line-verts + 320 dust ≈ **7.6k** desktop,
  ≈ 2.9k mobile.
- Zero textures loaded from network; two tiny canvas textures (128², 32²) + one 128²
  grain data-URL.
- Zero shadow passes, zero post-processing, zero render targets.
- Total network: `three.module.js` (~600 KB gzip-served by unpkg) + 3 font families.
  No other requests.

Target: 60fps desktop, ≥ 50fps on an iPhone 12 / mid-range Android.

---

## 10. Accessibility & fallback

- All decorative WebGL is `aria-hidden="true"` on the canvas.
- Every animated text node keeps its real text content in the DOM (the split wraps
  characters in spans — screen readers still read the string; each `.ch` inherits normal
  text flow and the title carries an `aria-label` with the plain string).
- `:focus-visible` on all links/buttons: `outline: 1px solid var(--amber);
  outline-offset: 4px`.
- If WebGL context creation throws, the canvas is removed and `body` falls back to
  `background: radial-gradient(70% 50% at 50% 30%, #141110, #0a0a0a)`. The whole page
  still reads and scrolls.
- Contrast on `--bg`: `--ink` 15.6:1, `--ink-2` 7.4:1, `--amber` 8.2:1, `--ink-3` 4.8:1.
  All pass AA at the sizes they are used. `--ink-3` carries the 11px meta text, so it is
  the binding constraint — do not darken it below `#837d75`.
