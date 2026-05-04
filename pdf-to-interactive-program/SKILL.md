---
name: pdf-to-interactive-program
description: >
  Analyze a congress/event PDF program and convert it into a fully interactive
  React island replacing the static PDF viewer. Use this skill when the user
  wants to make the program page dynamic, interactive, or wants to convert a
  PDF schedule into a component with day tabs, room columns, session cards,
  color-coded breaks, and Framer Motion animations.
argument-hint: "[pdf-path] (optional — auto-detected if omitted)"
---

You are an expert frontend engineer. Your task is to read a congress PDF program, extract its structured data, and build a fully interactive React island that replaces the static PDF iframe in `programa.astro`.

**This skill works on an existing Astro project** — run it after `medical-event-landing` has scaffolded the site.

---

## Step 1 — Find and read the PDF

Search for the program PDF in this order:
1. Path provided as `$ARGUMENTS`
2. `public/files/programa*.pdf` (glob)
3. `public/files/*.pdf`
4. Ask the user for the path if none found

Once located, **read the PDF using the Read tool**. Extract every piece of schedule information visible in the document.

---

## Step 2 — Extract structured data

From the PDF content, extract and structure:

```ts
interface Session {
  id: string;           // generated slug
  time: string;         // "09:00"
  timeEnd: string;      // "09:45"
  title: string;
  speaker?: string;     // "Dr. Juan García"
  room?: string;        // "Salón A" | "Auditorio Principal" | null (=plenary)
  type: SessionType;    // see below
  day: number;          // 1-based index
}

type SessionType =
  | 'keynote'      // Conferencia magistral
  | 'workshop'     // Taller
  | 'symposium'    // Simposio
  | 'clinical'     // Casos clínicos
  | 'panel'        // Mesa redonda / Panel
  | 'break'        // Receso / Coffee break
  | 'meal'         // Comida / Almuerzo
  | 'ceremony'     // Inauguración / Clausura / Premiación
  | 'social'       // Cóctel / Cena de gala
  | 'general';     // Any other session
```

**Rules for extraction:**
- Only extract what is in the PDF — do not invent sessions
- If a session spans multiple rooms simultaneously, create one entry per room
- If room information is absent, set `room: null` (treat as plenary)
- Normalize times to 24h format `"HH:mm"`
- Infer `type` from keywords: "magistral/keynote" → `keynote`, "taller/workshop" → `workshop`, "receso/coffee/break" → `break`, etc.
- For `day`, count from 1 based on dates or "Día 1/2/3" labels in the PDF

Save the result to **`src/data/program.ts`**:

```ts
export interface Session { /* ... */ }

export const days: { label: string; date: string }[] = [
  { label: 'Día 1', date: 'Mié 20 May' },
  // ...
];

export const rooms: string[] = ['Auditorio Principal', 'Salón A', 'Salón B'];
// Empty array if no room info in PDF

export const sessions: Session[] = [ /* extracted data */ ];
```

---

## Step 3 — Build the React island

Create **`src/components/organisms/InteractiveProgram.tsx`** with the full interactive program. Requirements:

### 3a — Color system by session type

```tsx
const TYPE_CONFIG: Record<SessionType, { bg: string; border: string; label: string; text: string }> = {
  keynote:   { bg: 'rgba(244,209,115,0.12)', border: 'rgba(244,209,115,0.4)', label: 'Magistral',  text: '#F4D173' },
  workshop:  { bg: 'rgba(52,199,89,0.12)',   border: 'rgba(52,199,89,0.4)',   label: 'Taller',     text: '#34C759' },
  symposium: { bg: 'rgba(46,124,212,0.12)',  border: 'rgba(46,124,212,0.4)', label: 'Simposio',   text: '#2E7CD4' },
  clinical:  { bg: 'rgba(175,82,222,0.12)',  border: 'rgba(175,82,222,0.4)', label: 'Caso Clínico', text: '#AF52DE' },
  panel:     { bg: 'rgba(0,196,180,0.12)',   border: 'rgba(0,196,180,0.4)',  label: 'Panel',      text: '#00C4B4' },
  break:     { bg: 'rgba(236,139,24,0.18)',  border: 'rgba(236,139,24,0.5)', label: 'Receso',     text: '#EC8B18' },
  meal:      { bg: 'rgba(236,139,24,0.10)',  border: 'rgba(236,139,24,0.3)', label: 'Comida',     text: '#EC8B18' },
  ceremony:  { bg: 'rgba(244,209,115,0.08)', border: 'rgba(244,209,115,0.5)', label: 'Ceremonia', text: '#F4D173' },
  social:    { bg: 'rgba(255,59,48,0.10)',   border: 'rgba(255,59,48,0.35)', label: 'Social',     text: '#FF6B6B' },
  general:   { bg: 'rgba(255,255,255,0.04)', border: 'rgba(255,255,255,0.1)', label: 'Sesión',    text: '#DBECFF' },
};
```

Adapt colors to match the project's active theme (dark/light). If using the `apple` theme, use lighter pastel variants instead.

### 3b — Layout structure

```
┌─────────────────────────────────────────────┐
│  [Día 1]  [Día 2]  [Día 3]  [Día 4]         │  ← sticky day tabs
├─────────────────────────────────────────────┤
│  [Todas las salas ▼]  (room filter — mobile) │  ← only shown if rooms exist
├──────────┬──────────┬──────────┬────────────┤
│  Hora    │ Auditorio│  Salón A │  Salón B   │  ← desktop columns (per room)
│  09:00   │          │          │            │
│  ────────┤  Magistral─────────────────────  │  ← plenary spans all columns
│  09:45   │  Taller  │  Simposio│            │
│  ...     │          │          │            │
└──────────┴──────────┴──────────┴────────────┘
```

**Desktop (≥ 1024px):** Time column + one column per room. Plenary sessions (room: null) span all room columns with `col-span-full`.

**Tablet (640–1023px):** Time column + single combined column. Room shown as a tag on each card.

**Mobile (< 640px):** Pure vertical timeline. Day tabs become a horizontal scroll strip. Room filter dropdown.

### 3c — Framer Motion animations

```tsx
// Day tab switch — slide content in from the direction of the tab
const direction = newDay > prevDay ? 1 : -1;
<AnimatePresence mode="wait" custom={direction}>
  <motion.div
    key={activeDay}
    custom={direction}
    variants={{
      enter: (d) => ({ opacity: 0, x: d * 40 }),
      center: { opacity: 1, x: 0 },
      exit: (d) => ({ opacity: 0, x: d * -40 }),
    }}
    initial="enter" animate="center" exit="exit"
    transition={{ duration: 0.28, ease: [0.25, 0.1, 0, 1] }}
  />
</AnimatePresence>

// Session cards stagger on day change
const cardVariants = {
  hidden: { opacity: 0, y: 16 },
  visible: (i: number) => ({
    opacity: 1, y: 0,
    transition: { duration: 0.35, delay: i * 0.04, ease: [0.25, 0.46, 0.45, 0.94] }
  }),
};

// Break / meal rows pulse subtly (CSS keyframes via Tailwind animate-pulse on the border)
```

### 3d — Session card component

Each session card shows:
- **Time range** — `09:00 – 09:45` (small, muted)
- **Type badge** — colored pill using `TYPE_CONFIG`
- **Title** — truncated to 2 lines, expands on click
- **Speaker** — if present, with a doctor icon
- **Room** — if no column layout (mobile/tablet), shown as a small tag

Breaks and meals are **compact rows** (no expand), not full cards — visually distinct.

Ceremonies and social events are **full-width highlighted rows** with a subtle gradient background.

### 3e — Legend

Below the day tabs, show a horizontal scrollable legend:
```tsx
{Object.entries(TYPE_CONFIG).map(([type, cfg]) => (
  <span key={type} style={{ color: cfg.text, borderColor: cfg.border, background: cfg.bg }}>
    {cfg.label}
  </span>
))}
```

---

## Step 4 — Update programa.astro

Replace the PDF iframe block with the React island, and move the iframe to a collapsible "Ver PDF original" section below:

```astro
---
import InteractiveProgram from '../components/organisms/InteractiveProgram';
---

<!-- Interactive Program -->
<GlassCard class="overflow-hidden mb-8">
  <InteractiveProgram client:load />
</GlassCard>

<!-- PDF original (collapsed by default) -->
<details class="mb-16">
  <summary class="cursor-pointer text-[#7A9DC0] text-sm py-3 hover:text-white transition-colors">
    Ver programa en PDF original
  </summary>
  <div class="w-full mt-3" style="height: 700px;">
    <iframe src="/files/programa_cimg2026.pdf#view=FitH" class="w-full h-full"
      title="Programa PDF" loading="lazy" />
  </div>
</details>
```

---

## Step 5 — Verify

Run `pnpm build` and confirm:
- No TypeScript errors
- `programa` page builds successfully
- All sessions from the PDF are represented in `src/data/program.ts`

Report to the user:
- Total sessions extracted
- Number of days and rooms detected
- Any ambiguous entries that needed a judgment call
