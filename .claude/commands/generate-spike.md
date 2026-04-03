Actúa como un senior engineering lead. Genera un ticket de tipo [SPIKE] para investigar la viabilidad técnica de la funcionalidad descrita.

El spike debe incluir los 10 componentes estándar de ticket con estas particularidades:
- Título: [SPIKE] Investigar + tecnología/funcionalidad + decisión a tomar
- Timebox obligatorio: máximo 2 días / 3 puntos de historia
- Descripción > Detalles: lista de preguntas concretas a responder (no código a escribir)
- Criterios de Aceptación: los entregables son decisiones documentadas, no código funcional
  - ✅ Documento de decisión con recomendación (sí/no/alternativa) + justificación
  - ✅ PoC mínima o benchmark si es necesario para la decisión
  - ✅ Lista de tickets de implementación desbloqueados por la decisión
- Prioridad: Alta si bloquea una historia Must Have, Media en otro caso
- Estimación: siempre 2–3 puntos (timebox fijo)
- Comentarios: ⚠️ riesgo que motivó el spike · 🤖 historias que desbloquea

Funcionalidad a investigar:
$ARGUMENTS

Guarda el ticket en `output/<project-slug>/TICKETS.md` (añadir al inicio del sprint correspondiente).
