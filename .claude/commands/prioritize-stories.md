Actúa como un Product Owner senior. Lee y aplica la skill `agents/user-story-generator/skills/prioritize-mvp.md`.

Prioriza el siguiente backlog de User Stories para el MVP usando los 7 criterios de scoring (escala 1–3 cada uno):

1. Valor del Negocio (retención, nuevos usuarios, ingresos directos)
2. Urgencia (compromisos de mercado o con stakeholders)
3. Dependencias (bloquea a otras historias — score 3 aplica override de orden)
4. Coste de Implementación (escala inversa: bajo coste = 3, alto coste = 1)
5. Riesgos y Obstáculos (bajo riesgo = 3; score 1 requiere spike recomendado)
6. Feedback del Usuario (demanda validada = 3, supuesta = 1)
7. Madurez Tecnológica (tecnología conocida = 3, experimental = 1)

Para cada historia genera una fila con puntuación por criterio y total (7–21).
Categorías: 17–21 → Must Have · 12–16 → Should Have · 8–11 → Could Have · 7 → Won't Have.
Regla: máximo 60% de historias en Must Have.

Escribe 3 párrafos de justificación: núcleo del MVP, historias diferidas, notas de riesgo.

User Stories a priorizar:
$ARGUMENTS

Guarda el resultado en `output/<project-slug>/USER-STORIES.md` (sección de priorización).
