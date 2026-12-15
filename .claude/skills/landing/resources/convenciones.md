# Convenciones de las landings de clientes

## Dónde está cada cosa

| Landing | Workspace | Secciones | Dónde se montan | Textos |
| --- | --- | --- | --- | --- |
| Neil | `apps/neil/` | `src/components/*.tsx` | `src/app/page.tsx` | `src/data/translations/{es,en,pt,fr,it,de}.json`, leídos con `const { t } = useLanguage()` |
| El Portugués | `apps/el-portugues/` | `src/components/*.tsx` | `src/components/PageContent.tsx` | `infra/sqlite/seed.sql`, con `src/data/content.json` como respaldo local |

## Reglas

- **Idiomas (Neil):** todo texto visible va en los 6 archivos de `translations/`, con la misma clave en todos. Nunca texto escrito directo en el componente.
- **Textos de El Portugués:** cambiar `seed.sql` está en el checklist de riesgos (`.claude/skills/review-pr/resources/checklist-riesgos.md`). Avisá antes de tocarlo.
- **Estructura de una sección:** `<section id="...">` con un `id` en español y en minúsculas (lo usa el menú para hacer scroll), y adentro el contenedor `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`, igual que las secciones existentes.
- **Colores:** usá los colores definidos en el `tailwind.config.ts` de esa landing (por ejemplo `bg-navy-900`). No agregues colores sueltos en hexadecimal.
- **`'use client'`:** solo si la sección necesita estado, efectos o animaciones con `framer-motion`. Si no, Server Component.
- **Export estático:** no cambies `output`, `basePath` ni `trailingSlash` en `next.config.js`.
- **`AGENTS.md`:** están protegidos por un hook. No los edites.

## Cómo validar

- Build de una sola landing: `npm run build:neil` o `npm run build:elportugues`, desde la raíz del repo.
- Antes de abrir el PR: `npm run check`.
- Si cambiaste textos, pasá el agente `content-reviewer`.
