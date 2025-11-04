
### HU1: 
Marcar una pregunta como libre,  Concern: Integridad de datos, Se probó el guardado y la persistencia del valor en la base de datos, asegurando que la etiqueta “Libre” se registre correctamente y no se pierda tras la recarga o actualización. 
### HU2: 
Gestión de etiquetas, Concern: Diseño para portabilidad , El módulo permite crear, editar y eliminar etiquetas sin modificar la estructura base de la aplicación. Se comprobó que las etiquetas se almacenan de forma independiente, facilitando su reutilización o migración. 
### HU3: 
Análisis de rendimiento por pregunta, Concern: Integridad de datos , Se validó que los porcentajes de aciertos y errores se calculan correctamente a partir de los datos de respuesta.
### HU4: 
Asignación de ensayos a cursos, Concern: Integridad de datos, Se validó que un ensayo no pueda asignarse a un curso inexistente, garantizando coherencia referencial. 
### HU5: 
Realización de ensayos,  Concern: Recuperación después de un error, Se comprobó que el sistema mantiene el progreso del estudiante si ocurre una desconexión o error de sesión.