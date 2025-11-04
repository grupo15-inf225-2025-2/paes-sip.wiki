## Data Integrity — Normalizar Ensayo↔Pregunta

Contexto: Ensayo guarda preguntas en JSONB (sin FK).
Objetivo: Garantizar integridad, evitar duplicados y huérfanas.
Opción: Tabla intermedia EnsayoPregunta con FKs y PK compuesta.
Por qué: La BD garantiza integridad y unicidad; facilita auditoría y consultas.
Trade-offs: Migración y JOINs extra.
Impacto: Ensayos consistentes, sin duplicados; reglas a nivel BD.
Riesgos & mitigación: Error en backfill → plan de prueba y rollback.
Métricas: Ensayo con id inválido ⇒ 400; duplicado ⇒ rechazado; 0 pérdidas tras despliegue.

## Fault recovery — Fast-fail 503 + Health con DB

Contexto: Cuando cae Postgres, la API puede “colgarse”.
Objetivo: Recuperación automática y tiempos predecibles.
Opciones:
A) Manejar todo en app sin health.
B) /api/health con sequelize.authenticate() + middleware que mapea errores de conexión a 503 + restart policy.
Decisión: B.
Por qué: Reduce MTTR, evita timeouts, se integra con orquestación.
Trade-offs: Más middleware/infra.
Métricas: 95% de requests → 503 < 200ms con DB caída; health UP <30s cuando vuelve.

## Portability — Persistir resultados en BD (no FS)

Contexto: Resultados en archivo rompe portabilidad/consistencia.
Objetivo: Mismo comportamiento en Win/macOS/Linux/CI.
Opciones:
A) Mantener archivo con volúmenes.
B) Persistir en Postgres (stateless containers).
Decisión: B.
Por qué: Evita discrepancias entre entornos y pérdidas al reiniciar.
Trade-offs: Esquema y migración menores.
Métricas: docker compose up → health UP < 10s en 3 OS; 0 pérdidas tras reinicios.