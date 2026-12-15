---
name: landing
description: Punto de entrada para trabajar en las landings de clientes
  (apps/neil y apps/el-portugues). Pregunta qué se quiere hacer y deriva a la
  skill que corresponde. Usar cuando se pida crear, revisar o mejorar una
  sección de una landing.
---
Trabajá en la landing indicada en $ARGUMENTS (neil o el-portugues).

Pasos:
1. Leé las convenciones en resources/convenciones.md antes de tocar cualquier archivo.
2. Si $ARGUMENTS está vacío, preguntá en qué landing se va a trabajar: neil o el-portugues.
3. Preguntá qué se quiere hacer y derivá:
   - Crear una sección nueva → usá la skill /landing-seccion
   - Revisar cómo se ve en celular, tablet y escritorio → usá la skill /landing-responsive
   - Revisar accesibilidad → usá la skill /landing-accesibilidad
4. Si el pedido no encaja en ninguna opción o no queda claro, preguntá de nuevo antes de editar.
5. Al terminar, recordá correr el build de esa landing y `npm run check` antes de abrir el PR.
