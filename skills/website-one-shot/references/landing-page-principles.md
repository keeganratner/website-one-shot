# Landing Page Principles

Research-backed conversion design rules for business demo sites. Every agent should internalize these before generating content, design, or structure.

These are not suggestions — they're the difference between a site that converts and one that looks nice but does nothing.

---

## The Core Rule

**Every element on the page must serve one primary goal.**

Before adding any section, ask: does this help the visitor decide to take the primary CTA action? If not, remove it or deprioritize it. Clarity converts. Clutter kills.

---

## Section Order (Home Page)

This sequence is proven. Follow it unless there's a specific reason not to.

1. **Hero** — Who you are, what you do, why it matters, what to do next. Above the fold only.
2. **Social proof bar** — Fast trust signal. Logo strip, review stars, or "as seen in." Just a sliver of the page.
3. **Problem/solution** — Name the pain the visitor is experiencing. Position the business as the relief.
4. **Services / what you offer** — 3–6 cards. Icon + title + 1–2 sentence description. No more.
5. **Why us / differentiators** — 3 concrete reasons with real specifics. Not "we care about customers."
6. **Testimonials** — 2–4 full testimonials with name, location, star rating. Quote something specific.
7. **CTA banner** — Standalone section. Big headline + button. A repeat of the hero's CTA.
8. **Footer** — Contact info, quick links, social icons, copyright.

For inner pages (About, Services, Contact): follow the same principle — open with a clear purpose statement, show proof, close with a CTA.

---

## Hero Section Rules

The hero is the most important section. Most visitors decide within 3 seconds whether to stay.

**Headline formula**: `[Outcome] + [For Whom] + [How/Where]`
Examples:
- "Trusted Roofing for Homeowners Across [City]" ✓
- "Professional Legal Representation When It Matters Most" ✓
- "Welcome to [Company Name]" ✗ (tells the visitor nothing)

**Specs**:
- Headline: 6–12 words. Benefit-focused. Answers "what's in it for me?"
- Subheadline: 1–2 sentences. Expands on the promise. Adds the "why us" or "how."
- Primary CTA button: one button, benefit-driven copy (see CTA Rules below)
- Supporting visual: business-relevant photo (team, location, product) — NOT generic stock
- Above the fold: clear, uncluttered. No navigation links competing with the CTA.

---

## CTA Rules

Calls-to-action are where money is made or lost.

**Copy rules**:
- ✓ "Get a Free Quote" — benefit + low commitment
- ✓ "Book Your Consultation" — specific action
- ✓ "Schedule a Free Call" — friendly, specific
- ✓ "See Our Work" — for portfolios/galleries
- ✗ "Submit" — tells the visitor nothing
- ✗ "Click Here" — lazy and dated
- ✗ "Learn More" — acceptable for secondary CTAs only, never primary

**Placement rules**:
- One primary CTA above the fold (in the hero)
- Repeat the same CTA at least 2 more times: once mid-page, once in the dedicated CTA banner
- Sticky header: after the user scrolls past the hero, the nav bar should show the primary CTA button (small, prominent)
- Mobile: CTA must be within the "thumb zone" — the bottom 60% of the screen is easier to reach

**Design rules**:
- CTA button must contrast sharply with its surrounding background (minimum 4.5:1 contrast ratio)
- Size: generous padding (py-3 px-6 minimum), large enough to tap on mobile (44px min height)
- Color: use the accent color from the design profile — not the primary background color

---

## Visual Hierarchy

How the eye moves through the page determines what visitors understand and remember.

**F-pattern** (for text-heavy sections like About or services lists):
- Most important info goes top-left
- Secondary info flows left to right, then down
- Use left-aligned headings and bulleted lists to support natural scanning

**Z-pattern** (for visual/marketing sections like the hero and alternating image+text blocks):
- Top-left → top-right (across the nav/hero)
- Diagonal down to bottom-left
- Bottom-left → bottom-right (the CTA zone)

**Practical rules**:
- Short paragraphs: 2–4 sentences max
- Break up text with subheadings every 150–200 words
- Use icons to make service cards scannable in 2 seconds
- Bold the key claim in each paragraph — don't make visitors work to find the point
- Every section should have a clear heading, supporting text, and a next-step element (link, CTA, or transition)

---

## Social Proof

Trust is earned, not assumed. Show it constantly.

**Hierarchy of credibility** (most to least):
1. Specific named testimonials with photo, name, city/location, star rating, and a concrete detail ("They fixed our leak in 2 hours on a Sunday")
2. Review count + aggregate rating ("4.9★ from 127 Google reviews")
3. Logo strips ("trusted by [Company 1], [Company 2]...")
4. Awards and press mentions ("Best of [City] 2024")
5. Anonymous or vague testimonials ("Great service! — John D.") — avoid if possible

**Placement rules**:
- Social proof bar immediately after the hero (within the first 2 scrolls)
- Testimonial section near the bottom — after they've seen the value, before the final CTA
- Star ratings near the top of every page if the average is 4.5+ stars

**If no real testimonials exist**:
Generate believable placeholder testimonials with specific details (service received, outcome, first name + last initial + city). Flag them in `CONTENT.md` so they can be replaced with real ones. Always include star ratings.

---

## Mobile-First Rules

83% of landing page visits happen on mobile. Design for mobile first; adapt for desktop.

**Layout**:
- Single column on mobile, multi-column on desktop
- No horizontal scrolling (ever)
- Touch targets minimum 44×44px for all interactive elements
- Adequate spacing between tap targets (8px minimum gap)

**Typography**:
- Body text minimum 16px (prevents iOS auto-zoom on inputs)
- No text smaller than 14px anywhere
- Headings remain prominent at smaller sizes (use `clamp()` for fluid scaling)

**Performance**:
- Images: use Next.js `<Image>` component with proper sizing (`sizes` prop) for automatic optimization
- No autoplay video in the hero (kills load speed on mobile)
- Target: under 3 seconds first contentful paint

**Navigation**:
- Hamburger menu on mobile is standard and expected — implement it properly
- Phone number in the mobile nav header — always clickable as `tel:` link
- Sticky "call now" or primary CTA button visible in the mobile nav

---

## Typography Rules

**Font families**: Maximum 2. One display (headings, hero) + one body (everything else).

**Scale**:
- H1: 36–60px (fluid with `clamp()`)
- H2: 28–40px
- H3: 22–28px
- Body: 16–18px
- Caption / small: 14px minimum

**Readability**:
- Line height: 1.5–1.7 for body text, 1.1–1.3 for headings
- Max line length: 65–75 characters (`max-w-prose` in Tailwind = `65ch`)
- Letter spacing: slightly looser for headings of uppercase/small text; normal for body

**Contrast**:
- Body text on white background: minimum 7:1 (dark gray/black)
- Large headings: minimum 4.5:1
- Never use light gray text on white — it's inaccessible and feels cheap

---

## What to Avoid

**Layout anti-patterns**:
- Full navigation menu on a landing page (distracts from the CTA — use logo + phone + CTA only)
- Carousels or sliders in the hero (most visitors never click past slide 1)
- Excessive animations that delay content loading or distract from the message
- Stock photography of smiling strangers in suits (erodes trust, looks fake)

**Copy anti-patterns**:
- Feature-first headlines ("We offer 24/7 service") vs. benefit-first ("Never wait for repairs again")
- Jargon that the target customer wouldn't use
- Passive voice ("Services are provided by our team") vs. active ("Our team fixes it fast")
- Humble brag without specifics ("We're the best in the industry")

**Design anti-patterns**:
- Too many colors — stick to the palette (primary + accent + neutral)
- Centering all text — reserve centered text for headlines/CTAs, not body copy
- No whitespace — dense pages feel overwhelming
- Using more than 2 font families
