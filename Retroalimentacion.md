# Visión general 
El proyecto demuestra una arquitectura bien pensada, centrada en tres pilares clave: portabilidad, integridad de datos y recuperación ante fallas. Se alcanzó una base sólida que permite ejecutar el sistema de forma confiable en distintos entornos, mantener consistencia en la base de datos y responder de manera resiliente ante errores de infraestructura.
Las mejoras implementadas —como la contenedorización con Docker, la validación de variables de entorno y el rediseño de relaciones entre entidades— garantizan entornos reproducibles y datos coherentes.

### Concern

| **Concern** | **Objetivo principal** | **Estado actual** | **Acciones implementadas** |
|--------------|------------------------|-------------------|-----------------------------|
| **Designing for Portability** | Ejecutar el sistema igual en cualquier entorno (local, nube o contenedor). | **Alto** | Uso de `Dockerfile` multi-stage, validación de `.env`, `docker-compose` unificado. |
| **Data Integrity** | Mantener datos consistentes y relaciones válidas entre Ensayos y Preguntas. | **Medio-Alto** | Creación de tabla `EnsayoPregunta`, plan de *backfill* y validación de claves foráneas. |
| **Fault Recovery** | Recuperarse automáticamente ante caídas de servicios o base de datos. | **Medio** | `healthcheck` en API, política `restart`, manejo de errores 503 y *graceful shutdown*. |

---
