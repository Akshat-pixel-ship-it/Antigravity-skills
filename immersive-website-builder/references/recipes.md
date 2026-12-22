# Recipes

## 1. Lenis + GSAP ScrollTrigger sync
```js
import Lenis from 'lenis';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
gsap.registerPlugin(ScrollTrigger);

const lenis = new Lenis({ lerp: 0.08, smoothWheel: true });
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((t) => lenis.raf(t * 1000));
gsap.ticker.lagSmoothing(0);
document.fonts.ready.then(() => ScrollTrigger.refresh());
```

## 2. Masked line reveal
```html
<h1 class="reveal"><span class="line"><span>We shape how brands</span></span></h1>
```
```css
.line { display:block; overflow:hidden; }
.line > span { display:block; will-change: transform; }
```
```js
gsap.fromTo('.reveal .line > span',
  { yPercent: 110 },
  { yPercent: 0, duration: 1.2, ease: 'power3.out', stagger: 0.08,
    scrollTrigger: { trigger: '.reveal', start: 'top 80%' } });
```

## 3. Pinned hero driving a 3D object
```js
const tl = gsap.timeline({
  scrollTrigger: { trigger: '.hero', start: 'top top', end: '+=200%',
                   scrub: 1, pin: true }
});
tl.to(mesh.rotation, { y: Math.PI * 2, x: 0.6, ease: 'none' }, 0)
  .to(mesh.scale, { x: 1.4, y: 1.4, z: 1.4 }, 0)
  .to(material.uniforms.uDissolve, { value: 1 }, 0.5)   // particle dissolve
  .to('.hero__title', { opacity: 0, y: -80 }, 0.2);
```

## 4. Chrome hero object (Three.js)
```js
import * as THREE from 'three';
import { RoomEnvironment } from 'three/examples/jsm/environments/RoomEnvironment.js';

const renderer = new THREE.WebGLRenderer({ canvas, antialias:true, alpha:true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.toneMapping = THREE.ACESFilmicToneMapping;
const scene = new THREE.Scene();
scene.environment = new THREE.PMREMGenerator(renderer)
  .fromScene(new RoomEnvironment(), 0.04).texture;

const mesh = new THREE.Mesh(
  new THREE.TorusKnotGeometry(1, 0.32, 256, 32),
  new THREE.MeshPhysicalMaterial({ color:0xffffff, metalness:1, roughness:0.18,
    clearcoat:1, envMapIntensity:1.4 })
);
scene.add(mesh);
renderer.setAnimationLoop(() => { mesh.rotation.y += 0.004; renderer.render(scene, camera); });
document.addEventListener('visibilitychange', () =>
  renderer.setAnimationLoop(document.hidden ? null : loop));
```

## 5. Custom cursor pill ("View works →")
```js
const cur = document.querySelector('.cursor');
const x = gsap.quickTo(cur, 'x', { duration:.4, ease:'power3' });
const y = gsap.quickTo(cur, 'y', { duration:.4, ease:'power3' });
addEventListener('pointermove', e => { x(e.clientX); y(e.clientY); });
document.querySelectorAll('[data-cursor]').forEach(el => {
  el.addEventListener('pointerenter', () => { cur.textContent = el.dataset.cursor; cur.classList.add('is-active'); });
  el.addEventListener('pointerleave', () => cur.classList.remove('is-active'));
});
```

## 6. Loader (counter then reveal)
```js
const tl = gsap.timeline({ defaults:{ ease:'power3.inOut' } });
tl.to({ n:0 }, { n:100, duration:1.6, onUpdate(){ counter.textContent = Math.round(this.targets()[0].n); } })
  .to('.loader', { yPercent:-100, duration:.9 })
  .from('.hero .line > span', { yPercent:110, stagger:.08, duration:1.1, ease:'power3.out' }, '-=.4');
```

## 7. Horizontal scroll carousel with progress bar
```js
const track = document.querySelector('.track');
gsap.to(track, { x: () => -(track.scrollWidth - innerWidth), ease:'none',
  scrollTrigger: { trigger:'.carousel', pin:true, scrub:1,
    end: () => '+=' + track.scrollWidth, invalidateOnRefresh:true,
    onUpdate: s => bar.style.transform = `scaleX(${s.progress})` } });
```

## 8. Film grain + vignette (cinematic archetype)
```css
.grain::after{content:"";position:fixed;inset:-50%;pointer-events:none;z-index:50;opacity:.07;
  background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='200' height='200'><filter id='n'><feTurbulence baseFrequency='.9' numOctaves='2'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");
  animation:grain 1s steps(6) infinite;}
@keyframes grain{0%{transform:translate(0)}20%{transform:translate(-3%,2%)}40%{transform:translate(2%,-3%)}60%{transform:translate(-2%,-2%)}80%{transform:translate(3%,3%)}100%{transform:translate(0)}}
.vignette{position:fixed;inset:0;pointer-events:none;z-index:49;
  background:radial-gradient(ellipse at center,transparent 45%,rgba(0,0,0,.65) 100%);}
```

## 9. Retro-OS window (technical archetype)
```css
.win{background:#c0c0b8;color:#111;border:1px solid #fff;box-shadow:inset -1px -1px #6b6b66, 6px 6px 0 rgba(0,0,0,.6);font:12px/1.4 var(--mono)}
.win__bar{display:flex;justify-content:space-between;padding:2px 6px;background:#1a22ff;color:#fff;text-transform:uppercase;letter-spacing:.08em}
```
