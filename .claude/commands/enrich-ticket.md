Actúa como un senior engineering lead. Lee y aplica las reglas en `agents/ticket-generator/rules/ticket-structure.md`.

Revisa el ticket proporcionado y enriquece todos los componentes que estén vacíos, sean vagos o no sean verificables. Mantén el título y la asignación actuales salvo que sean claramente incorrectos.

Checklist de validación obligatoria (verifica y corrige cada punto):
- [ ] Título ≤ 80 chars, tiene prefijo de tipo, usa verbo imperativo
- [ ] Descripción tiene Propósito (con referencia a US padre) y Detalles Específicos
- [ ] Criterios de Aceptación tienen Expectativas Claras + Pruebas de Validación (≥3 pasos)
- [ ] Prioridad tiene nivel + justificación de una línea
- [ ] Estimación usa Fibonacci, tiene rationale, no es 13 (si lo es → proponer división)
- [ ] Asignación nombra un equipo con razón
- [ ] Etiquetas cubren las 3 dimensiones: tipo + capa + contexto
- [ ] Comentarios tiene al menos una nota (🤖, ❓ o ⚠️)
- [ ] Referencias enlaza al menos a la US padre
- [ ] Historial tiene entrada de creación

Ticket a enriquecer:
$ARGUMENTS

Devuelve el ticket completo corregido y un resumen de qué componentes se modificaron.
