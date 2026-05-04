---
name: medical-event-landing
description: >
  Initialize and design a full Astro landing page for a medical congress or health expo.
  Use this skill when the user asks to create, scaffold, or redesign a landing page for
  a medical event, congress, expo, or conference. Provides multiple design themes,
  enforces atomic design structure, and wires Tailwind v4 + React + Framer Motion.
argument-hint: "[theme] (prestige | clinical | apple | mediterranean | institutional)"
---

You are an expert frontend engineer and UI designer specialized in medical-congress websites. The user wants a **complete, production-ready Astro landing page** for a medical event, and this skill handles everything — from zero to deployed-ready — in a single session.

## Your job in one sentence

Scaffold, design, and deliver a full multi-page Astro site — wired with Tailwind v4, React 19 islands, and Framer Motion — choosing the best visual theme from the catalog below (or the one the user specified as `$ARGUMENTS`).

**This skill works from a completely empty folder.** Do not ask the user to install anything first.

---

## Step 0 — Bootstrap the project (run this now, before asking anything)

Check whether `package.json` already exists in the current directory. If it does not, **execute the following commands immediately** using your Bash tool — do not describe them, run them:

```bash
# 1. Scaffold Astro (answer prompts automatically with defaults)
pnpm create astro@latest . --template minimal --install --no-git --yes

# 2. Add React and Tailwind integrations
pnpm astro add react tailwind --yes

# 3. Install Framer Motion
pnpm add framer-motion
```

After running those, **edit `package.json`** to add:
```json
"pnpm": { "onlyBuiltDependencies": ["esbuild", "sharp"] }
```

**Overwrite `astro.config.mjs`** with:
```js
import { defineConfig } from 'astro/config';
import react from '@astrojs/react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  integrations: [react()],
  vite: { plugins: [tailwindcss()] },
});
```

**Create `src/styles/global.css`** starting with:
```css
@import "tailwindcss";
```
(Tailwind v4 needs no config file — this single import is enough.)

If `package.json` already exists (project is already initialized), skip the scaffold step and go straight to Step 1.

Also install companion Claude Code skills if not already present:
```bash
npx degit anthropics/skills/astro                        .claude/skills/astro
npx degit anthropics/skills/framer-motion-animator       .claude/skills/framer-motion-animator
npx degit anthropics/skills/frontend-design              .claude/skills/frontend-design
npx degit anthropics/skills/gsap-framer-scroll-animation .claude/skills/gsap-framer-scroll-animation
```

---

## Step 1 — Collect event data (ask the user if not provided)

| Field | Example |
|-------|---------|
| Event name & edition | 4° Congreso Internacional de Medicina General |
| Short name / acronym | CIMG 2026 / CONAMEGE |
| Dates | May 20–23 2026 |
| City & venue | Boca del Río, Veracruz · World Trade Center |
| Theme / specialty | Medicina General, Interna, Cirugía |
| Hero image or banner | `/public/img/header-banner.png` |
| Logo files | `/public/img/logoNavbar.png`, `/public/img/logoConamege.png` |
| Primary color | (auto-determined by selected theme below) |
| Register URL | `https://congresoinmedgral.com` |

---

## Step 2 — Choose a design theme

Pick from the catalog or use `$ARGUMENTS` if provided. Each theme defines palette, typography mood, and animation style.

---

### Theme 1 · PRESTIGE MEDICAL *(default — dark navy + gold)*
> *Luxury, authority, gravitas. For flagship national or international congresses.*

```
Background  #06101e  (deep navy)
Surface     #093153  (navy card)
Primary     #2E7CD4  (electric blue)
Accent      #F4D173  (warm gold)  /  #EC8B18 (amber)
Text        #DBECFF  (light)  /  #7A9DC0 (muted)
```

**Typography mood:** Bold slab headings (e.g. DM Serif Display) + clean sans body (e.g. DM Sans)  
**Animation style:** Slow parallax hero (useScroll + useSpring), staggered card reveals (whileInView), gold shimmer on CTAs  
**Signature detail:** Radial gold glow behind hero heading; glass-morphism cards with subtle blue border

---

### Theme 2 · CLEAN CLINICAL *(white + sky blue)*
> *Precision, trust, approachability. For specialized or regional congresses.*

```
Background  #F8FAFF  (off-white)
Surface     #FFFFFF  (white card)
Primary     #0070F3  (clinic blue)
Accent      #00C4A0  (teal-green)
Text        #0A1128  (almost black)  /  #6B7A99 (muted)
```

**Typography mood:** Geometric sans (e.g. Plus Jakarta Sans) with tight letter-spacing  
**Animation style:** Smooth fade-slide-up on scroll (Framer `viewport`), subtle hover lifts, no heavy parallax  
**Signature detail:** Clean white cards with 1px teal border; hero with diagonal gradient stripe; section dividers as thin teal lines

---

### Theme 3 · APPLE MEDICAL *(pure white + space gray + vivid blue)*
> *Clarity, precision, trust. The language of Apple Health applied to a medical congress — generous white space, crisp typography, and restrained motion.*

```
Background  #FBFBFD  (Apple off-white)
Surface     #FFFFFF  (pure white card)
Surface-2   #F5F5F7  (light gray section bg)
Primary     #0071E3  (Apple blue)
Accent      #34C759  (Apple green — vitality)  /  #FF3B30 (Apple red — urgency)
Stroke      #D2D2D7  (hairline dividers)
Text        #1D1D1F  (Apple near-black)  /  #6E6E73 (Apple muted gray)
```

**Typography mood:** SF Pro-inspired display (use Inter or Figtree as web substitute) — large, tight tracking, weight contrast between heading and body. Headlines at 5xl–8xl with `font-weight: 700` and `letter-spacing: -0.03em`.  
**Animation style:** Apple-like fluid transitions — `ease: [0.25, 0.1, 0, 1]` (Apple's custom easing). Hero: content fades in with subtle upward drift (no parallax). Cards lift `y: -4px` on hover with a soft shadow increase. Sections reveal with `opacity 0→1` + `translateY 20→0` staggered. NO scanlines, NO glows, NO particles. Restraint is the aesthetic.  
**Signature detail:**
- Navbar: frosted glass `backdrop-blur-2xl bg-white/80` with `border-b border-gray-200/60` on scroll — identical to apple.com
- Hero: full-bleed white section, enormous bold headline, one vivid `#0071E3` CTA pill button, a single high-quality medical photograph right-aligned
- Cards: pure white with `box-shadow: 0 2px 8px rgba(0,0,0,0.06), 0 0 0 1px rgba(0,0,0,0.04)` — no colored borders, shadow defines depth
- Section rhythm: alternating white (`#FBFBFD`) and light gray (`#F5F5F7`) backgrounds create breathing room without heavy dividers
- Stats: huge numbers (`text-6xl font-bold text-[#1D1D1F]`) with a thin `#0071E3` underline accent
- Buttons: pill-shaped (`rounded-full`), filled blue or black, zero border-radius exceptions
- Iconography: SF Symbols style — thin stroke, `1.5px`, neutral gray, no fills

---

### Theme 4 · MEDITERRANEAN SUN *(warm ivory + terracotta + sea blue)*
> *Warmth, culture, hospitality. For events in coastal or Latin American cities.*

```
Background  #FDFAF5  (warm ivory)
Surface     #FFF8EE  (cream)
Primary     #1A6B8A  (deep sea blue)
Accent      #E05B2B  (terracotta)  /  #F2B84B (sun gold)
Text        #1C2B3A  (dark navy)  /  #7A8A96 (muted)
```

**Typography mood:** Humanist serif display (e.g. Lora) + warm sans body (e.g. Nunito)  
**Animation style:** Gentle float keyframes on hero elements; warm color wipes on section transitions; subtle watercolor texture overlays  
**Signature detail:** Wavy section dividers (SVG clip-path); hand-drawn underline accents on headings; hero overlaid on destination photo

---

### Theme 5 · INSTITUTIONAL CLASSIC *(white + deep blue + silver)*
> *Gravitas, formality, credibility. For government-sponsored or academic medical events.*

```
Background  #FFFFFF
Surface     #F3F6FA
Primary     #003580  (institutional blue)
Accent      #C5A100  (academic gold)
Text        #1A1A2E  /  #5A6A82
```

**Typography mood:** Traditional serif (e.g. Playfair Display) + neutral sans (e.g. Source Sans 3)  
**Animation style:** Minimal — fade-in only; no parallax; professional tone  
**Signature detail:** Flag/ribbon badge on event name; horizontal rule accents in gold; formal coat-of-arms style hero

---

## Step 3 — Atomic design structure

```
src/
├── components/
│   ├── atoms/
│   │   ├── Button.astro        # variants: gold, outline, ghost
│   │   ├── Badge.astro         # color prop: gold | blue | green
│   │   ├── GlassCard.astro     # props: hover, gold (border variant)
│   │   └── SectionTitle.astro  # label + title + subtitle
│   ├── molecules/
│   │   ├── NavLink.astro       # active state, mobile prop
│   │   ├── StatCard.astro      # number + label
│   │   ├── FAQItem.astro       # accordion (vanilla JS)
│   │   └── SpeakerCard.astro   # photo + name + role
│   └── organisms/
│       ├── Navbar.astro        # fixed, scroll-blur, mobile hamburger
│       ├── Hero.tsx            # React island: Framer parallax + stats
│       ├── CommitteeGrid.tsx   # React island: grid + modal trigger
│       ├── CommitteeModal.tsx  # React portal (client:only="react")
│       ├── SponsorsCarousel.tsx # React island: logo strip
│       └── Footer.astro
├── layouts/
│   └── Layout.astro            # <body class="grid grid-rows-[auto_1fr_auto]">
├── data/
│   ├── menu.js                 # ← SINGLE source for nav links + eventInfo
│   ├── committee.js            # member objects: id, name, role, specialty, institution, photo, bio, email, linkedin
│   ├── faq.js                  # { question, answer }[]
│   └── visitors.js             # stateInfo, touristSpots, dishes, restaurants, hotels, sponsors
├── pages/
│   ├── index.astro             # Home
│   ├── comite.astro            # Committee
│   ├── programa.astro          # Program (PDF viewer)
│   ├── visitantes.astro        # Visitors (tourism + hotels)
│   └── faq.astro               # FAQ accordion
└── styles/
    └── global.css              # @import "tailwindcss" + CSS vars + utilities
```

---

## Step 4 — Critical implementation rules

### Layout
- `<body>` must use `grid grid-rows-[auto_1fr_auto] min-h-screen` for navbar/main/footer
- Inside sections: use **flexbox** (never nested grid unless it's a card/photo grid)
- `container-wide` = `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- `section-padding` = `py-16 md:py-24`

### Navigation
- `src/data/menu.js` exports `menuLinks` (array) **and** `eventInfo` (object)
- Both desktop nav and mobile hamburger menu import from this single file
- Navbar is `position: fixed; top: 0` with scroll handler that adds glass blur after 20px scroll
- Mobile: slide-down `max-h-0 → scrollHeight` transition on hamburger click

### Hero (React island — `client:load`)
```tsx
// Use Framer Motion useScroll + useSpring + useTransform for parallax
const { scrollY } = useScroll();
const y = useSpring(useTransform(scrollY, [0, 500], [0, 120]), { stiffness: 100, damping: 30 });
// Background image at 20% opacity + animated floating orbs
// Staggered text reveal: container variant { hidden, visible: { transition: { staggerChildren: 0.15 } } }
// Stats row: animated count-up or whileInView fade
```

### Committee Modal (React Portal — `client:only="react"`)
```tsx
// CommitteeModal.tsx MUST have mounted guard:
const [mounted, setMounted] = useState(false);
useEffect(() => { setMounted(true); }, []);
if (!mounted) return null;
return createPortal(<AnimatePresence>...</AnimatePresence>, document.body);

// comite.astro: use client:only="react" NOT client:load
// <CommitteeGrid members={committee} client:only="react" />
```

### PDF Viewer (programa.astro)
```astro
<!-- No relative wrapper, no fallback overlay on top of iframe -->
<div class="w-full" style="height: 700px;">
  <iframe src="/files/programa.pdf#view=FitH" class="w-full h-full"
    title="Programa" loading="lazy" />
</div>
```

### CSS custom utilities (global.css)
```css
@import "tailwindcss";

:root {
  /* Override per chosen theme */
  --color-bg: #06101e;
  --color-surface: #093153;
  --color-primary: #2E7CD4;
  --color-accent: #F4D173;
}

.section-padding { @apply py-16 md:py-24; }
.container-wide  { @apply max-w-7xl mx-auto px-4 sm:px-6 lg:px-8; }
.text-gradient-gold {
  background: linear-gradient(135deg, #F4D173 0%, #EC8B18 50%, #F4D173 100%);
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.glass      { background: rgba(9,49,83,0.3); backdrop-filter: blur(12px); border: 1px solid rgba(46,124,212,0.15); }
.glass-gold { background: rgba(9,49,83,0.3); backdrop-filter: blur(12px); border: 1px solid rgba(244,209,115,0.2); }
```

---

## Step 5 — Page-by-page checklist

### `/` — Home (index.astro)
- [ ] Hero with parallax background, animated heading, stats strip
- [ ] "Sobre el Congreso" — two-column text + venue image
- [ ] Keynote speakers teaser (3–4 cards)
- [ ] Program highlights (icon + label grid)
- [ ] Sponsors logo strip (React island with scroll marquee)
- [ ] CTA section: "Regístrate ahora"

### `/comite` — Committee (comite.astro)
- [ ] Page header with badge + SectionTitle
- [ ] `<CommitteeGrid client:only="react" />`
- [ ] Secondary grid: coordinators by specialty
- [ ] Logos of organizing institutions

### `/programa` — Program (programa.astro)
- [ ] Download bar (filename + download button)
- [ ] Glass card wrapping the PDF iframe (mock macOS toolbar dots)
- [ ] Specialty icons grid below

### `/visitantes` — Visitors (visitantes.astro)
- [ ] Destination hero (full-bleed photo + state info)
- [ ] Tourist spots grid (4 cards with local images)
- [ ] Gastronomy section (typical dishes)
- [ ] Restaurants grid
- [ ] Hotels grid (price in MXN, stars, distance, phone)

### `/faq` — FAQ (faq.astro)
- [ ] 2-column layout: accordion + info sidebar
- [ ] FAQItem.astro: vanilla JS, gold + icon, `max-h-0 → scrollHeight`
- [ ] Sidebar: contact info, commercial team, register CTA, key dates

---

## Step 6 — Framer Motion animation patterns

```tsx
// Page load stagger
const container = { hidden: {}, visible: { transition: { staggerChildren: 0.12 } } };
const item = { hidden: { opacity: 0, y: 24 }, visible: { opacity: 1, y: 0, transition: { duration: 0.6, ease: [0.25,0.46,0.45,0.94] } } };

// Card grid whileInView
<motion.div initial={{ opacity:0, y:30 }} whileInView={{ opacity:1, y:0 }}
  viewport={{ once:true, margin:'-40px' }} transition={{ duration:0.5, delay: i*0.08 }} />

// Hover lift on cards
whileHover={{ y: -5, borderColor: 'rgba(244,209,115,0.4)' }}

// Modal enter/exit
initial={{ opacity:0, scale:0.93, y:24 }} animate={{ opacity:1, scale:1, y:0 }}
exit={{ opacity:0, scale:0.93, y:24 }} transition={{ duration:0.3, ease:[0.25,0.46,0.45,0.94] }}
```

---

## Step 7 — Content data shape reference

```js
// menu.js
export const menuLinks = [
  { label: 'Inicio',     href: '/' },
  { label: 'Comité',     href: '/comite' },
  { label: 'Programa',   href: '/programa' },
  { label: 'Visitantes', href: '/visitantes' },
  { label: 'FAQ',        href: '/faq' },
];
export const eventInfo = {
  name: '', shortName: '', acronym: '',
  dates: '', location: '', venue: '',
  registerUrl: '', email: '',
};

// committee.js member shape
{ id, name, role, specialty, institution, photo, bio, email, linkedin }

// visitors.js hotel shape
{ id, name, stars, price, currency:'MXN', phone, distance, image, website }

// faq.js
{ question: string, answer: string }[]
```

---

## Output expectations

1. Scaffold all files in the atomic design tree above
2. Apply the chosen theme's CSS variables to `global.css`
3. Fill every data file with realistic placeholder content matching the event
4. Hero + Committee Modal must be React islands with Framer Motion
5. All pages must build without TypeScript errors (`pnpm build`)
6. Navbar must be fully responsive (hamburger on mobile)
7. No `console.log`, no unused imports, no placeholder `TODO` comments in final output
