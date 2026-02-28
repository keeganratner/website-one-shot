# Wow Effects Reference

A catalogue of high-polish interactive effects for business demo sites. The design agent selects appropriate effects based on the aesthetic profile; the structure agent adds the necessary components; the merger agent implements them.

**Golden rule**: Maximum 2 wow effects per site — hero effect + scroll reveals is the standard combination. Never stack more than this or the site feels chaotic.

**Speed rule**: If the business is local services or healthcare, prioritize fast load time over impressive effects. An unimpressed visitor who got there fast is better than an impressed one who left during load.

---

## Effect 1: Particle Network Background

**Best for**: `professional-authority`, `modern-tech`
**Inspiration**: darminecapital.com

A canvas-based particle system where particles drift slowly and draw connecting lines between nearby ones. Mouse movement causes nearby connections to brighten and strengthen — creating the impression that the site responds to the visitor.

### Implementation Pattern (Next.js Client Component)

```tsx
// components/ParticleBackground.tsx
'use client'

import { useEffect, useRef } from 'react'

interface Particle {
  x: number
  y: number
  vx: number
  vy: number
}

export function ParticleBackground({ accentColor = 'rgba(201,164,78,' }: { accentColor?: string }) {
  const canvasRef = useRef<HTMLCanvasElement>(null)
  const mouse = useRef({ x: -9999, y: -9999 })

  useEffect(() => {
    const canvas = canvasRef.current
    if (!canvas) return
    const ctx = canvas.getContext('2d')!
    const dpr = window.devicePixelRatio || 1
    const PARTICLE_COUNT = 120
    const CONNECTION_DIST = 160
    const MOUSE_RADIUS = 220
    const particles: Particle[] = []

    const resize = () => {
      canvas.width = window.innerWidth * dpr
      canvas.height = window.innerHeight * dpr
      canvas.style.width = '100vw'
      canvas.style.height = '100vh'
      ctx.scale(dpr, dpr)
    }

    const init = () => {
      resize()
      particles.length = 0
      for (let i = 0; i < PARTICLE_COUNT; i++) {
        particles.push({
          x: Math.random() * window.innerWidth,
          y: Math.random() * window.innerHeight,
          vx: (Math.random() - 0.5) * 0.4,
          vy: (Math.random() - 0.5) * 0.4,
        })
      }
    }

    const draw = () => {
      ctx.clearRect(0, 0, window.innerWidth, window.innerHeight)

      for (const p of particles) {
        p.x += p.vx
        p.y += p.vy
        if (p.x < 0 || p.x > window.innerWidth) p.vx *= -1
        if (p.y < 0 || p.y > window.innerHeight) p.vy *= -1
      }

      for (let i = 0; i < particles.length; i++) {
        for (let j = i + 1; j < particles.length; j++) {
          const dx = particles[i].x - particles[j].x
          const dy = particles[i].y - particles[j].y
          const dist = Math.sqrt(dx * dx + dy * dy)
          if (dist < CONNECTION_DIST) {
            const mdx = mouse.current.x - particles[i].x
            const mdy = mouse.current.y - particles[i].y
            const mouseDist = Math.sqrt(mdx * mdx + mdy * mdy)
            const mouseBoost = mouseDist < MOUSE_RADIUS ? 1 - mouseDist / MOUSE_RADIUS : 0
            const opacity = (1 - dist / CONNECTION_DIST) * (0.15 + mouseBoost * 0.5)
            ctx.beginPath()
            ctx.moveTo(particles[i].x, particles[i].y)
            ctx.lineTo(particles[j].x, particles[j].y)
            ctx.strokeStyle = `${accentColor}${opacity})`
            ctx.lineWidth = mouseBoost > 0 ? 1.5 : 0.8
            ctx.stroke()
          }
        }
      }

      requestAnimationFrame(draw)
    }

    init()
    draw()

    const onMouse = (e: MouseEvent) => {
      mouse.current = { x: e.clientX, y: e.clientY }
    }
    window.addEventListener('resize', init)
    window.addEventListener('mousemove', onMouse)
    return () => {
      window.removeEventListener('resize', init)
      window.removeEventListener('mousemove', onMouse)
    }
  }, [accentColor])

  return (
    <canvas
      ref={canvasRef}
      className="fixed inset-0 pointer-events-none"
      style={{ zIndex: 0 }}
    />
  )
}
```

**Usage**: Place `<ParticleBackground accentColor="rgba(201,164,78," />` in the root layout or hero section. All page content must have `relative z-10` to sit above it.

**Tuning per brand**: Change `accentColor` to match the site accent. For navy/gold: `rgba(201,164,78,`. For blue/cyan: `rgba(6,182,212,`. For purple: `rgba(124,58,237,`.

---

## Effect 2: Scroll Storytelling — Intersection Observer Reveals

**Best for**: All profiles except `dependable-local`
**Standard pairing**: Always combine with any hero effect for the full experience.

Elements are invisible and slightly offset on load. As the user scrolls and they enter the viewport, they smoothly transition to visible. Children stagger so they cascade into view rather than all appearing at once.

### Implementation Pattern (Next.js Client Component)

```tsx
// components/RevealOnScroll.tsx
'use client'

import { useEffect, useRef, ReactNode } from 'react'

interface Props {
  children: ReactNode
  className?: string
  delay?: number // milliseconds, for manual stagger outside the component
  direction?: 'up' | 'left' | 'right'
}

export function RevealOnScroll({ children, className = '', delay = 0, direction = 'up' }: Props) {
  const ref = useRef<HTMLDivElement>(null)

  useEffect(() => {
    const el = ref.current
    if (!el) return

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setTimeout(() => {
            el.classList.add('revealed')
          }, delay)
          observer.disconnect()
        }
      },
      { threshold: 0.1, rootMargin: '0px 0px -40px 0px' }
    )
    observer.observe(el)
    return () => observer.disconnect()
  }, [delay])

  const transforms = {
    up: 'translateY(28px)',
    left: 'translateX(-28px)',
    right: 'translateX(28px)',
  }

  return (
    <div
      ref={ref}
      className={className}
      style={{
        opacity: 0,
        transform: transforms[direction],
        transition: 'opacity 0.7s cubic-bezier(0.22, 1, 0.36, 1), transform 0.7s cubic-bezier(0.22, 1, 0.36, 1)',
      }}
      data-reveal
    >
      {children}
    </div>
  )
}
```

**For staggered children** (e.g. a grid of service cards), wrap each card with increasing delay:
```tsx
{services.map((service, i) => (
  <RevealOnScroll key={service.id} delay={i * 80}>
    <ServiceCard {...service} />
  </RevealOnScroll>
))}
```

**CSS global class** (add to `globals.css`):
```css
[data-reveal].revealed {
  opacity: 1 !important;
  transform: none !important;
}
```

---

## Effect 3: Glassmorphism Navigation

**Best for**: `professional-authority`, `modern-tech`, `luxury-property`

Navigation that starts transparent at the top of the page and gains a frosted glass blur effect after the user scrolls past the hero.

### Implementation Pattern

```tsx
// components/GlassNav.tsx
'use client'

import { useEffect, useState } from 'react'

export function GlassNav({ children }: { children: React.ReactNode }) {
  const [scrolled, setScrolled] = useState(false)

  useEffect(() => {
    const onScroll = () => setScrolled(window.scrollY > 60)
    window.addEventListener('scroll', onScroll, { passive: true })
    return () => window.removeEventListener('scroll', onScroll)
  }, [])

  return (
    <nav
      className={`fixed top-0 left-0 right-0 z-50 transition-all duration-500 px-6 py-4 ${
        scrolled
          ? 'bg-white/10 backdrop-blur-xl border-b border-white/10 shadow-sm'
          : 'bg-transparent'
      }`}
    >
      {children}
    </nav>
  )
}
```

---

## Effect 4: Ambient Glow / Radial Gradient Hero

**Best for**: `professional-authority`, `modern-tech`, `approachable-expert`

A pulsing radial gradient glow behind the hero headline — adds depth and energy without being distracting.

### CSS-Only Implementation (no JS needed)

```css
/* In globals.css */
.hero-glow {
  position: relative;
}

.hero-glow::before {
  content: '';
  position: absolute;
  inset: -20%;
  background: radial-gradient(ellipse 60% 40% at 50% 50%, var(--accent-glow), transparent 70%);
  animation: glow-drift 10s ease-in-out infinite;
  pointer-events: none;
  z-index: -1;
}

@keyframes glow-drift {
  0%, 100% { transform: translate(0, 0) scale(1); opacity: 0.6; }
  33% { transform: translate(3%, -5%) scale(1.05); opacity: 0.8; }
  66% { transform: translate(-3%, 5%) scale(0.95); opacity: 0.5; }
}
```

Set `--accent-glow` in the Tailwind config or CSS variables to the brand's accent color at ~30% opacity.

---

## Effect 5: Noise Texture Overlay

**Best for**: Any profile — adds tactile quality at near-zero performance cost.

An SVG noise texture applied as a subtle overlay across the entire page surface. At 3% opacity, it's barely perceptible but adds depth that makes the design feel crafted rather than flat.

### Implementation (Single CSS class, no JS)

```css
/* Add to root layout or body in globals.css */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 9999;
  opacity: 0.03;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
  background-size: 200px 200px;
}
```

This is nearly always appropriate to include. Skip only for `dependable-local` where every byte counts.

---

## Effect 6: Organic Blob Background

**Best for**: `calm-organic`, `approachable-expert`

Soft, morphing blob shapes in the background that slowly animate — creates an organic, living quality without being aggressive.

### CSS-Only Implementation

```css
/* Blob component — use as an absolutely positioned div */
.blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(60px);
  opacity: 0.35;
  animation: blob-morph 12s ease-in-out infinite;
}

.blob-1 {
  width: 400px;
  height: 400px;
  background: var(--color-primary);
  top: -100px;
  right: -100px;
  animation-delay: 0s;
}

.blob-2 {
  width: 300px;
  height: 300px;
  background: var(--color-accent);
  bottom: -50px;
  left: -50px;
  animation-delay: -4s;
}

@keyframes blob-morph {
  0%, 100% { border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%; transform: translate(0, 0); }
  33% { border-radius: 30% 60% 70% 40% / 50% 60% 30% 60%; transform: translate(20px, -20px); }
  66% { border-radius: 50% 60% 30% 60% / 40% 30% 70% 60%; transform: translate(-20px, 20px); }
}
```

---

## Effect 7: Micro-interactions

**Best for**: All profiles — always implement these baseline micro-interactions.

These small touches make the site feel alive and crafted.

```css
/* Button lift */
.btn-primary {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px -6px var(--color-primary-shadow);
}

/* Card hover */
.card {
  transition: border-color 0.3s ease, box-shadow 0.3s ease, transform 0.3s ease;
}
.card:hover {
  border-color: var(--color-accent);
  box-shadow: 0 12px 40px -8px rgba(0, 0, 0, 0.15);
  transform: translateY(-3px);
}

/* Animated underline links */
.link-underline {
  position: relative;
  text-decoration: none;
}
.link-underline::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 1.5px;
  background: currentColor;
  transition: width 0.3s ease;
}
.link-underline:hover::after {
  width: 100%;
}
```

---

## Effect Selection Quick Guide

| Profile | Hero Effect | Scroll Effect | Extra |
|---|---|---|---|
| `professional-authority` | Particle network | Staggered fade-up | Glassmorphism nav + ambient glow |
| `modern-tech` | Dot grid pulse or gradient orbs | Fade + horizontal offset | Glassmorphism nav |
| `luxury-property` | CSS parallax on hero image | Full-section snap scroll | Image clip-mask reveals |
| `editorial-bold` | Text split reveal on load | Horizontal scroll portfolio | Cursor-trail color on hover |
| `warm-hospitality` | Warm gradient shift | Staggered card slides | None |
| `calm-organic` | Blob background morph | Gentle fade-up (no offset) | None |
| `bold-conversion` | Product carousel | Sticky CTA bar | Counter animations |
| `dependable-local` | **None** | Simple slide-in for cards | None |
| `clinical-trust` | Soft ambient glow | Gentle fade-up | None |
| `approachable-expert` | Gradient hero shift | Staggered testimonials | Blob background (subtle) |

**Always include**: Noise texture overlay (all profiles except `dependable-local`) + micro-interactions on buttons and cards.

---

## Animation Libraries: When to Use What

For effects that go beyond CSS/vanilla JS, use one of these libraries. Install only what's needed — don't add all of them to a single project.

### GSAP (GreenSock Animation Platform)
**npm**: `gsap`
**When to use**: Complex, sequenced, timeline-based animations. Best for `editorial-bold` and `modern-tech` profiles where animation IS the product.

**Key capabilities**:
- Timeline control for perfectly sequenced entrance animations
- SVG morphing (MorphSVG plugin) — letters/shapes transform into other shapes
- Complex motion paths — elements follow curved trajectories
- Fine-grained easing control with custom curves
- ScrollTrigger plugin for scroll-linked animations (elements animate as you scroll)
- 3D transforms and perspective effects
- Works with React via `useGSAP` hook

**Best use cases for demos**:
```tsx
// Hero text split-reveal (editorial-bold)
import { gsap } from 'gsap'
import { SplitText } from 'gsap/SplitText'

// Each character animates in with stagger
gsap.from(chars, {
  opacity: 0,
  y: 60,
  rotationX: -90,
  stagger: 0.02,
  duration: 0.8,
  ease: 'back.out(2)'
})
```

```tsx
// Scroll-triggered section reveals with ScrollTrigger
import ScrollTrigger from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)

gsap.from('.section-element', {
  y: 80,
  opacity: 0,
  duration: 1,
  scrollTrigger: {
    trigger: '.section',
    start: 'top 80%',
    end: 'top 20%',
    scrub: false, // true = animation scrubs with scroll
  }
})
```

**Install**: `npm install gsap`
**Weight**: ~60KB — only add for profiles where animation complexity justifies it (`editorial-bold`, `modern-tech`, `luxury-property`)

---

### Framer Motion
**npm**: `framer-motion`
**When to use**: React-native animations. Best default choice for React/Next.js projects needing beyond-CSS motion. Better DX than GSAP for React.

**Key capabilities**:
- `motion.div` wraps any element with animation superpowers
- `AnimatePresence` for smooth mount/unmount transitions
- `useScroll` + `useTransform` for scroll-linked effects
- `whileHover`, `whileTap`, `whileInView` for interaction states
- Layout animations (smooth transitions when DOM changes)
- Shared layout animations between pages

**Best use cases for demos**:
```tsx
// Scroll reveal (replaces RevealOnScroll component when framer-motion is installed)
import { motion } from 'framer-motion'

<motion.div
  initial={{ opacity: 0, y: 28 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true, margin: '-40px' }}
  transition={{ duration: 0.7, ease: [0.22, 1, 0.36, 1] }}
>
  {children}
</motion.div>

// Staggered children
<motion.div
  variants={{ visible: { transition: { staggerChildren: 0.08 } } }}
  initial="hidden"
  whileInView="visible"
  viewport={{ once: true }}
>
  {items.map(item => (
    <motion.div
      key={item.id}
      variants={{ hidden: { opacity: 0, y: 20 }, visible: { opacity: 1, y: 0 } }}
    >
      {item.content}
    </motion.div>
  ))}
</motion.div>

// Parallax hero (luxury-property)
import { useScroll, useTransform } from 'framer-motion'
const { scrollY } = useScroll()
const y = useTransform(scrollY, [0, 500], [0, 150])
<motion.div style={{ y }} className="hero-image" />
```

**Install**: `npm install framer-motion`
**Weight**: ~90KB — good default for most profiles except `dependable-local` and `clinical-trust` (speed > animation)
**Recommendation**: **This is the default animation library for this skill**. Add it unless the profile is `dependable-local` or `clinical-trust`.

---

### Anime.js
**npm**: `animejs`
**When to use**: Lightweight alternative to GSAP for SVG animations, counters, and single-effect animations. Good when you need one specific animated thing and don't want GSAP's weight.

**Key capabilities**:
- CSS property animations (colors, transforms, dimensions)
- SVG path drawing animations (lines draw themselves in)
- Animated number counters
- Staggered grid animations
- Easing library

**Best use cases for demos**:
```js
import anime from 'animejs'

// Animated counter (bold-conversion — show "500+ clients served")
anime({
  targets: '#counter',
  innerHTML: [0, 500],
  round: 1,
  easing: 'easeOutExpo',
  duration: 2000,
})

// SVG line drawing (modern-tech — animate a circuit/flow diagram)
anime({
  targets: '.svg-path',
  strokeDashoffset: [anime.setDashoffset, 0],
  easing: 'easeInOutSine',
  duration: 1500,
  delay: (el, i) => i * 250,
})
```

**Install**: `npm install animejs`
**Weight**: ~17KB — lightest option when GSAP/Framer Motion would be overkill

---

### Lottie
**npm**: `lottie-react` (for React/Next.js)
**When to use**: Playing designer-created animations exported from Adobe After Effects as JSON. Best for loading states, empty states, icon animations, and hero illustrations that need professional animation quality.

**Key capabilities**:
- Plays complex After Effects animations with perfect fidelity
- Lightweight at runtime (JSON file, not video)
- Controllable: play, pause, loop, speed, direction
- Free animations at LottieFiles.com

**Best use cases for demos**:
```tsx
import Lottie from 'lottie-react'
import heroAnimation from '@/animations/hero.json' // from lottiefiles.com

// Animated hero illustration (calm-organic, warm-hospitality)
<Lottie
  animationData={heroAnimation}
  loop={true}
  className="w-full max-w-md"
/>

// Loading state animation
<Lottie animationData={loadingJson} style={{ width: 80, height: 80 }} />
```

**Where to find free animations**: https://lottiefiles.com/featured
**Install**: `npm install lottie-react`
**Weight**: ~20KB base + animation JSON — good for hero illustrations, icons, loading states

---

## Library Selection Guide Per Profile

| Profile | Primary Library | When to Add GSAP | Notes |
|---|---|---|---|
| `professional-authority` | Framer Motion | No | Framer handles scroll reveals + parallax |
| `modern-tech` | Framer Motion | If text-split reveal needed | GSAP for SplitText only |
| `luxury-property` | Framer Motion + GSAP ScrollTrigger | Yes — for scroll-scrubbed effects | Parallax + clip reveals justify GSAP |
| `editorial-bold` | GSAP | Required | Complex sequences are GSAP's specialty |
| `warm-hospitality` | Framer Motion | No | Keep it simple and fast |
| `calm-organic` | Framer Motion | No | Gentle motion, no need for GSAP |
| `bold-conversion` | Anime.js | No | Counter animations + Framer for reveals |
| `dependable-local` | **None** | Never | Speed is priority |
| `clinical-trust` | Framer Motion | No | Subtle use only |
| `approachable-expert` | Framer Motion | No | Personal warmth over spectacle |

**Lottie**: Consider for any profile when a hero illustration would make the site more memorable than a static image. Check lottiefiles.com for industry-appropriate animations before committing to a static layout.
