# 1. Acceso y autenticación
## Inicio:
Los usuarios (estudiantes, docentes, directivos) acceden a la plataforma a través de una página de inicio.
## Login único:
El usuario selecciona “Iniciar sesión con Google Classroom”.
## Validación:
El sistema valida las credenciales con Google OAuth y determina el rol (estudiante, docente, directivo) y la pertenencia institucional.
# 2. Vista según perfil de usuario
## a. Estudiantes
- Visualizan los ensayos asignados por sus profesores.
- Pueden acceder directamente a prácticas libres seleccionando asignatura, eje y habilidad.
- Resuelven ensayos o prácticas.
- El avance y respuestas se almacenan en tiempo real.
- Visualizan retroalimentación y resultados al finalizar cada práctica o ensayo.
## b. Docentes
### Gestionan y configuran ensayos:
- Acceden a un banco de preguntas organizado por criterios pedagógicos (asignatura/eje/habilidad).
- Seleccionan preguntas para crear ensayos o las marcan como “libres” para prácticas autónomas de estudiantes.
### Asignan ensayos a cursos:
- Usan la integración con Google Classroom para seleccionar el curso y asignar el ensayo.
- Monitorean la participación y el rendimiento de los estudiantes mediante dashboards y reportes.
## c. Directivos
### Acceden a reportes y analíticas complejas:
- Visualizan gráficos de resultados agregado y comparativo (alumno, curso, histórico, referencia institucional y Mineduc).
- Pueden filtrar los reportes por curso, por tipo de pregunta, por periodo, etc.
- Descargan reportes para la toma de decisiones y seguimiento institucional.
# 3. Flujo de integración y sincronización
### Sincronización de cursos y usuarios:
Al iniciar sesión, la plataforma verifica y sincroniza la información de los estudiantes y cursos con Google Classroom y con las APIs internas de la institución.
### Carga de datos históricos:
Los datos oficiales del Mineduc y los registros internos de resultados se integran en la base de datos para habilitar análisis longitudinales automáticos.
# 4. Ejecución de ensayos y recopilación de resultados
Durante la realización del ensayo/práctica, el sistema presenta las preguntas secuencialmente con temporizador y guarda las respuestas de forma automática.
Al finalizar, se genera y muestra un reporte inmediato de desempeño para el estudiante y el docente.
# 5. Generación de reportes automáticos
Cada vez que un estudiante termina un ensayo o práctica, el sistema genera reportes automáticos con porcentajes de acierto, desglose por habilidad, comparativas históricas.
Los docentes/directivos pueden acceder a resultados agregados/individuales cuando lo requieran.