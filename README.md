# cautivaSkillWebSites

Colección de Claude Code skills para scaffolding y diseño de landing pages de eventos, congresos y expos.

---

## Skills disponibles

| Skill | Descripción |
|-------|-------------|
| [`medical-event-landing`](./medical-event-landing/SKILL.md) | Landing page completa para congresos y expos médicas (Astro + Tailwind v4 + React + Framer Motion) |

---

## Instalación en un proyecto

Desde la raíz de tu proyecto, ejecuta:

```bash
npx degit Integra-Meetings/cautivaSkillWebSites/medical-event-landing .claude/skills/medical-event-landing
```

Eso es todo. `degit` descarga únicamente el directorio del skill (sin historial de git) y lo copia directamente en `.claude/skills/`.

> **¿Por qué `degit` y no `npx skills add`?**  
> `npx skills add` no es un comando oficial de Claude Code. `npx degit` es el equivalente real: descarga la carpeta del repo y la deja como archivos físicos, que es lo que Claude Code necesita para leer el skill.

---

## Instalación global (disponible en todos tus proyectos)

```bash
npx degit Integra-Meetings/cautivaSkillWebSites/medical-event-landing ~/.claude/skills/medical-event-landing
```

---

## Uso

Una vez instalado, invócalo desde Claude Code con:

```
/medical-event-landing
```

O especifica un tema visual directamente:

```
/medical-event-landing prestige
/medical-event-landing clinical
/medical-event-landing apple
/medical-event-landing mediterranean
/medical-event-landing institutional
```

### Temas disponibles

| Tema | Paleta | Ideal para |
|------|--------|-----------|
| `prestige` | Navy oscuro + oro | Congresos nacionales e internacionales de alto perfil |
| `clinical` | Blanco + azul cielo | Congresos especializados o regionales |
| `apple` | Blanco puro + gris Apple + azul `#0071E3` | Estética Apple Health — limpio, moderno, airy |
| `mediterranean` | Marfil cálido + terracota | Eventos en ciudades costeras o latinoamericanas |
| `institutional` | Blanco + azul institucional | Eventos académicos o gubernamentales |

---

## Skills complementarios

El skill `medical-event-landing` asume que los siguientes skills también están instalados en el proyecto:

```bash
npx degit anthropics/skills/astro                      .claude/skills/astro
npx degit anthropics/skills/framer-motion-animator     .claude/skills/framer-motion-animator
npx degit anthropics/skills/frontend-design            .claude/skills/frontend-design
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

## Contribuir

1. Crea una carpeta con el nombre del skill: `mi-nuevo-skill/`
2. Agrega `mi-nuevo-skill/SKILL.md` con frontmatter válido — [documentación oficial de skills](https://docs.anthropic.com/en/docs/claude-code/skills)
3. Abre un PR contra `main`

---

Desarrollado por [Integra Meetings](https://github.com/Integra-Meetings).
