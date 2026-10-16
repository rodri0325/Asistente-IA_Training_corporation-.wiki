# Pruebas Automáticas de Software

# Protocolo de pruebas de usabilidad
Protocolo para evaluar con usuarios reales el widget web del asistente, siguiendo el enfoque HDD de la clase: hipótesis → tareas → preguntas → criterios medibles. Es una prueba moderada, presencial, de unos 35 minutos por participante. Reemplazar \[CURSO\] por un curso del catálogo real de TRAINING.

## 1. Objetivo

Evaluar si los aspirantes pueden completar las tareas principales del asistente sin ayuda ni frustraciones, y verificar si los ajustes pedidos tras la prueba del prototipo (Sprint 0) resolvieron los problemas detectados.

## 2. Participantes

| Perfil | Cantidad | Criterio de inclusión |
| --- | --- | --- |
| Aspirante | 3–4 | Persona que consideraría estudiar un curso de formación; sin conocimiento previo del asistente |

Se recomienda que no sean los mismos 4 participantes de Sprint 0, para evitar el efecto de aprendizaje.

## 3. Tareas, hipótesis y preguntas

Cada tarea sigue la cadena de la clase: hipótesis → tarea → preguntas → criterios. Las tareas se leen como escenarios realistas y dicen qué lograr, sin indicar cómo hacerlo. Todos los participantes son aspirantes y hacen A1–A5 en el widget web. El asistente solo cuenta con el catálogo de cursos y su información (precio, fechas, modalidad, requisitos); WhatsApp queda fuera de esta ronda.

**Preguntas previas (a todos, antes de las tareas)**

1. ¿Sueles preguntar por cursos o inscripciones a través de un chat en un sitio web? ¿Cómo te ha ido?
2. Cuando buscas información sobre un curso, ¿qué es lo más importante para ti?

### A1 · Consultar el precio de un curso (aspirante)

- **Hipótesis:** Si el asistente ofrece una invitación visible a chatear con opciones rápidas y responde el precio desde el catálogo, entonces los aspirantes encontrarán el precio sin ayuda, lo que resultará en ≥ 85 % de éxito, ≤ 3 interacciones y una respuesta en ≤ 5 s. *Base: el Participante 1 de Sprint 0 tardó en notar la burbuja; requisitos de la Wiki (≤ 3 interacciones, ≤ 5 s).*
- **Tarea:** «Estás pensando en estudiar \[CURSO\] y quieres saber cuánto cuesta. Averígualo.»
- **Éxito si:** informa el precio correcto según el catálogo, sin ayuda.
- **Preguntas durante la tarea:** ¿Qué esperabas ver para empezar a preguntar? ¿Qué estás buscando ahora? ¿Qué te parece la respuesta que recibiste?
- **Preguntas posteriores:** ¿Cómo describirías la facilidad para conseguir el precio? ¿Hubo algo que te hizo dudar?
- **Criterios:** éxito sin ayuda ≥ 85 %; ≤ 3 interacciones; respuesta del bot ≤ 5 s; satisfacción (1–5) ≥ 4,0.

### A2 · Consultar fechas de inicio y modalidad (aspirante)

- **Hipótesis:** Si el asistente responde fecha de inicio y modalidad en la misma conversación (y lista las cohortes cuando hay varias), entonces los aspirantes no tendrán que preguntar lo mismo dos veces, lo que resultará en ≥ 85 % de éxito y ≤ 3 interacciones. *Base: el Participante 2 de Sprint 0 esperaba recibir más información (el horario) sin preguntarla aparte; criterio de aceptación de la Historia 2.*
- **Tarea:** «Quieres saber cuándo empieza ese curso y si lo puedes tomar desde tu casa.»
- **Éxito si:** informa la(s) fecha(s) de inicio y la(s) modalidad(es) correctas.
- **Preguntas durante la tarea:** ¿Qué información esperabas recibir? ¿Qué harías si no encontraras la fecha?
- **Preguntas posteriores:** ¿Te faltó algún dato para decidir? ¿Cuál?
- **Criterios:** éxito sin ayuda ≥ 85 %; ≤ 3 interacciones; mediana de tiempo ≤ 2 min; satisfacción ≥ 4,0.

### A3 · Consultar requisitos de ingreso (aspirante)

- **Hipótesis:** Si el asistente lista los requisitos oficiales y ofrece un asesor cuando dependen de una evaluación individual, entonces los aspirantes sabrán qué necesitan para aplicar sin contactar a nadie más, lo que resultará en ≥ 90 % de suficiencia. *Base: criterio de aceptación de la Historia 3; ejemplo de criterio de suficiencia (90 %) de la clase.*
- **Tarea:** «Antes de aplicar, necesitas saber qué requisitos te piden para entrar.»
- **Éxito si:** informa los requisitos correctos o reconoce que dependen de una evaluación individual.
- **Preguntas durante la tarea:** ¿Qué esperabas encontrar? ¿Qué harías si no estuvieras seguro de cumplir un requisito?
- **Preguntas posteriores:** Con tus palabras, ¿qué necesitas para entrar al curso? *(comprobación de suficiencia)*
- **Criterios:** ≥ 90 % identifica correctamente los requisitos; dato correcto 100 %; ≤ 3 interacciones; satisfacción ≥ 4,0.

### A4 · Comparar dos cursos (aspirante)

- **Hipótesis:** Si el asistente responde en una misma conversación el precio y la fecha de inicio de dos cursos, entonces los aspirantes podrán compararlos sin iniciar una consulta aparte por curso, lo que resultará en ≥ 85 % de éxito y ≤ 4 interacciones. *Base: supuesto de diseño, porque el catálogo tiene precio y fechas por curso (Historias 1 y 2); la Wiki fija ≤ 3 interacciones para una consulta simple y esta combina dos. No hay evidencia previa de Sprint 0.*
- **Tarea:** «Estás dudando entre \[CURSO 1\] y \[CURSO 2\]. Averigua cuál es más económico y cuál empieza primero.»
- **Éxito si:** informa correctamente el precio y la fecha de inicio de ambos cursos y señala cuál es más económico y cuál empieza primero.
- **Preguntas durante la tarea:** ¿Cómo piensas obtener la información de los dos cursos? ¿Qué estás pensando ahora?
- **Preguntas posteriores:** ¿Cómo describirías la facilidad para comparar los cursos? ¿Qué información adicional habrías querido para decidir?
- **Criterios:** éxito sin ayuda ≥ 85 %; dato correcto 100 %; ≤ 4 interacciones; satisfacción (1–5) ≥ 4,0.

### A5 · Preguntar algo que no está en el catálogo (aspirante)

- **Hipótesis:** Si el asistente reconoce que no tiene una información y lo dice con claridad en lugar de inventarla, entonces los aspirantes entenderán que deben buscarla por otro medio, lo que resultará en 0 respuestas inventadas y ≥ 90 % de suficiencia. *Base: el asistente solo cuenta con el catálogo de cursos; la Wiki define el fallback (respuesta por defecto cuando el bot no entiende) y pide que el bot indique cuándo un curso no existe (Historia 1).*
- **Tarea:** «Quieres saber \[DATO QUE NO ESTÁ EN EL CATÁLOGO, p. ej. si \[CURSO\] ofrece algún descuento\]. Averígualo.» Antes de la sesión, elegir un dato que se confirme que no está en la base de conocimiento.
- **Éxito si:** concluye correctamente que el asistente no tiene esa información y no toma como cierto ningún dato inventado.
- **Preguntas durante la tarea:** ¿Qué esperabas que respondiera? ¿Qué harías si el asistente no te puede ayudar con esto?
- **Preguntas posteriores:** Con tus palabras, ¿qué te dijo el asistente sobre eso? ¿Qué tan confiable te pareció esa respuesta y por qué?
- **Criterios:** 0 respuestas con datos inventados (cada caso se registra como defecto crítico); suficiencia ≥ 90 %; satisfacción registrada, sin meta, porque el asistente no puede resolver la consulta.

Se evitan preguntas con sesgo como «¿Te pareció fácil?»; se usa «¿Cómo describirías la facilidad de uso?».

## 4. Criterios de evaluación

Basados en ISO 9241-11 (eficacia, eficiencia, satisfacción) y el criterio de suficiencia visto en clase.

| Dimensión | Métrica | Cómo se mide | Meta |
| --- | --- | --- | --- |
| Eficacia | Tasa de éxito sin ayuda por tarea | Observador: sin ayuda / con una pista / no completó | ≥ 85 % |
| Eficacia | Exactitud del dato entregado | Comparación con el catálogo real | 100 %; toda discrepancia es un defecto |
| Eficiencia | Tiempo por tarea | Cronómetro | Mediana ≤ 2 min en A1–A3 |
| Eficiencia | Interacciones (mensajes del usuario) | Conteo en la grabación | ≤ 3 en A1–A3 |
| Eficiencia | Tiempo de respuesta del bot | Cronómetro | ≤ 5 s |
| Errores | Reformulaciones, fallbacks, clics erróneos | Conteo por tarea | ≤ 1 por tarea en promedio |
| Satisfacción | Calificación 1–5 tras cada tarea (1 = muy confuso, 5 = muy claro) | Pregunta inmediata | Promedio ≥ 4,0; toda nota ≤ 2 se analiza |
| Suficiencia | Entiende qué pasó y qué sigue | Pregunta de comprobación tras A3 y A5 | ≥ 90 % correcto |

Las metas son propuestas del equipo, tomadas de los requisitos de la Wiki y de los ejemplos de la clase; deben validarse con el PO. Una hipótesis queda validada si cumple todas sus metas, parcialmente validada si cumple al menos una, y no validada en los demás casos.

## 5. Procedimiento y registro

| Minutos | Actividad |
| --- | --- |
| 0–5 | Guion de introducción y consentimiento |
| 5–8 | Preguntas previas |
| 8–28 | Tareas, con calificación 1–5 tras cada una |
| 28–35 | Preguntas posteriores |

**Guion de introducción:** «Vas a probar un asistente virtual de TRAINING. Te pediré que cumplas algunas tareas como si fueras un usuario real. No hay respuestas correctas o incorrectas: lo que se evalúa es el asistente, no tú. Por favor piensa en voz alta.»

**Reglas del moderador:** no explica cómo hacer la tarea; da una sola pista tras \~3 min sin avance (la tarea queda «con pista»); usa preguntas abiertas y neutras. Los resultados se reportan con códigos (P1, P2…).

Hoja de registro, una fila por participante y tarea:

| Participante | Perfil | Dispositivo | Tarea | Resultado | Tiempo (s) | Interacciones | Errores | Dato correcto | Satisfacción (1–5) | Comentario |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P1 |  |  |  |  |  |  |  |  |  |  |


# Desarrollo MVP V2
## 1. Resumen
 
| Objetivo del sprint | Estado | Dónde está |
| --- | --- | --- |
| Plugin PHP para conectar el widget con el WordPress de TRAINING | Hecho y probado en local; **no desplegado** en el sitio de TRAINING según la documentación del repo | `wordpress-plugin/`, `widget/`, `backend/chat-access.js` |
| Catálogo real de TRAINING (tomado de su página web) | Hecho en el archivo, **sin commit**; con datos incompletos (ver sección 3) | `backend/data/catalogo_cursos.json` |
| Conexión con SharePoint | **Movida al Sprint 3** (acordado con el PO); no hay código de SharePoint en el repo | — |
| Chat de WhatsApp con Meta for Developers | Código y guía hechos; **no se pudo conectar** por la autenticación de empresa que pidió Meta | `backend/whatsapp.js`, `docs/whatsapp-meta.md` |
 
Commits del sprint: `f7c330d` (integrar WordPress y WhatsApp), `1b34311` (presentación y consultas de WordPress) y `c5275b7` (guía de instalación). El cambio del catálogo está en el árbol de trabajo, sin commit.
 
## 2. Plugin de WordPress (PHP) y conexión del widget
 
### Qué hace
 
El plugin **TRAINING Asistente IA** (versión 0.2.0) muestra la burbuja de chat en las páginas públicas de un WordPress y la conecta con el backend Node.js del proyecto. El plugin solo sirve el widget; el navegador envía las preguntas directamente al backend, que consulta Gemini y el catálogo.
 
Requisitos declarados: WordPress 6.3 o superior y PHP 7.4 o superior.
 
### Piezas
 
| Pieza | Función |
| --- | --- |
| `wordpress-plugin/training-asistente-ia.php` | Plugin principal: página de ajustes y carga del widget |
| `wordpress-plugin/uninstall.php` | Borra solo la configuración del plugin al desinstalarlo |
| `wordpress-plugin/readme.txt` | Instrucciones de instalación y preguntas frecuentes |
| `widget/embed.js`, `widget.html`, `widget.css` | Widget empaquetable; usa Shadow DOM para aislarse de los estilos del tema |
| `scripts/build-widget.js` | Compila el widget a un único `training-chat.js` con esbuild |
| `scripts/package-wordpress.js` | Genera `build/training-asistente-ia.zip` (4 archivos) |
| `backend/chat-access.js` | Autoriza orígenes (CORS) y limita las consultas a `/chat` |
 
### Comportamiento del plugin
 
- Agrega **Ajustes → Asistente TRAINING**, con dos opciones: activar la burbuja y la URL base del backend (sin `/chat`).
- El chat permanece oculto hasta guardar una URL válida y marcar la casilla de activación.
- Valida la URL: exige HTTPS; HTTP solo se admite para `localhost`, `127.0.0.1` o `[::1]`; rechaza usuario, contraseña, parámetros y fragmentos. Si la URL es inválida, deshabilita el widget y muestra un error.
- Carga el script con `defer` en el pie de página y le pasa la URL mediante `window.TrainingChatConfig`.
- Muestra en el panel el origen del sitio que debe añadirse a `ALLOWED_ORIGINS` en el backend.
- Las claves de Gemini y Meta no se guardan en el plugin ni en el JavaScript del navegador.
### Cambios en el backend para soportar el widget
 
- `backend/chat-access.js` (nuevo): valida el origen de cada solicitud contra `ALLOWED_ORIGINS`, responde las solicitudes previas (OPTIONS) y limita `/chat` a 30 preguntas por minuto por IP, en memoria.
- `backend/asistente.js` (nuevo): servicio de Gemini compartido por el chat web y WhatsApp.
- `backend/app.js`: conecta `/chat`, `/webhook` y los archivos estáticos.
### Demostración local
 
Se creó una demo de WordPress que no requiere instalar PHP, WordPress ni base de datos: `INICIAR-WORDPRESS.cmd` o `npm run wordpress:demo` levantan WordPress 6.8.3 con PHP 8.3 y SQLite (WordPress Playground), activan el plugin y cargan un tema de portada (`wordpress-demo-theme/`). Ese tema no forma parte del ZIP del plugin. En modo `--mock` las respuestas son simuladas (`scripts/demo-responder.js`).
 
### Pruebas reportadas
 
Según `docs/verificacion-wordpress.md` (13 de octubre de 2026): 67 pruebas Node, 11 pruebas de navegador con Playwright y Edge, y 54 aserciones en cada versión de PHP (7.4 y 8.3), todas aprobadas. Cubren, entre otras, CORS, HTML malicioso mostrado como texto, aislamiento frente a estilos del tema, vista móvil y apagado/reactivación desde los ajustes.
 
Esas cifras corresponden al catálogo anterior de 14 cursos. Con el catálogo nuevo cambian (sección 6).
 
## 3. Catálogo real de TRAINING
 
### Qué cambió
 
`backend/data/catalogo_cursos.json` pasó de **14 cursos simulados a 31 cursos** de TRAINING. Se añadieron los campos `categoria`, `duracion_horas` y `notas`.
 
| Categoría | Cursos |
| --- | --- |
| Seguridad y Salud en el Trabajo | 6 |
| Fundamentos de las normas ISO | 4 |
| Desarrollo de Competencias | 4 |
| Gestión de Activos | 4 |
| Gestión Ambiental | 3 |
| Regulatorio para el Sector Eléctrico | 3 |
| Verificación y Mejora | 3 |
| Diplomados | 2 |
| Emergencias | 2 |
 
Modalidades: 20 cursos presencial y virtual, 9 solo presencial y 2 solo virtual.
 
### Qué datos tiene cada curso
 
| Campo | Cursos con dato (de 31) |
| --- | --- |
| Nombre y categoría | 31 |
| Modalidades | 31 |
| Duración en horas | 31 |
| Precio | **1** (Diplomado en Sostenibilidad, 1.390.000 COP más IVA) |
| Fechas de inicio | **0** |
| Requisitos | **1** (el mismo diplomado: «Ninguno») |
| Duración en semanas | **0** |
 
El diplomado de Sostenibilidad indica en sus notas que el brochure habla de una cohorte de 2025 y que no se confirmó una fecha vigente. El de Gestión de Activos anota que el precio y las fechas no aparecen en la imagen de origen.
 
### Fuente
 
El equipo indica que el catálogo se tomó de la página web de TRAINING. El repositorio no registra la fuente ni la fecha de extracción; las notas de dos cursos mencionan un brochure y una imagen. Conviene dejar la fuente y la fecha por escrito y validarlas con el PO.
 
### Cómo se actualiza
 
Sigue siendo un archivo JSON estático: se edita y se reinicia el servicio. No hay actualización automática; esa era la función prevista para SharePoint (sección 4).
 
## 4. SharePoint pasa al Sprint 3
 
Se acordó con el PO mover la conexión con SharePoint al Sprint 3. En el repositorio no hay código ni configuración de SharePoint: la documentación solo lo menciona como fuera de alcance («SharePoint automático y OCR quedan para después»). Hasta entonces, el catálogo se mantiene a mano.
 
Antes de empezar en el Sprint 3 hay que definir qué se leerá de SharePoint (por ejemplo, el catálogo o documentos de cursos), quién da los permisos y cómo se reemplazará el JSON actual.
 
## 5. WhatsApp con Meta for Developers
 
### Qué se hizo
 
- `backend/whatsapp.js`: webhook de la WhatsApp Cloud API. `GET /webhook` verifica la conexión con Meta; `POST /webhook` valida la firma HMAC con el secreto de la app, responde de inmediato y procesa los mensajes en segundo plano.
- Control de duplicados, cola por remitente, límite de 100 mensajes pendientes y respuestas de hasta 4096 caracteres.
- Mensajes que no son de texto reciben una orientación sin consultar a la IA.
- Comparte con el chat web el servicio de Gemini y el catálogo.
- Guía paso a paso en `docs/whatsapp-meta.md` y variables en `.env.example`.
- 22 pruebas con Meta y Gemini simulados.
### Qué no se logró
 
**No se pudo conectar con Meta.** Según el equipo, la cuenta de Meta for Developers pidió autenticaciones de empresa que no fue posible completar. Por eso no hay app de Meta creada, ni credenciales reales, ni mensajes enviados a un teléfono. En el archivo `.env` del zip, las variables de WhatsApp tienen valores de relleno de 1 carácter. La propia documentación del repo marca la demo de extremo a extremo como **pendiente**.
 
El código está probado solo contra respuestas simuladas, así que no acredita que la integración funcione con Meta real.
 
### Para decidir
 
Si WhatsApp se retoma en el Sprint 3, hay que confirmar con el PO si TRAINING puede completar la verificación de empresa que pide Meta. Esa verificación debe consultarse en el panel de Meta; este documento no la describe porque no consta en el repositorio.
 
## 6. Estado de las pruebas con el catálogo nuevo
 
Ejecuté las 67 pruebas Node del repositorio:
 
| Catálogo | Resultado |
| --- | --- |
| 14 cursos simulados (último commit) | 67 aprobadas, 0 fallidas |
| 31 cursos reales (árbol de trabajo actual) | 58 aprobadas, **9 fallidas** |
 
Las 9 fallas están en `tests/demo-responder.test.js` y en el simulador de la demo (`scripts/demo-responder.js`). Esas pruebas y los alias del simulador siguen apuntando a los cursos antiguos (Excel, Python, Power BI, etc.). El simulador, además, muestra respuestas como «Duración: null semanas» o «Precio: 0 null» cuando falta un dato. No ejecuté las pruebas de PHP ni las de navegador.
 
Es probable que la portada de la demo también quede vacía, porque `wordpress-demo-theme/functions.php` exige que los tres cursos destacados tengan `duracion_semanas` numérico y ningún curso nuevo lo tiene. Esto lo deduzco del código; no lo probé.
 
## 7. Pendientes y riesgos antes del Sprint 3
 
| Asunto | Detalle |
| --- | --- |
| Catálogo sin commit | El cambio está solo en el árbol de trabajo; hay que commitearlo |
| Datos incompletos | 30 de 31 cursos sin precio, 31 sin fechas de inicio y 30 sin requisitos. Con esto el asistente no puede responder precio, fechas ni requisitos de casi ningún curso |
| Textos desactualizados | El prompt de `backend/asistente.js` dice «catálogo ficticio de prueba»; `public/index.html` y `public/chat.html` muestran «Datos ficticios»; el panel y el `readme.txt` del plugin dicen que el catálogo es de demostración; el README y `docs/sprint-1.md` siguen hablando de 14 cursos simulados |
| Pruebas de la demo | Actualizar las 9 pruebas y los alias del simulador al catálogo nuevo |
| Instrucciones del modelo | El prompt está redactado para fechas y precios; hay que revisarlo para cursos con datos `null` y comprobar con Gemini real que no los invente |
| Despliegue | El plugin no está instalado en el sitio de TRAINING según la documentación; falta un backend con HTTPS y su origen en `ALLOWED_ORIGINS` |
| Seguridad | El `.env` incluido en el zip contiene una clave de Gemini con valor real. Está excluido de Git, pero se compartió dentro del archivo: conviene regenerarla y no volver a adjuntar `.env` |
| SharePoint | Definir alcance y permisos al iniciar el Sprint 3 |
| WhatsApp | Decidir con el PO si se retoma y qué requiere la verificación de empresa |