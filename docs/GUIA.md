# Guía: tu empresa automatizada con Claude Code

## 1. Las 6 piezas (lo que usan los que ya lo lograron)

| Pieza | Qué es | En tu empresa es... | Dónde vive |
|---|---|---|---|
| **CLAUDE.md** | Instrucciones que Claude lee siempre | El manual de la empresa | `CLAUDE.md` |
| **Subagentes** | Claudes especializados con su propio rol | Los trabajadores | `.claude/agents/*.md` |
| **Skills** | Recetas paso a paso reutilizables | Los procesos (SOPs) | `.claude/skills/*/SKILL.md` |
| **Conectores (MCP)** | Conexión con tus apps | Las herramientas de trabajo | Configuración de claude.ai |
| **Tareas programadas** | Claude trabaja solo a cierta hora | El turno automático | Se crean pidiéndoselo a Claude |
| **Uso de la computadora** | Claude ve tu pantalla y hace clics | El asistente en tu escritorio | App de escritorio de Claude |

El secreto de los que lo hacen bien no es la herramienta: es **escribir sus procesos una vez** (skills) y **dar reglas claras** (CLAUDE.md). Cada vez que repites algo 3 veces, conviértelo en skill.

## 2. Cómo usar a tus trabajadores
No necesitas recordar nombres. Habla normal y Claude delega:
- "Planea mi día" → asistente-agenda
- "Dame ideas de videos de audífonos" → investigador-tendencias
- "Escríbeme un guion de esta idea" → guionista
- "Hazme el video" → productor-video
- "Prográmalo para el jueves 7 pm" → community-manager
- "Ventas de ayer" → analista-meta-ads

También puedes llamarlos directo: "usa al guionista para...". Y los flujos completos con `/plan-del-dia`, `/video-de-idea-a-publicacion`, `/reunion-semanal`.

## 3. Lo que ya tienes conectado
Notion (agenda y tareas), vidIQ (investigación, video con IA, voz, música, miniaturas y **publicación en redes**), Meta (anuncios), Gmail, Google Drive, Shopify y Semrush. Con eso ya cubres videos, subir a redes, agenda y anuncios.

Falta conectar dentro de vidIQ tus cuentas de TikTok/Instagram/YouTube para publicar (se lo pides al community manager y te guía).

## 4. Automatizar sin que estés presente
Pídele a Claude, por ejemplo:
- "Crea una tarea programada de lunes a viernes a las 6:40 am que corra /plan-del-dia y me lo mande."
- "Todos los días a las 8 pm revisa las ventas de Electrosorios contra el gasto de Meta."
- "Cada domingo a las 6 pm haz la /reunion-semanal."

Las tareas programadas pueden **preparar borradores**, pero las reglas del manual hacen que publicar o gastar siga esperando tu "sí". Así automatizas sin riesgos.

## 5. Tareas en tu pantalla (computer use)
Para que Claude use apps de tu computadora (CapCut, carpetas, WhatsApp Web, etc.) necesitas la **app de escritorio de Claude** (Mac/Windows) y activar el uso de la computadora. Ahí Claude toma capturas y hace clics por ti. Úsalo para lo que no tiene conector; para lo que sí tiene (Notion, Meta, redes) es mejor el conector: más rápido y confiable.

## 6. Plan de 4 semanas
- **Semana 1 — Orden:** usa `/plan-del-dia` cada mañana. Crea en Notion las bases Tareas, Ideas y Contenido.
- **Semana 2 — Contenido:** haz 3 videos con `/video-de-idea-a-publicacion`. Corrige al guionista y al productor cuando algo no te guste ("agrega a tus reglas que...").
- **Semana 3 — Piloto automático:** crea las tareas programadas (plan del día, ventas diarias, reunión semanal).
- **Semana 4 — Escalar:** detecta qué sigues haciendo a mano y conviértelo en skill nueva o en un trabajador nuevo.

## 7. Cómo contratar un trabajador nuevo
Dile a Claude: "Crea un subagente llamado *atencion-clientes* que responda dudas de WhatsApp con el catálogo de Electrosorios, y nunca prometa precios sin revisarlos en Shopify." Claude crea el archivo en `.claude/agents/`. Para un proceso nuevo: "Convierte esto que acabamos de hacer en una skill".

## 8. Reglas para hacerlo bien
1. Un trabajador = una responsabilidad.
2. Todo lo que sale al público o cuesta dinero pasa por tu aprobación.
3. Mejora las instrucciones cada vez que algo salga mal: el sistema aprende porque **tú** editas los archivos.
4. Guarda todo en Notion: es la memoria de la empresa.
