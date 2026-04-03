# LTI — Leading Talent Intelligence
### Applicant Tracking System · Documento de Producto

---

## 1. Descripción del Software, Valor Añadido y Ventajas Competitivas

**LTI (Leading Talent Intelligence)** es un sistema ATS de nueva generación diseñado para transformar la gestión del talento en empresas medianas y grandes. Centraliza todo el ciclo de selección —desde la publicación de una oferta hasta la firma del contrato— en una única plataforma colaborativa, potenciada por Inteligencia Artificial en cada etapa del proceso.

### Propuesta de valor

> *"LTI convierte la selección de personal de un proceso reactivo y manual en uno sistemático, medible y escalable, reduciendo el time-to-hire un 40% y permitiendo a los equipos de RRHH centrarse en las personas, no en la administración."*

### Ventajas competitivas

| Diferenciador | Descripción |
|---|---|
| **IA como copiloto end-to-end** | No solo en la criba. IA en generación de JDs, scoring, detección de sesgos, resúmenes de candidatos, sugerencia de preguntas y predicción de aceptación de oferta. |
| **Colaboración en tiempo real** | Hiring managers y entrevistadores participan desde el móvil sin formación técnica. Feedback estructurado en menos de 3 minutos. |
| **Multi-tenant con aislamiento real** | Row-Level Security en PostgreSQL. Cada empresa opera en un entorno completamente aislado sin coste de infraestructura dedicada. |
| **GDPR by design** | Consentimiento, retención y derecho al olvido modelados como entidades de primera clase, no como funcionalidades añadidas. |
| **Pipeline de analítica nativo** | Data Warehouse propio (ClickHouse/BigQuery) con KPIs en tiempo real. Sin depender de exportaciones manuales ni herramientas externas. |
| **Ecosistema de integraciones** | Publicación en LinkedIn, Indeed e Infojobs con un clic. Sincronización con Google Calendar y Outlook. Conectores para los principales HRIS del mercado. |

---

## 2. Funciones Principales

### 🗂 Gestión de Ofertas
Creación asistida por IA de job descriptions con detector de lenguaje sesgado integrado. Publicación simultánea en múltiples portales con un solo clic. Página de carreras personalizable con dominio propio. Versionado de ofertas y plantillas reutilizables.

### 📥 Recepción y Centralización de Candidaturas
Todas las candidaturas —de cualquier canal— llegan a un único repositorio. El parsing automático extrae y estructura los datos del CV en segundos. El sistema detecta duplicados y fusiona perfiles en lugar de fragmentarlos.

### 🔄 Pipeline Kanban Configurable
Vista central de trabajo del reclutador. Etapas personalizables por proceso. Arrastrar y soltar candidatos con registro inmutable de cada movimiento. Filtros avanzados y vista de lista alternativa.

### 🤝 Colaboración en Tiempo Real
Hiring managers y entrevistadores se incorporan al proceso con una invitación. Ven solo los candidatos que les competen. Dejan feedback mediante scorecards estructurados desde cualquier dispositivo. El reclutador ve todas las evaluaciones en un panel unificado sin hacer seguimiento manual.

### 🤖 Asistencia de IA
- **Scoring automático** de candidatos (0–100) con explicabilidad de criterios
- **Resúmenes ejecutivos** del candidato para preparar entrevistas
- **Sugerencia de preguntas** personalizadas por perfil y puesto
- **Detección de sesgos** en el lenguaje de las ofertas
- **Redacción asistida** de emails y job descriptions
- **Predicción de aceptación** de oferta (offer acceptance likelihood)

### 📧 Comunicaciones Automatizadas
Emails automáticos al mover candidatos entre etapas. Plantillas con variables dinámicas. Agendado de entrevistas con sincronización de calendarios. Enlace de autoagendado para el candidato.

### 🗃 Talent Pool
Base de datos histórica de todos los candidatos, con búsqueda semántica sobre embeddings. Etiquetado y segmentación para campañas de reactivación. Función de reactivar candidato para nuevas aperturas relevantes.

### 📊 Analítica y Reportes
Dashboard ejecutivo con KPIs en tiempo real: time-to-hire, cost-per-hire, tasa de conversión por etapa, fuente de candidatos. Reportes exportables a PDF y Excel. Alertas automáticas si un proceso supera el time-to-hire objetivo.

### 🔐 Seguridad y Compliance
RBAC granular por rol y proceso. SSO con SAML 2.0 y OAuth 2.0. MFA para administradores. GDPR compliance nativo con registro de consentimientos, retención configurable y derecho al olvido automatizable. Audit log inmutable de todas las acciones.

---

## 3. Lean Canvas

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                          LTI — LEAN CANVAS                                          │
├──────────────────┬──────────────────┬───────────────────┬──────────────┬────────────┤
│  PROBLEMA        │  SOLUCIÓN        │ PROPUESTA DE      │  VENTAJA     │ SEGMENTOS  │
│                  │                  │ VALOR ÚNICA       │  ESPECIAL    │            │
│ 1. Procesos de   │ 1. Pipeline      │                   │              │ Empresas   │
│ selección        │ Kanban + IA      │ "El único ATS     │ IA           │ medianas   │
│ dispersos en     │                  │ donde reclutador, │ end-to-end   │ 200-2000   │
│ email y Excel    │ 2. Colaboración  │ hiring manager y  │ con          │ empleados  │
│                  │ en tiempo real   │ candidato viven   │ explicabi-   │            │
│ 2. Hiring        │ desde móvil      │ el proceso en     │ lidad        │ HR Depts.  │
│ managers         │                  │ tiempo real"      │              │ de 2-50    │
│ desconectados    │ 3. IA copiloto   │                   │ RBAC         │ personas   │
│ del proceso      │ en cada etapa    │                   │ multi-tenant │            │
│                  │                  │                   │ con RLS      │ Sectores:  │
│ 3. Sin datos     │ 4. Dashboard     │                   │              │ Tech, Fin, │
│ para medir ni    │ ejecutivo        │                   │ GDPR         │ Retail,    │
│ mejorar          │ nativo           │                   │ by design    │ Salud      │
├──────────────────┴──────────────────┤                   ├──────────────┴────────────┤
│  MÉTRICAS CLAVE                     │                   │  CANALES                  │
│                                     │                   │                           │
│ • Time-to-hire (objetivo: ≤25 días) │                   │ • Inbound: SEO + Content  │
│ • DAU/MAU ratio (objetivo: ≥40%)    │                   │ • Outbound: SDR a HR Dirs │
│ • Churn rate anual (objetivo: <10%) │                   │ • Partners: consultoras   │
│ • NPS producto (objetivo: ≥45)      │                   │   RRHH y portales empleo  │
│ • NRR (objetivo: ≥110%)             │                   │ • Comunidades HR (eventos │
│ • Adopción HM activos (objetivo:    │                   │   webinars, LinkedIn)     │
│   ≥80% de invitados)                │                   │ • Free trial 14 días      │
├─────────────────────────────────────┴───────────────────┴───────────────────────────┤
│  ESTRUCTURA DE COSTES                        │  FUENTES DE INGRESOS                 │
│                                              │                                      │
│ • Infraestructura cloud (AWS/GCP UE)         │ • SaaS mensual/anual por empresa     │
│ • Equipo de ingeniería (mayor coste)         │   (tiers: Starter / Growth / Scale)  │
│ • Coste por token LLM (variable con uso)     │ • Precio por número de usuarios      │
│ • Integraciones con portales de empleo       │   activos (reclutadores + HMs)       │
│ • Ventas, CS y soporte                       │ • Add-ons: módulos IA avanzada,      │
│ • Legal y compliance GDPR                   │   onboarding, assessments            │
│                                              │ • Setup fee para enterprise          │
└──────────────────────────────────────────────┴──────────────────────────────────────┘
```

---

## 4. Casos de Uso Principales

### CU-1: Publicar una Oferta de Empleo con Asistencia IA

**Actores:** Reclutador, Sistema IA, Portales externos (LinkedIn, Indeed, Infojobs)

**Descripción:** El reclutador crea una nueva posición, recibe asistencia de IA para redactar el job description, revisa posibles sesgos de lenguaje y publica la oferta simultáneamente en múltiples portales con un solo clic.

**Flujo principal:**
1. El reclutador accede al módulo de ofertas y pulsa "Nueva oferta"
2. Introduce datos básicos: título, departamento, modalidad, rango salarial
3. El sistema IA genera un borrador completo del job description (< 30 segundos)
4. El detector de sesgos subraya términos potencialmente excluyentes y sugiere alternativas
5. El reclutador revisa, edita y aprueba el texto final
6. Selecciona los portales de destino y pulsa "Publicar"
7. El sistema distribuye la oferta simultáneamente y confirma el estado por canal
8. La oferta aparece activa en la página de carreras pública de la empresa

```mermaid
sequenceDiagram
    actor R as Reclutador
    participant JS as Job Service
    participant AI as AI Orchestrator
    participant CS as Careers Page
    participant LP as LinkedIn API
    participant IN as Indeed API

    R->>JS: Crear oferta (título, depto, modalidad, salario)
    JS->>AI: Generar Job Description
    AI-->>JS: Borrador JD + alertas de sesgo
    JS-->>R: Muestra borrador con sugerencias
    R->>JS: Aprueba y edita JD final
    R->>JS: Selecciona portales y publica
    JS->>CS: Publicar en página de carreras
    CS-->>R: Confirmación online
    JS->>LP: POST /jobs (LinkedIn API)
    LP-->>JS: job_id + url publicada
    JS->>IN: POST /jobs (Indeed Publisher API)
    IN-->>JS: job_id + url publicada
    JS-->>R: Resumen de publicaciones por canal
```

---

### CU-2: Gestionar Candidatura en el Pipeline y Colaborar con el Hiring Manager

**Actores:** Reclutador, Hiring Manager, Candidato (pasivo), Sistema IA

**Descripción:** Una candidatura entra en el sistema, es puntuada por IA, avanza por las etapas del pipeline y el hiring manager proporciona feedback estructurado desde su móvil sin necesidad de entrar al sistema manualmente.

**Flujo principal:**
1. La candidatura entra por web, portal externo o importación manual
2. El sistema parsea el CV y calcula el AI score (0-100) automáticamente
3. El reclutador revisa el pipeline, ve el score y mueve al candidato a "Entrevista HR"
4. El sistema envía automáticamente el email de citación al candidato
5. Tras la entrevista HR, el reclutador mueve el candidato a "Entrevista con Manager"
6. El sistema notifica al Hiring Manager con un enlace de acceso directo
7. El HM revisa el perfil resumido y completa el scorecard en < 3 minutos
8. El reclutador ve el feedback del HM en tiempo real y toma la decisión de avance

```mermaid
sequenceDiagram
    actor C as Candidato
    actor R as Reclutador
    actor HM as Hiring Manager
    participant AS as Application Service
    participant AI as AI Orchestrator
    participant NS as Notification Service
    participant EV as Evaluation Service

    C->>AS: Envía candidatura (CV + formulario)
    AS->>AI: Parsear CV + calcular AI score
    AI-->>AS: score=82, resumen ejecutivo
    AS-->>R: Candidatura visible en pipeline con score

    R->>AS: Mueve a "Entrevista HR"
    AS->>NS: Trigger email citacion candidato
    NS-->>C: Email con fecha y enlace

    R->>AS: Mueve a "Entrevista con Manager"
    AS->>NS: Notificar Hiring Manager
    NS-->>HM: Push notification + enlace directo

    HM->>EV: Abre perfil resumido del candidato
    EV-->>HM: Muestra resumen IA + scorecard
    HM->>EV: Completa scorecard (5 preguntas)
    EV-->>R: Feedback HM disponible en tiempo real

    R->>AS: Mueve candidato a "Oferta"
    AS->>NS: Trigger email oferta al candidato
    NS-->>C: Email con detalles de la oferta
```

---

### CU-3: Buscar Talento en el Pool Histórico para una Nueva Apertura

**Actores:** Reclutador, Sistema (búsqueda semántica + IA)

**Descripción:** Ante una nueva apertura, el reclutador consulta el talent pool histórico antes de publicar externamente, recuperando candidatos descartados en procesos anteriores que ahora encajan perfectamente.

**Flujo principal:**
1. El reclutador abre el Talent Pool desde una nueva oferta
2. Introduce términos de búsqueda en lenguaje natural
3. El sistema ejecuta búsqueda semántica sobre embeddings del histórico de CVs
4. Devuelve candidatos rankeados por relevancia con su AI score relativo al nuevo rol
5. El reclutador revisa perfiles, notas del proceso anterior y evaluaciones históricas
6. Selecciona candidatos y los reactiva directamente en el pipeline de la nueva oferta
7. El sistema envía email de reactivación personalizado con asistencia IA

```mermaid
sequenceDiagram
    actor R as Reclutador
    participant CS as Candidate Service
    participant ES as Elasticsearch
    participant AI as AI Orchestrator
    participant AS as Application Service
    participant NS as Notification Service
    actor C as Candidato (reactivado)

    R->>CS: Busca en Talent Pool ("senior backend python fintech")
    CS->>AI: Generar embedding de la query
    AI-->>CS: vector[1536]
    CS->>ES: KNN search sobre embeddings historicos
    ES-->>CS: Top 10 candidatos por similitud semantica
    CS->>AI: Re-score candidatos vs nueva oferta
    AI-->>CS: Candidatos rankeados con score actualizado
    CS-->>R: Lista de candidatos con perfil + score + historial

    R->>CS: Selecciona 3 candidatos para reactivar
    CS->>AS: Crear applications en nueva oferta (etapa: Talent Pool)
    AS->>NS: Trigger email reactivacion personalizado
    AI-->>NS: Borrador email contextualizado por perfil
    NS-->>C: Email personalizado de reactivacion
    AS-->>R: Candidatos activos en pipeline de nueva oferta
```

---

## 5. Modelo de Datos

El modelo cubre 21 entidades organizadas en 8 dominios funcionales.

```mermaid
erDiagram

    COMPANY {
        uuid   id              PK
        string name
        string slug
        string logo_url
        string careers_page_url
        string timezone
        string language
        string plan
        bool   is_active
        timestamp created_at
    }

    USER {
        uuid   id              PK
        uuid   company_id      FK
        string email
        string full_name
        string password_hash
        string avatar_url
        bool   is_active
        bool   mfa_enabled
        timestamp last_login_at
        timestamp created_at
    }

    ROLE {
        uuid   id              PK
        uuid   company_id      FK
        string name
        json   permissions
    }

    USER_ROLE {
        uuid   id              PK
        uuid   user_id         FK
        uuid   role_id         FK
    }

    JOB_POSTING {
        uuid   id                   PK
        uuid   company_id           FK
        uuid   created_by           FK
        uuid   pipeline_template_id FK
        string title
        string department
        string location
        string modality
        string employment_type
        string salary_range
        text   description
        text   requirements
        string status
        timestamp published_at
        timestamp closed_at
        timestamp created_at
    }

    JOB_CHANNEL {
        uuid   id              PK
        uuid   job_posting_id  FK
        string portal_name
        string external_id
        string url
        string status
        timestamp published_at
        timestamp expires_at
    }

    PIPELINE_TEMPLATE {
        uuid   id              PK
        uuid   company_id      FK
        string name
        bool   is_default
        timestamp created_at
    }

    PIPELINE_STAGE {
        uuid   id                   PK
        uuid   pipeline_template_id FK
        uuid   email_template_id    FK
        string name
        int    position
        string stage_type
        string color
        bool   auto_send_email
    }

    CANDIDATE {
        uuid   id              PK
        uuid   company_id      FK
        string email
        string full_name
        string phone
        string linkedin_url
        string location
        string source
        text   ai_summary
        bool   is_duplicate
        timestamp created_at
    }

    CV {
        uuid   id              PK
        uuid   candidate_id    FK
        string file_url
        text   raw_text
        json   parsed_data
        timestamp parsed_at
    }

    CONSENT {
        uuid   id              PK
        uuid   candidate_id    FK
        uuid   company_id      FK
        string type
        bool   granted
        string ip_address
        string legal_basis
        timestamp granted_at
        timestamp expires_at
        timestamp revoked_at
    }

    APPLICATION {
        uuid   id                    PK
        uuid   candidate_id          FK
        uuid   job_posting_id        FK
        uuid   current_stage_id      FK
        uuid   assigned_recruiter_id FK
        int    ai_score
        json   ai_score_detail
        string status
        string source
        string discard_reason
        timestamp applied_at
        timestamp updated_at
    }

    APPLICATION_STAGE_LOG {
        uuid   id              PK
        uuid   application_id  FK
        uuid   from_stage_id   FK
        uuid   to_stage_id     FK
        uuid   moved_by        FK
        string trigger
        timestamp moved_at
    }

    INTERVIEW {
        uuid   id                  PK
        uuid   application_id      FK
        uuid   organizer_id        FK
        string title
        string interview_type
        timestamp scheduled_at
        int    duration_minutes
        string location_or_url
        string status
        string calendar_event_id
        string calendar_provider
    }

    INTERVIEW_PARTICIPANT {
        uuid   id              PK
        uuid   interview_id    FK
        uuid   user_id         FK
        string participant_role
        string status
    }

    SCORECARD_TEMPLATE {
        uuid   id              PK
        uuid   company_id      FK
        uuid   job_posting_id  FK
        string name
        timestamp created_at
    }

    SCORECARD_QUESTION {
        uuid   id                    PK
        uuid   scorecard_template_id FK
        string question_text
        string question_type
        int    weight
        int    position
    }

    EVALUATION {
        uuid   id                    PK
        uuid   application_id        FK
        uuid   scorecard_template_id FK
        uuid   evaluator_id          FK
        uuid   interview_id          FK
        int    overall_score
        string recommendation
        text   summary
        timestamp submitted_at
    }

    EVALUATION_ANSWER {
        uuid   id                    PK
        uuid   evaluation_id         FK
        uuid   scorecard_question_id FK
        int    score
        text   comment
    }

    NOTE {
        uuid   id              PK
        uuid   application_id  FK
        uuid   author_id       FK
        text   content
        bool   is_pinned
        timestamp created_at
    }

    EMAIL_TEMPLATE {
        uuid   id              PK
        uuid   company_id      FK
        string name
        string subject
        text   body_html
        json   variables
        string trigger_event
        timestamp created_at
    }

    EMAIL_LOG {
        uuid   id              PK
        uuid   application_id  FK
        uuid   candidate_id    FK
        uuid   template_id     FK
        uuid   sent_by         FK
        string to_email
        string subject
        string status
        timestamp sent_at
    }

    TALENT_POOL_TAG {
        uuid   id              PK
        uuid   company_id      FK
        string name
        string color
        text   description
    }

    CANDIDATE_TAG {
        uuid   id              PK
        uuid   candidate_id    FK
        uuid   tag_id          FK
        uuid   assigned_by     FK
        timestamp assigned_at
    }

    AUDIT_LOG {
        uuid   id              PK
        uuid   company_id      FK
        uuid   user_id         FK
        string entity_type
        uuid   entity_id
        string action
        json   changes
        string ip_address
        timestamp created_at
    }

    COMPANY             ||--|{  USER                  : "tiene"
    COMPANY             ||--|{  ROLE                  : "define"
    COMPANY             ||--|{  JOB_POSTING           : "publica"
    COMPANY             ||--|{  PIPELINE_TEMPLATE     : "configura"
    COMPANY             ||--|{  CANDIDATE             : "almacena"
    COMPANY             ||--|{  EMAIL_TEMPLATE        : "gestiona"
    COMPANY             ||--|{  TALENT_POOL_TAG       : "crea"
    COMPANY             ||--|{  AUDIT_LOG             : "registra"
    USER                ||--|{  USER_ROLE             : "tiene"
    ROLE                ||--|{  USER_ROLE             : "asignado a"
    JOB_POSTING         ||--o{  JOB_CHANNEL           : "publicada en"
    JOB_POSTING         }o--||  PIPELINE_TEMPLATE     : "usa"
    JOB_POSTING         ||--o{  SCORECARD_TEMPLATE    : "asocia"
    USER                ||--o{  JOB_POSTING           : "crea"
    PIPELINE_TEMPLATE   ||--|{  PIPELINE_STAGE        : "contiene"
    PIPELINE_STAGE      }o--o|  EMAIL_TEMPLATE        : "dispara"
    CANDIDATE           ||--|{  APPLICATION           : "genera"
    CANDIDATE           ||--o{  CV                    : "tiene"
    CANDIDATE           ||--|{  CONSENT               : "otorga"
    CANDIDATE           ||--o{  CANDIDATE_TAG         : "etiquetado con"
    APPLICATION         }o--||  JOB_POSTING           : "pertenece a"
    APPLICATION         }o--||  PIPELINE_STAGE        : "esta en"
    APPLICATION         ||--|{  APPLICATION_STAGE_LOG : "historial"
    APPLICATION         ||--o{  INTERVIEW             : "tiene"
    APPLICATION         ||--o{  EVALUATION            : "recibe"
    APPLICATION         ||--o{  NOTE                  : "acumula"
    APPLICATION         ||--o{  EMAIL_LOG             : "genera"
    USER                ||--o{  APPLICATION           : "gestiona"
    APPLICATION_STAGE_LOG }o--|| PIPELINE_STAGE       : "desde/hacia"
    INTERVIEW           ||--o{  INTERVIEW_PARTICIPANT  : "incluye"
    INTERVIEW           ||--o{  EVALUATION            : "origina"
    USER                ||--o{  INTERVIEW             : "organiza"
    SCORECARD_TEMPLATE  ||--|{  SCORECARD_QUESTION    : "define"
    SCORECARD_TEMPLATE  ||--o{  EVALUATION            : "usada en"
    EVALUATION          ||--|{  EVALUATION_ANSWER     : "contiene"
    EVALUATION_ANSWER   }o--||  SCORECARD_QUESTION    : "responde"
    USER                ||--o{  EVALUATION            : "realiza"
    USER                ||--o{  NOTE                  : "escribe"
    EMAIL_TEMPLATE      ||--o{  EMAIL_LOG             : "origina"
    TALENT_POOL_TAG     ||--o{  CANDIDATE_TAG         : "agrupa"
```

---

## 6. Diseño del Sistema a Alto Nivel

### Descripción

LTI sigue una **arquitectura de microservicios con comunicación híbrida**: síncrona vía API REST para operaciones de lectura/escritura directa, y asíncrona vía bus de eventos para procesos derivados (notificaciones, analytics, actualizaciones IA). Cada servicio es independiente, desplegable de forma autónoma y propietario de sus datos.

El sistema se organiza en **7 capas**:

**Capa 0 — Clientes:** Web App (React/Next.js) para usuarios internos, Mobile App (iOS/Android) enfocada en hiring managers, Careers Page en SSG para SEO y rendimiento, y un endpoint de API para integraciones externas.

**Capa 1 — Edge:** CDN para activos estáticos, WAF para protección contra DDoS y rate limiting, y un API Gateway que centraliza routing, validación de tokens y throttling.

**Capa 2 — Autenticación:** Auth Service independiente que emite JWT y gestiona SSO/MFA. El RBAC Engine es un servicio separado que evalúa permisos por rol, proceso y tenant en cada request.

**Capa 3 — Servicios de negocio:** 11 microservicios agrupados en 5 dominios funcionales (Core, Colaboración, Comunicaciones, Inteligencia, Administración). Cada servicio es propietario de su esquema en PostgreSQL gracias a Row-Level Security multi-tenant.

**Capa 4 — Bus de eventos:** Kafka/RabbitMQ como columna vertebral asíncrona. Cuando ocurre un evento de negocio (candidato movido, entrevista creada), los servicios suscritos reaccionan de forma independiente sin acoplamiento directo.

**Capa 5 — Almacenamiento:** 5 motores especializados: PostgreSQL (transaccional), Elasticsearch (búsqueda semántica), Redis (sesiones y caché IA), Object Storage (CVs/adjuntos) y Data Warehouse (analítica histórica).

**Capa 6 — Integraciones:** Adaptadores hacia portales de empleo, calendarios, proveedores LLM, sistemas de comunicación y ecosistema HR. Cada adaptador encapsula los detalles del proveedor externo.

### Diagrama de Arquitectura

```mermaid
graph TB

    subgraph CLIENTS ["Clientes"]
        direction LR
        WEB["Web App\nReact / Next.js"]
        MOB["Mobile App\niOS / Android"]
        EXT["Careers Page\nPortal publico\nNext.js SSG"]
        API_EXT["API Externa\n3rd party / webhooks"]
    end

    subgraph EDGE ["Edge y Seguridad"]
        direction LR
        CDN["CDN\nCloudFront / Fastly"]
        WAF["WAF\nDDoS · Rate Limit"]
        GW["API Gateway\nRouting · Auth · Throttle"]
    end

    subgraph AUTH_LAYER ["Autenticacion y Autorizacion"]
        direction LR
        AUTH_SVC["Auth Service\nJWT · OAuth 2.0\nSAML · MFA"]
        RBAC["RBAC Engine\nPermisos por rol\ny tenant"]
    end

    subgraph SERVICES ["Servicios de Negocio"]
        direction TB

        subgraph CORE ["Dominio Core"]
            JOB_SVC["Job Service\nOfertas · Pipeline\nPublicacion multicanal"]
            APP_SVC["Application Service\nCandidaturas · Etapas\nScoring · Historial"]
            CAND_SVC["Candidate Service\nPerfiles · CV\nTalent Pool · Tags"]
        end

        subgraph COLLAB ["Dominio Colaboracion"]
            INTERVIEW_SVC["Interview Service\nEntrevistas · Agenda\nCalendario sync"]
            EVAL_SVC["Evaluation Service\nScorecards · Notas\nFeedback"]
        end

        subgraph COMMS ["Dominio Comunicaciones"]
            NOTIF_SVC["Notification Service\nEmail · Push\nIn-app · Webhooks"]
            TEMPLATE_SVC["Template Service\nPlantillas de email\nVariables dinamicas"]
        end

        subgraph INTEL ["Dominio Inteligencia"]
            AI_SVC["AI Orchestrator\nGeneracion JD · Scoring\nResumenes · Bias detect"]
            ANALYTICS_SVC["Analytics Service\nKPIs · Reportes\nDashboard ejecutivo"]
        end

        subgraph ADMIN ["Dominio Administracion"]
            TENANT_SVC["Tenant Service\nEmpresas · Planes\nOnboarding"]
            GDPR_SVC["GDPR Service\nConsentimiento · Retencion\nDerecho al olvido"]
            AUDIT_SVC["Audit Service\nLog inmutable\nTrazabilidad"]
        end
    end

    subgraph EVENTS ["Bus de Eventos"]
        direction LR
        BROKER["Message Broker\nKafka / RabbitMQ"]
        SCHEDULER["Job Scheduler\nCron · Delayed jobs\nBullMQ / Temporal"]
    end

    subgraph STORAGE ["Capa de Datos"]
        direction LR
        PG[("PostgreSQL\nmulti-tenant RLS")]
        ES[("Elasticsearch\nTalent Pool semantico")]
        REDIS[("Redis\nSesiones · Cache IA")]
        S3[("Object Storage\nCVs · Adjuntos")]
        DW[("Data Warehouse\nKPIs historicos")]
    end

    subgraph EXTERNAL ["Integraciones Externas"]
        direction LR
        PORTALS["Portales\nLinkedIn · Indeed\nInfojobs"]
        CALS["Calendarios\nGoogle · Outlook"]
        AI_P["IA\nOpenAI · Anthropic"]
        COMMS_E["Comms\nSendGrid · FCM"]
        HRS["HR Systems\nHRIS · DocuSign"]
    end

    subgraph OBS ["Observabilidad"]
        direction LR
        LOGS["Logs\nDatadog / ELK"]
        METRICS["Metricas\nPrometheus"]
        TRACES["Trazas\nOpenTelemetry"]
        ALERTS["Alertas\nPagerDuty"]
    end

    WEB --> WAF
    MOB --> WAF
    API_EXT --> WAF
    EXT --> CDN
    CDN --> WAF
    WAF --> GW
    GW --> AUTH_SVC
    AUTH_SVC --> RBAC
    RBAC --> JOB_SVC
    RBAC --> APP_SVC
    RBAC --> CAND_SVC
    RBAC --> INTERVIEW_SVC
    RBAC --> EVAL_SVC
    RBAC --> NOTIF_SVC
    RBAC --> AI_SVC
    RBAC --> ANALYTICS_SVC
    RBAC --> TENANT_SVC
    RBAC --> GDPR_SVC
    RBAC --> AUDIT_SVC
    JOB_SVC --> BROKER
    APP_SVC --> BROKER
    CAND_SVC --> BROKER
    INTERVIEW_SVC --> BROKER
    EVAL_SVC --> BROKER
    GDPR_SVC --> BROKER
    BROKER --> NOTIF_SVC
    BROKER --> AI_SVC
    BROKER --> ANALYTICS_SVC
    BROKER --> SCHEDULER
    JOB_SVC --> PG
    APP_SVC --> PG
    CAND_SVC --> PG
    INTERVIEW_SVC --> PG
    EVAL_SVC --> PG
    TENANT_SVC --> PG
    GDPR_SVC --> PG
    AUDIT_SVC --> PG
    CAND_SVC --> ES
    AI_SVC --> REDIS
    AUTH_SVC --> REDIS
    CAND_SVC --> S3
    JOB_SVC --> S3
    ANALYTICS_SVC --> DW
    BROKER --> DW
    JOB_SVC --> PORTALS
    INTERVIEW_SVC --> CALS
    AI_SVC --> AI_P
    NOTIF_SVC --> COMMS_E
    TENANT_SVC --> HRS
    SERVICES --> LOGS
    SERVICES --> METRICS
    SERVICES --> TRACES
    METRICS --> ALERTS

    classDef client     fill:#E3F2FD,stroke:#1565C0,stroke-width:1.5px,color:#0D47A1
    classDef edge       fill:#E8EAF6,stroke:#283593,stroke-width:1.5px,color:#1A237E
    classDef auth       fill:#FCE4EC,stroke:#880E4F,stroke-width:1.5px,color:#880E4F
    classDef svc_core   fill:#E8F5E9,stroke:#1B5E20,stroke-width:1.5px,color:#1B5E20
    classDef svc_collab fill:#F3E5F5,stroke:#4A148C,stroke-width:1.5px,color:#4A148C
    classDef svc_comms  fill:#FFF3E0,stroke:#E65100,stroke-width:1.5px,color:#E65100
    classDef svc_intel  fill:#E0F7FA,stroke:#006064,stroke-width:1.5px,color:#006064
    classDef svc_admin  fill:#FBE9E7,stroke:#BF360C,stroke-width:1.5px,color:#BF360C
    classDef broker     fill:#F9FBE7,stroke:#827717,stroke-width:2px,color:#827717
    classDef db         fill:#ECEFF1,stroke:#37474F,stroke-width:1.5px,color:#263238
    classDef external   fill:#FAFAFA,stroke:#616161,stroke-width:1px,color:#424242
    classDef obs        fill:#FFFDE7,stroke:#F57F17,stroke-width:1px,color:#F57F17

    class WEB client
    class MOB client
    class EXT client
    class API_EXT client
    class CDN edge
    class WAF edge
    class GW edge
    class AUTH_SVC auth
    class RBAC auth
    class JOB_SVC svc_core
    class APP_SVC svc_core
    class CAND_SVC svc_core
    class INTERVIEW_SVC svc_collab
    class EVAL_SVC svc_collab
    class NOTIF_SVC svc_comms
    class TEMPLATE_SVC svc_comms
    class AI_SVC svc_intel
    class ANALYTICS_SVC svc_intel
    class TENANT_SVC svc_admin
    class GDPR_SVC svc_admin
    class AUDIT_SVC svc_admin
    class BROKER broker
    class SCHEDULER broker
    class PG db
    class ES db
    class REDIS db
    class S3 db
    class DW db
    class PORTALS external
    class CALS external
    class AI_P external
    class COMMS_E external
    class HRS external
    class LOGS obs
    class METRICS obs
    class TRACES obs
    class ALERTS obs
```

---

## 7. Diagrama C4 — AI Orchestrator (Zoom hasta Componentes)

El AI Orchestrator es el componente más diferenciador de LTI. Se despliega como un servicio independiente y orquesta todas las capacidades de inteligencia artificial del sistema.

### Nivel 1 — Contexto del Sistema

```mermaid
graph TB
    R["Reclutador\n[Persona]"]
    HM["Hiring Manager\n[Persona]"]

    subgraph LTI ["LTI ATS [Sistema de Software]"]
        ATS["ATS Core\nGestiona ofertas, candidaturas\ny pipeline de seleccion"]
        AIORQ["AI Orchestrator\nProvee capacidades IA\na todos los servicios"]
    end

    LLM["OpenAI / Anthropic\n[Sistema Externo]"]
    ES_EXT["Elasticsearch\n[Sistema Externo]"]

    R -->|"Usa"| ATS
    HM -->|"Usa"| ATS
    ATS -->|"Solicita inferencia IA"| AIORQ
    AIORQ -->|"Llama API LLM"| LLM
    AIORQ -->|"Indexa y busca embeddings"| ES_EXT

    classDef person  fill:#08427B,color:#fff,stroke:#073B6F
    classDef system  fill:#1168BD,color:#fff,stroke:#0E5AA7
    classDef ext     fill:#999,color:#fff,stroke:#888

    class R,HM person
    class ATS,AIORQ system
    class LLM,ES_EXT ext
```

### Nivel 2 — Contenedor: AI Orchestrator

```mermaid
graph TB
    subgraph AI_ORC ["AI Orchestrator [Servicio]"]
        API["API REST\nNode.js / Fastify\n:3000"]
        WORKER["Queue Worker\nBullMQ consumers\nTareas asincronas"]
        CACHE["Cache Layer\nRedis\nRespuestas LLM"]
    end

    APP_SVC_C["Application Service\n[Servicio LTI]"]
    JOB_SVC_C["Job Service\n[Servicio LTI]"]
    CAND_SVC_C["Candidate Service\n[Servicio LTI]"]
    BROKER_C["Message Broker\nKafka\n[Infraestructura]"]
    LLM_C["LLM API\nOpenAI / Anthropic\n[Externo]"]
    ES_C["Elasticsearch\n[Infraestructura]"]
    REDIS_C["Redis\n[Infraestructura]"]

    APP_SVC_C -->|"POST /score-candidate\nREST sync"| API
    JOB_SVC_C -->|"POST /generate-jd\nREST sync"| API
    CAND_SVC_C -->|"POST /generate-summary\nREST sync"| API
    BROKER_C -->|"Consume eventos\ncv.uploaded, application.created"| WORKER
    API --> CACHE
    WORKER --> CACHE
    CACHE -->|"Miss: llama LLM"| LLM_C
    WORKER -->|"Genera embeddings"| LLM_C
    WORKER -->|"Indexa vectores"| ES_C
    CACHE -.->|"Almacena"| REDIS_C

    classDef container fill:#1168BD,color:#fff,stroke:#0E5AA7
    classDef infra     fill:#666,color:#fff,stroke:#555
    classDef ext       fill:#999,color:#fff,stroke:#888

    class API,WORKER,CACHE container
    class BROKER_C,ES_C,REDIS_C infra
    class LLM_C ext
```

### Nivel 3 — Componentes del AI Orchestrator

```mermaid
graph TB
    subgraph AI_ORC ["AI Orchestrator — Componentes Internos"]

        subgraph API_LAYER ["API Layer"]
            ROUTER["Router\nFastify routes\n/generate-jd\n/score-candidate\n/detect-bias\n/generate-summary\n/suggest-questions\n/draft-email"]
            AUTH_MW["Auth Middleware\nValida JWT interno\nverifica origen"]
            RATE_MW["Rate Limiter\nPor tenant\nPor endpoint"]
        end

        subgraph USECASES ["Use Cases (Aplicacion)"]
            JD_UC["JD Generator\nRedacta job descriptions\ndesde inputs minimos"]
            SCORE_UC["Candidate Scorer\nCalcula AI score 0-100\ncon detalle de criterios"]
            BIAS_UC["Bias Detector\nAnaliza lenguaje\ne identifica sesgos"]
            SUMMARY_UC["Profile Summarizer\nResumen ejecutivo\nde candidato"]
            QUESTIONS_UC["Question Suggester\nPreguntas de entrevista\npersonalizadas por perfil"]
            EMAIL_UC["Email Drafter\nBorradores de email\ncontextualizados"]
            EMBED_UC["Embedding Worker\nGeneracion e indexacion\nde vectores semanticos"]
            PREDICT_UC["Offer Predictor\nProbabilidad de aceptacion\nde oferta"]
        end

        subgraph INFRA_PORTS ["Puertos de Infraestructura"]
            LLM_PORT["LLM Adapter\nAbstrae proveedor\nOpenAI vs Anthropic\nPrompt builder"]
            CACHE_PORT["Cache Adapter\nRedis client\nTTL por tipo de tarea"]
            VECTOR_PORT["Vector Adapter\nElasticsearch client\nKNN search"]
            QUEUE_PORT["Queue Adapter\nBullMQ producer\ny consumer"]
        end
    end

    EXT_LLM["LLM API\n[Externo]"]
    EXT_REDIS["Redis\n[Infra]"]
    EXT_ES["Elasticsearch\n[Infra]"]
    EXT_QUEUE["Kafka / BullMQ\n[Infra]"]

    ROUTER --> AUTH_MW
    AUTH_MW --> RATE_MW
    RATE_MW --> JD_UC
    RATE_MW --> SCORE_UC
    RATE_MW --> BIAS_UC
    RATE_MW --> SUMMARY_UC
    RATE_MW --> QUESTIONS_UC
    RATE_MW --> EMAIL_UC
    QUEUE_PORT --> EMBED_UC
    QUEUE_PORT --> PREDICT_UC

    JD_UC --> LLM_PORT
    SCORE_UC --> LLM_PORT
    BIAS_UC --> LLM_PORT
    SUMMARY_UC --> LLM_PORT
    QUESTIONS_UC --> LLM_PORT
    EMAIL_UC --> LLM_PORT
    EMBED_UC --> LLM_PORT
    PREDICT_UC --> LLM_PORT

    JD_UC --> CACHE_PORT
    SCORE_UC --> CACHE_PORT
    SUMMARY_UC --> CACHE_PORT

    EMBED_UC --> VECTOR_PORT
    SCORE_UC --> VECTOR_PORT

    LLM_PORT --> EXT_LLM
    CACHE_PORT --> EXT_REDIS
    VECTOR_PORT --> EXT_ES
    QUEUE_PORT --> EXT_QUEUE

    classDef layer    fill:#1168BD,color:#fff,stroke:#0E5AA7
    classDef uc       fill:#08427B,color:#fff,stroke:#073B6F
    classDef port     fill:#438DD5,color:#fff,stroke:#3A7BBF
    classDef ext      fill:#999,color:#fff,stroke:#888

    class ROUTER,AUTH_MW,RATE_MW layer
    class JD_UC,SCORE_UC,BIAS_UC,SUMMARY_UC,QUESTIONS_UC,EMAIL_UC,EMBED_UC,PREDICT_UC uc
    class LLM_PORT,CACHE_PORT,VECTOR_PORT,QUEUE_PORT port
    class EXT_LLM,EXT_REDIS,EXT_ES,EXT_QUEUE ext
```

### Nivel 4 — Código: CandidateScorer

El Nivel 4 del modelo C4 desciende al código fuente. Se focaliza en el componente **`CandidateScorer`** — el caso de uso más crítico del AI Orchestrator — y expone sus clases, interfaces y relaciones internas siguiendo los principios de **Arquitectura Hexagonal** (Ports & Adapters) y **SOLID**.

```mermaid
classDiagram

    %% ── CAPA DE ENTRADA (Driving side) ─────────────────────────

    class ScoreController {
        +POST /score-candidate
        -useCase: CandidateScorerUseCase
        +handle(req: ScoringRequest) ScoringResponse
        -validatePayload(req) void
        -mapToCommand(req) ScoreCandidateCommand
    }

    class ScoreCandidateCommand {
        +applicationId: string
        +candidateId: string
        +jobPostingId: string
        +cvText: string
        +jobRequirements: string[]
        +scoringCriteria: ScoringCriteria
    }

    class ScoringCriteria {
        +experienceWeight: number
        +skillsWeight: number
        +educationWeight: number
        +locationWeight: number
        +normalize() void
        +validate() boolean
    }

    %% ── CASO DE USO (Application core) ─────────────────────────

    class CandidateScorerUseCase {
        <<interface>>
        +execute(cmd: ScoreCandidateCommand) ScoringResult
    }

    class CandidateScorerService {
        -llmPort: LLMPort
        -cachePort: CachePort
        -vectorPort: VectorPort
        -promptBuilder: ScoringPromptBuilder
        -eventBus: EventBus
        +execute(cmd: ScoreCandidateCommand) ScoringResult
        -checkCache(key: string) ScoringResult
        -buildPrompt(cmd) string
        -parseScore(raw: string) ScoringResult
        -publishEvent(result: ScoringResult) void
    }

    class ScoringResult {
        +applicationId: string
        +score: number
        +scoreDetail: ScoreDetail
        +explanation: string
        +computedAt: Date
        +fromCache: boolean
    }

    class ScoreDetail {
        +experienceScore: number
        +skillsScore: number
        +educationScore: number
        +locationScore: number
        +missingSkills: string[]
        +strongMatches: string[]
    }

    class ScoringPromptBuilder {
        -SYSTEM_PROMPT: string
        -templateVersion: string
        +build(cmd: ScoreCandidateCommand) PromptPayload
        -formatCriteria(criteria: ScoringCriteria) string
        -formatRequirements(reqs: string[]) string
        -sanitizeCvText(text: string) string
    }

    class PromptPayload {
        +systemPrompt: string
        +userPrompt: string
        +temperature: number
        +maxTokens: number
        +responseFormat: string
    }

    %% ── PUERTOS (Interfaces de salida) ──────────────────────────

    class LLMPort {
        <<interface>>
        +complete(payload: PromptPayload) LLMResponse
        +getModel() string
    }

    class CachePort {
        <<interface>>
        +get(key: string) string
        +set(key: string, value: string, ttlSeconds: number) void
        +buildKey(parts: string[]) string
    }

    class VectorPort {
        <<interface>>
        +knnSearch(vector: number[], topK: number) VectorMatch[]
        +getSimilarCandidates(candidateId: string) VectorMatch[]
    }

    class EventBus {
        <<interface>>
        +publish(topic: string, payload: object) void
    }

    %% ── ADAPTADORES (Driven side / Infraestructura) ─────────────

    class OpenAIAdapter {
        -client: OpenAI
        -model: string
        -apiKey: string
        +complete(payload: PromptPayload) LLMResponse
        +getModel() string
        -handleRateLimit(err) void
        -mapResponse(raw) LLMResponse
    }

    class AnthropicAdapter {
        -client: Anthropic
        -model: string
        -apiKey: string
        +complete(payload: PromptPayload) LLMResponse
        +getModel() string
        -mapResponse(raw) LLMResponse
    }

    class RedisCacheAdapter {
        -client: RedisClient
        -prefix: string
        +get(key: string) string
        +set(key: string, value: string, ttlSeconds: number) void
        +buildKey(parts: string[]) string
        -serialize(value: object) string
        -deserialize(raw: string) object
    }

    class ElasticsearchVectorAdapter {
        -client: ESClient
        -indexName: string
        +knnSearch(vector: number[], topK: number) VectorMatch[]
        +getSimilarCandidates(candidateId: string) VectorMatch[]
        -buildKnnQuery(vector: number[], topK: number) object
    }

    class KafkaEventBusAdapter {
        -producer: KafkaProducer
        -topicPrefix: string
        +publish(topic: string, payload: object) void
        -serialize(payload: object) Buffer
    }

    class LLMResponse {
        +content: string
        +model: string
        +tokensUsed: number
        +finishReason: string
    }

    class VectorMatch {
        +candidateId: string
        +score: number
        +metadata: object
    }

    %% ── RELACIONES ───────────────────────────────────────────────

    ScoreController --> ScoreCandidateCommand : crea
    ScoreController --> CandidateScorerUseCase : usa
    ScoreCandidateCommand --> ScoringCriteria : contiene

    CandidateScorerUseCase <|.. CandidateScorerService : implementa

    CandidateScorerService --> LLMPort : puerto de salida
    CandidateScorerService --> CachePort : puerto de salida
    CandidateScorerService --> VectorPort : puerto de salida
    CandidateScorerService --> EventBus : puerto de salida
    CandidateScorerService --> ScoringPromptBuilder : usa
    CandidateScorerService --> ScoringResult : produce

    ScoringPromptBuilder --> PromptPayload : produce
    ScoringResult --> ScoreDetail : contiene

    LLMPort <|.. OpenAIAdapter : implementa
    LLMPort <|.. AnthropicAdapter : implementa
    CachePort <|.. RedisCacheAdapter : implementa
    VectorPort <|.. ElasticsearchVectorAdapter : implementa
    EventBus <|.. KafkaEventBusAdapter : implementa

    OpenAIAdapter --> LLMResponse : produce
    AnthropicAdapter --> LLMResponse : produce
    ElasticsearchVectorAdapter --> VectorMatch : produce
```

**Principios de diseño aplicados en este nivel:**

| Principio | Aplicación concreta |
|---|---|
| **Dependency Inversion (DIP)** | `CandidateScorerService` depende de interfaces (`LLMPort`, `CachePort`, `VectorPort`), nunca de implementaciones concretas. |
| **Open/Closed (OCP)** | Añadir un nuevo proveedor LLM (ej. Gemini) solo requiere crear un nuevo adaptador; el caso de uso no se modifica. |
| **Single Responsibility (SRP)** | `ScoringPromptBuilder` es exclusivamente responsable de construir y versionar los prompts. El servicio no conoce la estructura del prompt. |
| **Hexagonal Architecture** | El dominio (`CandidateScorerService`) está completamente aislado de la infraestructura. Los tests pueden ejecutarse con mocks de los puertos sin levantar Redis ni llamar a OpenAI. |
| **Command Pattern** | `ScoreCandidateCommand` encapsula todos los parámetros de entrada, facilitando logging, auditoría y reintento de operaciones. |

---

### Decisiones de diseño del AI Orchestrator

| Decisión | Justificación |
|---|---|
| **Adaptador de proveedor LLM** | Abstrae OpenAI vs Anthropic. Si cambia el proveedor, solo cambia el adaptador, no los casos de uso. |
| **Caché en Redis por tipo de tarea** | Scoring de un mismo CV contra el mismo puesto no necesita re-llamar al LLM. TTL diferenciado: JDs (24h), scores (1h), emails (no cacheado). |
| **Cola para embeddings** | La generación de embeddings es costosa y no bloquea el flujo principal. Se hace en background al subir un CV. |
| **Rate limiter por tenant** | Evita que un cliente con pico de uso degrade el servicio del resto. Límites configurables por plan. |
| **Prompt Builder centralizado** | Los prompts son la lógica de negocio de la IA. Se versionan, testean y mejoran de forma independiente al resto del código. |

---

*Documento generado en el contexto del proyecto LTI — Leading Talent Intelligence · v1.1 · Marzo 2026*
