# Concerns priorizados

# Designing for portability
Capacidad de ejecutar el mismo sistema en distintos entornos/OS/proveedores (Windows, Linux, MacOS, nube; local, VM, contenedor) sin cambiar código, solo con configuración.

### Impacto
Onboarding y despliegues confiables; evitando el “funciona en mi PC”.

### Relevancia
Necesidad de que el front/back/DB inicien igual en cualquier entorno y que no dependan del filesystem local.

### Estado actual
Implementado. Existe Docker-compose y .env para portabilidad.

### Cómo abordar
- Dockerfile multi-stage con `Node LTS` fijo y `npm ci` (build reproducible en Win/macOS/Linux).
- `.env.example` y validador de variables (envalid/zod).
- Paridad de entornos: usar el mismo docker compose en dev/CI/staging (mismas imágenes y versiones).

### Trade-offs y riesgos asociados
Más archivos de infra y mantenimiento de imágenes; a cambio, entornos reproducibles y despliegues predecibles.

# Data Integrity
Garantizar datos correctos, consistentes y durables con restricciones, validación referencial y transacciones.

### Impacto
Confiabilidad de ensayos/preguntas/resultados; menos bugs silenciosos.

### Relevancia
Un `Ensayo` referencia múltiples `Preguntas`. Hoy esa relación está en un atributo JSONB (IDs), lo que no garantiza referencias válidas ni evita duplicados.

### Estado actual
Bajo. Relaciones sin FK, posibilidad de duplicidad en la DB.

### Cómo abordar
- Crear la tabla `EnsayoPregunta` con PK (Ensayo_id, Pregunta_id) para evitar duplicidad y garantizar integridad por BD.
- Backfill: por cada Ensayo, migrar sus IDs JSONB a filas en `EnsayoPregunta`.
- Mantener temporalmente el JSONB (para verificar que la migración esté correcta) y luego eliminarlo.

### Trade-offs y riesgos asociados
Esfuerzo de migración (crear tabla y backfill) y mayor complejidad, a cambio de integridad garantizada y métricas claras de uso.

# Fault recovery
Recuperarse automáticamente de fallas (p. ej., DB caída), fallar rápido y volver a estado UP sin intervención.

### Impacto
MTTR (tiempo medio de restauración) bajo; menos downtime (sistema no disponible) percibido; servicio estable.

### Relevancia
Dependemos de Postgres. Si se cae o arranca tarde, la API debe fallar rápido (503) y recuperarse sola al volver la DB.

### Estado actual
Muy bajo. Solo está implementado API health para conocer el estado (UP|DOWN) de nuestra DB, sin 503 rápido y graceful shutdown/restart policy.

### Cómo abordar
- `/api/health` con sequelize.authenticate(). (200 si DB UP o 503 si DOWN)
- Middleware de errores: detectar `SequelizeConnection*/ETIMEDOUT/ECONNRESET` y responder 503 inmediato.
- `docker compose` con restart, dependencias y healthchecks (`restart: unless-stopped`, `depends_on: service_healthy`, healthcheck de la API apuntando a `/api/health`).
- Graceful shutdown: al recibir `SIGTERM/SIGINT`, cerrar server y el pool de DB para apagar ordenadamente y evitar pérdidas/corrupciones.

### Trade-offs y riesgos asociados
Más lógica operativa/middleware; hay que monitorear para no “encubrir” fallas crónicas con reintentos.

### Evaluación de HU's trabajadas en el Hito 2 e Hito 3
-HU1: Marcar una pregunta como libre,  no hay concern implicado. Nivel de cobertura: Completo, puesto que no se modifica la lógica del código.

-HU2: Se relaciona principalmente con el concern de Data Integrity. Esta historia de usuario, busca mantener la coherencia e integridad entre los ensayos y las preguntas, que intermedian una relación entre sí. 
