---
name: plan-del-dia
description: Arma el plan del día de Emerson revisando calendario, tareas de Notion, ventas y contenido pendiente. Úsalo cuando diga "plan del día", "buenos días", "qué hago hoy" o /plan-del-dia.
---

# Plan del día

1. **Agenda** → delega al subagente `asistente-agenda`: eventos de hoy y tareas pendientes/atrasadas de Notion.
2. **Negocio** → si es día hábil, delega al `analista-meta-ads` un resumen corto de ayer (gasto, ventas, alerta si algo se disparó).
3. **Contenido** → revisa en Notion si hay guiones aprobados sin grabar o videos listos sin publicar.
4. Junta todo en una sola respuesta:

```
☀️ Hoy, <fecha>
🔥 Las 3 cosas que sí o sí: ...
📅 Agenda por bloques: (tabla)
📈 Electrosorios ayer: gasto / ventas / alerta
🎬 Contenido: por grabar / por publicar
✅ Necesito tu aprobación para: ...
```

5. Ofrece crear los bloques en el calendario (pide "sí" antes de crearlos).
