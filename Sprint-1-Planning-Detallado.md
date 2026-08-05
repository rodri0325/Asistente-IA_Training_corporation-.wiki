# Sprint 1 Planning — Detalle completo
## Asistente IA Comercial y Académico — TRAINING Corporation

> Historias tomadas del backlog (Épica 1: Atención conversacional básica, Épica 2: Canal WhatsApp y sitio web). Estimación en puntos de historia (escala Fibonacci: 1-2-3-5-8-13); ajustar según la métrica que use el equipo. 

---

### Historia 1 — Consultar precios de cursos
Como aspirante, quiero preguntarle al bot por los precios de un curso para decidir si me interesa.
- **Tareas:**
  - Definir estructura de datos del catálogo de cursos y precios.
  - Configurar la intención "consultar precio" en el motor de NLU/LLM.
  - Conectar el bot a la fuente de datos del catálogo.
  - Redactar y validar las respuestas base con el equipo comercial.
- **Criterios de aceptación:**
  - Dado "¿cuánto cuesta el curso de X?", el bot responde con el precio vigente en ≤ 5 segundos.
  - Si el curso no existe, el bot lo indica y ofrece escalar a un asesor.
- **Estimación:** 5 puntos.
- **Responsable:** 

---

### Historia 2 — Consultar fechas de inicio de cursos
Como aspirante, quiero preguntar las fechas de inicio de un curso para planificar mi inscripción.
- **Tareas:**
  - Agregar el campo "fecha de inicio" (y próximas cohortes) al catálogo.
  - Configurar la intención "consultar fecha/cohorte".
  - Manejar el caso de cursos con varias fechas disponibles (listar opciones).
- **Criterios de aceptación:**
  - Dado "¿cuándo empieza el curso de X?", el bot responde con la(s) próxima(s) fecha(s) disponible(s).
  - Si hay más de una cohorte abierta, el bot las lista y pregunta cuál interesa.
- **Estimación:** 3 puntos.
- **Responsable:** 

---

### Historia 3 — : Consultar requisitos de ingreso
Como aspirante, quiero consultar los requisitos de ingreso de un programa antes de aplicar.
- **Tareas:**
  - Cargar los requisitos de ingreso por curso/programa en la base de conocimiento.
  - Configurar la intención "consultar requisitos".
  - Definir respuesta de fallback si el requisito varía por caso (ej. validación de estudios previos).
- **Criterios de aceptación:**
  - Dado "¿qué necesito para entrar al curso de X?", el bot lista los requisitos oficiales.
  - Si el requisito depende de una evaluación individual, el bot ofrece escalar a un asesor.
- **Estimación:** 3 puntos.
- **Responsable:** 

---

### Historia 4 —Consultar modalidades disponibles
 Como aspirante, quiero preguntar por modalidades (presencial/virtual) disponibles.
- **Tareas:**
  - Etiquetar cada curso con su(s) modalidad(es) disponibles en el catálogo.
  - Configurar la intención "consultar modalidad".
- **Criterios de aceptación:**
  - Dado "¿el curso de X es virtual o presencial?", el bot responde con la(s) modalidad(es) reales.
- **Estimación:** 2 puntos.
- **Responsable:** 

---

### Historia 5 —  Consultar horario de clases vía WhatsApp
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
Abrir chat flotante desde el sitio web
Como visitante del sitio web, quiero abrir un chat flotante para hacer mis preguntas.
- **Tareas:**
  - Desarrollar el widget de chat embebible (botón flotante + ventana de conversación).
  - Integrar el widget con el backend/orquestador.
  - Publicar el script de embebido en el sitio web de TRAINING (ambiente de pruebas primero).
- **Criterios de aceptación:**
  - El widget aparece en el sitio y permite enviar/recibir mensajes con el bot sin recargar la página.
- **Estimación:** 5 puntos.
- **Responsable:** 

---

### Historia 11 — Continuar conversación entre WhatsApp y web sin perder contexto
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

| Historia | Puntos |
|---|---|
| 1 | 5 |
| 2 | 3 |
| 3 | 3 |
| 4 | 2 |
| 5 | 8 |
| 6 | 2 |
| 7 | 5 |
| 8 | 3 |
| 9 | 8 |
| 10 | 5 |
| 11 | 8 |
| **Total** | **52** |

>  Comparar el total (52 puntos) contra la velocidad/capacidad real del equipo. Si supera la capacidad disponible para Sprint 1, priorizar primero las historias 1, 2, 3, 9 y 10 (dan un MVP navegable de FAQ + canal web), y mover el resto (5, 7, 8, 11) a Sprint 2.
