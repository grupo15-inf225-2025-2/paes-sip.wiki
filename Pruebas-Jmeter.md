# Pruebas de performance – Hito 5

Este directorio contiene el plan de pruebas de carga de EDUPAES realizado con Apache JMeter, junto con los resultados de la ejecución.

El foco de las pruebas está en la funcionalidad de **gestión y realización de ensayos**, que es crítica para el uso real de la aplicación.

- `plan-ensayos.jmx`: plan de pruebas de JMeter.
- `results/`: resultados exportados (`.csv`) y gráficos de tiempo de respuesta (`.png`).

---

## Resumen de pruebas definidas

| Prueba | Método y endpoint         | Usuarios | Loop | Objetivo principal                                       | Ejecutada |
|--------|---------------------------|----------|-----:|----------------------------------------------------------|:---------:|
| 1      | `GET /api/ensayo`         | 150      | 5    | Promedio de respuesta \< 10 milisegundos                 | ✅        |
| 2      | `GET /api/pregunta`       | 150      | 5    | Promedio de respuesta \< 15 milisegundos                 | ⚪        |
| 3      | `POST /api/ensayo`        | 150      | 5    | Sin errores 4xx/5xx y tiempo promedio \< 20 milisegundos | ⚪        |

La **Prueba 1** es la que se ejecuta y documenta en detalle (con gráfico de Response Time).

---

## Prueba 1 – `GET /api/ensayo` (listar ensayos)

**Objetivo:**  
Medir el tiempo de respuesta del endpoint que lista los ensayos disponibles (`GET /api/ensayo`) bajo carga concurrente de usuarios. Este endpoint se utiliza cuando un estudiante entra a la sección de ensayos para elegir cuál rendir.

**Configuración en JMeter:**

- Thread Group: `Prueba 1 - Listado de ensayos`
- Usuarios (threads): **150**
- Ramp-up: **20 segundos**
- Loop count: **5** por usuario
- Total de peticiones esperadas: 150 × 5 = **750** peticiones
- HTTP Request:
  - Method: `GET`
  - Path: `/api/ensayo`
- Listeners:
  - `Summary Report`
  - `Response Time Graph`

**Resultados observados: (summary y gráfico)**

- No se registraron errores (`Error % = 0`).
- El tiempo de respuesta se mantuvo del orden de **unos pocos milisegundos** (≈ 3 ms), muy por debajo del objetivo de 10 milisegundos.
- El gráfico de Response Time muestra una serie casi plana entre ~2.6 ms y ~3.0 ms, lo que indica un comportamiento estable durante toda la prueba.

<img width="1135" height="583" alt="Response Time Graph" src="https://github.com/user-attachments/assets/866a733a-ebc1-450c-b71b-baa19cee8537" />

**Conclusión de la Prueba 1:**

El endpoint `GET /api/ensayo` cumple holgadamente el objetivo de rendimiento definido (promedio \< 10 ms).

---

## Prueba 2 – `GET /api/pregunta` (detalle de una pregunta)

**Objetivo:**  
Simular profesores entrando y cargando el Banco de Preguntas, midiendo la latencia de `GET /api/pregunta`.

**Configuración planificada:**

- Thread Group: `Prueba 2 - Listado de preguntas`
- Usuarios: **150**
- Ramp-up: **20 s**
- Loop: **5**
- HTTP Request:
  - Method: `GET`
  - Path: `/api/pregunta`
- Objetivo: Promedio de respuesta \< **15 ms**

**Estado:**  
Prueba definida en el performance, ejecutable a futuro.

---

## Prueba 3 – `POST /api/ensayo` (creación de ensayos)

**Objetivo:**  
Evaluar el comportamiento del sistema al crear ensayos en paralelo, simulando un uso más intensivo de la funcionalidad de administración.

**Configuración planificada:**

- Thread Group: `Prueba 3 - Crear ensayo`
- Usuarios: **150**
- Ramp-up: **20 s**
- Loop: **5**
- HTTP Request:
  - Method: `POST`
  - Path: `/api/ensayo`
  - Body (JSON de ejemplo):

    ```json
    {
      "titulo": "Ensayo JMeter",
      "descripcion": "Ensayo creado en prueba de carga",
      "preguntas": [1, 2, 3]
    }
    ```

  - Header Manager:
    - `Content-Type: application/json`
- Objetivo:
  - Sin errores 4xx/5xx.
  - Tiempo promedio de respuesta \< **20 ms**.

**Estado:**  
Prueba definida en el performance, ejecutable a futuro.

---

## Conclusiones generales

- La prueba ejecutada (Prueba 1) muestra que el endpoint principal de listado de ensayos responde muy por debajo del tiempo objetivo, incluso con 150 usuarios concurrentes.
- Se deja definido un plan de pruebas adicional (Prueba 2 y 3) para:
  - listado de preguntas en el Banco de Preguntas (`GET /api/pregunta`), y
  - medir operaciones de escritura en la base (`POST /api/ensayo`).
- Estas pruebas permiten extender el análisis del performance en el futuro o las mejoras del proyecto.
