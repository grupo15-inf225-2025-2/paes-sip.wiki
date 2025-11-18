### Re estimación de HU´s
Para este hito se realizó una re estimación de las HU´s considerando el trabajo hecho en los hitos anteriores.

HU1 — Marcar una pregunta como “libre”

- Estimación inicial: 1 SP
- Complejidad real: Se trató de un CRUD simple, sin modificaciones en la base de datos ni impacto arquitectónico. Las pruebas unitarias fueron directas.
-Re-estimación: 1 SP
-Conclusión: La complejidad real coincidió completamente con lo esperado; la estimación inicial fue acertada.

HU2 - Crear un ensayo asignando preguntas

- Estimación inicial: 2–3 SP
- Complejidad real observada: La implementación del endpoint POST /api/ensayo requirió validación de IDs, control de la relación ensayo–preguntas y manejo de posibles duplicidades. Durante el desarrollo se evidenció la necesidad de migrar esta relación a una tabla intermedia, lo que implicó cambios en la arquitectura de la base de datos.
- Re-estimación: 5 SP
-Conclusión: La HU abarcó tanto lógica de API como rediseño del modelo de datos. La complejidad fue mayor a la prevista debido a problemas de integridad de datos identificados durante los hitos previos.

HU3 - Listar preguntas (GET /api/pregunta)
- Estimación inicial: 1 SP
- Complejidad real: El endpoint correspondió a una operación de lectura sencilla, sin validaciones especiales ni interacción compleja con la base de datos.
- Re-estimación: 1 SP
- Conclusión:La estimación se mantuvo, ya que el desarrollo fue simple y sin desafíos adicionales.

HU4 - Listar ensayos (GET /api/ensayo)
- Estimación inicial: 1 SP
- Complejidad real: Al igual que el caso anterior, se trató de un endpoint de lectura simple, sin impacto de los rediseños aplicados al modelo.
- Re-estimación: 1 SP
- Conclusión: La complejidad real fue equivalente a la estimada inicialmente. 

HU5 - Mantener integridad entre ensayos y preguntas
- Estimación inicial: 3 SP (incertidumbre)
- Complejidad real observada: La evaluación arquitectónica reveló un problema crítico: la relación entre Ensayo y Preguntas estaba almacenada en un atributo JSONB sin claves foráneas, lo que permitía inconsistencias y duplicaciones. Para resolverlo fue necesario crear una tabla intermedia (EnsayoPregunta), realizar un proceso de migración y backfill, validar claves foráneas y ajustar el endpoint correspondiente.
- Re-estimación: 8 SP
- Conclusión: Esta HU demandó cambios profundos en la arquitectura de datos, migración, validaciones adicionales y actualización de la API. La complejidad real superó ampliamente la estimación inicial debido a problemas estructurales que no eran visibles al comienzo del proyecto.


### 📊 Tabla comparativa: Estimación inicial vs Re-estimación



| HU  | Descripción                                  | SP Inicial | SP Re-estimado | Variación | Motivo                                                                                      |
|-----|----------------------------------------------|------------|----------------|-----------|---------------------------------------------------------------------------------------------|
| HU1 | Marcar pregunta como libre                   | 1          | 1              | =         | CRUD simple, sin cambios en BD ni impacto arquitectónico.                                   |
| HU2 | Crear ensayo asignando preguntas             | 2–3        | 5              | ↑         | Rediseño de relación ensayo-pregunta, validaciones, necesidad de tabla intermedia.          |
| HU3 | Listar preguntas                             | 1          | 1              | =         | Endpoint de lectura simple, sin lógica compleja.                                            |
| HU4 | Listar ensayos                               | 1          | 1              | =         | Operación de lectura sin impacto arquitectónico.                                            |
| HU5 | Mantener integridad entre ensayos y preguntas| 3          | 8              | ↑↑↑       | Migración, creación de tabla intermedia, validación de FK, refactor estructural necesario.  |


### Análisis del cambio de estimaciones

- Historias CRUD simples no cambiaron
1. HU1, HU2 y HU4 no cambiaron, esto quiere decir que la estimación inicial fue correcta para tareas de bajo riesgo.

- Historias dependientes de la arquitectura aumentaron su costo
1. HU2 y HU5 mostraron que la estimación inicial no contemplaba: problemas en el modelo de datos, rediseño de entidades, migración lógica, validación de integridad, nuevos concerns como Fault Recovery y Portability. ESto quiere decir que a arquitectura real reveló complejidad oculta imposible de anticipar al inicio.

### Conclusión
Tras los hitos posteriores a la estimación inicial, se evidenció que:
- El costo total del proyecto en SP aumentó por descubrimiento de complejidad arquitectónica.
- Las HU de simple CRUD no variaron.
- Las HU relacionadas a integridad de datos y relaciones internas aumentaron.
- La re-estimación refleja de forma más precisa la complejidad real del sistema.
Con esta re-estimación, ahora existe una visión más completa del esfuerzo total del proyecto y una base más sólida para futuras planificaciones.
