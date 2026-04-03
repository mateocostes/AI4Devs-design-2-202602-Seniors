# LTI — Leading Talent Intelligence
## User Stories · MVP Backlog

> **Proyecto:** LTI ATS  
> **Agente:** user-story-generator  
> **Equipo:** 4 desarrolladores · Sprints de 2 semanas  
> **Épicas cubiertas:** Gestión de Ofertas · Pipeline Kanban · Colaboración en Tiempo Real · Ingesta de Candidaturas · Scoring IA

---

## User Stories

---

### US-001: Publicar oferta de empleo con asistencia de IA en múltiples portales

**Historia:**
Como **Reclutador**, quiero **crear una oferta con ayuda de IA y publicarla simultáneamente en LinkedIn, Indeed e Infojobs con un solo clic**, para **reducir el tiempo de publicación multicanal de horas a menos de 5 minutos y garantizar un job description libre de sesgos desde el primer borrador**.

**Criterios de Aceptación:**

**Escenario 1: Publicación multicanal exitosa (happy path)**
- **Dado que** el Reclutador ha rellenado los campos obligatorios de la oferta (título, departamento, modalidad, salario) y tiene los canales LinkedIn e Indeed conectados
- **Cuando** acepta el borrador generado por IA, selecciona ambos portales y pulsa "Publicar"
- **Entonces** la oferta cambia a estado "Publicada", aparece en la página de carreras de la empresa en menos de 60 segundos, y el sistema muestra el enlace y estado de publicación por cada portal externo

**Escenario 2: Canal externo no conectado (edge case)**
- **Dado que** el Reclutador intenta publicar en LinkedIn pero la integración OAuth no está autorizada para su empresa
- **Cuando** selecciona LinkedIn como canal y pulsa "Publicar"
- **Entonces** la oferta se publica solo en los portales conectados, se muestra un banner de advertencia "LinkedIn no está conectado — ve a Integraciones para activarlo", y se registra el intento fallido en el historial de la oferta

**Escenario 3: Campo obligatorio faltante (error)**
- **Dado que** el Reclutador ha creado una oferta sin descripción del puesto
- **Cuando** intenta publicarla
- **Entonces** el botón "Publicar" está deshabilitado y aparece el mensaje de validación "La descripción del puesto es obligatoria para publicar"

**Estimación:** L — Requiere integración con al menos dos APIs externas (LinkedIn Jobs API, Indeed Publisher API), lógica de distribución multicanal, gestión de estado por canal y llamada al LLM para generación de borrador. Múltiples capas técnicas.

**Evaluación INVEST:**
| Dimensión | Estado | Nota |
|-----------|--------|------|
| Independent | ✅ Pass | No depende de otras historias de este conjunto; la gestión del pipeline puede asumirse vacía |
| Negotiable | ✅ Pass | Describe el objetivo (publicar rápido y sin sesgos), no la UI específica |
| Valuable | ✅ Pass | Valor directo al Reclutador: reduce tiempo y mejora calidad del JD |
| Estimable | ✅ Pass | El equipo puede dimensionar backend, integraciones y frontend por separado |
| Small | ⚠️ Partial | Es L pero cabe en un sprint de 2 semanas para 4 devs dividiendo en tickets por capa |
| Testable | ✅ Pass | Los 3 escenarios BDD son verificables con tests de integración y E2E |

---

### US-002: Gestionar el avance de candidatos en el pipeline Kanban

**Historia:**
Como **Reclutador**, quiero **mover candidatos entre las etapas del pipeline con arrastrar y soltar y ver su AI score en cada tarjeta**, para **tener visibilidad del estado de cada proceso en tiempo real y priorizar mi atención en los candidatos con mayor potencial sin revisar cada perfil individualmente**.

**Criterios de Aceptación:**

**Escenario 1: Mover candidato entre etapas (happy path)**
- **Dado que** el Reclutador tiene una oferta activa con al menos un candidato en la etapa "CV Recibido" con AI score calculado
- **Cuando** arrastra la tarjeta del candidato a la etapa "Entrevista HR"
- **Entonces** la tarjeta se mueve visualmente en menos de 1 segundo, el sistema registra el cambio de etapa con timestamp en el historial inmutable, y se dispara automáticamente el email de citación al candidato si la etapa tiene auto_send_email activado

**Escenario 2: Filtrar candidatos por AI score (edge case)**
- **Dado que** el pipeline de una oferta tiene 50 candidatos en distintas etapas
- **Cuando** el Reclutador aplica el filtro "AI Score ≥ 70"
- **Entonces** solo se muestran las tarjetas de candidatos con score igual o superior a 70, el contador de la etapa se actualiza en tiempo real, y el filtro permanece activo al navegar entre etapas

**Escenario 3: Intento de mover candidato a etapa bloqueada (error)**
- **Dado que** la etapa "Oferta" requiere que exista al menos una evaluación de Hiring Manager completada
- **Cuando** el Reclutador intenta mover un candidato a "Oferta" sin evaluación previa
- **Entonces** la tarjeta vuelve a su posición original, aparece el mensaje "Este candidato necesita evaluación del Hiring Manager antes de pasar a Oferta", y no se registra ningún movimiento en el historial

**Estimación:** M — Vista Kanban con drag-and-drop, lógica de transiciones de etapa y disparo de notificaciones. Sin integraciones externas. Frontend complejo pero backend acotado.

**Evaluación INVEST:**
| Dimensión | Estado | Nota |
|-----------|--------|------|
| Independent | ✅ Pass | Funciona con datos de candidatos ya existentes; no bloquea ni es bloqueada por otras historias del set |
| Negotiable | ✅ Pass | La implementación del drag-and-drop es negociable; el objetivo es visibilidad y priorización |
| Valuable | ✅ Pass | Es el flujo de trabajo central del Reclutador en el día a día |
| Estimable | ✅ Pass | Scope claro: una vista, reglas de transición, disparo de email |
| Small | ✅ Pass | M, cabe en un sprint sin problemas |
| Testable | ✅ Pass | BDD verificable con tests de componente (drag-and-drop) y de integración (historial, email) |

---

### US-003: Recoger feedback estructurado del Hiring Manager mediante scorecard

**Historia:**
Como **Hiring Manager**, quiero **recibir una notificación con el perfil resumido del candidato y completar un scorecard de 5 preguntas desde mi móvil**, para **dar mi evaluación en menos de 3 minutos sin necesidad de acceder al ATS completo ni hacer seguimiento con el reclutador**.

**Criterios de Aceptación:**

**Escenario 1: Evaluación completada desde móvil (happy path)**
- **Dado que** el Reclutador ha movido a un candidato a la etapa "Entrevista con Manager" y el Hiring Manager tiene acceso activo a la oferta
- **Cuando** el Hiring Manager abre el enlace de la notificación en su móvil y completa las 5 preguntas del scorecard
- **Entonces** el feedback queda guardado, el Reclutador ve la evaluación en tiempo real en el panel de colaboración, y el tiempo total desde notificación hasta feedback queda registrado

**Escenario 2: Hiring Manager no ha aceptado la invitación (edge case)**
- **Dado que** el Hiring Manager fue invitado al proceso pero no ha activado su cuenta
- **Cuando** el sistema intenta enviarle la notificación de evaluación
- **Entonces** el sistema le envía un email con enlace de activación + acceso directo al scorecard, y el Reclutador ve el estado "Pendiente de activación" en el panel de colaboración

**Escenario 3: Scorecard enviado con campos incompletos (error)**
- **Dado que** el Hiring Manager ha rellenado solo 3 de las 5 preguntas del scorecard
- **Cuando** pulsa "Enviar evaluación"
- **Entonces** aparece la validación "Debes responder todas las preguntas antes de enviar", los campos faltantes se resaltan visualmente, y el scorecard no se registra

**Estimación:** M — Requiere modelo de evaluación, vista mobile-first del scorecard, notificaciones push/email y actualización en tiempo real para el Reclutador (WebSocket o polling). Sin integraciones externas de terceros.

**Evaluación INVEST:**
| Dimensión | Estado | Nota |
|-----------|--------|------|
| Independent | ✅ Pass | El HM puede evaluar con datos de candidato ya existentes; no depende de US-001 ni US-002 para ser desarrollada |
| Negotiable | ✅ Pass | El número y formato de preguntas del scorecard es negociable en refinamiento |
| Valuable | ✅ Pass | Resuelve directamente el problema de HMs desconectados del proceso, una de las ventajas competitivas clave de LTI |
| Estimable | ✅ Pass | Scope acotado: scorecard, notificación, vista de resultados |
| Small | ✅ Pass | M, cabe en un sprint |
| Testable | ✅ Pass | Los 3 BDD son verificables con tests de integración y tests E2E mobile |

---

### US-004: Aplicar a una vacante sin crear cuenta

**Historia:**
Como **Candidato**, quiero **postularme a una oferta publicada en la página de carreras de la empresa adjuntando mi CV sin necesidad de registrarme**, para **completar mi candidatura en menos de 5 minutos y sin barreras de entrada que me hagan abandonar el proceso**.

**Criterios de Aceptación:**

**Escenario 1: Candidatura enviada correctamente (happy path)**
- **Dado que** el Candidato accede a la página de carreras de una empresa y selecciona una oferta activa
- **Cuando** rellena nombre, email, adjunta su CV (PDF ≤ 10 MB) y pulsa "Enviar candidatura"
- **Entonces** la candidatura queda registrada en el pipeline de la oferta en la etapa inicial, el candidato recibe un email de confirmación, y el AI score se calcula en segundo plano en menos de 60 segundos

**Escenario 2: CV duplicado detectado (edge case)**
- **Dado que** el Candidato ya había aplicado a la misma oferta con el mismo email en los últimos 30 días
- **Cuando** intenta enviar una nueva candidatura
- **Entonces** el sistema muestra el mensaje "Ya tienes una candidatura activa para esta oferta. Si quieres actualizar tu CV, usa el enlace que te enviamos por email", y no se crea un perfil duplicado

**Escenario 3: Formato de archivo no válido (error)**
- **Dado que** el Candidato adjunta un archivo en formato .docx
- **Cuando** intenta enviar la candidatura
- **Entonces** aparece el error "Solo se aceptan CVs en formato PDF. Convierte tu archivo e inténtalo de nuevo", y el formulario no se envía

**Estimación:** M — Formulario público sin autenticación, parsing de CV, deduplicación, trigger de AI scoring y email de confirmación. Requiere atención a accesibilidad y UX mobile.

**Evaluación INVEST:**
| Dimensión | Estado | Nota |
|-----------|--------|------|
| Independent | ✅ Pass | La candidatura entra al pipeline aunque no haya flujo posterior; no depende de otras historias del set |
| Negotiable | ✅ Pass | Los campos del formulario y las restricciones de archivo son negociables |
| Valuable | ✅ Pass | Sin esta historia no hay candidatos en el sistema; es la entrada del funnel |
| Estimable | ✅ Pass | Scope bien definido: formulario, parsing, deduplicación, email |
| Small | ✅ Pass | M, cabe en un sprint |
| Testable | ✅ Pass | Todos los escenarios son verificables con tests E2E y de integración |

---

### US-005: Ver el AI score y el resumen ejecutivo de un candidato

**Historia:**
Como **Reclutador**, quiero **ver el score automático (0–100) y un resumen ejecutivo generado por IA de cada candidato directamente en su tarjeta del pipeline**, para **reducir el tiempo de cribado manual de 15 minutos por CV a menos de 30 segundos y priorizar mis revisiones en los perfiles con mayor ajuste al puesto**.

**Criterios de Aceptación:**

**Escenario 1: Score y resumen disponibles (happy path)**
- **Dado que** un candidato ha enviado su candidatura y su CV ha sido procesado por el sistema
- **Cuando** el Reclutador abre la tarjeta del candidato en el pipeline
- **Entonces** ve el AI score (número de 0 a 100 con indicador de color: rojo < 40, naranja 40–69, verde ≥ 70), un resumen de 3–5 líneas con los puntos fuertes y débiles del candidato respecto a la oferta, y los 3 criterios de scoring con mayor peso

**Escenario 2: Oferta sin criterios de evaluación configurados (edge case)**
- **Dado que** la oferta fue publicada sin definir criterios de evaluación explícitos (competencias, años de experiencia, idiomas)
- **Cuando** el sistema calcula el AI score del candidato
- **Entonces** el score se muestra con una advertencia visual "Score estimado — esta oferta no tiene criterios configurados. Configúralos para mejorar la precisión", y el resumen indica los aspectos más destacados del CV de forma genérica

**Escenario 3: Error en el servicio de IA (error)**
- **Dado que** el servicio de IA no está disponible en el momento de procesar el CV
- **Cuando** el Reclutador abre la tarjeta del candidato
- **Entonces** se muestra el estado "Puntuación pendiente" con el indicador de carga, el sistema reintenta el cálculo automáticamente en background hasta 3 veces, y el Reclutador puede revisar el CV manualmente mientras tanto

**Estimación:** L — Requiere integración con LLM (OpenAI GPT-4o), diseño del prompt de scoring con explicabilidad, pipeline de procesamiento asíncrono de CVs y componente de visualización del score. Alto riesgo técnico en latencia y coste por token.

**Evaluación INVEST:**
| Dimensión | Estado | Nota |
|-----------|--------|------|
| Independent | ✅ Pass | El score puede calcularse con el CV del candidato; no depende de otras historias del set para ser implementada |
| Negotiable | ✅ Pass | El algoritmo de scoring, el formato del resumen y los umbrales de color son negociables |
| Valuable | ✅ Pass | Impacto directo en el time-to-hire y en la propuesta de valor diferencial de LTI |
| Estimable | ⚠️ Partial | La latencia y el coste por token del LLM añaden incertidumbre; se recomienda un spike previo |
| Small | ⚠️ Partial | Es L pero divisible en: (a) pipeline de procesamiento asíncrono y (b) componente de visualización |
| Testable | ✅ Pass | Los 3 escenarios son verificables con mocks del LLM para tests unitarios y tests E2E con el servicio real |

---

## Priorización MVP

### Tabla de Scoring

| Prioridad | Historia | Negocio | Urgencia | Depend. | Coste | Riesgo | Feedback | Madurez | Total | Categoría |
|-----------|----------|:-------:|:--------:|:-------:|:-----:|:------:|:--------:|:-------:|:-----:|-----------|
| 1 | US-004: Aplicar a vacante sin cuenta | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 21 | **Must Have** ↑ Bloqueante |
| 2 | US-001: Publicar oferta con IA multicanal | 3 | 3 | 3 | 1 | 2 | 3 | 2 | 17 | **Must Have** ↑ Bloqueante |
| 3 | US-002: Gestionar pipeline Kanban | 3 | 3 | 2 | 2 | 3 | 3 | 3 | 19 | **Must Have** |
| 4 | US-003: Scorecard del Hiring Manager | 3 | 2 | 1 | 2 | 3 | 3 | 3 | 17 | **Must Have** |
| 5 | US-005: AI Score y resumen ejecutivo | 3 | 2 | 1 | 1 | 1 | 3 | 1 | 12 | **Should Have** ⚠️ Spike recomendado |

> **Nota de dependencias bloqueantes:** US-004 (ingesta de candidatos) y US-001 (publicación de ofertas) son prerrequisitos funcionales para US-002 y US-005. Se ordenan primero aunque su score total sea igual o inferior al de otras historias.

---

### Justificación

**Justificación del núcleo del MVP**

Las historias US-004, US-001 y US-002 forman el flujo mínimo viable de LTI: sin candidatos aplicando (US-004) y sin ofertas publicadas (US-001), el pipeline (US-002) no tiene contenido. Estas tres historias permiten a un Reclutador completar el job-to-be-done principal —pasar un candidato de "descubrimiento" a "decisión"— sin depender de ninguna funcionalidad adicional. Las tres puntúan 17 o más en el scoring, con máximo en Valor de Negocio y Feedback de Usuario, lo que confirma que responden a los pain points más críticos identificados en el mercado objetivo.

**Historias diferidas**

US-003 (scorecard del HM) alcanza 17 puntos y entra en Must Have, pero se coloca después del núcleo porque puede desarrollarse en paralelo sin bloquear el flujo base. Su urgencia es media (2): el flujo del Reclutador funciona sin el HM en las primeras iteraciones. US-005 (AI Score) se clasifica como Should Have (12 puntos) principalmente por su alto riesgo técnico y baja madurez tecnológica (score 1 en ambos). No incluirla en el MVP duro no rompe la propuesta de valor mínima, aunque sí limita el diferencial competitivo de LTI. Esta historia debería entrar en Sprint 2 una vez completado el spike técnico recomendado.

**Notas de riesgo**

US-005 puntúa 1 tanto en Riesgos como en Madurez Tecnológica: la dependencia del LLM introduce incertidumbre en latencia (objetivo < 60s por CV), coste por token a escala y calidad del scoring sin fine-tuning. **Se recomienda ejecutar un SPIKE técnico antes de incluir esta historia en un sprint**: el spike debe validar la latencia de GPT-4o para CVs de hasta 5 páginas, estimar el coste por candidato con el modelo de pricing actual y definir la estructura del prompt de scoring con explicabilidad. US-001 puntúa 2 en Riesgo por la dependencia de las APIs externas (LinkedIn, Indeed): sus SLAs y rate limits deben validarse en la fase de integración.

---

*Generado por `user-story-generator` · LTI Leading Talent Intelligence · 2026-04-03*

---

# LTI — Leading Talent Intelligence · Work Tickets

> **Generado por:** Ticket Generator Agent  
> **Fuente:** 1 User Story (US-004)  
> **Tickets generados:** 5  
> **Fecha:** 2026-04-03

---

## Story Coverage

| User Story | Título | Tickets generados |
|------------|--------|-------------------|
| US-004 | Aplicar a una vacante sin crear cuenta | TICKET-001, TICKET-002, TICKET-003, TICKET-004, TICKET-005 |

---

## Dependency Map

```mermaid
%% Mapa de dependencias — US-004
flowchart TD
  T001["TICKET-001\n[TASK] Migración BD: tabla applications\ne índices de deduplicación"]
  T002["TICKET-002\n[FEAT] Backend: POST /applications\nvalidación, upload CV y deduplicación"]
  T003["TICKET-003\n[FEAT] Backend: Email de confirmación\ny trigger asíncrono de scoring IA"]
  T004["TICKET-004\n[FEAT] Frontend: Formulario público\nde candidatura (mobile-first)"]
  T005["TICKET-005\n[TEST] Tests E2E: flujo completo\nde candidatura sin cuenta"]

  T001 --> T002
  T002 --> T003
  T001 --> T004
  T002 --> T005
  T003 --> T005
  T004 --> T005

  style T001 fill:#d4edda,stroke:#28a745
  style T002 fill:#d4edda,stroke:#28a745
  style T003 fill:#fff3cd,stroke:#ffc107
  style T004 fill:#d4edda,stroke:#28a745
  style T005 fill:#d1ecf1,stroke:#17a2b8
```

> **Nota de paralelización:** TICKET-004 (Frontend) puede iniciarse en paralelo con TICKET-002 usando un API mock del endpoint POST /applications mientras el backend no esté disponible.

---

## Tickets

---

### TICKET-001: [TASK] Migración BD: tabla applications e índices de deduplicación

**Título:** `[TASK] Migración BD: tabla applications e índices de deduplicación`

---

**Descripción:**

**Propósito:**
Crea la estructura de datos necesaria para persistir las candidaturas de candidatos a ofertas de empleo. Sin esta migración ningún otro ticket de US-004 puede ejecutarse. Pertenece a: US-004 — Aplicar a una vacante sin crear cuenta.

**Detalles Específicos:**
- Crear tabla `applications` con los siguientes campos:
  - `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
  - `job_posting_id` UUID NOT NULL REFERENCES job_postings(id) ON DELETE CASCADE
  - `candidate_name` VARCHAR(255) NOT NULL
  - `candidate_email` VARCHAR(255) NOT NULL
  - `cv_file_path` TEXT NOT NULL — ruta al archivo en almacenamiento (S3/equivalente)
  - `cv_original_filename` VARCHAR(255) NOT NULL
  - `cv_file_size_bytes` INTEGER NOT NULL
  - `status` VARCHAR(50) NOT NULL DEFAULT 'received' — valores: received | scoring | scored | rejected
  - `ai_score` SMALLINT NULL — rango 0–100, NULL hasta que scoring finalice
  - `submitted_at` TIMESTAMPTZ NOT NULL DEFAULT NOW()
  - `created_at` TIMESTAMPTZ NOT NULL DEFAULT NOW()
  - `updated_at` TIMESTAMPTZ NOT NULL DEFAULT NOW()
- Crear índice UNIQUE en `(job_posting_id, candidate_email)` para soportar la consulta de deduplicación.
- Crear índice en `submitted_at` para consultas de ventana temporal (últimos 30 días).
- La deduplicación se valida en capa de aplicación (TICKET-002); el índice UNIQUE es la salvaguarda a nivel BD.
- No crear tabla de candidatos (`candidates`) en este ticket — se asume que el candidato anónimo se identifica solo por email dentro del scope de una oferta.

---

**Criterios de Aceptación:**

**Expectativas Claras:**
1. La tabla `applications` existe en la base de datos con todos los campos especificados y sus tipos correctos.
2. El índice UNIQUE `(job_posting_id, candidate_email)` está creado y activo.
3. El índice en `submitted_at` está creado y activo.
4. La migración es reversible (existe un `down` o `rollback` equivalente que elimina la tabla sin afectar otras tablas).
5. La migración se ejecuta sin errores en un entorno limpio y en un entorno con datos preexistentes en `job_postings`.

**Pruebas de Validación:**
- Paso 1 (happy path): Ejecutar la migración en entorno de desarrollo → verificar con `\d applications` (psql) o equivalente que la tabla existe con todos los campos y constraints.
- Paso 2 (integridad referencial): Insertar una application con un `job_posting_id` inexistente → debe lanzar violación de FK.
- Paso 3 (deduplicación a nivel BD): Insertar dos filas con el mismo `(job_posting_id, candidate_email)` → la segunda inserción debe fallar con error de índice UNIQUE.
- Paso 4 (rollback): Ejecutar el rollback de la migración → la tabla `applications` debe desaparecer sin afectar `job_postings`.

---

**Prioridad:** Crítica — Bloquea los TICKET-002 y TICKET-004; sin el esquema no se puede desarrollar ni el endpoint ni el formulario.

---

**Estimación:** 2 puntos de historia — Migración con schema bien definido, sin lógica de negocio. Bajo riesgo técnico.

---

**Asignado a:** Backend — Es una tarea de base de datos que debe ejecutarse y validarse junto con el resto del código backend de US-004.

---

**Etiquetas:** `task` `database` `sprint-1` `mvp`

---

**Comentarios y Notas:**
- 🤖 Se asume PostgreSQL como motor de base de datos. Ajustar tipos si se usa otro motor.
- 🤖 Se asume que la tabla `job_postings` ya existe con al menos el campo `id` UUID. Si no existe, este ticket debe bloquearse hasta que esté disponible.
- ❓ ¿Se requiere campo `ip_address` del candidato para auditoría/GDPR? No se incluye por defecto pero puede añadirse aquí.
- ❓ ¿El almacenamiento de CVs será S3 (AWS), GCS u otro? `cv_file_path` almacena la ruta/key; confirmar convención de naming.
- ⚠️ El índice UNIQUE `(job_posting_id, candidate_email)` implementa la deduplicación estructural. La lógica de "30 días" se aplica en capa de aplicación (TICKET-002) para dar el mensaje amigable antes de llegar a BD.

---

**Referencias:**
- User Story: US-004 — Aplicar a una vacante sin crear cuenta
- Bloquea: TICKET-002 — Backend: POST /applications con validación y deduplicación
- Bloquea: TICKET-004 — Frontend: Formulario público de candidatura (mobile-first)

---

**Historial de Cambios:**

| Fecha | Cambio | Autor |
|-------|--------|-------|
| 2026-04-03 | Ticket creado por agente a partir de US-004 | 🤖 ticket-generator |
| — | — | — |

---

### TICKET-002: [FEAT] Backend: POST /applications con validación, upload CV y deduplicación

**Título:** `[FEAT] Backend: POST /applications con validación, upload CV y deduplicación`

---

**Descripción:**

**Propósito:**
Implementa el endpoint principal que recibe la candidatura del candidato, valida los datos, sube el CV al almacenamiento, verifica duplicados y persiste la candidatura en base de datos. Es el núcleo funcional de US-004 y el punto de integración entre el formulario público y el sistema interno. Pertenece a: US-004 — Aplicar a una vacante sin crear cuenta.

**Detalles Específicos:**
- **Endpoint:** `POST /api/v1/applications`
- **Autenticación:** Ninguna. Ruta pública.
- **Content-Type:** `multipart/form-data`
- **Campos del body:**
  - `job_posting_id` (UUID, obligatorio)
  - `candidate_name` (string, obligatorio, máx. 255 chars)
  - `candidate_email` (string, obligatorio, formato email válido)
  - `cv_file` (file, obligatorio, PDF only, máx. 10 MB)
- **Validaciones a implementar (en orden):**
  1. `job_posting_id` existe y la oferta está en estado `published` (no draft, no closed).
  2. `candidate_email` tiene formato válido.
  3. `cv_file` es PDF (validar MIME type `application/pdf`, no solo extensión).
  4. `cv_file` ≤ 10 MB.
  5. Deduplicación: buscar en `applications` donde `job_posting_id` = input AND `candidate_email` = input AND `submitted_at` >= NOW() - INTERVAL '30 days'. Si existe → devolver 409 con mensaje específico.
- **Flujo de éxito:**
  1. Subir CV al almacenamiento con key: `applications/{job_posting_id}/{uuid}-{sanitized_filename}.pdf`
  2. Insertar fila en tabla `applications` con status `received`.
  3. Encolar job asíncrono (ver TICKET-003).
  4. Devolver 201 con body: `{ "application_id": UUID, "message": "Candidatura recibida correctamente" }`.
- **Respuestas de error:**
  - `400` — Validación fallida: `{ "error": "VALIDATION_ERROR", "field": "cv_file", "message": "Solo se aceptan CVs en formato PDF. Convierte tu archivo e inténtalo de nuevo" }`
  - `404` — Oferta no encontrada o cerrada: `{ "error": "JOB_NOT_FOUND" }`
  - `409` — Duplicado: `{ "error": "DUPLICATE_APPLICATION", "message": "Ya tienes una candidatura activa para esta oferta. Si quieres actualizar tu CV, usa el enlace que te enviamos por email" }`
  - `413` — Archivo demasiado grande: `{ "error": "FILE_TOO_LARGE", "message": "El CV no puede superar los 10 MB" }`
  - `500` — Error interno: `{ "error": "INTERNAL_ERROR" }` (nunca exponer stack trace)
- **Rate limiting:** Aplicar rate limit de 5 requests/minuto por IP para este endpoint.
- **Tamaño máximo de upload:** Configurar el servidor para aceptar multipart hasta 11 MB (10 MB del archivo + overhead del form).

---

**Criterios de Aceptación:**

**Expectativas Claras:**
1. El endpoint acepta multipart/form-data con los cuatro campos definidos y devuelve 201 en el happy path.
2. Un archivo .docx o cualquier MIME type distinto de `application/pdf` es rechazado con 400.
3. Un archivo PDF > 10 MB es rechazado con 413.
4. Un candidato que aplica dos veces a la misma oferta en menos de 30 días recibe 409 con el mensaje definido.
5. El CV queda almacenado en el bucket con la key especificada tras una candidatura exitosa.
6. La fila en `applications` se crea con `status = 'received'` y `ai_score = NULL`.
7. El endpoint no está protegido por autenticación (accesible sin token).

**Pruebas de Validación:**
- Paso 1 (happy path): POST con nombre, email válido, PDF ≤ 10 MB a oferta publicada → respuesta 201, fila creada en BD, CV en storage.
- Paso 2 (edge case deduplicación): POST con el mismo email y job_posting_id dentro de 30 días → respuesta 409 con `DUPLICATE_APPLICATION`.
- Paso 3 (error formato): POST con archivo .docx → respuesta 400 con mensaje sobre PDF.
- Paso 4 (error tamaño): POST con PDF de 11 MB → respuesta 413.
- Paso 5 (oferta cerrada): POST a una oferta en estado `closed` → respuesta 404.
- Paso 6 (campos faltantes): POST sin `candidate_email` → respuesta 400 con campo y mensaje específico.

---

**Prioridad:** Crítica — Es el endpoint principal de US-004. Bloquea TICKET-003 (trigger async) y TICKET-005 (E2E tests). TICKET-004 puede desarrollarse en paralelo con mock.

---

**Estimación:** 5 puntos de historia — Validación de archivos, gestión de storage, lógica de deduplicación con ventana temporal y múltiples respuestas de error bien definidas. 1-2 días de desarrollo.

---

**Asignado a:** Backend — Endpoint API, lógica de negocio, gestión de archivos y acceso a base de datos.

---

**Etiquetas:** `feature` `backend` `api` `database` `sprint-1` `mvp`

---

**Comentarios y Notas:**
- 🤖 Se asume que el almacenamiento de archivos es S3-compatible (AWS S3, MinIO, GCS). El SDK de storage debe estar ya configurado en el proyecto.
- 🤖 La validación de MIME type se hace inspeccionando el header `Content-Type` del archivo en el multipart Y leyendo los primeros bytes (magic bytes `%PDF`) para evitar bypass por renombrado.
- ❓ ¿El job asíncrono de scoring (TICKET-003) se encola con una cola de mensajes (SQS, RabbitMQ, Redis/BullMQ) o con un worker background del mismo proceso? Confirmar arquitectura antes de implementar.
- ❓ ¿Qué ocurre si la subida al storage falla tras insertar en BD? Confirmar si se necesita transacción compensatoria o si se acepta inconsistencia temporal con cleanup job.
- ⚠️ Rate limiting: si el proyecto no tiene middleware de rate limit implementado, añadir esta tarea al ticket o crear un TICKET-000 previo.
- ⚠️ GDPR: el email del candidato y su CV son datos personales. Verificar con el equipo de producto si se necesita registro de consentimiento en este formulario.

---

**Referencias:**
- User Story: US-004 — Aplicar a una vacante sin crear cuenta
- Bloqueado por: TICKET-001 — Migración BD: tabla applications e índices de deduplicación
- Bloquea: TICKET-003 — Backend: Email de confirmación y trigger asíncrono de scoring IA
- Bloquea: TICKET-005 — Tests E2E: flujo completo de candidatura sin cuenta

---

**Historial de Cambios:**

| Fecha | Cambio | Autor |
|-------|--------|-------|
| 2026-04-03 | Ticket creado por agente a partir de US-004 | 🤖 ticket-generator |
| — | — | — |

---

### TICKET-003: [FEAT] Backend: Email de confirmación y trigger asíncrono de scoring IA

**Título:** `[FEAT] Backend: Email de confirmación y trigger asíncrono de scoring IA`

---

**Descripción:**

**Propósito:**
Implementa los dos efectos secundarios que deben ocurrir tras una candidatura exitosa: enviar el email de confirmación al candidato y disparar el job asíncrono que calculará el AI score en segundo plano. Ambas acciones deben completarse sin bloquear la respuesta al candidato. Pertenece a: US-004 — Aplicar a una vacante sin crear cuenta.

**Detalles Específicos:**
- **Email de confirmación:**
  - Destinatario: `candidate_email` de la candidatura recibida.
  - Asunto: `"Hemos recibido tu candidatura para [nombre de la oferta] en [nombre de la empresa]"`
  - Cuerpo: nombre del candidato, nombre de la oferta, nombre de la empresa, mensaje de confirmación, enlace de seguimiento/actualización de CV (formato: `{base_url}/apply/status?token={signed_jwt_token}`).
  - El `signed_jwt_token` debe codificar `application_id` + `candidate_email` con expiración de 30 días.
  - Proveedor de email: usar el servicio de email transaccional ya configurado en el proyecto (SendGrid, SES o equivalente). Si no existe, crear una abstracción `EmailService` con un adaptador mock para tests.
  - El envío se realiza de forma asíncrona (job en cola) para no bloquear la respuesta 201.
- **Trigger de scoring IA:**
  - Encolar un job `score_application` con payload: `{ application_id, job_posting_id, cv_file_path }`.
  - El job lo procesará el worker de scoring (implementado en US-005). En US-004 solo se encola; no se implementa la lógica de scoring.
  - Actualizar `applications.status` a `'scoring'` al encolar el job.
  - Si el encolado falla: registrar el error en logs pero NO fallar la respuesta 201 — la candidatura ya está guardada. El scoring puede reintentarse con un cron job de recuperación.
- **Orden de ejecución tras TICKET-002:**
  1. Responder 201 al cliente.
  2. Encolar job `send_confirmation_email`.
  3. Encolar job `score_application`.
  4. Los workers procesan los jobs de forma independiente.

---

**Criterios de Aceptación:**

**Expectativas Claras:**
1. Tras una candidatura exitosa, el candidato recibe un email de confirmación en menos de 60 segundos.
2. El email contiene el nombre del candidato, nombre de la oferta y un enlace de seguimiento válido firmado con JWT.
3. El job `score_application` queda encolado con el payload correcto tras cada candidatura exitosa.
4. El campo `applications.status` se actualiza a `'scoring'` cuando el job de scoring es encolado.
5. Si el servicio de email falla, la candidatura NO se revierte — se registra el error y se reintenta el envío (máximo 3 veces con backoff exponencial).
6. Si el encolado del job de scoring falla, la candidatura NO se revierte — se registra el error para reintento manual o por cron.

**Pruebas de Validación:**
- Paso 1 (happy path): Crear candidatura exitosa → verificar en el proveedor de email (mock o sandbox) que se recibió el mensaje con asunto y cuerpo correctos; verificar que el job `score_application` aparece en la cola.
- Paso 2 (edge case — email bounce): Simular fallo del proveedor de email en el primer intento → verificar que el job se reencola para reintento y que la candidatura permanece en BD con status `scoring`.
- Paso 3 (error — cola no disponible): Simular que el broker de mensajes no está disponible → verificar que la respuesta 201 ya fue enviada, la candidatura está en BD, y el error queda en logs.

---

**Prioridad:** Alta — Parte del flujo principal de US-004 (el candidato debe recibir confirmación). No bloquea el despliegue del formulario pero sí la experiencia completa.

---

**Estimación:** 3 puntos de historia — Template de email, integración con servicio de email, encolado de jobs. Sin lógica de negocio compleja.

---

**Asignado a:** Backend — Integración con servicio de email transaccional y sistema de colas.

---

**Etiquetas:** `feature` `backend` `integrations` `sprint-1` `mvp`

---

**Comentarios y Notas:**
- 🤖 Se asume que existe un sistema de colas (BullMQ/Redis, SQS o similar) ya configurado o que será configurado como prerequisito de infra del sprint.
- 🤖 El enlace de actualización de CV del email (token JWT) es el mecanismo que permite al candidato actualizar su candidatura sin crear cuenta, tal como indica el escenario 2 de US-004.
- ❓ ¿El diseño del template de email sigue un sistema de diseño existente o debe crearse desde cero? Confirmar con el equipo de producto.
- ❓ ¿Se requiere registro de todos los emails enviados en BD para auditoría? No se incluye por defecto.
- ⚠️ El job `score_application` depende de la implementación de US-005. En US-004, el worker puede ser un stub que solo lee el job y lo marca como completado — evitar que jobs pendientes llenen la cola indefinidamente durante el desarrollo.

---

**Referencias:**
- User Story: US-004 — Aplicar a una vacante sin crear cuenta
- Bloqueado por: TICKET-002 — Backend: POST /applications con validación y deduplicación
- Bloquea: TICKET-005 — Tests E2E: flujo completo de candidatura sin cuenta
- Relacionado con: US-005 — Ver el AI score (worker de scoring que consumirá el job encolado aquí)

---

**Historial de Cambios:**

| Fecha | Cambio | Autor |
|-------|--------|-------|
| 2026-04-03 | Ticket creado por agente a partir de US-004 | 🤖 ticket-generator |
| — | — | — |

---

### TICKET-004: [FEAT] Frontend: Formulario público de candidatura con upload de CV (mobile-first)

**Título:** `[FEAT] Frontend: Formulario público de candidatura con upload CV (mobile-first)`

---

**Descripción:**

**Propósito:**
Implementa la página pública de candidatura que los candidatos ven al acceder a la página de carreras de la empresa. Es la interfaz principal de entrada de candidatos al sistema y debe ser accesible sin autenticación, optimizada para móvil y completable en menos de 5 minutos. Pertenece a: US-004 — Aplicar a una vacante sin crear cuenta.

**Detalles Específicos:**
- **Ruta:** `/careers/[company_slug]/jobs/[job_posting_id]/apply`
- **Sin autenticación:** La página y el formulario son accesibles sin ningún token o sesión.
- **Campos del formulario:**
  - Nombre completo (input text, obligatorio, máx. 255 chars)
  - Email (input email, obligatorio, validación de formato en cliente)
  - CV (file input, obligatorio, solo PDF, máx. 10 MB — mostrar este límite en el label)
- **Validaciones en cliente (antes de enviar):**
  - Campos vacíos: mostrar mensaje de error inline bajo el campo.
  - Formato de email inválido: `"Introduce un email válido"`.
  - Tipo de archivo incorrecto (no PDF): `"Solo se aceptan CVs en formato PDF. Convierte tu archivo e inténtalo de nuevo"` — validar por extensión Y por MIME type si el browser lo expone.
  - Archivo > 10 MB: `"El CV no puede superar los 10 MB"`.
  - El botón "Enviar candidatura" debe estar **deshabilitado** mientras los campos obligatorios estén vacíos o haya errores de validación activos.
- **Estados de la UI:**
  - **Idle:** formulario vacío listo para completar.
  - **Loading:** botón muestra spinner, campos bloqueados para edición, texto "Enviando candidatura…"
  - **Success:** ocultar formulario, mostrar card de confirmación: "¡Candidatura enviada! Revisa tu email — te hemos enviado una confirmación a [email]."
  - **Error (duplicado - 409):** mostrar banner inline: "Ya tienes una candidatura activa para esta oferta. Si quieres actualizar tu CV, usa el enlace que te enviamos por email."
  - **Error (servidor - 500):** mostrar banner: "Ha ocurrido un error. Por favor, inténtalo de nuevo en unos minutos."
- **Requisitos de accesibilidad (WCAG 2.1 AA):**
  - Todos los campos tienen `label` asociado.
  - Errores de validación se anuncian vía `aria-live="polite"`.
  - Contraste de texto ≥ 4.5:1.
  - Navegación completa por teclado.
- **Diseño responsive:** El formulario debe ser usable en viewport de 375px de ancho (iPhone SE) sin scroll horizontal.
- **Integración con API:** Llamar a `POST /api/v1/applications` con `multipart/form-data`. No se puede proceder con esta integración hasta que TICKET-002 esté disponible, pero puede desarrollarse en paralelo con una API mock.
- **Información adicional visible en la página:** Mostrar el título de la oferta y el nombre de la empresa sobre el formulario (datos del `job_posting`).

---

**Criterios de Aceptación:**

**Expectativas Claras:**
1. El formulario es accesible en la ruta especificada sin necesidad de autenticación.
2. El botón "Enviar candidatura" está deshabilitado hasta que nombre, email y CV (PDF válido) estén completados.
3. Al adjuntar un archivo .docx, aparece el error de tipo de archivo antes de intentar el envío.
4. Al adjuntar un PDF > 10 MB, aparece el error de tamaño antes de intentar el envío.
5. Tras un envío exitoso, se muestra la pantalla de confirmación con el email del candidato.
6. En respuesta 409 del servidor, se muestra el banner de candidatura duplicada.
7. El formulario es completamente funcional en móvil (viewport 375px) con navegación por teclado.
8. Los campos tienen labels visibles y los errores se anuncian con `aria-live`.

**Pruebas de Validación:**
- Paso 1 (happy path): Abrir la página sin sesión, rellenar los tres campos con datos válidos, adjuntar PDF ≤ 10 MB, pulsar "Enviar candidatura" → aparece pantalla de confirmación con el email.
- Paso 2 (edge case — archivo no válido): Adjuntar un .docx → aparece el mensaje de error de formato sin enviar la petición al servidor.
- Paso 3 (error — duplicado): Simular respuesta 409 del servidor → aparece el banner con el mensaje de candidatura activa.
- Paso 4 (validación del botón): Con formulario parcialmente rellenado (sin CV) → el botón "Enviar candidatura" está deshabilitado.
- Paso 5 (accesibilidad): Navegar por el formulario solo con teclado (Tab/Shift+Tab/Enter) → todos los campos y el botón son accesibles y los errores se anuncian.

---

**Prioridad:** Alta — Es la interfaz directa con el candidato. Sin este formulario US-004 no tiene valor para el usuario final.

---

**Estimación:** 5 puntos de historia — Formulario con múltiples estados, validaciones en cliente, gestión de archivo, accesibilidad WCAG y diseño mobile-first. 1-2 días incluyendo tests de componente.

---

**Asignado a:** Frontend — Componente de UI, validaciones en cliente, integración con API y accesibilidad.

---

**Etiquetas:** `feature` `frontend` `ui-ux` `sprint-1` `mvp`

---

**Comentarios y Notas:**
- 🤖 TICKET-004 puede iniciarse en paralelo con TICKET-002 usando un servidor mock (MSW o similar) que simule las respuestas 201, 409 y 500 del endpoint.
- 🤖 Se asume que el design system o librería de componentes del proyecto ya tiene inputs, buttons y banners base. Si no existe, añadir 1 punto extra.
- ❓ ¿Existe una página de carreras (`/careers/[company_slug]`) ya implementada donde enlazar este formulario? Si no, ¿debe crearse en este ticket o en uno separado?
- ❓ ¿Se muestra el logo de la empresa en la página de candidatura? Confirmar con diseño.
- ⚠️ El límite de 10 MB debe validarse en cliente para buena UX, pero la validación definitiva ocurre en el servidor (TICKET-002). Ambas validaciones son necesarias.
- ⚠️ Accesibilidad: el file input nativo tiene estilos difíciles de personalizar en móvil. Si se usa un componente custom, verificar que sea accesible con screen readers (VoiceOver, TalkBack).

---

**Referencias:**
- User Story: US-004 — Aplicar a una vacante sin crear cuenta
- Bloqueado por: TICKET-001 — Migración BD (para integración real con API)
- Puede iniciarse en paralelo con: TICKET-002 — Backend: POST /applications (usando mock)
- Bloquea: TICKET-005 — Tests E2E: flujo completo de candidatura sin cuenta

---

**Historial de Cambios:**

| Fecha | Cambio | Autor |
|-------|--------|-------|
| 2026-04-03 | Ticket creado por agente a partir de US-004 | 🤖 ticket-generator |
| — | — | — |

---

### TICKET-005: [TEST] Tests E2E: flujo completo de candidatura sin cuenta

**Título:** `[TEST] Tests E2E: flujo completo de candidatura sin cuenta`

---

**Descripción:**

**Propósito:**
Automatiza los tres escenarios BDD definidos en US-004 como tests de extremo a extremo que validan el flujo completo desde el formulario público hasta la persistencia en base de datos y el envío del email de confirmación. Garantiza la no regresión del flujo de entrada de candidatos al sistema. Pertenece a: US-004 — Aplicar a una vacante sin crear cuenta.

**Detalles Específicos:**
- **Framework E2E:** Playwright (o el framework E2E del proyecto si ya existe).
- **Entorno:** Staging o entorno de test con base de datos limpia y servicio de email en sandbox.
- **Fixtures necesarios:**
  - Una empresa con slug de test.
  - Una oferta en estado `published` con `job_posting_id` conocido.
  - Una oferta en estado `closed` para el test negativo de oferta no activa.
  - Un PDF de test ≤ 10 MB (incluir en `tests/fixtures/`).
  - Un archivo .docx de test (incluir en `tests/fixtures/`).
  - Un PDF de test > 10 MB (incluir en `tests/fixtures/`).
- **Tests a implementar (mapeo BDD → test case):**
  - **TC-001 — Candidatura enviada correctamente (Escenario 1):** Navegar a la página de candidatura, rellenar nombre + email + PDF válido, pulsar "Enviar candidatura", verificar pantalla de confirmación, verificar fila en BD con `status = 'received'` o `'scoring'`, verificar email en sandbox.
  - **TC-002 — CV duplicado detectado (Escenario 2):** Crear una candidatura previa con el mismo email y job_posting_id en los últimos 30 días (via API directa o seed), intentar enviar una nueva candidatura → verificar banner "Ya tienes una candidatura activa…", verificar que no se creó duplicado en BD.
  - **TC-003 — Formato de archivo no válido (Escenario 3):** Adjuntar archivo .docx en el formulario → verificar que aparece el mensaje de error de formato, verificar que no se realizó ninguna petición al servidor (validación en cliente).
- **Tests adicionales de cobertura:**
  - **TC-004 — Archivo PDF > 10 MB:** Adjuntar PDF oversized → verificar error de tamaño en cliente.
  - **TC-005 — Campos obligatorios vacíos:** Intentar enviar con email vacío → botón deshabilitado o error de validación.
- **Cobertura de accesibilidad en E2E:** Incluir un test de axe-core sobre la página del formulario para verificar WCAG 2.1 AA (0 violaciones críticas).

---

**Criterios de Aceptación:**

**Expectativas Claras:**
1. Los tests TC-001, TC-002 y TC-003 (los 3 escenarios BDD) pasan en CI de forma estable (0 flakiness en 5 ejecuciones consecutivas).
2. TC-001 verifica la persistencia en BD y el envío de email, no solo la UI.
3. TC-002 verifica a nivel de BD que no se crearon registros duplicados.
4. TC-003 verifica que la validación ocurre en cliente (0 peticiones al servidor).
5. Los tests limpian sus datos de test tras cada ejecución (no dejan datos sucios en BD).
6. Los tests se ejecutan en menos de 3 minutos en total.

**Pruebas de Validación:**
- Paso 1 (happy path — TC-001): Ejecutar TC-001 en entorno staging → test pasa, candidatura en BD, email en sandbox.
- Paso 2 (edge case — TC-002): Ejecutar TC-002 con seed previo → test pasa, 0 filas duplicadas en BD.
- Paso 3 (error — TC-003): Ejecutar TC-003 → test pasa, 0 requests al servidor interceptados por Playwright.
- Paso 4 (CI): Ejecutar suite completa en pipeline → todos los tests pasan, tiempo total < 3 minutos.

---

**Prioridad:** Media — No bloquea el despliegue de US-004 pero es requisito para marcar la historia como "Done" con confianza. Puede completarse en paralelo con el final de TICKET-003.

---

**Estimación:** 3 puntos de historia — 5 test cases con fixtures y verificaciones de BD y email. Alcance bien definido por los escenarios BDD.

---

**Asignado a:** QA — Automatización E2E. Puede ser co-desarrollado por Frontend si el equipo de QA no tiene disponibilidad en el sprint.

---

**Etiquetas:** `test` `frontend` `backend` `sprint-1` `mvp`

---

**Comentarios y Notas:**
- 🤖 Se asume Playwright como framework E2E. Si el proyecto usa Cypress u otro, adaptar la implementación; el esfuerzo es equivalente.
- 🤖 Los fixtures de archivos (PDF válido, PDF grande, .docx) deben incluirse en el repositorio en `tests/fixtures/us-004/`. No usar archivos reales con datos personales.
- ❓ ¿El entorno de staging tiene un servicio de email sandbox (Mailtrap, SendGrid sandbox) configurado? Necesario para TC-001.
- ❓ ¿Existe una API de seed/teardown de datos de test? Si no, los tests deben crear y limpiar sus fixtures directamente vía BD o API interna.
- ⚠️ TC-002 (deduplicación) requiere un estado previo en BD. Usar `beforeEach` para crear la candidatura seed y `afterEach` para limpiarla. Evitar dependencia entre tests.
- ⚠️ Los tests E2E de upload de archivos pueden ser frágiles en CI si el entorno tiene restricciones de tamaño de archivo. Verificar la configuración del servidor en staging.

---

**Referencias:**
- User Story: US-004 — Aplicar a una vacante sin crear cuenta
- Bloqueado por: TICKET-002 — Backend: POST /applications con validación y deduplicación
- Bloqueado por: TICKET-003 — Backend: Email de confirmación y trigger asíncrono de scoring IA
- Bloqueado por: TICKET-004 — Frontend: Formulario público de candidatura (mobile-first)

---

**Historial de Cambios:**

| Fecha | Cambio | Autor |
|-------|--------|-------|
| 2026-04-03 | Ticket creado por agente a partir de US-004 | 🤖 ticket-generator |
| — | — | — |

---

## Summary Table

| Ticket | Tipo | Título (resumen) | Prioridad | Puntos | Equipo | Sprint |
|--------|------|-----------------|-----------|--------|--------|--------|
| TICKET-001 | task | Migración BD: tabla applications e índices | Crítica | 2 | Backend | sprint-1 |
| TICKET-002 | feature | Backend: POST /applications (validación + dedup) | Crítica | 5 | Backend | sprint-1 |
| TICKET-003 | feature | Backend: Email confirmación + trigger scoring IA | Alta | 3 | Backend | sprint-1 |
| TICKET-004 | feature | Frontend: Formulario público candidatura (mobile) | Alta | 5 | Frontend | sprint-1 |
| TICKET-005 | test | Tests E2E: flujo completo candidatura sin cuenta | Media | 3 | QA | sprint-1 |
| **TOTAL** | | | | **18** | | |

### Distribución por equipo

| Equipo | Tickets | Puntos |
|--------|---------|--------|
| Backend | 3 (T-001, T-002, T-003) | 10 |
| Frontend | 1 (T-004) | 5 |
| QA | 1 (T-005) | 3 |
| **Total** | **5** | **18** |

---

*Generado por `ticket-generator` · LTI Leading Talent Intelligence · 2026-04-03*
