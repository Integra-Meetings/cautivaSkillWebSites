# cautivaSkillWebSites

Colección de Claude Code skills para scaffolding y diseño de landing pages de eventos, congresos y expos.

---

## Skills disponibles

| Skill | Descripción | Requiere |
|-------|-------------|---------|
| [`medical-event-landing`](./medical-event-landing/SKILL.md) | Scaffoldea y diseña una landing page completa desde carpeta vacía | — |
| [`pdf-to-interactive-program`](./pdf-to-interactive-program/SKILL.md) | Lee el PDF del programa y lo convierte en un programa interactivo React con tabs por día, columnas por salón y animaciones Framer | `medical-event-landing` |
| [`update-program-from-pdf`](./update-program-from-pdf/SKILL.md) | Re-analiza el PDF y actualiza solo las sesiones que cambiaron (diff mínimo) | `pdf-to-interactive-program` |

### Flujo típico de un proyecto

```
1. /medical-event-landing apple      → genera todo el sitio Astro
2. /pdf-to-interactive-program       → convierte el PDF en programa interactivo
3. /update-program-from-pdf          → cuando el PDF del congreso se actualiza
```

---

## Instalación rápida

### Instalar un skill individual

```bash
# medical-event-landing
npx degit Integra-Meetings/cautivaSkillWebSites/medical-event-landing .claude/skills/medical-event-landing

# pdf-to-interactive-program
npx degit Integra-Meetings/cautivaSkillWebSites/pdf-to-interactive-program .claude/skills/pdf-to-interactive-program

# update-program-from-pdf
npx degit Integra-Meetings/cautivaSkillWebSites/update-program-from-pdf .claude/skills/update-program-from-pdf
```

### Instalar los tres de una vez

```bash
for skill in medical-event-landing pdf-to-interactive-program update-program-from-pdf; do
  npx degit Integra-Meetings/cautivaSkillWebSites/$skill .claude/skills/$skill
done
```

### Global (disponible en todos tus proyectos)

```bash
for skill in medical-event-landing pdf-to-interactive-program update-program-from-pdf; do
  npx degit Integra-Meetings/cautivaSkillWebSites/$skill ~/.claude/skills/$skill
done
```

> `npx degit` descarga solo la carpeta del skill como archivos reales — sin symlinks, sin historial de git. Es lo que Claude Code necesita para detectar el skill.

---

## ¿Necesito instalar Astro primero?

**No.** El skill arranca desde una carpeta completamente vacía.

Cuando invocas `/medical-event-landing`, Claude ejecuta automáticamente:
- `pnpm create astro@latest` con React + Tailwind
- `pnpm add framer-motion`
- Toda la configuración de `astro.config.mjs` y `global.css`
- Todos los archivos de componentes, datos y páginas

Lo único que necesitas antes de invocarlo es tener `pnpm` instalado en tu máquina.

---

## Cómo usarlo en Claude Code CLI

### Lo más simple — dejar que el skill elija el tema

```
/medical-event-landing
```

Claude te preguntará por el nombre del evento, fechas y ubicación, y elegirá el mejor tema según el contexto.

---

### Especificar un tema visual

```
/medical-event-landing apple
```

```
/medical-event-landing prestige
```

---

### Darle toda la info de golpe (recomendado)

```
/medical-event-landing clinical

El congreso se llama CardioMex 2026, es el 5° congreso nacional de cardiología,
se realiza del 10 al 13 de septiembre en el Centro Médico Nacional, CDMX.
Organizador: Sociedad Mexicana de Cardiología. El logo está en /public/img/logo.png,
el banner en /public/img/banner.jpg. URL de registro: https://cardiomex.mx
```

---

### Desde carpeta vacía, de cero

```bash
mkdir mi-congreso && cd mi-congreso
npx degit Integra-Meetings/cautivaSkillWebSites/medical-event-landing .claude/skills/medical-event-landing
claude  # abre Claude Code CLI en esta carpeta
```

Dentro de Claude Code:

```
/medical-event-landing apple

Congreso Internacional de Neurología CONANE 2027
Fechas: 8–11 de abril, Sede: Camino Real, Guadalajara
Especialidades: Neurología, Neurocirugía, Neurorehabilitación
Logo en /public/img/logoConane.png — fondo blanco
```

Claude scaffoldea todo el proyecto Astro y entrega las 5 páginas listas.

---

### Rediseñar un proyecto ya existente

Si ya tienes el proyecto Astro inicializado y solo quieres cambiar el tema visual:

```
/medical-event-landing mediterranean

Rediseña el sitio actual con el tema Mediterranean Sun.
Mantén todos los datos y contenido, solo cambia la paleta, tipografía y animaciones.
```

---

### Convertir el PDF del programa en programa interactivo

Con el sitio ya generado y el PDF en `public/files/`:

```
/pdf-to-interactive-program
```

Claude lee el PDF automáticamente, extrae todos los horarios, salones y ponentes, y reemplaza el iframe estático por un programa interactivo React con:
- Tabs por día con transición animada
- Columnas por salón (desktop) / línea de tiempo (mobile)
- Sesiones con color según tipo (magistral, taller, simposio, receso…)
- Cards expandibles con ponente y horario

Si el PDF está en una ruta no estándar:

```
/pdf-to-interactive-program public/files/mi-programa-v2.pdf
```

---

### Actualizar el programa cuando cambia el PDF

Cuando el congreso actualiza el programa y tienes un PDF nuevo:

```
/update-program-from-pdf
```

Claude compara el PDF con los datos actuales, te muestra exactamente qué cambió (sesiones nuevas, modificadas, eliminadas) y espera tu confirmación antes de tocar nada:

```
📋 Program diff — 6 changes found
✅ UNCHANGED   38 sessions
➕ ADDED        3 sessions
  · Día 2 · 11:30 · Taller de Sutura Avanzada (Salón B)
  ...
✏️  MODIFIED    2 sessions
  · Día 1 · 14:00 · Simposio de Cirugía [ponente actualizado]
  ...
🗑️  REMOVED     1 session
  · Día 3 · 17:00 · Sesión cancelada
Proceed with update?
```

Solo edita `src/data/program.ts` — el componente React no se toca.

---

## Temas disponibles

| Tema | Paleta | Ideal para |
|------|--------|-----------|
| `prestige` | Navy oscuro + oro | Congresos nacionales e internacionales de alto perfil |
| `clinical` | Blanco + azul cielo + teal | Congresos especializados o regionales |
| `apple` | Blanco puro + gris Apple + azul `#0071E3` | Estética Apple Health — limpio, moderno, airy |
| `mediterranean` | Marfil cálido + terracota + azul mar | Eventos en ciudades costeras o latinoamericanas |
| `institutional` | Blanco + azul institucional + dorado | Eventos académicos o gubernamentales |

---

## Skills complementarios

El skill instala automáticamente estos companions si no están presentes:

| Skill | Qué aporta |
|-------|-----------|
| `astro` | Patrones y mejores prácticas de Astro |
| `framer-motion-animator` | Animaciones con Framer Motion |
| `frontend-design` | UI/UX de producción sin estética genérica de IA |
| `gsap-framer-scroll-animation` | Animaciones de scroll avanzadas |

Para instalarlos manualmente:

```bash
npx degit anthropics/skills/astro                        .claude/skills/astro
npx degit anthropics/skills/framer-motion-animator       .claude/skills/framer-motion-animator
npx degit anthropics/skills/frontend-design              .claude/skills/frontend-design
npx degit anthropics/skills/gsap-framer-scroll-animation .claude/skills/gsap-framer-scroll-animation
```

---

## Stack generado

- **Framework:** Astro 6 (output estático)
- **CSS:** Tailwind CSS v4 (`@tailwindcss/vite`, sin archivo de config)
- **UI Interactiva:** React 19 (islas de Astro)
- **Animaciones:** Framer Motion 12
- **Package manager:** pnpm
- **Diseño:** Atomic Design (atoms → molecules → organisms → layouts → pages)

---

## Páginas generadas

| Ruta | Contenido |
|------|-----------|
| `/` | Hero con parallax, stats, speakers teaser, sponsors |
| `/comite` | Grid de fotos con modal React Portal |
| `/programa` | PDF viewer + botón de descarga |
| `/visitantes` | Turismo, gastronomía, hoteles del destino |
| `/faq` | Accordion + sidebar de contacto |

---

## Contribuir

1. Crea una carpeta con el nombre del skill: `mi-nuevo-skill/`
2. Agrega `mi-nuevo-skill/SKILL.md` con frontmatter válido — [documentación oficial de Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills)
3. Abre un PR contra `main`

---

Desarrollado por [Integra Meetings](https://github.com/Integra-Meetings).
