# ENDPOINTS ESCOGIDOS

Los endpoints escogidos de /api son:

### /api/pregunta
* Creación de preguntas y poder marcarlas como libres.
* Códigos: 200, 201, 400, 404, 500

### /api/ensayo
* Creación de ensayos.
* Códigos: 200, 201, 400, 404, 500


# Pruebas unitarias

### Caso: GET /api/pregunta — lista con datos
| Campo | Detalle |
|---|---|
| Endpoint | GET /api/pregunta |
| Contexto de ejecución | Cargar preguntas existentes para el banco de preguntas |
| Input | — |
| Output esperado | **200**; Body: Array de preguntas (largo ≥ 0) |

### Caso: POST /api/pregunta — creación válida
| Campo | Detalle |
|---|---|
| Endpoint | POST /api/pregunta |
| Contexto de ejecución | Un profesor o miembro del departamento de innovación crea/genera una nueva pregunta |
| Input | Body: `{ "asignatura": "Ciencias y Tecnología", "tematica": "Física Cuántica", "habilidad": "Conceptualización", "pregunta", "Pregunta de prueba única", "opciones": {"a": "Opción X", "b": "Opción Y"}, "correcta": 1, "puntos": 5, "libre": True, "etiquetas": ["Cuántica"] }` |
| Output esperado | **201**; Body completo de pregunta (incluye ´id´, fechas de creación y último cambio; además de los ingresados) |

### Caso: GET /api/ensayo — lista con datos
| Campo | Detalle |
|---|---|
| Endpoint | GET /api/ensayo |
| Contexto de ejecución | Cargar ensayos existentes para su realización |
| Input | — |
| Output esperado | **200**; Body: Array de ensayos (largo ≥ 0) |

### Caso: POST /api/ensayo — creación válida
| Campo | Detalle |
|---|---|
| Endpoint | POST /api/ensayo |
| Contexto de ejecución | Un profesor crea un ensayo en el banco de preguntas |
| Input | Body: `{ "titulo":"Ensayo Diagnóstico", "descripcion":"...", "preguntas":[1,2,3] }` |
| Output esperado | **201**; Body completo de ensayo (incluye ´id´; además de los ingresados) |


# Screenshot
<img width="1485" height="757" alt="image" src="https://github.com/user-attachments/assets/df24fe34-1fff-4bd1-ab07-5abc61918aee" />

