## Diagrama de Contexto
El sistema se define con las siguientes entidades que interactúan con el,

![Diagrama_de_Contexto](https://github.com/user-attachments/assets/b5b92b3f-f0b5-4f20-84ea-6b62a6d9e717)

[Versión Antigua](https://github.com/doxter6/GRUPO12-2025-PROYINF/wiki/Actores-relevantes-y-Diagrama-de-contexto)

## Actores relevantes
Se identifican los siguientes actores que tendrán interacción con el sistema que se desarrollará,

* **Docentes:** Encargados de crear, asignar y gestionar los ensayos PAES para sus estudiantes. También deberán revisar los resultados y realizar un seguimiento del rendimiento estudiantil, lo que les permitirá reforzar habilidades y contenidos deficientes. Además, posee la posibilidad de crear preguntas.

* **Visualizador de Reportes:** Representa al personal con funciones analíticas o de gestión como directivos o personal administrativo, observa el rendimiento global de los estudiantes por colegio, curso o nivel. Su función principal es acceder a reportes agregados, estadísticas y visualizaciones que permitan tomar decisiones educativas informadas. 

* **Alumnos:** Son los usuarios finales que rendirán los ensayos PAES en línea, utilizando sus Chromebook. Deben poder visualizar claramente los ensayos disponibles para su curso y colegio.

* **Departamento de Innovación Pedagógica:** El responsable de generar y definir los contenidos pedagógicos y las preguntas que alimentarán el banco de preguntas del sistema. Proveen los insumos académicos que garantizan la calidad y coherencia de los ensayos, pues aseguran que las preguntas estén alineadas con las habilidades y conocimientos propuestos por el Ministerio de Educación (MINEDUC) y el Departamento de Evaluación, Medición y Registro Educacional (DEMRE).

* **Google Classroom (Proveedor de cursos y roster):** Permite sincronizar las clases y listas de alumnos/docentes que tiene cada profesor en Classroom. La plataforma importa, en solo lectura, los cursos y sus integrantes. Con esa sincronización, el docente puede asignar un ensayo a un curso de Classroom y los alumnos de ese curso lo rinden en la plataforma.

* **MINEDUC (Proveedor de datos oficiales):** Fuente de verdad para los resultados históricos de acceso a la educación superior (PAES). Publica y mantiene los datasets oficiales en la plataforma de Datos Abiertos, que el sistema consume en modo solo lectura para cargar y actualizar resultados históricos por establecimiento. Su responsabilidad es garantizar disponibilidad y calidad de los datos. La integración es unidireccional y no implica acceso del MINEDUC a la plataforma ni al tratamiento de datos personales internos.

**Justificación de cambios** Dado que el cliente solicita la carga de datos desde los Datos Abiertos de Mineduc, este pasa a ser un actor externo, el cual abastece de datos fidedignos al Software EduPAES.
En cuanto a Google Classroom, este se encarga de enviarnos, mediante sincronización, las listas de alumnos a las cuales enseña un profesor, pasando a ser un actor externo que nos entrega asociaciones en tiempo real de un profesor y alumnos. Permitiendo funciones como, asociar un Ensayo especifico a un curso o grupo de estudiantes específicos.