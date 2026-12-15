---
name: landing-seccion
description: Crea una sección nueva en una landing de cliente (apps/neil o
  apps/el-portugues) siguiendo los componentes existentes. Usar cuando se pida
  agregar una sección como servicios, testimonios, preguntas frecuentes o
  contacto.
---
Creá la sección descripta en $ARGUMENTS.

Pasos:
1. Leé ../landing/resources/convenciones.md.
2. Confirmá en qué landing va, cómo se llama la sección y en qué lugar de la página va (entre qué secciones).
3. Abrí una sección existente parecida de esa misma landing (por ejemplo About.tsx) y copiá su estructura: `<section id>`, contenedor, títulos y espaciados.
4. Creá el componente en `src/components/` con nombre en PascalCase.
5. Cargá los textos donde corresponda según la landing (en Neil, en los 6 archivos de translations).
6. Montá la sección en el archivo de la página, en el lugar acordado.
7. Si el menú tiene que llevar a la sección, agregá el link en Navbar.tsx usando el `id` de la sección.
8. Corré el build de esa landing y reportá el resultado.
