# cautivaSkillWebSites

Colección de Claude Code skills para scaffolding y diseño de landing pages de eventos, congresos y expos.

---

## Skills disponibles

| Skill | Descripción |
|-------|-------------|
| [`medical-event-landing`](./medical-event-landing/SKILL.md) | Landing page completa para congresos y expos médicas (Astro + Tailwind v4 + React + Framer Motion) |

---

## Instalación global (disponible en todos tus proyectos)

```bash
# Clona el repo en tu directorio global de skills de Claude Code
git clone git@github.com:Integra-Meetings/cautivaSkillWebSites.git ~/.claude/skills-repo

# Copia (o crea symlinks) los skills que quieras usar globalmente
cp -r ~/.claude/skills-repo/medical-event-landing ~/.claude/skills/
```

> **Nota:** Claude Code busca skills en `~/.claude/skills/<nombre>/SKILL.md` (global) y en `.claude/skills/<nombre>/SKILL.md` (por proyecto).

---

## Instalación por proyecto

```bash
# Desde la raíz del proyecto Astro
mkdir -p .claude/skills
cp -r ~/.claude/skills-repo/medical-event-landing .claude/skills/
```

O clona directamente en el proyecto:

```bash
git clone git@github.com:Integra-Meetings/cautivaSkillWebSites.git .claude/skills-repo
cp -r .claude/skills-repo/medical-event-landing .claude/skills/
```

---

## Uso del skill `medical-event-landing`

Una vez instalado, invócalo desde Claude Code con:

```
/medical-event-landing
```

O especifica un tema visual directamente:

```
/medical-event-landing prestige
/medical-event-landing clinical
/medical-event-landing neon
/medical-event-landing mediterranean
/medical-event-landing institutional
```

### Temas disponibles

| Tema | Paleta | Ideal para |
|------|--------|-----------|
| `prestige` | Navy oscuro + oro | Congresos nacionales e internacionales de alto perfil |
| `clinical` | Blanco + azul cielo | Congresos especializados o regionales |
| `neon` | Negro + cyan eléctrico | Expos de biotecnología e innovación médica |
| `mediterranean` | Marfil cálido + terracota | Eventos en ciudades costeras o latinoamericanas |
| `institutional` | Blanco + azul institucional | Eventos académicos o gubernamentales |

---

## Skills complementarios recomendados

Estos skills se instalan automáticamente en cada proyecto cuando usas `medical-event-landing`:

- [`astro`](https://www.npmjs.com/package/@anthropic-ai/astro-skill) — Patrones y mejores prácticas de Astro
- [`framer-motion-animator`](https://www.npmjs.com/package/@anthropic-ai/framer-motion-animator-skill) — Animaciones con Framer Motion
- [`frontend-design`](https://www.npmjs.com/package/@anthropic-ai/frontend-design-skill) — UI/UX de producción
- [`gsap-framer-scroll-animation`](https://www.npmjs.com/package/@anthropic-ai/gsap-framer-scroll-animation-skill) — Animaciones de scroll avanzadas

Instálalos con `npx skills add` o copiando manualmente a `.claude/skills/`.

---

## Stack generado por el skill

- **Framework:** Astro 6 (output estático)
- **CSS:** Tailwind CSS v4 (`@tailwindcss/vite`, sin archivo de config)
- **UI Interactiva:** React 19 (islas de Astro)
- **Animaciones:** Framer Motion 12
- **Package manager:** pnpm
- **Diseño:** Atomic Design (atoms → molecules → organisms → layouts → pages)

---

## Contribuir

1. Crea una carpeta con el nombre del skill: `mi-nuevo-skill/`
2. Agrega `mi-nuevo-skill/SKILL.md` con frontmatter válido (ver [docs de Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills))
3. Abre un PR contra `main`

---

Desarrollado por [Integra Meetings](https://github.com/Integra-Meetings).
