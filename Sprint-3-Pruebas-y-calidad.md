# Pruebas y calidad del Sprint 3

Fecha: 4 de noviembre de 2026. Código: b93830c. Entorno: Windows, Node.js 24.11.1, Nuxt 4.5.2 y Vue 3.5.43. La verificación documental utilizó la app local, sin claves ni llamadas reales a Gemini/Meta.

## Resultados automatizados ejecutados

| Verificación | Resultado | Alcance |
| --- | --- | --- |
| Node test runner | 68 aprobadas, 0 fallidas, 0 omitidas; 960,1514 ms en esta ejecución | Contratos HTTP, catálogo/reglas, historial, acceso, errores y webhook con proveedores simulados |
| ESLint | Código de salida 0, sin errores | Backend y tests incluidos en el comando actual |
| Nuxt typecheck | Código de salida 0 | Comprobación de tipos del frontend |
| Compilación de producción | No ejecutada en esta revisión documental | El arranque de desarrollo no sustituye el build |
| Integración real con Gemini/Meta | No ejecutada en esta revisión | Requiere credenciales, entorno autorizado y evidencia |

Evidencias: [Node TAP](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/evidence/node-tests.tap), [lint](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/evidence/lint.txt), [tipos](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/evidence/typecheck.txt) e [inventario y ejemplos del catálogo](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/evidence/catalogue-and-examples.json).

Las 68 pruebas son el total que informa el ejecutor, incluidos subcasos. No se suman las 45 entradas superiores del TAP a ese total. No se calculó cobertura porcentual. Una primera ejecución restringida produjo EACCES al conectar a sus propios puertos; se repitió con acceso local y el resultado válido es el de la tabla.

## Casos funcionales recorridos durante la documentación

Estos recorridos los ejecutó el asistente de documentación; no son nuevas sesiones de usabilidad con participantes.

| Caso | Acción | Resultado observado | Estado |
| --- | --- | --- | --- |
| F01 | Abrir inicio y localizar el asistente | Navegación y botón disponibles | Aprobado local |
| F02 | Abrir chat y consultar precio de Trabajo Seguro en Alturas | Respuesta de 1.900.000 COP antes de IVA desde JSON | Aprobado contra catálogo, sin validar precio oficial |
| F03 | Preguntar ¿Y la modalidad? | Conserva el curso y comunica modalidad no especificada; muestra enlace WhatsApp | Aprobado local |
| F04 | Cerrar con Escape y abrir menú móvil 390 × 844 | Chat se cierra; menú muestra secciones | Aprobado local |
| F05 | Buscar 55001 en Servicios | Cuatro resultados de servicios | Aprobado local |
| F06 | Agregar auditoría ISO 55001 y abrir cotización | Un servicio seleccionado, visible en formulario | Aprobado local |
| F07 | Enviar formulario sin nombre, correo ni consentimiento | Tres avisos; no se envía una solicitud externa | Aprobado local |
| F08 | Consultar próxima cohorte de gestión de activos | Tipo Formación y mensaje prellenados | Aprobado local |
| F09 | Solicitar cursos de Gestión de Activos y luego otra consulta | La lista de 1870 caracteres hace inválido el historial posterior | Fallido, D01 |
| F10 | Abrir el chat en escritorio 1265 × 712 | La cabecera fija del sitio tapa parte superior del panel | Fallido visual, D03 |
| F11 | Preguntar por descuentos de Trabajo Seguro en Alturas al servicio local | Devuelve ficha de otros datos; no contesta explícitamente sobre descuento | Fallido semántico, D02 |
| F12 | Abrir la IP pública registrada en la Wiki | El navegador agotó el tiempo de conexión | No verificado; requiere nueva comprobación |

Capturas: [inicio](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/images/01-inicio.png), [precio móvil](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/images/04-chat-movil.png), [seguimiento](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/images/05-seguimiento-whatsapp.png), [búsqueda](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/images/07-buscar-servicios.png), [formulario](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/images/09-validacion-formulario.png) y [error de historial](https://raw.githubusercontent.com/wiki/rodri0325/Asistente-IA_Training_corporation-/assets/sprint-3/images/11-error-contexto.png).

## Casos diseñados para completar la aceptación

| ID | Precondición y acción | Resultado esperado | Estado |
| --- | --- | --- | --- |
| R01 | Catálogo aprobado; preguntar precio vigente por curso | Precio, moneda e impuestos correctos; registrar latencia individual y criterio de 5 s | Pendiente PO/proveedor real |
| R02 | Curso con varias fechas; preguntar próximas cohortes | Solo fechas no pasadas, todas las opciones y pregunta de preferencia | Pendiente real |
| R03 | Curso sin requisitos o con evaluación individual | Reconocer ausencia y ofrecer contacto sin inventar condiciones | Pendiente con datos aprobados |
| R04 | Curso desconocido y dato no existente | Aclaración o ausencia explícita; no sustituir por otra ficha | Pendiente tras D02 |
| R05 | Comparar precio y fecha de dos cursos | Responder ambos cursos correctamente o pedir aclaración | Pendiente |
| R06 | Historial con respuesta extensa y suma mayor de 4000 caracteres | Recorte coherente y conversación recuperable, sin 400 persistente | Pendiente tras D01 |
| R07 | Interrumpir API durante una consulta | Error visible, pregunta recuperada y reintento exitoso al restaurarla | Pendiente en frontend actual |
| R08 | Receptor del formulario configurado; datos de prueba autorizados | Confirmación solo después de entrega; receptor registra una solicitud | Pendiente de receptor |
| R09 | URL pública y proveedor disponibles; pruebas desde red externa | Sitio, chat y formulario funcionan; registrar commit, URL, HTTPS y captura | Pendiente |
| R10 | 10 variantes por intención de HU7 | Al menos 90 % identificadas correctamente; guardar cada pregunta y resultado | Pendiente |
| R11 | Meta habilitado si se reactiva HU9 | Mensaje real, respuesta y latencia menores de 5 s según criterio original | Fuera de alcance actual |

Cada ejecución debe registrar ID, fecha, responsable, commit, URL, datos de entrada, esperado, observado, tiempo, evidencia y resultado. La aceptación del PO se registra por separado. Los tiempos de tarea de usabilidad no equivalen al tiempo de respuesta del bot.

[Índice del Sprint 3](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Indice) · [Página principal del sprint](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3)
