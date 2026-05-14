# Observatorio Médico — Documento de Requisitos v1

*Sistema de inteligencia clínica para clínicas de injerto capilar y longevidad*

**Versión:** 1.0
**Fecha:** Mayo 2026
**Autor:** Andree Díaz
**Estado:** Borrador para implementación con Claude Code

---

## 1. Contexto y visión

Las clínicas de estética con foco en injerto capilar (y a futuro, longevidad) tienen un problema crónico: la velocidad de aparición de nuevas técnicas, dispositivos, regulaciones y alertas clínicas supera con creces el tiempo del que dispone un médico para mantenerse al día. La información valiosa está dispersa entre revistas peer-reviewed, bases de datos regulatorias, sociedades médicas, conferencias y comunicaciones de clínicas top. El doctor termina enterándose tarde, mal o por canales poco fiables.

**Visión.** Construir un *observatorio médico* que monitoree fuentes confiables todos los días, descarte ruido, clasifique las novedades según relevancia clínica, y entregue un boletín semanal de inteligencia accionable a doctores suscritos. Toda la información trazable, citada y enlazada a fuente primaria — nunca generada ni recomendada por el sistema.

**No-objetivos explícitos del MVP.**

- No es una plataforma de educación médica continuada.
- No emite recomendaciones clínicas ni diagnósticas.
- No reemplaza la lectura primaria — la complementa.
- No es un agregador genérico de medicina estética: tiene disciplina editorial sobre tres motivaciones específicas.

---

## 2. Audiencia objetivo y motivaciones

**Audiencia inicial (Vertical 1):** cirujanos y médicos de clínicas estéticas hispanohablantes con foco en injerto capilar. Tamaño objetivo del piloto: 5-15 doctores ya identificados con interés expresado.

**Audiencia futura (Vertical 2):** clínicas de longevidad y antienvejecimiento. Fuera de alcance del MVP — se aborda solo cuando Vertical 1 demuestre product-market fit.

**Tres motivaciones a servir** (confirmadas con el fundador). Toda novedad publicada debe encajar en una de estas cubetas o se descarta:

- **(b) Defensa competitiva.** Saber qué están haciendo o lanzando otras clínicas top y los KOLs del campo. Permite no quedar rezagado frente al competidor directo.
- **(c) Oportunidad de revenue.** Detectar técnicas, dispositivos o protocolos que el doctor podría incorporar a su menú en 6-12 meses, junto con la evidencia de outcomes y viabilidad.
- **(d) Riesgo y alertas.** Complicaciones publicadas, retiros de dispositivos, advertencias regulatorias, retractaciones y position statements de sociedades médicas. Información asimétricamente importante: una sola alerta puede evitar un caso problemático.

**Disciplina editorial.** Si una novedad no encaja claramente en (b), (c) o (d), no se publica. Da igual que sea científicamente interesante. Este es el principal diferenciador frente a cualquier newsletter médico genérico.

---

## 3. Alcance del MVP (Vertical 1)

**Idioma de entrega:** español. Fuentes de origen mayoritariamente en inglés — se traduce/contextualiza en el resumen.

**Cobertura temática:**

- Técnicas quirúrgicas (FUE, DHI, FUE robotizado, long-hair FUE, etc.).
- Dispositivos (Artas, NeoGraft, SmartGraft, etc.) y software de planificación.
- Coadyuvantes y farmacología (PRP, exosomas, minoxidil oral, finasteride tópico, dutasteride).
- Manejo postoperatorio y complicaciones.
- Regulación: FDA, EMA, AEMPS, autoridades latinoamericanas (ANMAT, INVIMA, COFEPRIS) en lo aplicable.
- Movimientos de clínicas top (Eugenix, HLC, Bosley, Maral, FUE Europe, Turquía en general).

**Cobertura explícitamente fuera del MVP:** estética facial general, dermatología cosmética que no toque cuero cabelludo, gestión de clínica, marketing.

---

## 4. Fases del proyecto

El proyecto avanza en cuatro fases. Cada fase tiene criterios de salida claros — no se pasa a la siguiente sin cumplirlos.

### Fase 1 — Extracción, clasificación y observabilidad (semanas 1-4)

**Objetivo.** Pipeline automatizado que descubre candidatos a novedades en las fuentes definidas, los clasifica con un LLM contra las tres motivaciones, y los persiste en una base de datos. Una UI interna permite al fundador (Andree) inspeccionar la cola, validar la calidad de la extracción y de la clasificación, y hacer overrides manuales que sirvan como dato de entrenamiento/calibración.

**Esta es la fase fundacional.** Hasta que la calidad de extracción y clasificación esté validada, ninguna otra fase tiene sentido.

#### 4.1 Entregables Fase 1

1. **Catálogo de fuentes.** Lista versionada de 30-50 fuentes con tier asignado, tipo de acceso (RSS, API, scraping), configuración y estado activo/inactivo.
2. **Scout automatizado.** Worker que corre diariamente y consulta todas las fuentes activas, persistiendo candidatos crudos sin clasificar.
3. **Classifier LLM.** Servicio que toma un candidato crudo y devuelve un JSON estructurado con clasificación.
4. **Base de datos.** Esquema relacional con `sources`, `source_runs`, `candidates`, `classifications`, `audit_logs`.
5. **UI de observabilidad interna.** Aplicación web protegida con auth básica que expone runs, fuentes, candidatos, clasificaciones y métricas.
6. **Documentación operativa.** Cómo añadir una fuente nueva, cómo re-clasificar, cómo interpretar métricas.

#### 4.2 Requisitos funcionales Fase 1

**RF1.1 — Catálogo de fuentes.**

- El sistema mantiene una tabla `sources` con: nombre, URL/endpoint, tier (1-6 según jerarquía editorial), tipo (`rss` | `api` | `scrape`), `bucket_hint` (b/c/d/general), configuración JSON específica (selectores CSS, parámetros de API, frecuencia), idioma, estado.
- Las fuentes se pueden activar/desactivar sin redespliegue.
- Cada fuente declara cuántos candidatos espera producir por run (rango razonable) — sirve para detectar fallos silenciosos.

**Jerarquía de tiers (regla editorial):**

| Tier | Tipo | Ejemplos | Acción |
|---|---|---|---|
| 1 | Peer-reviewed primario | Hair Transplant Forum, JAAD, Dermatologic Surgery | Publicable directamente |
| 2 | Reguladores y sociedades | FDA, EMA, AEMPS, ISHRS, AAD | Publicable directamente |
| 3 | Conferencias y proceedings | ISHRS World Congress, FUE Europe, IMCAS | Publicable directamente |
| 4 | KOLs y clínicas top verificadas | LinkedIn/sitio de clínicas con historial peer-reviewed | Requiere verificación cruzada con Tier 1-3 |
| 5 | Prensa especializada / industria | Dermatology Times, comunicados de fabricantes | Requiere verificación cruzada |
| 6 | Ruido social | Twitter/X, Reddit, foros | No se publica. Solo radar de tema. |

**RF1.2 — Scout / Discoverer.**

- Corre como cron diario configurable por fuente (default: 1x día, algunas 2x si lo amerita).
- Para fuentes RSS: parsea el feed, extrae items nuevos por `guid`/URL.
- Para fuentes API (PubMed E-utilities, openFDA): consulta con queries pre-configuradas y paginación.
- Para fuentes scraping: descarga HTML, aplica selectores, extrae items. Respeta robots.txt y rate limits.
- Cada item descubierto se persiste en `candidates` con: `source_id`, `external_id` (hash determinístico de URL+título), `title`, `url`, `published_at`, `raw_text` (cuerpo principal), `raw_metadata_json`, `fetched_at`.
- **Deduplicación**: si un `external_id` ya existe, se omite. Si dos candidatos distintas fuentes apuntan al mismo paper (por DOI), se registran ambos pero se enlazan en un grupo `dedup_key`.
- Cada ejecución crea un registro en `source_runs` con: inicio, fin, estado (`ok|partial|error`), candidatos encontrados, mensaje de error.
- **Resiliencia**: si una fuente falla, las demás continúan. Reintento exponencial (3 intentos) por fuente.

**RF1.3 — Classifier.**

- Procesa candidatos pendientes de clasificar en cola.
- Por cada candidato, llama a un LLM (Claude Haiku 4.5 para coste/velocidad; con escalado a Sonnet para casos ambiguos) con prompt estructurado que incluye: descripción de las tres motivaciones, jerarquía editorial, ejemplos de in-scope y out-of-scope.
- Devuelve y persiste en `classifications` un JSON validado:

```json
{
  "in_scope": true,
  "bucket": "c",
  "topic": "device_approval",
  "subtopic": "fue_robotics",
  "tier_assigned": 2,
  "language": "en",
  "raw_score": 0.82,
  "reason": "Aprobación FDA de nueva versión de Artas iX con mejora documentada en velocidad de extracción; encaja en oportunidad de revenue para clínicas que evalúan adoptar FUE robotizado.",
  "needs_verification": false,
  "llm_model": "claude-haiku-4-5"
}
```

- Validación de output: si el JSON no parsea o falta campo obligatorio, el candidato queda en estado `classification_error` y se reintenta hasta 2 veces.
- **Idempotencia**: re-clasificar un candidato sobrescribe la última clasificación pero conserva el histórico (`classifications` lleva `classified_at` y `version`).

**RF1.4 — Storage.**

- Base de datos relacional (PostgreSQL). Esquema en sección 6.
- Backups diarios automáticos.
- Retención: candidatos descartados se mantienen al menos 90 días para análisis.

**RF1.5 — UI de Observabilidad.**

Esta UI **NO es para los doctores** — es para Andree, para validar que el pipeline funciona. Páginas obligatorias:

- **`/runs` — Historial de ejecuciones.** Tabla con últimos 100 runs: timestamp, fuente, estado, candidatos encontrados, duración, error si lo hubo. Filtros por fuente y estado.
- **`/sources` — Salud de fuentes.** Lista de fuentes con: último run, % de éxito últimos 30 días, candidatos promedio/run, candidatos in-scope promedio (yield), tier, estado. Botón para forzar run manual.
- **`/candidates` — Cola de candidatos.** Tabla searchable con filtros (fuente, bucket, in-scope, tier, fecha, idioma). Cada fila muestra: título, fuente, fecha, bucket clasificado, razón corta. Click → detalle.
- **`/candidates/:id` — Detalle.** Texto crudo completo, metadata, clasificación completa con razón del LLM, enlace a fuente original, botones para override manual (cambiar bucket, marcar in/out of scope, forzar tier) y comentario textual del fundador. El override queda registrado y se usa para mejorar el prompt en iteraciones futuras.
- **`/metrics` — Vista agregada.** Candidatos/día (gráfico 30 días), distribución por bucket, % in-scope, distribución por tier, top fuentes por yield, top fuentes por descarte. Distribución de `raw_score`.
- **`/logs` — Logs estructurados.** Últimos 1000 eventos con filtro por nivel y componente.

**Estética:** funcional, no bonita. Tablas densas, filtros rápidos, sin animaciones. Es herramienta interna.

**RF1.6 — Override manual y aprendizaje.**

- Cualquier candidato puede ser re-clasificado manualmente desde la UI.
- Los overrides se guardan con `manual_override=true` y comentario.
- Se exporta un dataset CSV de overrides cada semana — sirve como golden set para evaluar la calidad del classifier y refinar el prompt.

#### 4.3 Requisitos no funcionales Fase 1

- **Idempotencia.** Re-ejecutar un scout no duplica candidatos. Re-ejecutar el classifier no duplica clasificaciones.
- **Resiliencia.** Fallo en una fuente no rompe el resto. Fallo del LLM (rate limit, error 500) reintenta con backoff exponencial.
- **Logging estructurado.** Todos los eventos como JSON (timestamp, level, component, event, context). Persistidos en DB y enviados a stdout.
- **Coste LLM acotado.** Budget mensual de clasificación ≤ €50 en Fase 1. Asumiendo ~200 candidatos/día, Haiku puede mantenerse holgadamente por debajo.
- **Auth básica.** UI protegida por contraseña simple (basic auth o un único usuario) — no se expone a internet abierto.
- **Tiempo de respuesta UI.** Cualquier vista en < 1s con hasta 10k candidatos en DB.

#### 4.4 Criterios de salida Fase 1

Antes de pasar a Fase 2, se debe cumplir:

1. 7 días consecutivos con scouts ejecutándose sin errores no recuperables.
2. ≥ 30 fuentes activas, distribuidas en al menos 4 tiers distintos.
3. ≥ 85 % de candidatos clasificados sin error en el primer intento.
4. La UI permite seleccionar 5-7 candidatos publicables de una semana en menos de 15 minutos.
5. Andree ha hecho al menos 50 overrides manuales y los ha incorporado al prompt del classifier.
6. La distribución de buckets entre candidatos in-scope es aproximadamente (b) 35 %, (c) 35 %, (d) 30 %, sin que ningún bucket domine artificialmente por sesgo de fuente.

---

### Fase 2 — Curaduría y envío del digest semanal (semanas 5-8)

**Objetivo.** Convertir candidatos clasificados en un email semanal real entregado a los doctores piloto.

**Entregables.**

- UI de curaduría que extiende `/candidates`: vista "Edición de la semana" donde Andree marca 5-7 ítems para publicar.
- Editor de resumen asistido: para cada ítem publicado, el sistema sugiere headline + cuerpo + cita literal con enlace; Andree edita y aprueba.
- Plantilla de email (HTML responsive sobrio, branding mínimo).
- Integración con proveedor de email transaccional (Resend o Postmark).
- Gestión de suscriptores: tabla `subscribers` con email, nombre, clínica, estado, fecha de alta. Doble opt-in.
- Métrica básica de engagement: opens (con pixel), clicks por ítem (con redirect tracking), respuestas (forward manual a una casilla de feedback).

**Criterios de salida.** 4 ediciones enviadas a ≥ 5 doctores. Al menos una respuesta cualitativa por edición.

---

### Fase 3 — Verificación automatizada y resumen asistido (semanas 9-12)

**Objetivo.** Automatizar las partes que se hicieron a mano en Fase 2 sin sacrificar calidad ni introducir alucinaciones.

**Entregables.**

- **Verifier.** Para candidatos Tier 4-5, agente que busca corroboración en Tier 1-3 (vía PubMed + sitios regulatorios) y marca el candidato como `verified` o `unverified`.
- **Summarizer.** Genera headline, párrafo de contexto y "qué significa para la clínica" (neutral, no recomendación) preservando una cita literal del texto fuente. Política estricta: si una afirmación clínica no aparece literal en la fuente, no se incluye.
- **Guard de alucinación.** Capa de verificación que compara el resumen generado contra el texto fuente; si introduce hechos no soportados, el ítem vuelve a la cola.

**Criterios de salida.** ≥ 70 % de los ítems publicados pasan sin edición humana significativa. Cero alucinaciones detectadas en QA semanal.

---

### Fase 4 — App de historial pública + monetización (mes 4+)

**Objetivo.** Convertir el observatorio en un producto cobrable.

**Entregables.**

- App pública con archivo searchable de digests pasados.
- Autenticación de doctores (Clerk o Auth.js).
- Suscripción de pago (Stripe) — modelo a definir según resultados de Fase 2-3, hipótesis: € 30-50/mes individual, tarifa de clínica por equipo.
- Admin de suscriptores con reportes de engagement, churn, MRR.
- Panel ejecutivo para el fundador con KPIs del negocio.

**Esta fase se planifica con más detalle al cerrar Fase 3.**

---

## 5. Arquitectura y tecnología

### 5.1 Principios de diseño

- **Monorepo TypeScript.** Un solo lenguaje, un solo deploy mental. Claude Code rinde muy bien en pila TS moderna.
- **Boring tech first.** Postgres, Next.js, Node cron. Nada exótico. Las decisiones interesantes se reservan para la lógica de clasificación, no para la infra.
- **LLM como subrutina, no como arquitectura.** El sistema funciona aunque el LLM cambie. Las llamadas a Claude están encapsuladas tras una interfaz.
- **Trazabilidad por defecto.** Cada candidato, clasificación, override y envío deja registro. La observabilidad no es un add-on — es columna vertebral.

### 5.2 Stack recomendado

| Capa | Tecnología | Justificación |
|---|---|---|
| Lenguaje | TypeScript (Node 20+) | Una pila, fluido con Claude Code |
| Framework web/UI | Next.js 15 (App Router) | UI interna + API routes en un solo proyecto |
| UI components | Tailwind + shadcn/ui | Velocidad sin sacrificar consistencia |
| ORM | Drizzle ORM | Tipado fuerte, migraciones simples, buen DX con Claude Code |
| Base de datos | PostgreSQL 16 | Estándar, robusto, JSONB para metadata flexible |
| Scheduler | `node-cron` (Fase 1) → BullMQ + Redis (si se necesita en Fase 3+) | Empezar simple |
| HTTP client | `undici` / `fetch` nativo | — |
| Parsing RSS | `rss-parser` | — |
| Parsing HTML | `cheerio` | — |
| LLM SDK | `@anthropic-ai/sdk` | Claude Haiku 4.5 default, Sonnet 4.6 para casos ambiguos |
| Validación | `zod` | Validar JSON de classifier y configs de fuente |
| Logging | `pino` + persistencia a DB | Estructurado, performante |
| Email (Fase 2) | Resend | API limpia, buen DX |
| Auth UI interna | Basic Auth middleware | Suficiente Fase 1 |
| Hosting | Railway o Fly.io | Postgres + worker + web en un mismo paneo, despliegue desde Git |
| Repo | GitHub | Claude Code se integra natural |

**Alternativa Python.** Si en algún momento se decide separar el worker (scraping intensivo, librerías más maduras en Python como `feedparser`, `newspaper3k`), el worker puede ser un servicio Python aparte mientras la UI sigue en Next.js. No se justifica para Fase 1.

### 5.3 Arquitectura lógica (Fase 1)

```
┌────────────────────────────────────────────────────────────────┐
│                       Observatorio Médico                       │
│                                                                  │
│  ┌────────────┐    ┌───────────────┐    ┌──────────────────┐   │
│  │  Scout     │───▶│  Candidates   │───▶│  Classifier      │   │
│  │  (cron)    │    │  (Postgres)   │    │  (Claude Haiku)  │   │
│  └────────────┘    └───────────────┘    └──────────────────┘   │
│        │                   ▲                      │             │
│        │                   │                      ▼             │
│        ▼                   │            ┌──────────────────┐   │
│  ┌────────────┐            │            │  Classifications │   │
│  │  Sources   │            │            │  (Postgres)      │   │
│  │  Catalog   │            │            └──────────────────┘   │
│  └────────────┘            │                      │             │
│                            │                      │             │
│  ┌─────────────────────────┴──────────────────────┴──────────┐ │
│  │              UI de Observabilidad (Next.js)                │ │
│  │   /runs   /sources   /candidates   /metrics   /logs        │ │
│  └────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘
```

### 5.4 Componentes detallados

**Scout (worker).** Proceso Node ejecutado por cron (uno por fuente o batch). Lee `sources` activas, despacha por tipo (RSS / API / Scrape), normaliza al modelo `candidate`, inserta con `ON CONFLICT DO NOTHING` sobre `external_id`. Escribe `source_runs` con métricas y estado.

**Classifier (worker).** Proceso Node que consume candidatos sin clasificar (cola simple en DB con `SELECT ... FOR UPDATE SKIP LOCKED` o tabla de jobs). Construye prompt con sistema editorial, llama a Claude, valida JSON con `zod`, persiste en `classifications`. Falla controlada en cada paso.

**Web (Next.js).** UI de observabilidad + API routes para acciones (forzar run, override manual). Server Components donde posible, Client Components solo para tablas con filtros.

**Postgres.** Única fuente de verdad. Schema en sección 6.

### 5.5 Llamada al LLM — patrón canónico

Todas las llamadas a Claude pasan por una capa fina (`lib/llm.ts`) que:

1. Construye el prompt desde plantilla versionada (`prompts/classifier-v3.md`).
2. Llama al SDK con timeout, reintentos exponenciales, fallback a Sonnet si Haiku devuelve incertidumbre alta.
3. Valida output con `zod`.
4. Loguea entrada/salida/coste/duración en `llm_calls`.
5. Devuelve resultado tipado.

Esto facilita: cambiar de modelo, A/B test de prompts, auditoría de coste y calidad.

---

## 6. Modelo de datos (Fase 1)

```sql
-- Fuentes monitoreadas
sources (
  id              uuid pk,
  name            text not null,
  url             text not null,
  tier            int not null check (tier between 1 and 6),
  type            text not null check (type in ('rss','api','scrape')),
  bucket_hint     text check (bucket_hint in ('b','c','d','general')),
  language        text not null default 'en',
  config          jsonb not null default '{}',
  active          boolean not null default true,
  expected_yield  int,                        -- candidatos esperados/run
  created_at      timestamptz default now(),
  updated_at      timestamptz default now()
);

-- Ejecuciones del scout por fuente
source_runs (
  id                uuid pk,
  source_id         uuid references sources(id),
  started_at        timestamptz not null,
  finished_at       timestamptz,
  status            text not null check (status in ('ok','partial','error')),
  candidates_found  int default 0,
  candidates_new    int default 0,
  error_msg         text,
  context           jsonb default '{}'
);

-- Candidatos crudos descubiertos
candidates (
  id              uuid pk,
  source_id       uuid references sources(id),
  source_run_id   uuid references source_runs(id),
  external_id     text not null,             -- hash determinístico
  dedup_key       text,                       -- DOI / canonical URL
  title           text not null,
  url             text not null,
  published_at    timestamptz,
  raw_text        text,
  raw_metadata    jsonb default '{}',
  fetched_at      timestamptz default now(),
  unique (source_id, external_id)
);

-- Clasificaciones (histórico, una vigente)
classifications (
  id                  uuid pk,
  candidate_id        uuid references candidates(id),
  version             int not null default 1,
  in_scope            boolean not null,
  bucket              text check (bucket in ('b','c','d')),
  topic               text,
  subtopic            text,
  tier_assigned       int,
  language            text,
  raw_score           numeric(3,2),
  reason              text,
  needs_verification  boolean default false,
  llm_model           text,
  llm_cost_usd        numeric(8,5),
  manual_override     boolean default false,
  override_comment    text,
  classified_at       timestamptz default now(),
  unique (candidate_id, version)
);

-- Auditoría de llamadas LLM
llm_calls (
  id            uuid pk,
  component     text,                         -- 'classifier','verifier',...
  prompt_id     text,                         -- versión de plantilla
  input         jsonb,
  output        jsonb,
  model         text,
  tokens_in     int,
  tokens_out    int,
  cost_usd      numeric(8,5),
  duration_ms   int,
  error         text,
  created_at    timestamptz default now()
);

-- Log estructurado
audit_logs (
  id          bigserial pk,
  level       text,
  component   text,
  event       text,
  context     jsonb,
  created_at  timestamptz default now()
);
```

---

## 7. Observabilidad y métricas

Métricas que la UI debe exponer desde la Fase 1:

- **Volumen.** Candidatos descubiertos/día, candidatos clasificados/día, candidatos in-scope/día.
- **Salud por fuente.** % runs exitosos últimos 30 días, candidatos promedio/run, yield (% in-scope).
- **Calidad de clasificación.** Distribución de `raw_score`, % de clasificaciones con override manual, tiempo medio entre clasificación automática y override (proxy de cuánto confiamos en el classifier).
- **Coste.** USD/día gastados en LLM, USD/candidato clasificado, proyección mensual.
- **Latencia.** Tiempo medio entre `fetched_at` y `classified_at`.

---

## 8. Riesgos y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Classifier produce alucinaciones / clasificaciones erróneas | Alta | Medio | Override manual + golden set + límite editorial: nada se publica sin revisión humana hasta Fase 3 |
| Fuente Tier 4-5 se cita como verdad sin verificación | Media | Alto (médico-legal) | Regla editorial: solo se publica con fuente Tier 1-3 o verificación cruzada |
| Coste LLM se dispara | Baja | Medio | Haiku por defecto, budget mensual con alerta, sampling agresivo de candidatos descartables (filtros previos por keywords) |
| Scraping rompe por cambios en sitios | Alta | Bajo | Por fuente, alertar si yield cae > 50 % vs. baseline; mantener selectores en config DB para parche rápido |
| Doctores no abren el email | Media | Alto (mata el producto) | Las entrevistas de Semana 1-2 reducen este riesgo; medición desde Edición 1 |
| Regulación de uso de IA en salud limita el producto | Baja | Medio | Producto se posiciona como agregador de fuentes públicas, no genera contenido clínico; cada ítem enlaza fuente primaria |

---

## 9. Glosario

- **Candidato.** Ítem crudo descubierto por el scout, aún sin clasificar.
- **Ítem publicable.** Candidato que pasó clasificación (in_scope + tier suficiente) y está disponible para curaduría editorial.
- **Edición / Digest.** Email semanal con 5-7 ítems publicados.
- **Bucket.** Una de las tres motivaciones: (b) competitiva, (c) revenue, (d) riesgo.
- **Tier.** Nivel de autoridad de la fuente (1-6).
- **Yield.** Porcentaje de candidatos de una fuente que terminan in_scope.

---

## 10. Próximos pasos inmediatos

1. **Andree:** Completar entrevistas con 2-3 doctores piloto (preguntas en la conversación previa).
2. **Andree:** Confirmar stack (TypeScript/Next.js) o proponer ajuste.
3. **Andree + Claude Code:** Bootstrapping del repo, schema de Postgres, primer scout para 3 fuentes piloto (PubMed, FDA RSS, ISHRS blog).
4. **Andree + Claude Code:** Classifier v1 con prompt inicial basado en este documento.
5. **Andree:** Primera ronda de overrides manuales sobre 100 candidatos para calibrar el prompt.

---

*Fin del documento v1. Iterar conforme avance la Fase 1.*
