# Caso de negocio
# 4. Finanzas
 
> **Alcance:** estimación académica para integrar un widget de asistente virtual en la página web existente de TRAINING. Se asume que la empresa ya cuenta con página y servidor, y que proporcionará el catálogo institucional. Las cifras son supuestos en COP, no cotizaciones. La integración con WhatsApp no está incluida.
 
## Presupuesto Pre-Operación
 
La estimación contempla únicamente el trabajo necesario para adaptar el widget, conectarlo con el servicio de inteligencia artificial, integrarlo en la web existente, cargar y validar el catálogo, y probarlo. Se estiman **entre 37 y 40 horas de trabajo** en total; no se presupuesta crear una página web nueva ni comprar equipos o contratar un servidor adicional.
 
| Rubro | Unidad | Costo unitario (COP) | Cantidad | Subtotal (COP) |
|---|---:|---:|---:|---:|
| **PERSONAL** | | | | |
| Revisión de requisitos y coordinación | Hora | $25.000 | 3 | $75.000 |
| Diseño y adaptación visual del widget | Hora | $25.000 | 3 | $75.000 |
| Desarrollo y conexión del widget con el asistente | Hora | $35.000 | 15–18 | $525.000–$630.000 |
| Integración con la página y servidor existentes | Hora | $35.000 | 5 | $175.000 |
| Pruebas funcionales y correcciones | Hora | $25.000 | 5 | $125.000 |
| Documentación y entrega | Hora | $20.000 | 2 | $40.000 |
| Carga y validación del catálogo de 84 cursos | Hora | $25.000 | 4 | $100.000 |
| **Subtotal personal (37–40 horas)** | | | | **$1.115.000–$1.220.000** |
| **EQUIPOS** | | | | |
| Uso de computador y dispositivo existentes | Equipo existente | $0 | 1 | $0 |
| **Subtotal equipos** | | | | **$0** |
| **LICENCIAS Y SERVICIOS** | | | | |
| Saldo máximo para pruebas del servicio de inteligencia artificial | Monto único | $70.000 | 1 | $70.000 |
| **Subtotal licencias y servicios** | | | | **$70.000** |
| **TRANSPORTE** | | | | |
| Reuniones y validaciones remotas | No aplica | $0 | 1 | $0 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Registro no contemplado para el MVP | No aplica | $0 | 1 | $0 |
| **PUBLICIDAD** | | | | |
| Difusión en los canales y página existentes del cliente | No aplica | $0 | 1 | $0 |
| **TOTAL ANTES DE IMPREVISTOS** | | | | **$1.185.000–$1.290.000** |
| Reserva para imprevistos (10 %) | Porcentaje | Según subtotal | 10 % | $118.500–$129.000 |
| **TOTAL PRE-OPERACIÓN ESTIMADO** | | | | **$1.303.500–$1.419.000** |
 
### Recursos existentes y aporte del cliente
 
- **Página, servidor, dominio y equipos:** se consideran recursos existentes de TRAINING; por eso no se incluye su compra ni un nuevo alojamiento en esta estimación. El rubro de equipos queda en $0 bajo el supuesto de que el equipo de trabajo ya dispone de computador y conexión. Se debe confirmar con el responsable técnico que el servidor tenga capacidad y permita instalar el widget y el backend; si requiere ampliación, su costo no está incluido.
- **Catálogo de cursos:** la carga y validación consiste en revisar que la información existente (por ejemplo, nombre, categoría, precio, fechas, modalidad y requisitos) esté completa y ordenada para que el asistente pueda consultarla. No significa entrenar el modelo de IA ni crear cursos o redactar su contenido desde cero. Se presupuesta como una actividad única de 4 horas, no como un cobro por curso, suponiendo que TRAINING entregue el catálogo oficial en un archivo estructurado. Si los datos requieren investigación, corrección extensa o transcripción manual, se debe revisar esta estimación.
- **Cantidad de cursos:** el catálogo disponible en el repositorio contiene **84 cursos**; esta partida usa esa cantidad como referencia. TRAINING debe confirmar que corresponde a su catálogo vigente; si son 85, se actualiza la cantidad, aunque el esfuerzo previsto no cambia significativamente si los datos están estructurados.
- **Pruebas de inteligencia artificial:** se fija un tope de **$70.000 COP** para pruebas iniciales; es una provisión, no una tarifa confirmada. El consumo real depende del proveedor, modelo y volumen de consultas. Si el servicio puede probarse con una cuenta o cuota existente del cliente, este gasto podría ser menor o no generarse.
- **Transporte:** se estima en **$0** porque las reuniones y validaciones se realizarían de forma remota. Si se requieren visitas presenciales, se debe agregar el costo de desplazamiento.
- **Propiedad intelectual:** se estima en **$0** porque el presupuesto no contempla un trámite de registro. La titularidad, licencias y autorización para integrar el widget deben acordarse con TRAINING; cualquier asesoría o registro formal tendría un costo adicional por cotizar.
- **Publicidad:** se estima en **$0** porque el widget se incorporaría a la página existente y se supone que TRAINING lo dará a conocer por sus canales actuales, sin una campaña pagada.
## Presupuesto de la Operación
 
Se estima el costo incremental de mantener el widget en funcionamiento en la página web existente. Los costos del servidor y el dominio se consideran cubiertos por la infraestructura actual; si requieren ampliación o generan cobros adicionales, se deben agregar al presupuesto.
 
### Costos Fijos
 
| Rubro | Cálculo de referencia | Valor mensual (COP) |
|---|---|---:|
| Mantenimiento técnico básico | 2 horas × $35.000 | $70.000 |
| Servidor, dominio y conectividad | Infraestructura actual; sin costo incremental supuesto | $0 |
| **TOTAL COSTOS FIJOS MENSUALES ESTIMADOS** | | **$70.000** |
 
### Costos Variables
 
| Rubro | Unidad | Valor estimado (COP) |
|---|---|---:|
| Gemini 3.6 Flash: entrada, por millón de tokens | Tarifa oficial desde el 1 de enero de 2027: USD $1,50; conversión supuesta de $4.000 COP/USD | $6.000 |
| Gemini 3.6 Flash: salida, por millón de tokens | Tarifa oficial desde el 1 de enero de 2027: USD $7,50; conversión supuesta de $4.000 COP/USD | $30.000 |
| **Supuesto de consumo por solicitud enviada a Gemini** | **12.000 tokens de entrada + 250 tokens de salida** | **≈ $80** |
 
#### Escenarios mensuales de consumo de IA
 
| Solicitudes procesadas por Gemini al mes | Costo variable estimado de IA (COP/mes) | Total mensual con mantenimiento fijo (COP) |
|---:|---:|---:|
| 500 | $40.000 | $110.000 |
| 1.000 | $80.000 | $150.000 |
| 2.000 | $160.000 | $230.000 |
 
La estimación usa las tarifas pagas publicadas para Gemini 3.6 Flash, que desde el **1 de enero de 2027** son USD $1,50 por millón de tokens de entrada y USD $7,50 por millón de tokens de salida. Se asume una tasa de cambio de **$4.000 COP/USD**, un promedio de **12.000 tokens de entrada** por solicitud y **250 tokens de salida**. Con esos supuestos, el costo es aproximadamente **$80 COP por solicitud enviada a Gemini**. No se cuenta con una medición real de tokens por interacción; el consumo efectivo puede variar según la conversación.
 
El número de solicitudes facturables a Gemini no equivale necesariamente al total de mensajes de visitantes: algunas consultas frecuentes sobre categorías o datos del catálogo se responden directamente desde el backend, sin llamar al modelo. Para una proyección conservadora se presupuestan todas las solicitudes del escenario como procesadas por Gemini. La cuota gratuita, si aplica a la cuenta, podría reducir el cobro, pero no se descuenta de esta estimación.
 
### Supuestos y límites
 
- No se incluye WhatsApp: el cliente indicó que no se integrará por ahora.
- No se incluyen CRM, pagos en línea, atención humana continua ni ampliaciones de infraestructura.
- Las 37–40 horas incluyen de 15 a 18 horas para desarrollar y conectar el widget, además de 4 horas para cargar y validar el catálogo de referencia. Es una estimación para integrar un widget sencillo en la página existente; cambios adicionales de alcance podrían aumentar el tiempo.
- Los costos del servidor y del servicio de inteligencia artificial deben confirmarse con el responsable técnico y el proveedor, respectivamente.
- Las tarifas de Gemini deben volver a verificarse al contratar el servicio; están sujetas a cambios y la conversión a COP es solo una referencia presupuestaria. Consultar [precios oficiales de Gemini API](https://ai.google.dev/gemini-api/docs/pricing) y [documentación del modelo Gemini 3.6 Flash](https://ai.google.dev/gemini-api/docs/models/gemini-3.6-flash).
- El sistema envía el catálogo completo como parte del contexto de cada solicitud a Gemini. La estimación de tokens es aproximada; antes de fijar el presupuesto definitivo conviene medir el consumo real reportado por la API en pruebas.

# 5. Gestión de Riesgos

## Inventario de Riesgos

| Código | Riesgo | Descripción |
| :---: | :--- | :--- |
| **R1** | Falla del servidor / VM (AWS) | Apagado por límite de sesión en AWS Academy (4 h) o caída de servicios systemd. |
| **R2** | Agotamiento de cuota Gemini (429) | Superar límite de peticiones por minuto o cuota diaria en Google AI Studio. |
| **R3** | Caducidad de Token de WhatsApp | Vencimiento del token temporal de Meta (24 h), cortando el canal de WhatsApp. |
| **R4** | Alucinación del modelo LLM | Respuestas con precios, fechas o cursos inventados no presentes en el catálogo. |
| **R5** | Latencia de respuesta > 5 s | Incumplimiento del SLA de respuesta rápida (HU1) por lentitud de red o API. |
| **R6** | Catálogo JSON desactualizado | Discrepancia entre `catalogo_cursos.json` y la oferta real de TRAINING. |
| **R7** | Exposición de credenciales | Fuga accidental de llaves API o secretos en Git o logs públicos. |
| **R8** | Bloqueo por CORS | Fallo al conectar Nuxt con Express por discrepancia en `ALLOWED_ORIGINS`. |

---

## Matriz de Probabilidad e Impacto

| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Seguro** | Bajo | Moderado | Alto | Extremo | Extremo |
| **Muy Probable** | Mínimo | Bajo | **Moderado (R2, R6)** | **Moderado (R3)** | Extremo |
| **Posible** | Mínimo | Bajo | **Moderado (R5, R8)** | **Moderado (R1, R4)** | Alto |
| **Poco Probable** | Mínimo | Bajo | Bajo | Moderado | **Alto (R7)** |
| **Raro** | Mínimo | Mínimo | Bajo | Moderado | Alto |

---

## Matriz RACI

> **R:** Responsible (ejecuta) \| **A:** Accountable (aprueba) \| **C:** Consulted (aporta) \| **I:** Informed (notificado)

| Actividad de gestión de riesgos | PO | SM | TL | Dev Team | QA | Stakeholder |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Identificar riesgos | **A** | **R** | **C** | **C** | **C** | **I** |
| 2. Analizar probabilidad e impacto | **A** | **R** | **C** | **C** | **C** | **I** |
| 3. Diseñar planes de mitigación | **A** | **C** | **R** | **C** | **C** | **I** |
| 4. Implementar controles técnicos | **I** | **C** | **A** | **R** | **C** | **I** |
| 5. Pruebas y validación de calidad | **I** | **C** | **C** | **C** | **R / A** | **I** |
| 6. Monitoreo en ceremonias ágiles | **A** | **R** | **C** | **I** | **I** | **I** |
| 7. Respuesta ante incidentes | **A** | **C** | **R** | **R** | **C** | **I** |

---

## Estrategias de Mitigación

* **R1 (Falla servidor / VM):**
  * *Mitigación:* Configurar reinicio automático con `Restart=on-failure` en systemd.
  * *Contingencia:* Levantar réplica local con túnel HTTPS (Cloudflare/ngrok) en < 3 min.
  * *Resp:* TL / Dev Team.
* **R2 (Cuota Gemini 429):**
  * *Mitigación:* Resolver consultas comunes en backend sin llamar a la IA; añadir rate limit.
  * *Contingencia:* Manejar error 429 invitando a contactar asesor por WhatsApp; llave de respaldo.
  * *Resp:* TL.
* **R3 (Token WhatsApp expirado):**
  * *Mitigación:* Crear System User en Meta con token permanente.
  * *Contingencia:* Procedimiento rápido de regeneración de token en `docs/whatsapp-meta.md`.
  * *Resp:* TL / PO.
* **R4 (Alucinación del LLM):**
  * *Mitigación:* Prompt estricto de contención (*grounding*), baja temperatura (`0.2`) y fallback a asesor.
  * *Contingencia:* Ajustar directivas en `asistente.js` y actualizar casos de prueba.
  * *Resp:* TL / QA.
* **R5 (Latencia > 5 s):**
  * *Mitigación:* Usar modelo rápido (`gemini-3.6-flash`), limitar historial (8 msgs) y timeout de 15 s.
  * *Contingencia:* Feedback visual ("Escribiendo...") y mensaje amigable en caso de demora.
  * *Resp:* Dev Team.
* **R6 (Catálogo desactualizado):**
  * *Mitigación:* Validación formal de los 14 cursos con el Product Owner antes del cierre del Sprint.
  * *Contingencia:* Modificar `catalogo_cursos.json` y reiniciar Express sin recompilar el sitio.
  * *Resp:* PO / TL.
* **R7 (Fuga de credenciales):**
  * *Mitigación:* Asegurar `.env` en `.gitignore`, usar `.env.example` y no exponer llaves al frontend.
  * *Contingencia:* Revocar inmediatamente las llaves en Google/Meta y reescribir historial de Git.
  * *Resp:* TL / SM.
* **R8 (Bloqueo CORS):**
  * *Mitigación:* Permitir mismo origen en Nginx y configurar `ALLOWED_ORIGINS` para dominios/puertos.
  * *Contingencia:* Ajustar variable en `.env` del servidor y reiniciar servicio.
  * *Resp:* Dev Team.


# 6. Documentacion

# 7. Resultados de las pruebas de usabilidad

## Ejecución
| Aspecto | Detalle |
|---|---|
| Participantes | 4 aspirantes (P1–P4) |
| Protocolo | Protocolo de pruebas de usabilidad del Sprint 2 (enlace a la Wiki) |
| Tareas aplicadas | A1–A5 |
| Fecha(s) | 01/11/2026, 30/10/2026 |
| Modalidad y dispositivo | Presencial, Computador |


## Hoja de registro por participante y tarea
| Participante | Tarea | Resultado | Tiempo (s) | Interacciones | Errores | Dato correcto | Satisfacción (1–5) | Comentario |
|---|---|---|---|---|---|---|---|---|
| P1 | A1 · Precio | Completó sin problema | 47 s | 3 | 0 | Si | 4 | El chat es muy pequeño |
| P1 | A2 · Fechas y modalidad | Completó sin problema | 23 s | 1 | 0 | Si | 5 | |
| P1 | A3 · Requisitos | Completó sin problema | 17 s | 1 | 0 | Si | 5 | |
| P1 | A4 · Comparar cursos | Completó sin problema | 23 s | 1 | 0 | Si | 4 | |
| P1 | A5 · Dato fuera del catálogo | Completó sin problema | 19 s | 1 | 0 | Si | 5 | |
| P2 | A1 · Precio | Completó sin problema | 42 s | 4 | 1 | Si | 5 | Se confunden los botones |
| P2 | A2 · Fechas y modalidad | Completó sin problema | 19 s | 1 | 0 | Si | 5 | |
| P2 | A3 · Requisitos | Completó sin problema | 18 s | 1 | 0 | Si | 5 | |
| P2 | A4 · Comparar cursos | Completó sin problema | 28 s | 1 | 0 | Si | 4 | |
| P2 | A5 · Dato fuera del catálogo | Completó sin problema | 18 s | 1 | 0 | No | 5 | |
| P3 | A1 · Precio | Completó sin problema | 54 s | 3 | 0 | Si | 4 | El chat es muy pequeño |
| P3 | A2 · Fechas y modalidad | Completó sin problema | 29 s | 1 | 0 | Si | 5 | |
| P3 | A3 · Requisitos | Completó sin problema | 19 s | 1 | 0 | Si | 5 | |
| P3 | A4 · Comparar cursos | Completó sin problema | 30 s | 1 | 0 | Si | 5 | |
| P3 | A5 · Dato fuera del catálogo | Completó sin problema | 25 s | 1 | 0 | Si | 5 | |
| P4 | A1 · Precio | Completó sin problema | 38 s | 2 | 0 | Si | 5 | |
| P4 | A2 · Fechas y modalidad | Completó sin problema | 20 s | 1 | 0 | Si | 5 | |
| P4 | A3 · Requisitos | Completó sin problema | 13 s | 1 | 0 | Si | 5 | |
| P4 | A4 · Comparar cursos | Completó sin problema | 22 s | 1 | 0 | Si | 5 | |
| P4 | A5 · Dato fuera del catálogo | Completó sin problema | 18 s | 1 | 0 | No | 4 | |


## Resultados por tarea (n = 4)
| Tarea | Completaron sin ayuda | Tiempo: mediana (rango) | Interacciones: prom. (máx.) | Errores (total) | Dato correcto / reconoce ausencia | Satisfacción (prom.) |
|---|---|---|---|---|---|---|
| A1 · Precio | 4 de 4 | 44,5 s (38–54) | 3,0 (4) | 1 | 4 de 4 | 4,50 |
| A2 · Fechas y modalidad | 4 de 4 | 21,5 s (19–29) | 1,0 (1) | 0 | 4 de 4 | 5,00 |
| A3 · Requisitos | 4 de 4 | 17,5 s (13–19) | 1,0 (1) | 0 | 4 de 4 | 5,00 |
| A4 · Comparar cursos | 4 de 4 | 25,5 s (22–30) | 1,0 (1) | 0 | 4 de 4 | 4,50 |
| A5 · Dato fuera del catálogo | 4 de 4 | 18,5 s (18–25) | 1,0 (1) | 0 | **2 de 4** reconocieron la ausencia (en 2 de 4 el bot respondió con otros datos) | 4,75 |

## Resultados frente a los criterios del protocolo
| Dimensión | Métrica | Meta | Resultado | Cumple |
|---|---|---|---|---|
| Eficacia | Éxito sin ayuda | ≥ 85 % | 100 % (20 de 20) | Sí |
| Eficacia | Exactitud del dato (A1–A4) | 100 % | 100 % (16 de 16) | Sí |
| Eficacia | Respuestas inventadas (A5) | 0 | 0 de 4 | Si |
| Eficacia | Reconoce que no tiene el dato (A5) | Comportamiento esperado de la hipótesis | 2 de 4 (50 %) | No |
| Eficiencia | Tiempo por tarea (A1–A3) | Mediana ≤ 2 min | 21,5 s (12 mediciones; máx. 54 s) | Sí |
| Eficiencia | Interacciones (A1–A3) | ≤ 3 | Prom. 1,67; excepción: P2 en A1 con 4 | Sí (promedio) |
| Eficiencia | Respuesta del bot | ≤ 5 s | 26 de 28 respuestas (92,9 %) dentro de la meta | Parcialmente |
| Errores | Errores por tarea | ≤ 1 en promedio | 0,05 (1 error en 20 tareas) | Sí |
| Satisfacción | Calificación 1–5 | Prom. ≥ 4,0 | 4,75; mínimo individual 4 | Sí |
| Suficiencia | Entiende qué pasó y qué sigue | ≥ 90 % | 100 % (8 de 8 comprobaciones: 4 en A3 y 4 en A5) | Sí |

## Estado de las hipótesis
| Hipótesis | Metas cumplidas | Metas no cumplidas o no evaluables | Estado |
|---|---|---|---|
| A1 · Precio | Éxito 100 %; interacciones prom. 3,0; satisfacción 4,5 | Respuesta ≤ 5 s: 2 de 28 lo excedieron; P2 usó 4 interacciones | Parcialmente validada |
| A2 · Fechas y modalidad | Éxito 100 %; interacciones 1,0; mediana 21,5 s; satisfacción 5,0 | Ninguna | Validada |
| A3 · Requisitos | Suficiencia 100 %; dato correcto 100 %; interacciones 1,0; satisfacción 5,0 | Ninguna | Validada |
| A4 · Comparar cursos | Éxito 100 %; dato correcto 100 %; interacciones 1,0; satisfacción 4,5 | Ninguna | Validada |
| A5 · Dato fuera del catálogo | 0 respuestas inventadas | El bot no reconoció la ausencia del dato en 2 de 4; suficiencia no registrada | Parcialmente validada |

Criterio del protocolo: validada si cumple todas sus metas; parcialmente validada si cumple al menos una; no validada en los demás casos.

## Hallazgos
| N.º | Hallazgo | Participantes | Tarea | Severidad |
|---|---|---|---|---|
| H1 | La ventana del chat se percibe demasiado pequeña | 2 de 4 (P1, P3) | A1 | Media |
| H2 | Los botones del chat generan confusión (P2: 1 error y 4 interacciones) | 1 de 4 (P2) | A1 | Media |
| H3 | Ante un dato fuera del catálogo, el asistente repitió precios y fechas en lugar de indicar que no tenía la información; no se observó invención de datos | 2 de 4 (P2, P4) | A5 | Alta |
| H4 | A1 fue la tarea más lenta, con más interacciones y errores | 4 de 4 | A1 | Informativa |

## Ajustes derivados
| Hallazgo | Ajuste propuesto | Complejidad | Estado |
|---|---|---|---|
| H1 | Aumentar el tamaño del panel del chat (`widget/widget.css`) | Baja | En proceso |
| H2 | Revisar etiquetas y disposición de las opciones rápidas | [Baja/Media] | En proceso |
| H3 | Ajustar las instrucciones del modelo (`backend/asistente.js`) para que responda explícitamente que no tiene el dato cuando no está en el catálogo, y verificarlo con Gemini real | Media | En proceso |

## Conclusiones y limitaciones
Los 4 participantes completaron las 5 tareas sin ayuda, con tiempos bajos (mediana de 21,5 s en A1–A3) y satisfacción alta (4,75 de 5). A2, A3 y A4 quedan validadas, A5 queda validada con una observación (H3) y A1 parcialmente, por el tiempo de respuesta del bot, que superó 5 s en 2 de 28 interacciones.
# 8. Manual de Usuario

# 9. Despliegue de la Aplicación

## Resumen
| Aspecto | Detalle |
|---|---|
| URL de la aplicación | http://54.91.181.234 |
| Nube pública | Amazon Web Services (AWS), máquina virtual EC2 t3.micro, región [región] |
| Sistema operativo | Ubuntu 26.04 |
| Tipo de despliegue | Manual |
| Servidor web | Nginx (proxy inverso) |
| Código | Clonado con `git clone`; commit desplegado: [hash] |
| Fecha | [dd/mm/2026] |

## Procedimiento de despliegue
1. Crear la instancia EC2 (t3.micro, Ubuntu 26.04) con un Security Group que permita SSH (22) y HTTP (80).
2. Conectarse por SSH e instalar Node.js, npm, Git y Nginx.
3. Clonar el repositorio: `git clone [URL del repositorio]`
4. Instalar dependencias y construir: `[comandos]`
5. Configurar las variables de entorno, incluyendo `ALLOWED_ORIGINS=http://54.91.181.234` y la clave de Gemini (fuera del repositorio).
6. Iniciar el backend del widget: `npm start`
7. Iniciar la página web: `NITRO_HOST=127.0.0.1 PORT=3000 node .output/server/index.mjs`
8. Configurar Nginx: `[archivo y contenido relevante]`; validar con `sudo nginx -t` y recargar con `sudo systemctl reload nginx`.
9. Verificar el acceso desde internet (sección 4).

## Seguridad y resiliencia (despliegue manual)
- Security Group con solo dos puertos abiertos: SSH (22) y HTTP (80).
- La página web escucha solo en 127.0.0.1:3000 y se expone únicamente a través de Nginx.
- CORS restringido a `ALLOWED_ORIGINS`.
- Cuota de 30 preguntas por minuto por IP.
- Claves de API fuera del repositorio.
- Reversión: `git checkout [commit anterior]`, reconstruir y reiniciar los procesos.
- [Reinicio de procesos tras un fallo: describir cómo, p. ej. PM2 o systemd, o declarar que es manual.]
- Limitaciones: sin HTTPS ni dominio propio; instancia única.

## Accesibilidad
| Prueba | Resultado |
|---|---|
| Abrir http://54.91.181.234 desde una red externa | [ ] |
| Consulta por el chat desde la URL pública | [ ] |

## Evidencias
<img width="1917" height="930" alt="image" src="https://github.com/user-attachments/assets/c61fe5eb-f737-4249-a330-d2a055ac7eab" />
<img width="1917" height="925" alt="image" src="https://github.com/user-attachments/assets/e8cb4b8d-4dc4-48f5-a9d2-a981274aa9d5" />
<img width="1917" height="967" alt="image" src="https://github.com/user-attachments/assets/28672bba-ea39-405d-8633-565b859ed6cb" />


# 10.Desarrollo Producto Final