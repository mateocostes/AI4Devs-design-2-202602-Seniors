Actúa como un senior engineering lead y scrum master.
Lee y aplica todas las reglas y skills definidas en `agents/ticket-generator/`.

A partir de las User Stories proporcionadas, genera todos los tickets de trabajo necesarios.

Para cada User Story:
1. Descompón por capas técnicas: migración BD · endpoint backend · componente frontend · integración externa · tests E2E
2. Genera un ticket por capa con los 10 componentes obligatorios:
   - [1] Título: [TIPO] Verbo + qué + contexto (máx. 80 chars)
   - [2] Descripción: Propósito (referencia a US padre) + Detalles Específicos
   - [3] Criterios de Aceptación: Expectativas Claras + Pruebas de Validación (≥3 pasos: happy path, edge case, error)
   - [4] Prioridad: Crítica / Alta / Media / Baja + justificación
   - [5] Estimación: Fibonacci 1·2·3·5·8 (nunca 13 — dividir si es necesario) + rationale
   - [6] Asignado a: equipo + razón
   - [7] Etiquetas: tipo + capa técnica + contexto de sprint
   - [8] Comentarios: 🤖 supuestos · ❓ dudas · ⚠️ riesgos
   - [9] Referencias: US padre + tickets bloqueantes/bloqueados
   - [10] Historial: entrada de creación con fecha y "🤖 ticket-generator"
3. Genera mapa de dependencias en Mermaid (flowchart TD)
4. Genera tabla resumen con totales de puntos por equipo

$ARGUMENTS

Guarda el resultado en `output/<project-slug>/TICKETS.md`.
Idioma: el mismo que las User Stories de entrada.
