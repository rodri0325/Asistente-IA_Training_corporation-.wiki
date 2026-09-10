# Sprint 1 (MVP V1)

**Proyecto:** Asistente IA Comercial y Académico — TRAINING Corporation S.A.S.  
**Asignatura:** Proyecto Integrador 2  
**Repositorio:** https://github.com/rodri0325/Asistente-IA_Training_corporation-  
**Rama de trabajo:** `sprint-1-mvp`

---

### Nota de alcance del Sprint 1 (10/09/2026)

La visión completa del producto incluye canal WhatsApp, calificación de leads, transferencia a asesor humano y conexión a SharePoint como fuente de conocimiento.  

**El Sprint 1 actual** comprende únicamente:

- Historias de Usuario: **HU1, HU2, HU3, HU4 y HU10**
- Canal: **Widget Web**
- Puntos: **18**
- Estado: **En validación**

Consulta **Sprint-1-Planning-Detallado** para la planificación completa y los pendientes de revisión con el Product Owner.

---

## Caso de Negocio — Training Corporation S.A.S.

### Sección 1. Descripción del Negocio

#### 1.1 Descripción General del Negocio

Training Corporation S.A.S. es una organización colombiana con presencia en más de 20 departamentos (Antioquia, Atlántico, Santander, Cundinamarca, Valle del Cauca, entre otros) y cobertura internacional en Costa Rica y El Salvador. Está certificada bajo la norma ISO 9001.

Se especializa en servicios de **Formación, Consultoría y Evaluación Organizacional**. Su portafolio B2B está fuertemente orientado al sector industrial y energético (clientes como EPM, ISA, EBSA, CENS, Electrohuila, Emcali) y a entidades públicas o corporaciones ambientales (Gobernaciones, CORNARE, CORANTIOQUIA).

**Problema identificado**  
El equipo comercial y académico destina entre el 30 % y el 40 % de su jornada laboral respondiendo preguntas repetitivas (precios, fechas de inicio, requisitos de ingreso, contenidos y modalidades), tanto dentro como fuera del horario laboral. Esta saturación genera retrasos en la atención de prospectos con alta intención de compra y resta tiempo a la asesoría de mayor valor.

**Solución software propuesta (visión completa)**  
Un Asistente Virtual Conversacional Inteligente (Widget Web + WhatsApp) entrenado con el catálogo oficial de TRAINING Corporation. El sistema opera 24/7, responde preguntas frecuentes en lenguaje natural, califica el nivel de interés del visitante y escala a un asesor humano cuando es necesario, entregando el historial completo de la conversación.

**Alcance del Sprint 1**  
Se entrega únicamente el **Widget Web** con capacidad de consultar precios, fechas, requisitos y modalidades a partir de un catálogo estructurado (actualmente simulado).

#### 1.2 Propósito Empresarial, Misión y Visión

Training Corporation S.A.S. opera bajo el siguiente Propósito Empresarial:

> "Como empresa que fortalece el crecimiento de las organizaciones mediante la transferencia de conocimientos en servicios de evaluación, formación, consultoría y asesoría, Training Corporation S.A.S. proyecta para 2030 alcanzar su meta de ventas y consolidar su presencia nacional e internacional, a partir de la mejora de la calidad de vida de sus grupos de interés."

- **Valores corporativos:** Respeto, Responsabilidad, Unidad, Honestidad.
- **Principios:** Inclusividad, Relevancia, Capacidad de respuesta, Sostenibilidad.

**Coherencia con la solución**  
El asistente entrega respuestas inmediatas, transparentes y basadas exclusivamente en información verificada del catálogo, alineándose directamente con los principios de capacidad de respuesta, honestidad y responsabilidad.

---

### Sección 2. Análisis del Mercado

#### 2.1 Investigación de Mercado

El sector de servicios empresariales en Colombia muestra recuperación impulsada por la transformación digital. En el nicho B2B industrial/energético de TRAINING Corporation, la oferta se orienta al cumplimiento de estándares normativos (ISO 55001, HSEQ, Gestión Ambiental) y a la certificación de competencias.

- Más del 85 % de las interacciones comerciales en Colombia ocurren a través de WhatsApp Business, por lo que la continuidad entre widget web y WhatsApp es crítica a mediano plazo.
- En formación certificada, los errores en fechas o precios generan riesgos legales y de reputación. Por ello la arquitectura debe garantizar **cero alucinaciones**.

#### 2.2 Segmentación del Mercado y Clientes Objetivo

| Segmento                                    | Tipo de Cliente                                | Necesidad Principal                                                              | Canal Principal                     |
|---------------------------------------------|------------------------------------------------|----------------------------------------------------------------------------------|-------------------------------------|
| Grandes Empresas Industriales / Energéticas | B2B (EPM, ISA, CENS, Emcali)                   | Capacitación técnica en normas ISO 55001, HSEQ y Gestión Ambiental               | Asesores corporativos y Sitio Web   |
| Entidades Públicas y Gremiales              | B2G (Gobernaciones, Corporaciones Ambientales) | Formación y evaluación organizacional dentro de marcos regulatorios              | Licitaciones y WhatsApp Business    |
| Aspirantes / Profesionales Individuales     | B2C (Ingenieros, consultores)                  | Consultar precios, fechas de inicio, requisitos y modalidades de diplomados      | Chat Web y WhatsApp                 |
| Estudiantes Activos                         | Alumnos matriculados                           | Horarios, certificados, soporte de plataforma y cambios de cohorte               | Campus Virtual y Chatbot            |

**Perfil del Cliente Objetivo (User Persona)**  
**Ing. Carlos Mendoza** – Coordinador HSEQ / Aspirante a Diplomado  
- Edad: 34 años · Sector Energético · Canal preferido: WhatsApp Business  
- Comportamiento: Busca especializarse en ISO 55001 fuera de su horario laboral (noches y fines de semana).  
- Frustración: Enviar formularios de contacto web y esperar 24-48 horas por una respuesta.  
- Expectativa: Consultar precios, fechas y modalidades de inmediato desde su celular.
### Sección 3. Producto o Servicio

#### 3.1 Descripción del Producto / Servicio

El **Asistente IA Comercial y Académico** es una solución conversacional basada en arquitectura RAG (Retrieval-Augmented Generation). Está diseñada para automatizar la atención inicial de prospectos y el soporte básico a estudiantes de TRAINING Corporation S.A.S.

**Fuente de conocimiento actual (Sprint 1)**  
El sistema consume un archivo JSON estructurado (`catalogo_cursos.json`) que actúa como fuente única de verdad. Este catálogo es **simulado** y contiene 14 cursos de prueba.  

**Visión futura de la fuente de conocimiento**  
Se conectará a una página de **SharePoint** de TRAINING Corporation, donde el equipo académico y comercial mantendrá documentos oficiales (PDF, PowerPoint, Excel) con la oferta formativa real. El asistente recuperará información verificada desde esos documentos.

**Módulos y Funcionalidades**

| #  | Funcionalidad                     | Alcance          | Descripción                                                                 |
|----|-----------------------------------|------------------|-----------------------------------------------------------------------------|
| 1  | Consultas de Precios              | Sprint 1 (MVP)   | Devuelve el costo exacto en COP del programa consultado                     |
| 2  | Consultas de Fechas               | Sprint 1 (MVP)   | Informa las fechas de inicio oficiales registradas                          |
| 3  | Consultas de Requisitos           | Sprint 1 (MVP)   | Muestra los prerrequisitos académicos o de experiencia                      |
| 4  | Consultas de Modalidades          | Sprint 1 (MVP)   | Detalla si el programa está disponible en Virtual, Presencial o Híbrida     |
| 5  | Widget de Chat Web                | Sprint 1 (MVP)   | Interfaz flotante e interactiva para el sitio web institucional             |
| 6  | Canal WhatsApp Business           | Backlog Futuro   | Integración vía API para atención desde el celular                          |
| 7  | Calificación de Leads             | Backlog Futuro   | Identificación automática del nivel de interés                              |
| 8  | Escalamiento a Humano             | Backlog Futuro   | Transferencia de la sesión al asesor con historial completo                 |
| 9  | Conexión a SharePoint             | Backlog Futuro   | Extracción automática de información desde documentos oficiales (PDF, PPT, Excel) |
| 10 | Panel Administrativo              | Backlog Futuro   | Módulo para actualizar el catálogo sin necesidad de programar               |

**Aclaración sobre los datos de prueba (Sprint 1)**  
El catálogo utilizado en esta entrega consta de **14 programas simulados**. Este conjunto permite validar el motor conversacional, el rendimiento del widget y las pruebas. En sprints posteriores se reemplazará por la oferta formativa real B2B de la empresa (Diplomado en Gestión de Activos ISO 55001, HSEQ, Gestión Ambiental, etc.).

#### 3.2 Propuesta de Valor

> “Asistente conversacional web de TRAINING Corporation que responde con información verificada del catálogo oficial (precios, fechas, requisitos y modalidades) en menos de 5 segundos, con cero alucinaciones, y preparado para evolucionar hacia WhatsApp, calificación de leads y conexión directa a SharePoint.”

**Beneficios clave para TRAINING Corporation**
- Atención inmediata fuera del horario laboral.
- Respuestas estrictamente fundamentadas en el catálogo oficial (cero alucinaciones).
- Reducción significativa del tiempo dedicado a preguntas repetitivas de primer nivel.
- Base técnica lista para escalar a canales adicionales y a la fuente de conocimiento real (SharePoint).
## Documentación Técnica, Calidad y Pruebas

### 1. Estándares de Código y Nombramiento

- **JavaScript (Backend y Frontend):** `camelCase` para variables, funciones y métodos.
- **Estructuras de datos y JSON:** `snake_case` para las claves del catálogo.
- **Archivos y módulos:** `kebab-case`.
- **Clases y componentes:** `PascalCase`.

**Justificación:** Seguir las convenciones oficiales de la comunidad Node.js/JavaScript facilita la lectura por pares y reduce errores de integración.

### 2. Calidad de Software y Análisis Estático

#### 2.1 Herramienta de Análisis Estático

Se utiliza **ESLint** configurado con reglas recomendadas para JavaScript ES6+.

```bash
npm run lint
```

Resultado actual: **0 errores / 0 advertencias**.

#### 2.2 Auditoría de Seguridad

```bash
npm audit --omit=dev --audit-level=high
```

Resultado: **0 vulnerabilidades de severidad alta o crítica** en dependencias de producción.

#### 2.3 Estrategia de Ramas (Git)

Se adopta **GitHub Flow**:

- `main` → código estable.
- `sprint-1-mvp` → rama de desarrollo del Sprint 1.
- Toda integración a la rama principal requiere Pull Request + aprobación + paso exitoso de pruebas y linter.
---

### 3. Catálogo y Validación — Sprint 1

**Actualización:** 2026-04-10  
**Alcance:** HU1–HU4 y HU10 · 18 puntos · Estado: En validación

#### Fuente y estructura del catálogo

El backend carga al iniciar el archivo `backend/data/catalogo_cursos.json` (commit `e97fb4a`).  
Cada objeto contiene: `id`, `nombre`, `precio`, `moneda`, `fechas_inicio`, `modalidades`, `requisitos` y `duracion_semanas`.

**Importante:**

- Los 14 cursos son **simulados**.
- No existe aún extracción automática desde SharePoint.
- La aprobación o sustitución de estos datos por el Product Owner sigue pendiente.
- No representan una oferta comercial confirmada.

| ID | Curso | Precio | Inicios | Modalidades | Requisitos | Semanas |
|---|---|---|---|---|---|---:|
| curso-001 | Excel Avanzado | 450000 COP | 2026-10-05; 2026-11-10 | virtual; presencial | Bachiller; Manejo básico de PC | 6 |
| curso-002 | Python para Análisis de Datos | 620000 COP | 2026-10-20 | virtual | Ninguno | 8 |
| curso-003 | Power BI para Inteligencia de Negocios | 580000 COP | 2026-10-13; 2026-11-24 | virtual; presencial | Manejo básico de Excel | 6 |
| curso-004 | SQL y Bases de Datos | 540000 COP | 2026-10-27; 2026-12-01 | virtual | Nociones básicas de informática | 7 |
| curso-005 | Inteligencia Artificial Generativa para Empresas | 680000 COP | 2026-10-15; 2026-11-19 | virtual; híbrida | Ninguno | 5 |
| curso-006 | Desarrollo Web Frontend | 750000 COP | 2026-10-06; 2026-12-03 | presencial; virtual | Manejo básico de computador; Disponibilidad para practicar | 10 |
| curso-007 | Ciberseguridad para Usuarios y Empresas | 630000 COP | 2026-10-22; 2026-12-10 | virtual | Ninguno | 6 |
| curso-008 | Gestión de Proyectos con Metodologías Ágiles | 520000 COP | 2026-10-08; 2026-11-26 | virtual; híbrida | Ninguno | 5 |
| curso-009 | Marketing Digital y Redes Sociales | 490000 COP | 2026-10-29; 2026-12-08 | virtual | Ninguno | 6 |
| curso-010 | Diseño UX/UI para Productos Digitales | 720000 COP | 2026-11-03; 2026-12-15 | presencial; virtual | Manejo básico de computador | 8 |
| curso-011 | Computación en la Nube | 700000 COP | 2026-11-05 | virtual | Nociones básicas de redes; Manejo básico de computador | 8 |
| curso-012 | Liderazgo y Comunicación Efectiva | 420000 COP | 2026-10-17; 2026-11-28 | presencial; virtual | Ninguno | 4 |
| curso-013 | Finanzas Básicas para Emprendedores | 460000 COP | 2026-10-24; 2026-12-12 | virtual; presencial | Ninguno | 5 |
| curso-014 | Automatización de Procesos con Herramientas No Code | 570000 COP | 2026-11-12 | virtual | Manejo básico de herramientas digitales | 6 |