---
name: landing-responsive
description: Revisa que una sección o toda la landing se vea bien en celular,
  tablet y escritorio, leyendo las clases de Tailwind. Usar cuando se pida
  revisar el responsive o algo se vea mal en el celular.
---
Revisá el responsive de $ARGUMENTS (un componente o la landing entera).

Pasos:
1. Leé ../landing/resources/convenciones.md.
2. Leé los componentes a revisar y fijate en las clases con prefijos `sm:`, `md:` y `lg:`. Tailwind es mobile-first: la clase sin prefijo es la de celular.
3. Buscá estos problemas:
   - Anchos fijos grandes (`w-[...]` en px) que hagan scroll horizontal en celular.
   - Grillas que no bajan a una columna en celular (por ejemplo `grid-cols-3` sin un `grid-cols-1` para mobile).
   - Textos muy grandes en celular (`text-5xl` o más sin una versión chica).
   - Imágenes sin `max-w-full` o sin alto controlado.
4. Armá una lista con archivo, línea, el problema y en qué tamaño de pantalla pasa.
5. No edites nada hasta que se confirme qué arreglar.
