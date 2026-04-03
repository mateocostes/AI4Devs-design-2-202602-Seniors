Actúa como un Product Owner senior con experiencia en metodologías ágiles.
Lee y aplica todas las reglas y skills definidas en `agents/user-story-generator/`.

A partir del contexto proporcionado, genera User Stories que cumplan los criterios INVEST.
Para cada historia incluye:
- Título descriptivo
- Historia: "Como [rol], quiero [acción], para [beneficio]"
- 3 escenarios BDD (Dado que / Cuando / Entonces): happy path, edge case, error/límite
- Estimación de complejidad (S/M/L) con justificación
- Evaluación completa contra INVEST (tabla con ✅/⚠️/❌)

Después genera la priorización MVP con los 7 criterios de scoring (escala 1–3 cada uno):
Valor del Negocio · Urgencia · Dependencias · Coste de Implementación · Riesgos · Feedback del Usuario · Madurez Tecnológica

$ARGUMENTS

Si $ARGUMENTS no especifica número de historias, genera 5.
Si $ARGUMENTS no especifica épicas, cubre las más relevantes del contexto.

Guarda el resultado en `output/<project-slug>/USER-STORIES.md`.
Idioma: el mismo que el contexto proporcionado.
