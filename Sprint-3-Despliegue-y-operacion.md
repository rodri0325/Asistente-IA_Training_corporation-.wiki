# Despliegue y operación del Sprint 3

Revisión: 4 de noviembre de 2026. Versión integrada de referencia: `b93830c5bf8d919d23419e0eaefd8fe025ad9b13`.

## Estado comprobado

La Wiki registra **http://54.91.181.234** como dirección de demostración en AWS EC2. El intento de apertura durante esta revisión agotó el tiempo de conexión. Esto no determina la causa ni prueba una caída permanente, pero impide acreditar su disponibilidad actual. El commit efectivamente desplegado, región, fecha de despliegue y responsable de operación siguen sin evidencia completa.

Se verificó la ejecución local en Windows, las 68 pruebas Node, ESLint y la comprobación de tipos. No se ejecutaron aquí una compilación de producción, una conexión real a Gemini, una entrega del formulario ni cambios en AWS. El procedimiento siguiente documenta cómo operar la arquitectura del repositorio; no es una constancia de despliegue realizado.

## Arquitectura de publicación

```mermaid
flowchart LR
  V[Visitante] --> N[Nginx: HTTPS público]
  N -->|/chat| E[Express: 127.0.0.1:5000]
  N -->|resto de rutas| U[Nuxt: 127.0.0.1:3000]
  E --> C[Catálogo JSON]
  E --> G[Gemini: credencial privada]
  U -->|/api/contacto| R[Receptor de solicitudes configurado]
```

No publique los puertos 3000 y 5000 directamente. La implementación del backend escucha en loopback. El servicio Nuxt de producción debe usar `NITRO_HOST=127.0.0.1`. El webhook opcional de Meta no forma parte de este procedimiento de entrega web.

## Instalación local y preparación

Desde la raíz del repositorio, con Node.js 22.13 o superior:

```powershell
npm.cmd ci
corepack pnpm --dir training-main install --frozen-lockfile
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

El repositorio no fija una versión de pnpm. En esta revisión pnpm 11.25.0 instaló dependencias pero terminó con una advertencia/error de aprobación de scripts de esbuild; `pnpm.onlyBuiltDependencies` de package.json no fue suficiente para esa versión. Registrar y resolver D05 con una versión compatible o una configuración explícitamente revisada antes de asegurar una instalación reproducible. No aceptar indiscriminadamente scripts de dependencias. El arranque local y typecheck sí funcionaron con las dependencias disponibles.

Configure la clave en el archivo privado `.env`, sin copiarla a la Wiki, capturas ni repositorio. Terminal 1:

```powershell
$env:ALLOWED_ORIGINS = "http://127.0.0.1:3000,http://localhost:3000"
npm.cmd start
```

Terminal 2:

```powershell
npm.cmd run dev
```

Abra http://127.0.0.1:3000. Sin una clave válida funcionan únicamente las rutas deterministas de catálogo; las consultas que requieren Gemini devuelven error controlado.

## Variables y responsabilidades

| Variable | Lugar y propósito |
| --- | --- |
| GEMINI_API_KEY | Entorno privado del backend; habilita el proveedor real |
| GEMINI_MODEL | Backend; comprobar disponibilidad del modelo configurado en la cuenta antes de entrega |
| ALLOWED_ORIGINS | Backend; orígenes exactos autorizados, separados por comas |
| PORT | Backend: 5000; proceso Nuxt: 3000. Configurar por servicio |
| NUXT_PUBLIC_CHAT_API_URL | Vacía en producción con proxy del mismo origen; URL base HTTPS del backend si está separado |
| NUXT_CONTACT_WEBHOOK | Entorno privado del proceso Nuxt; receptor del formulario. Nunca usar prefijo PUBLIC para este secreto |
| NITRO_HOST | Proceso Nuxt: 127.0.0.1 detrás del proxy |

El backend usa el `.env` raíz mediante el comando de inicio. La ejecución directa del servidor Nuxt construido necesita sus variables en el entorno de ese proceso; no se debe suponer que leerá el `.env` del backend.

## Preparar una versión en la VM

Confirme los accesos, capacidad y rutas con el responsable del servidor. Instale Node compatible, Git y Nginx desde fuentes oficiales. Registre las versiones realmente utilizadas.

```bash
git clone https://github.com/rodri0325/Asistente-IA_Training_corporation-.git
cd Asistente-IA_Training_corporation-
git checkout b93830c5bf8d919d23419e0eaefd8fe025ad9b13
npm ci
corepack pnpm --dir training-main install --frozen-lockfile
npm test
npm run lint
npm run website:typecheck
npm run build
```

No continúe con una instalación o comprobación fallida. Para desplegar una revisión posterior que corrija los hallazgos, sustituya el hash por el aprobado y registre ese cambio. El build produce `training-main/.output/`; el sitio incluye un endpoint servidor para contacto y no se entrega únicamente como archivos estáticos.

## Proxy y arranque persistente

Ejemplo base de Nginx para una demostración HTTP. Para producción se requiere completar dominio, certificado TLS y redirección a HTTPS en la infraestructura real; este bloque por sí solo no configura TLS.

```nginx
server {
    listen 80;
    server_name _;
    location = /chat {
        proxy_pass http://127.0.0.1:5000/chat;
        proxy_set_header Host $host;
        proxy_read_timeout 75s;
    }
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
    }
}
```

Ubique el archivo en la configuración de sitios de Nginx, habilítelo sin duplicar el servidor predeterminado y ejecute `sudo nginx -t` antes de recargar. Restrinja SSH a las IP de administración. Para la entrega pública habilite los puertos del proxy que se utilicen (HTTPS 443 y HTTP 80 para redirección); mantenga cerrados 3000 y 5000. La demo HTTP no cifra los datos y no debe recibir información personal real.

Los ejemplos siguientes suponen `/home/ubuntu/Asistente-IA_Training_corporation-` y `/usr/bin/node`. Confirme y adapte ambas rutas. Archivo `/etc/systemd/system/training-api.service`:

```ini
[Unit]
Description=TRAINING chat API
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/Asistente-IA_Training_corporation-
Environment=PORT=5000
ExecStart=/usr/bin/node --env-file-if-exists=.env backend/server.js
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Archivo `/etc/systemd/system/training-web.service`:

```ini
[Unit]
Description=TRAINING website
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/Asistente-IA_Training_corporation-/training-main
Environment=PORT=3000
Environment=NITRO_HOST=127.0.0.1
EnvironmentFile=/etc/training/web.env
ExecStart=/usr/bin/node .output/server/index.mjs
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

El administrador debe crear `/etc/training/web.env` con el receptor de contacto aprobado y permisos restringidos; nunca publicar su contenido. Si el receptor no está configurado, el sitio podrá navegarse pero el formulario devolverá servicio no disponible. Para mismo origen, omita `NUXT_PUBLIC_CHAT_API_URL`; para hosts separados, configúrela antes del build y autorice el origen exacto en Express.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now training-api training-web
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status training-api training-web --no-pager
```

## Comprobación y registro de entrega

Desde una red externa, abrir el sitio, navegar y preguntar precio, fecha, requisito ausente y seguimiento de un curso. Medir respuestas individuales con Gemini real. Enviar al receptor una solicitud de prueba autorizada y verificar recepción. Probar recuperación después de reiniciar los servicios y validar los casos de error. No registrar claves, teléfonos personales ni contenido privado en la evidencia pública.

| Dato del despliegue | Estado en este corte |
| --- | --- |
| URL registrada | http://54.91.181.234; sin respuesta durante la revisión |
| URL final HTTPS | Pendiente de confirmar |
| Commit desplegado | Pendiente de evidencia del servidor |
| Región y fecha efectiva | Pendientes de completar por quien opera AWS |
| Responsable y acceso de soporte | Pendientes de asignación del equipo |
| Build, servicios y Nginx | Procedimiento documentado; ejecución en nube pendiente |
| Chat real y latencias | Pendientes de evidencia |
| Receptor del formulario | Pendiente de configuración y entrega comprobada |

## Operación, incidentes y reversión

- Para revisar fallos: `sudo journalctl -u training-api -u training-web -n 50 --no-pager`. Revisar localmente y anonimizar antes de compartir registros.
- Si cambia la IP pública de la VM, actualizar la URL documentada y los orígenes autorizados; confirmar DNS/certificado cuando existan.
- Tras cambiar el catálogo, validar JSON y pruebas, conservar la revisión previa y reiniciar la API. Nuxt y el chat tienen fuentes de cursos diferentes: comprobar coherencia C05.
- La cuota por IP y la deduplicación de Meta están en memoria y se reinician con el proceso. Detrás de Nginx se debe revisar la identificación real de IP antes de afirmar que la cuota es por visitante; no habilitar confianza indiscriminada en proxies.
- Antes de actualizar, registrar el hash que funciona y guardar la configuración fuera de Git. Una reversión usa una carpeta de versión anterior, reinstala con sus lockfiles, reconstruye y reinicia los servicios después de verificarla. Evitar sobrescribir cambios locales con un reset destructivo.
- Una única VM no aporta alta disponibilidad. systemd puede recuperar un proceso, pero no una instancia apagada ni la cuota agotada del proveedor. No hay evidencia de un objetivo de recuperación medido.

Véanse [pruebas](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Pruebas-y-calidad), [backlog](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Backlog-actualizado) y [documentación técnica](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Documentacion-tecnica).

[Índice del Sprint 3](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3-Indice) · [Página principal del sprint](https://github.com/rodri0325/Asistente-IA_Training_corporation-/wiki/Sprint-3)
