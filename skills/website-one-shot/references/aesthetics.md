# Aesthetics Reference

Maps business industry to a design profile. Read this during Phase 2 (Synthesis) to select the right aesthetic for the site.

Each profile includes: color system, typography pairing, layout style, animation personality, and recommended wow effects from `wow-effects.md`.

---

## Industry Classification Guide

Classify the business into one of these categories based on `BRIEF.md`:

| Industry | Examples | Profile |
|---|---|---|
| Law, Finance, Consulting | Law firms, accountants, financial advisors, management consultants, insurance | `professional-authority` |
| Restaurant, Café, Food | Restaurants, cafés, bakeries, catering, food trucks, breweries | `warm-hospitality` |
| Health, Wellness, Spa | Gyms, yoga studios, spas, massage therapy, nutritionists, mental health | `calm-organic` |
| Technology, SaaS, Software | Software products, dev agencies, IT services, cybersecurity, AI startups | `modern-tech` |
| Real Estate | Realtors, property management, home builders, commercial real estate | `luxury-property` |
| Creative Services | Design studios, photographers, videographers, architects, artists | `editorial-bold` |
| Retail, E-commerce | Physical retail, online stores, boutiques, product brands | `bold-conversion` |
| Local Services | Plumbers, electricians, HVAC, landscaping, cleaning, auto repair, contractors | `dependable-local` |
| Medical, Dental, Healthcare | Dental offices, clinics, chiropractors, physical therapy, veterinarians | `clinical-trust` |
| Education, Coaching | Tutors, coaches, training programs, online courses, schools | `approachable-expert` |

If a business spans two categories, pick the one that better matches their primary audience and revenue.

---

## Profile Definitions

### `professional-authority`
*For: Law, Finance, Consulting, Insurance*

**Feel**: Refined, trustworthy, established. Signals expertise and credibility before a word is read.

**Colors**:
- Primary: `#1a2744` (deep navy)
- Secondary: `#2c3e6b` (lighter navy)
- Accent: `#c9a44e` (antique gold)
- Neutral: `#f8f7f4` (warm white)
- Text: `#1a1a2e` (near-black)

**Typography**:
- Display: `Playfair Display` (serif, authoritative)
- Body: `Source Sans 3` (clean, readable)

**Layout**: Generous whitespace, centered or left-aligned sections, subtle borders and dividers, never cluttered.

**Animation personality**: Slow, deliberate. Fade-ins only, no bounce or spring.

**Recommended wow effects**:
- Hero: Particle network (canvas particles with mouse-reactive connections — data/precision aesthetic)
- Scroll: Staggered fade-up section reveals via IntersectionObserver
- Nav: Glassmorphism (`backdrop-filter: blur(20px)`)
- Ambient: Subtle radial gradient glow behind hero heading
- Micro: Button lifts 2px on hover, underline links animate width

---

### `warm-hospitality`
*For: Restaurants, Cafés, Catering, Food & Beverage*

**Feel**: Inviting, appetite-inducing, sensory. Photography-first. Makes visitors want to walk through the door.

**Colors**:
- Primary: `#8b4513` (warm sienna/brown)
- Secondary: `#d4702a` (burnt orange)
- Accent: `#f5e6c8` (cream/wheat)
- Neutral: `#fdf8f0` (off-white warm)
- Text: `#2d1a0e` (dark brown)

**Typography**:
- Display: `Cormorant Garamond` (elegant serif, food-editorial feel)
- Body: `Lato` (clean, approachable)

**Layout**: Large imagery sections, full-bleed photos, slightly dense but warm — like a well-designed menu.

**Animation personality**: Warm, smooth. Gentle fades and slides, nothing jarring.

**Recommended wow effects**:
- Hero: Slow warm gradient shift (amber/sienna hues morph across hero background)
- Scroll: Menu items and cards slide in staggered from slight offset
- Nav: Slight transparency with warm background tint
- Micro: Card hover reveals warm overlay with "View Menu" / "Reserve" CTA

---

### `calm-organic`
*For: Health, Wellness, Spa, Yoga, Mental Health, Nutrition*

**Feel**: Serene, grounded, breathable. Visitors should feel calmer just by looking at it.

**Colors**:
- Primary: `#4a7c59` (sage green)
- Secondary: `#8b7355` (warm stone)
- Accent: `#c8b8a2` (soft sand)
- Neutral: `#f9f7f4` (cream white)
- Text: `#2a2a2a` (soft black)

**Typography**:
- Display: `Cormorant` (organic, flowing)
- Body: `Nunito` (round, friendly)

**Layout**: Abundant whitespace, rounded corners everywhere, soft shadows, organic shapes (blob SVGs as dividers/backgrounds).

**Animation personality**: Float-in, very soft. Like things gently settling into place.

**Recommended wow effects**:
- Hero: Floating blob/gradient morphing in background (CSS `border-radius` animation on a blur div)
- Scroll: Elements fade in with slight upward drift (no dramatic motion)
- Nav: Minimal, borderless, sticky with light blur
- Micro: Buttons have soft pulse on hover, forms have gentle focus rings

---

### `modern-tech`
*For: SaaS, Software, Dev Agencies, IT, AI, Cybersecurity*

**Feel**: Sharp, capable, forward-looking. Signals technical credibility and innovation.

**Colors** (dark mode default):
- Background: `#0d0d14` (near-black)
- Primary: `#7c3aed` (electric violet)
- Secondary: `#2563eb` (electric blue)
- Accent: `#06b6d4` (cyan highlight)
- Surface: `#1a1a2e` (dark card)
- Text: `#e2e8f0` (light gray)

**Typography**:
- Display: `Space Grotesk` (geometric, technical)
- Body: `Inter` (system-level clean)
- Code: `JetBrains Mono` for any code snippets

**Layout**: Dense grid, tight spacing, monospace accents, glowing borders on cards.

**Animation personality**: Fast, precise. Things snap into place. Typewriter effects acceptable in hero.

**Recommended wow effects**:
- Hero: Animated dot grid/matrix that pulses slowly (CSS grid + keyframe opacity)
- Scroll: Elements translate in with slight horizontal offset (not just vertical)
- Nav: Thin glowing border-bottom on active, blurred dark background
- Ambient: Gradient glow orbs floating behind hero (blurred circles, `mix-blend-mode: screen`)
- Micro: Buttons emit brief glow pulse on hover

---

### `luxury-property`
*For: Real Estate, Property Management, High-End Builders*

**Feel**: Premium, data-forward, aspirational. Every property should look like a cover story.

**Colors**:
- Primary: `#0a0a0a` (near-black)
- Secondary: `#1c1c1c` (dark charcoal)
- Accent: `#b8960c` (gold)
- Neutral: `#f5f0e8` (warm cream)
- Text on light: `#1a1a1a`

**Typography**:
- Display: `Cormorant Garamond` (editorial, luxury magazine)
- Body: `Montserrat` (clean data-presentation)

**Layout**: Full-screen hero with dramatic photography, generous section heights, property stats displayed like editorial data visualizations.

**Animation personality**: Slow, deliberate parallax. Section transitions that feel like turning pages.

**Recommended wow effects**:
- Hero: CSS parallax on hero image (`transform: translateY()` tied to scroll position)
- Scroll: Full-section snap scrolling (`scroll-snap-type: y mandatory`)
- Image reveals: Photos slide in from behind a clipping mask on scroll
- Nav: Minimal — just logo + phone + "Book Viewing" button
- Micro: Property cards expand slightly on hover with featured image zoom

---

### `editorial-bold`
*For: Design Agencies, Photographers, Videographers, Artists, Architects*

**Feel**: Unapologetically opinionated. The site IS the portfolio — it's the work.

**Colors**: These should be decided per-project based on the brand, but default to:
- Background: `#f2f0eb` (warm paper/off-white)
- Primary: `#0f0f0f` (ink black)
- Accent: One bold punchy color tied to their brand
- Typography: Black and white with accent pops

**Typography**:
- Display: `Bebas Neue` or `Anton` (impact, condensed bold) — but vary this per-brand
- Body: `DM Sans` (clean, modern)

**Layout**: Asymmetric. Grid-breaking elements. Overlap. Large type. Full-bleed images alternating with tight text blocks.

**Animation personality**: Snappy and theatrical. Type splits, images slide, elements overlap.

**Recommended wow effects**:
- Hero: Large text that splits/reveals letter by letter or word by word on load
- Scroll: Cursor leaves a color trail (CSS clip-path reveal on scroll, not actual cursor tracking)
- Horizontal scroll: Portfolio section scrolls horizontally while page scrolls vertically
- Micro: Images have dramatic overlay on hover with project title

---

### `bold-conversion`
*For: Retail, E-commerce, Product Brands, Consumer Apps*

**Feel**: High energy, urgent, product-forward. Every scroll should feel like opportunity.

**Colors**:
- Primary: `#e11d48` (bold red/pink — or match brand)
- Secondary: `#1d4ed8` (electric blue as contrast)
- Accent: `#fbbf24` (amber — urgency/offers)
- Neutral: `#ffffff` (pure white to let products pop)
- Text: `#111827` (near-black)

**Typography**:
- Display: `Barlow Condensed` or `Oswald` (bold, compact — sale/retail energy)
- Body: `Inter` (clean and readable)

**Layout**: Dense, product-grid forward, floating banners, sticky CTA bars, social proof everywhere.

**Animation personality**: Fast, punchy. Nothing subtle.

**Recommended wow effects**:
- Hero: Auto-rotating product/offer carousel
- Scroll: CTA sticky bar appears after passing the hero
- Social proof: Live-update style animation on review counts (CSS counter animation)
- Micro: Add-to-cart buttons have satisfying click animation

---

### `dependable-local`
*For: Plumbers, Electricians, HVAC, Landscaping, Cleaning, Auto Repair, Contractors*

**Feel**: Trustworthy, no-nonsense, easy to contact. Fast to load. Focused on getting the phone to ring.

**Colors**:
- Primary: `#1e40af` (trust blue)
- Secondary: `#ea580c` (action orange — phone number, CTA)
- Neutral: `#f9fafb` (light gray background)
- Text: `#111827` (near-black)

**Typography**:
- Display: `Roboto Slab` (sturdy, readable, no-frills)
- Body: `Roboto` (same family, very clean)

**Layout**: Simple, fast-loading, large phone number above the fold, service cards in a clear grid, reviews front and center.

**Animation personality**: Minimal to none. Load speed matters more than wow factor.

**Recommended wow effects**:
- Hero: None — phone number is the hero element, keep it clean
- Scroll: Simple slide-in from left for service cards (CSS `translateX` transition)
- Nav: Sticky, clearly shows phone number + "Get a Quote" button
- Micro: Service cards lift slightly on hover, CTA buttons change background color

---

### `clinical-trust`
*For: Dental, Medical, Chiropractic, Physical Therapy, Veterinary*

**Feel**: Clean, professional, reassuring. Patients need to feel safe and confident.

**Colors**:
- Primary: `#0ea5e9` (clear sky blue)
- Secondary: `#0284c7` (deeper blue)
- Accent: `#10b981` (health green)
- Neutral: `#f0f9ff` (light blue-white)
- Text: `#0f172a` (dark navy text)

**Typography**:
- Display: `Nunito Sans` (approachable yet professional)
- Body: `Open Sans` (maximum legibility)

**Layout**: Structured, clean grid, large service descriptions with icons, staff bios with photos.

**Recommended wow effects**:
- Hero: Soft ambient glow (blue/green tints, not dramatic)
- Scroll: Fade-up reveals with gentle spring (less stiff than professional-authority)
- Micro: "Book Appointment" button is always prominently sticky

---

### `approachable-expert`
*For: Coaches, Tutors, Online Educators, Trainers, Consultants (personal brand)*

**Feel**: Warm but credible. The person is the brand — their personality should shine.

**Colors**:
- Primary: `#7c3aed` (confident purple — or match personal brand)
- Secondary: `#db2777` (warm pink accent)
- Neutral: `#fafafa` (clean white)
- Text: `#18181b` (near-black)

**Typography**:
- Display: `Plus Jakarta Sans` (friendly, professional, modern)
- Body: `Inter` (clean and readable)

**Layout**: Personal photo prominently featured, testimonials heavy, clear results/outcomes, simple booking flow.

**Recommended wow effects**:
- Hero: Subtle gradient background shift behind the hero headshot
- Scroll: Staggered fade-up reveals for results/testimonials
- Micro: "Book a Call" button pulses gently to draw attention
