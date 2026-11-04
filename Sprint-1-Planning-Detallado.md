> **Referencia histórica.** Se conserva esta planificación y sus estimaciones. El estado al 4 de noviembre de 2026, el catálogo ampliado y las decisiones pendientes están en el [backlog actualizado](Backlog-actualizado).

# Sprint 1 Planning — Detalle completo
## Asistente IA Comercial y Académico — TRAINING Corporation

> Historias tomadas del backlog (Épica 1: Atención conversacional básica, Épica 2: Canal WhatsApp y sitio web). Estimación en puntos de historia (escala Fibonacci: 1-2-3-5-8-13); ajustar según la métrica que use el equipo. 

**Actualización: 2026-08-20.** El alcance de Sprint 1 conforme al instructivo es **HU1, HU2, HU3, HU4 y HU10 (18 puntos)**, con el canal web. La ratificación de esta planificación y la aceptación final por el Product Owner (PO) están pendientes. HU5, HU6, HU7, HU8, HU9 y HU11 permanecen en el backlog para próximos sprints; se conservan sus criterios y estimaciones.

Las cinco historias seleccionadas están **En validación**. El catálogo local contiene **14 cursos de prueba, sin aprobación del PO**; su existencia no acredita que precios, fechas, requisitos o modalidades sean oficiales. La matriz de validación del catálogo está en [[Catalogo-y-validacion-Sprint-1]].

[[Sprint-1]] y [[Casos-de-uso-Sprint-1]] contienen evidencia parcial de HU1 y HU2. Las capturas disponibles no acreditan todos los criterios ni la latencia. Para cerrar las historias deben registrarse la validación del PO y resultados de pruebas con Gemini real, incluyendo medición del tiempo de respuesta de HU1. Se mantiene el criterio **≤ 5 segundos**: un timeout técnico de 15 segundos no modifica ese requisito.

---

### Historia 1 — Consultar precios de cursos

- **Estado:** En validación — seleccionada para Sprint 1.

Como aspirante, quiero preguntarle al bot por los precios de un curso para decidir si me interesa.

- **Tareas:**
  - Definir estructura de datos del catálogo de cursos y precios.
  - Configurar la intención "consultar precio" en el motor de NLU/LLM.
  - Conectar el bot a la fuente de datos del catálogo.
  - Redactar y validar las respuestas base con el equipo comercial.
  - Validar con el PO los precios vigentes, moneda y fuente oficial de los 14 cursos del catálogo de prueba; registrar su aprobación antes de presentarlos como datos oficiales.
  - Ejecutar los casos de precio de [[Catalogo-y-validacion-Sprint-1]] con Gemini real y registrar pregunta, respuesta, resultado esperado y tiempo transcurrido para verificar ≤ 5 segundos, además del curso inexistente y la oferta de escalamiento.
- **Criterios de aceptación:**
  - Dado "¿cuánto cuesta el curso de X?", el bot responde con el precio vigente en ≤ 5 segundos.
  - Si el curso no existe, el bot lo indica y ofrece escalar a un asesor.
- **Estimación:** 5 puntos.
- **Responsable:** 

---

### Historia 2 — Consultar fechas de inicio de cursos

- **Estado:** En validación — seleccionada para Sprint 1.

Como aspirante, quiero preguntar las fechas de inicio de un curso para planificar mi inscripción.

- **Tareas:**
  - Agregar el campo "fecha de inicio" (y próximas cohortes) al catálogo.
  - Configurar la intención "consultar fecha/cohorte".
  - Manejar el caso de cursos con varias fechas disponibles (listar opciones).
  - Validar con el PO las próximas fechas y cohortes abiertas de los 14 cursos; registrar la fuente oficial y su aprobación.
  - Ejecutar los casos de fechas de [[Catalogo-y-validacion-Sprint-1]] con Gemini real y completar la evidencia parcial existente. Incluir un curso con varias cohortes abiertas y verificar que se muestran todas y se pregunta cuál interesa.
- **Criterios de aceptación:**
  - Dado "¿cuándo empieza el curso de X?", el bot responde con la(s) próxima(s) fecha(s) disponible(s).
  - Si hay más de una cohorte abierta, el bot las lista y pregunta cuál interesa.
- **Estimación:** 3 puntos.
- **Responsable:** 

---

### Historia 3 — : Consultar requisitos de ingreso

- **Estado:** En validación — seleccionada para Sprint 1.

Como aspirante, quiero consultar los requisitos de ingreso de un programa antes de aplicar.

- **Tareas:**
  - Cargar los requisitos de ingreso por curso/programa en la base de conocimiento.
  - Configurar la intención "consultar requisitos".
  - Definir respuesta de fallback si el requisito varía por caso (ej. validación de estudios previos).
  - Validar con el PO los requisitos oficiales de los 14 cursos y registrar su fuente y aprobación.
  - Ejecutar los casos de requisitos de [[Catalogo-y-validacion-Sprint-1]] con Gemini real; comprobar la oferta de consultar con un asesor cuando falta información o se necesita evaluación individual, sin inventar requisitos.
- **Criterios de aceptación:**
  - Dado "¿qué necesito para entrar al curso de X?", el bot lista los requisitos oficiales.
  - Si el requisito depende de una evaluación individual, el bot ofrece escalar a un asesor.
- **Estimación:** 3 puntos.
- **Responsable:** 

---

### Historia 4 —Consultar modalidades disponibles

- **Estado:** En validación — seleccionada para Sprint 1.

 Como aspirante, quiero preguntar por modalidades (presencial/virtual) disponibles.

- **Tareas:**
  - Etiquetar cada curso con su(s) modalidad(es) disponibles en el catálogo.
  - Configurar la intención "consultar modalidad".
  - Validar con el PO las modalidades reales de cada uno de los 14 cursos y registrar su fuente y aprobación.
  - Ejecutar los casos de modalidades de [[Catalogo-y-validacion-Sprint-1]] con Gemini real y conservar evidencia de que la respuesta incluye todas las modalidades disponibles de cada curso.
- **Criterios de aceptación:**
  - Dado "¿el curso de X es virtual o presencial?", el bot responde con la(s) modalidad(es) reales.
- **Estimación:** 2 puntos.
- **Responsable:** 

---

### Historia 5 —  Consultar horario de clases vía WhatsApp

- **Estado:** Backlog — próximos sprints; fuera del alcance de Sprint 1.

Como estudiante activo, quiero consultar mi horario de clases por WhatsApp.

- **Tareas:**
  - Definir cómo el bot identifica que quien escribe es un estudiante activo (validación por número/documento, según lo acuerde el cliente).
  - Conectar (o simular en el MVP) la consulta de horario contra el sistema académico/LMS.
  - Configurar la intención "consultar horario".
- **Criterios de aceptación:**
  - Un estudiante identificado recibe su horario vigente al preguntar por él.
  - Si el estudiante no puede identificarse, el bot lo escala a un asesor académico.
- **Estimación:** 8 puntos *(mayor esfuerzo por la integración/validación de identidad)*.
- **Responsable:** 

---

### Historia 6 —  Solicitar instrucciones para descargar certificado

- **Estado:** Backlog — próximos sprints; fuera del alcance de Sprint 1.

Como estudiante activo, quiero preguntar cómo descargar mi certificado.

- **Tareas:**
  - Documentar el proceso oficial de descarga de certificados como contenido de la base de conocimiento.
  - Configurar la intención "solicitar certificado".
- **Criterios de aceptación:**
  - Dado "¿cómo descargo mi certificado?", el bot explica el paso a paso oficial o el enlace correspondiente.
- **Estimación:** 2 puntos.
- **Responsable:** 

---

### Historia 7 — Comprender preguntas informales o con errores de tipeo

- **Estado:** Backlog — próximos sprints; fuera del alcance de Sprint 1.

Como usuario, quiero que el bot entienda preguntas escritas de forma informal o con errores de tipeo.

- **Tareas:**
  - Definir y probar un conjunto de variaciones/coloquialismos por cada intención clave (precio, fecha, requisitos, etc.).
  - Ajustar el prompt/instrucciones del motor de NLU/LLM para tolerar errores ortográficos y jerga.
  - Crear un set de pruebas de regresión con al menos 10 variantes por intención.
- **Criterios de aceptación:**
  - El bot identifica correctamente la intención en ≥ 90% de las variantes de prueba definidas por el equipo.
- **Estimación:** 5 puntos.
- **Responsable:** 

---

### Historia 8 — Recibir respuestas automáticas fuera de horario laboral

- **Estado:** Backlog — próximos sprints; fuera del alcance de Sprint 1.

Como usuario, quiero recibir una respuesta cuando escribo fuera del horario de atención humana.

- **Tareas:**
  - Definir el mensaje y comportamiento fuera de horario (el bot sigue respondiendo FAQ; solo el escalamiento a humano queda en cola).
  - Configurar la lógica de horario de atención en el orquestador.
- **Criterios de aceptación:**
  - Fuera de horario, el bot sigue resolviendo preguntas frecuentes con normalidad.
  - Si el usuario pide un asesor humano fuera de horario, el bot informa el horario de atención y deja el caso en cola para el siguiente turno hábil.
- **Estimación:** 3 puntos.
- **Responsable:** 

---

### Historia 9 —  Interactuar con el asistente desde WhatsApp

- **Estado:** Backlog — próximos sprints; fuera del alcance de Sprint 1.

Como aspirante, quiero escribirle al asistente desde WhatsApp sin instalar nada adicional.

- **Tareas:**
  - Configurar el número de WhatsApp Business y el proveedor (BSP, ej. Twilio) para el proyecto.
  - Conectar el webhook de WhatsApp con el backend/orquestador.
  - Probar el flujo de mensaje entrante → respuesta del bot → mensaje saliente.
- **Criterios de aceptación:**
  - Un usuario puede escribir al número de WhatsApp de TRAINING y recibir respuesta del bot en menos de 5 segundos.
- **Estimación:** 8 puntos *(incluye configuración de infraestructura externa).*
- **Responsable:** 

---

### Historia 10 —  Abrir chat flotante desde el sitio web

- **Estado:** En validación — seleccionada para Sprint 1.

Abrir chat flotante desde el sitio web
Como visitante del sitio web, quiero abrir un chat flotante para hacer mis preguntas.

- **Tareas:**
  - Desarrollar el widget de chat embebible (botón flotante + ventana de conversación).
  - Integrar el widget con el backend/orquestador.
  - Publicar el script de embebido en el sitio web de TRAINING (ambiente de pruebas primero).
  - Registrar la integración y probar el widget en el ambiente de pruebas del sitio web de TRAINING: apertura del chat, envío y recepción de mensajes con el backend y Gemini real, sin recargar la página.
  - Adjuntar la URL del ambiente, fecha y evidencia de la prueba, y registrar la validación del PO para cerrar HU10.
- **Criterios de aceptación:**
  - El widget aparece en el sitio y permite enviar/recibir mensajes con el bot sin recargar la página.
- **Estimación:** 5 puntos.
- **Responsable:** 

---

### Historia 11 — Continuar conversación entre WhatsApp y web sin perder contexto

- **Estado:** Backlog — próximos sprints; fuera del alcance de Sprint 1.

Como usuario, quiero continuar la misma conversación si cambio de WhatsApp al sitio web (o viceversa), sin repetir todo.

- **Tareas:**
  - Definir un identificador único de conversación/usuario que persista entre canales (ej. número de teléfono o correo como llave).
  - Diseñar el modelo de datos para asociar mensajes de distintos canales a una misma conversación.
  - Probar el escenario de continuidad entre canales.
- **Criterios de aceptación:**
  - Un usuario que se identifica igual en ambos canales (mismo teléfono/correo) puede continuar su conversación sin repetir la información ya dada.
- **Estimación:** 8 puntos *(mayor complejidad de modelado de datos).*
- **Responsable:** 

---

## Resumen de capacidad del sprint

| Historia | Puntos | Planificación | Estado |
|---|---:|---|---|
| HU1 | 5 | Sprint 1 | En validación |
| HU2 | 3 | Sprint 1 | En validación |
| HU3 | 3 | Sprint 1 | En validación |
| HU4 | 2 | Sprint 1 | En validación |
| HU10 | 5 | Sprint 1 | En validación |
| **Total seleccionado** | **18** | **Sprint 1** | **Aceptación final del PO pendiente** |
| HU5 | 8 | Próximos sprints | Backlog |
| HU6 | 2 | Próximos sprints | Backlog |
| HU7 | 5 | Próximos sprints | Backlog |
| HU8 | 3 | Próximos sprints | Backlog |
| HU9 | 8 | Próximos sprints | Backlog |
| HU11 | 8 | Próximos sprints | Backlog |
| **Total pendiente de planificar** | **34** | **Próximos sprints** | **Backlog** |
| **Total del backlog documentado** | **52** | Sprint 1 + próximos sprints | |

> Comparar los **18 puntos seleccionados para Sprint 1** con la velocidad/capacidad real del equipo y ratificar el alcance con el PO. Los **34 puntos restantes** se planificarán en próximos sprints. HU9 (WhatsApp) conserva sus requisitos en el backlog; el canal seleccionado para este sprint es HU10 (web).
