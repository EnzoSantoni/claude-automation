---
name: landing-accesibilidad
description: Revisa la accesibilidad básica de una landing de cliente
  (imágenes, botones, formularios, títulos y contraste). Usar cuando se pida
  revisar la accesibilidad antes de entregar o mergear.
---
Revisá la accesibilidad de $ARGUMENTS (un componente o la landing entera).

Pasos:
1. Leé ../landing/resources/convenciones.md.
2. Revisá en cada componente:
   - Toda imagen tiene `alt`. Si es decorativa, `alt=""`.
   - Los botones que solo tienen un ícono tienen `aria-label`.
   - Cada campo de formulario tiene su `label`.
   - Hay un solo `h1` en la página y los títulos siguen el orden h2 → h3 sin saltos.
   - El texto no usa colores de bajo contraste contra su fondo (por ejemplo gris claro sobre blanco).
3. En Neil, si agregás un `aria-label` con texto, cargalo en los 6 archivos de translations.
4. Armá una lista con archivo, línea, el problema y cómo arreglarlo.
5. No edites nada hasta que se confirme qué arreglar.
