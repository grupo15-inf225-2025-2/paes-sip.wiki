# Visión general 
El proyecto demuestra una arquitectura bien pensada, centrada en tres pilares clave: portabilidad, integridad de datos y recuperación ante fallas. Se alcanzó una base sólida que permite ejecutar el sistema de forma confiable en distintos entornos, mantener consistencia en la base de datos y responder de manera resiliente ante errores de infraestructura.
Las mejoras implementadas —como la contenedorización con Docker, la validación de variables de entorno y el rediseño de relaciones entre entidades— garantizan entornos reproducibles y datos coherentes.

### 1. Evaluación de HU's trabajadas en el Hito 2 e Hito 3
-HU1: Marcar una pregunta como libre,  no hay concern implicado. Nivel de cobertura: Completo, puesto que no se modifica la lógica del código.

-HU5: Se relaciona principalmente con el concern de Data Integrity. Esta historia de usuario, busca mantener la coherencia e integridad entre los ensayos y las preguntas, que intermedian una relación entre sí. 


### 2. Concern

| **Concern** | **Objetivo principal** | **Estado actual** | **Acciones implementadas** |
|--------------|------------------------|-------------------|-----------------------------|
| **Designing for Portability** | Ejecutar el sistema igual en cualquier entorno (local, nube o contenedor). | **Alto** | Uso de `Dockerfile` multi-stage, validación de `.env`, `docker-compose` unificado. |
| **Data Integrity** | Mantener datos consistentes y relaciones válidas entre Ensayos y Preguntas. | **Bajo** | Creación de tabla `EnsayoPregunta`, plan de *backfill* y validación de claves foráneas. |
| **Fault Recovery** | Recuperarse automáticamente ante caídas de servicios o base de datos. | **Muy bajo** | `healthcheck` en API, política `restart`, manejo de errores 503 y *graceful shutdown*. |

---

### 3. Nivel código: Integración de datos y relación con HU5:
Se implementó una tabla intermedia para fortalecer la integración y consistencia de los datos entre las entidades Ensayo y Pregunta. Esta tabla cumple la función de asociar de manera referencial y estructurada las preguntas que pertenecen a cada ensayo.
Esta mejora corresponde directamente a la HU5 en el flujo: 

-Yo como: Estudiante

-Quiero: Poder rendir un ensayo asignado en la plataforma

-Para: Medir mis conocimientos y prepararme para la prueba oficial.

Con esta modificación mejorariamos la integridad de los datos, facilitando la trazabilidad entre ensayos y preguntas, y asegurando un comportamiento consistente durante la realización y registro de resultados, alineando la arquitectura de datos con los objetivos funcionales de la plataforma.

