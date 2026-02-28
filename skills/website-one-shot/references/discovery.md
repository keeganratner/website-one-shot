# Discovery Reference

Two parts: (1) what to research autonomously from public sources before asking the user anything, and (2) the question bank for remaining gaps.

---

## Part 1: Autonomous Research Checklist

Run these searches sequentially and record all findings in `BRIEF.md`. Mark each field as `[FOUND]`, `[PARTIAL]`, or `[MISSING]`.

| # | Research Goal | Search Query Pattern | What to Extract |
|---|---|---|---|
| 1 | Reviews & reputation | `"[business name]" "[city]" reviews` | Star rating, top praise, top complaint, number of reviews |
| 2 | Google Maps / Business listing | `"[business name]" "[city]"` (check SERP snippet) | Hours, address, phone number, category tag |
| 3 | Social media presence | `"[business name]" site:linkedin.com OR site:facebook.com OR site:instagram.com` | About blurb, follower count, post tone, profile photo URL |
| 4 | Local competitors | `"[industry]" "[city]" -site:[their domain]` | 2–3 competitor names, what each emphasizes (price? speed? luxury?) |
| 5 | Press & trust signals | `"[business name]" award OR featured OR "as seen in" OR "best of"` | Any third-party validation, publication mentions |
| 6 | Better Business Bureau | `"[business name]" site:bbb.org` | Accreditation status, letter grade, any complaints |
| 7 | Yelp listing | `"[business name]" site:yelp.com` | Rating, review count, category, standout review quotes |
| 8 | LinkedIn company page | `"[business name]" site:linkedin.com/company` | Founded year, employee count, industry description |

### What to Record in BRIEF.md

After running the above searches, write a `## Research Findings` section in `BRIEF.md`:

```
## Research Findings

Business Name: [name]
Industry/Category: [category]
Location: [city, state]
Phone: [FOUND: xxx-xxx-xxxx] or [MISSING]
Address: [FOUND: 123 Main St] or [MISSING]
Hours: [FOUND: Mon-Fri 9-5] or [MISSING]
Founded: [FOUND: 1998] or [MISSING]
Employee Count: [FOUND: ~12] or [MISSING]

Reputation:
- Google/Yelp rating: [FOUND: 4.8★ (127 reviews)] or [MISSING]
- Top praise: [FOUND: "fast turnaround, professional staff"] or [MISSING]
- Top complaint: [FOUND: "parking can be tricky"] or [MISSING]

Social:
- Facebook/Instagram: [FOUND: active, casual tone, posts weekly] or [MISSING]
- LinkedIn: [FOUND: professional presence] or [MISSING]

Trust Signals:
- Awards/Press: [FOUND: "Best of City 2023"] or [MISSING]
- BBB: [FOUND: A+ accredited] or [MISSING]

Competitors (local):
1. [Competitor name] — emphasizes [low price / speed / expertise / luxury]
2. [Competitor name] — emphasizes [...]
3. [Competitor name] — emphasizes [...]

Differentiation opportunity: [What gap exists that this business could fill?]
```

---

## Part 2: Gap-Filling Questions

After completing the research, identify all `[MISSING]` fields. Ask **only** about missing items, batched into a single conversational message. Never ask about something already found.

**Target**: ≤ 4 questions for Mode A (existing site), ≤ 8 for Mode B (no site).

### Question Bank

Pull from this list only as needed:

**Primary goal (critical — always ask if not clear from scrape):**
> "What's the #1 action you want visitors to take — call you, book an appointment, fill out a contact form, or something else?"

**Differentiators (ask if competitors were found and the business doesn't stand out clearly):**
> "What makes [Business Name] better than [Competitor 1] or [Competitor 2]? What do your best customers say about why they chose you?"

**Target customer (ask if audience isn't evident):**
> "Who's the ideal customer — describe them in one sentence. For example: 'Homeowners in [city] who need fast, reliable HVAC service.'"

**Tone shift (Mode A only — if current site tone seems wrong):**
> "The current site feels [formal/dated/generic]. Should the demo keep that feel, or shift toward [modern/warm/premium]?"

**Must-have sections (ask if unclear from scrape):**
> "Any sections you specifically want — like a before/after gallery, pricing table, team bios, FAQ, or booking widget?"

**Must-have facts (ask if no specific claims were found):**
> "Any stats, awards, or specific facts that must appear? For example: years in business, number of clients served, certifications, or a guarantee."

**Reference site (optional, but useful for design):**
> "Is there a competitor's site or any other website whose look and feel you'd like to borrow from?"

**Greenfield description (Mode B only — no existing site):**
> "Describe the business in 2–3 sentences as if explaining it to a stranger. What do they do, who do they serve, and what makes them worth calling?"

---

## How to Handle No Results

If a business is hard to find online (new business, unusual name, no Google presence):
- Note in BRIEF.md: "Limited public info found — working primarily from user input"
- Ask 3 foundational questions: primary CTA, differentiators, target customer
- Ask for a competitor reference site for design inspiration
- Proceed to synthesis with what you have — the greenfield approach applies
