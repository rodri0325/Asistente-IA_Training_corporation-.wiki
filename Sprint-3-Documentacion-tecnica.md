# Documentación técnica del producto Sprint 3

Actualización: 4 de noviembre de 2026. Base revisada: `b93830c5bf8d919d23419e0eaefd8fe025ad9b13`. Rama integrada: `main`; trabajo documental local: `docs/sprint-3-documentacion`.

## Propósito y alcance

El producto integra el sitio corporativo de TRAINING con un asistente de cursos. La interfaz está en Nuxt 4, Vue 3 y TypeScript. Express procesa el chat y conserva el webhook de WhatsApp. El catálogo se mantiene en JSON. El sitio permite explorar servicios, preparar solicitudes de cotización, consultar diplomados y acceder a canales de contacto.

La versión documentada es la de [rodri0325](https://github.com/rodri0325/Asistente-IA_Training_corporation-). [AmazingJuan/training](https://github.com/AmazingJuan/training), commit `50e4cbc`, se revisó como referencia del sitio, pero contiene funciones y una estructura diferentes y no incluye el chat integrado. No se mezclaron sus prestaciones con esta entrega.

El plugin PHP y la demo de WordPress pertenecen a `sprint-2-mvp`. En `main` fueron reemplazados por `training-main/`. No ejecutar los antiguos comandos `wordpress:demo` ni `package:wordpress` para iniciar Sprint 3.

## Arquitectura y responsabilidades

```mermaid
flowchart TD
  U[Visitante] --> N[Interfaz Nuxt y componente ChatWidget]
  N -->|POST /chat| E[Backend Express]
  E --> C[Catálogo JSON y reglas deterministas]
  E -->|Cuando las reglas no resuelven| G[Gemini API]
  G --> E
  E --> N
  N -->|Formulario| F[POST /api/contacto en Nuxt]
  F -->|Si está configurado| W[Webhook de recepción de solicitudes]
  N -->|Enlace manual| A[WhatsApp del equipo]
  M[Meta Cloud API opcional] -->|Webhook firmado| E
```

| Componente | Responsabilidad | Archivo |
| --- | --- | --- |
| Sitio Nuxt | Páginas, navegación y contenido corporativo | `training-main/app/` |
| Chat Vue | Mensajes, estados de espera, historial reciente y enlace a WhatsApp | `training-main/app/components/ChatWidget.vue` |
| API Express | Validación de solicitudes y contratos de chat/webhook | `backend/app.js` |
| Asistente | Reglas de catálogo y consulta a Gemini | `backend/asistente.js` |
| Acceso | CORS y cuota por IP | `backend/chat-access.js` |
| Canal Meta | Verificación, firma, colas y deduplicación en memoria | `backend/whatsapp.js` |
| Formulario | Validación y reenvío al receptor configurado | `training-main/server/api/contacto.post.ts` |
| Cotización | Selección local de servicios, sin pago | `training-main/app/composables/useQuote.ts` |

## Flujo de consulta y contexto

El navegador envía `{"mensaje":"pregunta","historial":[{"role":"user","text":"mensaje anterior"}]}` a `/chat`. El mensaje admite de 1 a 1000 caracteres. El historial es opcional, acepta hasta 8 elementos, cada uno de hasta 1000 caracteres y como máximo 4000 caracteres acumulados. El cuerpo JSON tiene un límite de 8 KB.

El componente toma los últimos 8 mensajes de usuario/asistente; no incluye los mensajes de error. El backend puede reconocer el curso en una intervención previa del usuario. Esta continuidad funciona dentro de la conversación web y no constituye persistencia ni continuidad entre WhatsApp y web.

Primero se intenta resolver la categoría solicitada y después un curso por nombre normalizado. Para un curso reconocido, precio, modalidad, requisitos y duración pueden responderse directamente desde JSON. Fechas y solicitudes de información completa pasan al proveedor. Las consultas generales restantes también requieren Gemini. Por eso algunas preguntas funcionan sin clave y otras devuelven 503.

El catálogo completo se incluye en las instrucciones de las solicitudes al proveedor. No hay entrenamiento propio, embeddings ni base vectorial en esta implementación. Gemini dispone de 60 segundos de espera y el navegador de 70 segundos. Son límites técnicos; no demuestran cumplimiento del criterio original de respuesta en 5 segundos.

Respuesta exitosa: `{"respuesta":"texto"}`. Puede añadirse `"accion":"whatsapp"` cuando el sistema reconoce una solicitud de inscripción o falta de información. El frontend muestra el enlace corporativo. No se transfiere el historial ni se registra automáticamente una matrícula.

## Contrato de errores

| Código | Significado |
| --- | --- |
| 400 | Pregunta, historial o JSON inválido |
| 403 | Origen o solicitud previa no permitidos |
| 405 | Método distinto de POST/OPTIONS en chat |
| 413 | Cuerpo demasiado grande |
| 415 | Tipo de contenido incorrecto |
| 429 | Cuota local o cuota del proveedor agotada |
| 502 | Fallo de conexión, proveedor o respuesta incompleta |
| 503 | Clave ausente o proveedor temporalmente no disponible |
| 504 | Se agotó el tiempo de espera del proveedor |

## Datos y actualización del catálogo

El inventario revisado contiene **84 cursos y 9 categorías**. Los 84 tienen precio numérico y duración en horas, 30 tienen alguna fecha registrada, 41 tienen modalidades y ninguno tiene una lista no vacía de requisitos. Tener un campo lleno no acredita vigencia, fuente comercial ni aceptación del PO; las fechas registradas pueden haber vencido.

El catálogo del asistente (`backend/data/catalogo_cursos.json`), los diplomados de la página (`training-main/app/data/courses.ts`) y los servicios (`training-main/app/data/services.ts`) son fuentes distintas. Debe comprobarse su consistencia antes de publicar. El prompt todavía identifica los datos como catálogo ficticio de prueba.

Para actualizar: conservar una copia o commit anterior, registrar fuente y aprobación del PO, editar los campos, validar JSON y sus tipos, ejecutar las pruebas y reiniciar Express. Cambios en páginas Vue o datos TypeScript requieren reconstruir Nuxt. SharePoint no sincroniza el catálogo: el enlace de intranet es un acceso externo.

## Configuración y ejecución local

Requisito declarado del backend: Node.js 22.13 o superior. La revisión se realizó con Node.js 24.11.1. Instale dependencias en la raíz con `npm.cmd ci` y en `training-main` con la versión de pnpm compatible con el lockfile. El repositorio usa `pnpm.onlyBuiltDependencies`; pnpm 11 avisa que esa configuración fue movida y dejó pendientes scripts de esbuild durante esta revisión. Registrar y resolver la versión de pnpm utilizada antes de exigir una instalación reproducible.

```powershell
npm.cmd ci
corepack pnpm --dir training-main install --frozen-lockfile
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Complete `GEMINI_API_KEY` localmente sin compartir su valor. Revise que `GEMINI_MODEL` esté disponible para la cuenta. El valor por defecto del código es `gemini-3.6-flash`; su funcionamiento real no se acreditó en esta revisión.

Terminal del backend:

```powershell
$env:ALLOWED_ORIGINS = "http://127.0.0.1:3000,http://localhost:3000"
npm.cmd start
```

Terminal del sitio:

```powershell
npm.cmd run dev
```

Abra `http://127.0.0.1:3000`. Express escucha en `127.0.0.1:5000`. Para la documentación se usó un arranque aislado sin claves: no se efectuaron llamadas reales a Gemini ni Meta.

| Variable | Entorno | Uso |
| --- | --- | --- |
| GEMINI_API_KEY | Backend privado | Credencial del proveedor |
| GEMINI_MODEL | Backend | Modelo habilitado para la cuenta |
| ALLOWED_ORIGINS | Backend | Orígenes exactos autorizados |
| PORT | Backend | Puerto de escucha; predeterminado 5000 |
| NUXT_PUBLIC_CHAT_API_URL | Nuxt público | Base del backend; en producción vacía utiliza /chat del mismo origen |
| NUXT_PUBLIC_SITE_URL | Nuxt público | URL canónica del sitio |
| NUXT_CONTACT_WEBHOOK | Nuxt privado | Receptor del formulario de contacto |
| WHATSAPP_* | Backend privado | Canal Meta opcional, según `.env.example` y guía específica |

## Formulario y cotizaciones

La selección de servicios usa localStorage con la clave `tc-solicitud`, evita duplicados y se limpia tras un envío satisfactorio. No registra una compra. El formulario admite cotización, formación, PQR u otro asunto. Valida nombre, correo, teléfono opcional, tipo, autorización y mensaje cuando no existen servicios seleccionados. Admite hasta 60 servicios y 4000 caracteres de mensaje.

El endpoint `/api/contacto` devuelve 422 si faltan datos; 503 si no existe `NUXT_CONTACT_WEBHOOK`; 502 si el receptor falla; y `{"ok":true}` si el reenvío se completa. La configuración y la recepción real deben validarse antes de presentar el formulario como canal operativo. No hay CRM, bandeja de administración ni seguimiento de solicitudes en esta versión.

## Controles y límites

Las claves quedan en el backend, el chat usa interpolación de texto Vue y existe una lista de orígenes CORS. La cuota del chat es de 30 consultas por minuto por IP, almacenada en memoria. CORS no es autenticación y la cuota se comparte por IP de conexión detrás de un proxy mientras no exista una configuración de confianza específica.

El webhook de Meta valida HMAC sobre el cuerpo original, confirma recepción y procesa colas por remitente. Su estado y deduplicación se pierden al reiniciar; no hay cola durable ni continuidad de conversación multicanal. La Wiki excluye WhatsApp automatizado del alcance final; se conserva como implementación opcional, distinta del enlace de contacto.

## Calidad y deuda técnica

La ejecución local del 4 de noviembre obtuvo 68 pruebas Node aprobadas, ESLint sin errores y comprobación de tipos Nuxt aprobada. Las pruebas simulan proveedores. La primera ejecución restringida no pudo conectarse a sus propios puertos (EACCES); la repetición con acceso local produjo el resultado válido. Las cifras de 67 pruebas Node, 11 E2E y PHP del Sprint 2 son históricas y no se atribuyen al frontend Vue actual.

Se registran en el backlog: datos faltantes, respuesta incorrecta ante datos fuera del catálogo, comparación de cursos, historial con mensajes de más de 1000 caracteres, encabezado del chat oculto en una ventana de escritorio baja, validación real del formulario y disponibilidad pública. No se modificó el comportamiento de la aplicación durante el trabajo documental.

## Referencias de implementación

- [ChatWidget.vue](https://github.com/rodri0325/Asistente-IA_Training_corporation-/blob/b93830c5bf8d919d23419e0eaefd8fe025ad9b13/training-main/app/components/ChatWidget.vue)
- [Servicio del asistente](https://github.com/rodri0325/Asistente-IA_Training_corporation-/blob/b93830c5bf8d919d23419e0eaefd8fe025ad9b13/backend/asistente.js)
- [API y contratos](https://github.com/rodri0325/Asistente-IA_Training_corporation-/blob/b93830c5bf8d919d23419e0eaefd8fe025ad9b13/backend/app.js)
- [Catálogo de cursos](https://github.com/rodri0325/Asistente-IA_Training_corporation-/blob/b93830c5bf8d919d23419e0eaefd8fe025ad9b13/backend/data/catalogo_cursos.json)
- [Guía de despliegue del repositorio](https://github.com/rodri0325/Asistente-IA_Training_corporation-/blob/b93830c5bf8d919d23419e0eaefd8fe025ad9b13/docs/training-main.md)
- [Manual de usuario](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Manual-de-usuario), [backlog](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Backlog-actualizado) y [verificación](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Pruebas-y-calidad).

[Índice del Sprint 3](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Indice) · [Página principal del sprint](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3)
