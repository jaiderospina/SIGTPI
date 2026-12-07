# SIGTPI v3.0 — Documento Técnico de Estado Actual (v2.0) y Especificación de Evolución hacia Ecosistema de Investigación

**Código del Documento:** `SIGTPI-DT-2026-v3.0`  
**Alcance:** Diagnóstico Funcional y Técnico v2.0 + Especificación Arquitectónica y Funcional v3.0  
**Estado:** Especificación Técnica (Solo Diseño — Sin Implementación)  
**Sistema Base Auditado:** SIGTPI v2.0.0 (*Sistema Integral de Gestión de Tutorías de Postgrado y Trabajos de Investigación*)  
**Evolución Propuesta:** SIGTPI v3.0 (*Sistema Integral de Gestión de Tutorías, Postgrados e Investigación*)

---

## 1. Resumen Ejecutivo y Diagnóstico de la Arquitectura Actual (v2.0)

### 1.1 Propósito Actual del Sistema
**SIGTPI v2.0** es una aplicación web *full-stack* diseñada para instituciones de educación superior que gestionan programas de especialización, maestría y doctorado. Su objetivo central es centralizar la trazabilidad del ciclo tutorial y de los Trabajos de Investigación / Trabajos de Grado (TI), articulando a administradores, coordinadores académicos, directores, tutores, jurados y estudiantes bajo un esquema de Control de Acceso Basado en Roles (RBAC).

### 1.2 Stack Tecnológico Vigente (v2.0)
De acuerdo con la implementación actual del repositorio (`package.json`, `server.ts`, `src/`), el sistema opera sobre la siguiente pila tecnológica:

| Capa | Tecnología | Versión Base | Rol Actual en SIGTPI v2.0 |
|---|---|---|---|
| **Runtime** | Node.js | 22.x (LTS) | Ejecución nativa de TypeScript en producción (`node server.ts`) y `tsx` en desarrollo |
| **Lenguaje** | TypeScript | 5.6.3 | Tipado estático compartido en frontend y backend |
| **Frontend SPA** | React + ReactDOM | 18.3.1 | Interfaz modular basada en componentes funcionales y hooks |
| **Enrutamiento** | React Router DOM | 6.28.0 | Navegación SPA protegida por roles (`ProtectedRoute`) |
| **Build & Bundler** | Vite | 6.0.5 | Compilación de producción (`dist/`) y middleware en modo desarrollo |
| **Estilos e Iconografía** | Tailwind CSS + Lucide React | 3.4.17 / 0.468.0 | Sistema de diseño institucional de alto contraste |
| **Estado y Datos** | TanStack Query + Zustand + Axios | 5.62.7 / 5.0.3 / 1.7.9 | Cache asíncrono, sesión de autenticación y cliente HTTP |
| **Formularios y Validación** | React Hook Form + Zod | 7.54.2 / 3.24.1 | Validación tipada de formularios y contratos |
| **Visualización y Reportes** | Recharts + jsPDF + autoTable | 2.15.0 / 4.2.1 / 5.0.8 | Gráficos de avance y exportación de reportes/manuales en PDF |
| **Backend API** | Express.js | 4.21.2 | API RESTful, servicio de estáticos (`/docs`, `dist/`) y middleware RBAC |
| **Seguridad y Autenticación** | jsonwebtoken + bcryptjs + qrcode | 9.0.2 / 2.4.3 / 1.5.4 | Tokens JWT, hash de contraseñas y generación QR para MFA TOTP |
| **Archivos y Correo** | Multer + Nodemailer | 1.4.5-lts.1 / 10.0.10 | Carga multipart de entregables y envío SMTP real |

### 1.3 Modelo de Despliegue y Persistencia Actual
- **Punto de entrada único (`server.ts`):** En desarrollo monta `vite.middlewares` (`npm run dev` → `tsx server.ts`) y en producción sirve los estáticos compilados desde `dist/` (`npm run start` → `node server.ts`), escuchando en `process.env.PORT || 3000` y exponiendo verificación de salud en `GET /api/health`.
- **Modelo de persistencia híbrido (limitación crítica para producción masiva):**
  1. **Datos en memoria con semilla inicial:** Programas, matrículas, asignaciones, trabajos de investigación, hitos, avances, sesiones, evaluaciones y notificaciones viven principalmente en estructuras en memoria inicializadas al arrancar el servidor.
  2. **Persistencia local en archivos JSON:** Determinados módulos persisten cambios en disco mediante archivos JSON ocultos en la raíz del proyecto (`.users-custom.json`, `.roles-custom.json`, `.smtp-config.json`, `.ti-files.json`, `.ti-folders.json`).
  3. **Almacenamiento físico de documentos:** Los archivos cargados en cada Trabajo de Investigación se almacenan en el sistema de archivos local bajo `uploads/ti-files/` (con respaldo automático en `/tmp/sigtpi-uploads/ti-files` si el volumen raíz es de solo lectura).

### 1.4 Brechas Técnicas y Funcionales Detectadas en v2.0

1. **Ausencia de dominio de investigación institucional:** SIGTPI v2.0 gestiona eficazmente trabajos de grado individuales, pero no contempla grupos de investigación, semilleros, convocatorias de proyectos I+D+i, presupuestos, avales de ética, producción científica bibliométrica ni transferencia tecnológica.
2. **Seguridad empresarial:** Falta federación de identidades institucionales (SSO SAML/OIDC), rotación de *refresh tokens*, registro de auditoría inmutable y firma digital con certificados X.509 reales.

---

## 2. Catálogo Detallado de Funcionalidades Actuales (SIGTPI v2.0)

### 2.1 Autenticación, Seguridad, Onboarding y RBAC
- **Inicio de sesión y sesión persistente (`Login.tsx`, `useAuthStore`):** Autenticación con correo y contraseña mediante JWT Bearer.
- **Control de Acceso Basado en Roles (RBAC):** Perfiles institucionales diferenciados (`ADM` Administrador, `COO` Coordinador, `DIR` Director, `TUT` Tutor, `EST` Estudiante y soporte a `JUR` Jurado) aplicados tanto en la navegación/rutas del frontend (`ProtectedRoute`) como en middlewares del backend.
- **Autenticación Multifactor (MFA / 2FA TOTP):** Configuración compatible con RFC 6238 (Google Authenticator, Authy, Microsoft Authenticator) con generación de código QR, verificación de códigos temporales y gestión desde configuración de cuenta.
- **Flujo de Onboarding y Asignación Inicial de Contraseña:** Al registrar un nuevo usuario se envía un correo de bienvenida con enlace directo (`/login?action=set-password&email=...`) hacia la pestaña *"Asignar Contraseña"*, conectado a `POST /api/auth/password/assign-initial` y `POST /api/auth/password/request-reset`. Generación de identificadores únicos mediante `crypto.randomUUID()` para evitar colisiones entre reinicios.

### 2.2 Tableros de Control y Visualización por Rol
- **Dashboard adaptativo (`Dashboard.tsx`):** Presentación diferenciada según el rol autenticado (visión agregada para `ADM`/`COO`/`DIR`, carga tutorial para `TUT` y estado del trabajo de grado para `EST`).
- **Analítica gráfica (`TIDashboardChart.tsx`):** Indicadores y gráficos de distribución por estado, progreso de trabajos de investigación y alertas activas.
- **Paneles operativos integrados:** Tarjetas de alertas administrativas (`AdminNotificationsCard.tsx`) y resumen de mensajería reciente (`DashboardMessagesCard.tsx`).

### 2.3 Gestión de Usuarios, Roles y Programas Académicos
- **Administración de usuarios (`Users.tsx`):** Listado, búsqueda, creación, edición, activación/desactivación y asignación de roles RBAC (acceso restringido a `ADM`).
- **Registro rápido de estudiantes (`RegisterStudentModal.tsx`):** Alta ágil de maestrantes/doctorandos con vínculo a programas académicos.
- **Gestión de programas (`Programs.tsx`, `ProgramListComponent.tsx`):** Catálogo de programas de postgrado (Especialización, Maestría, Doctorado), modalidades, créditos y endpoints de matrículas y prerrequisitos académicos.

### 2.4 Gestión de Tutorías, Carga Docente y Comités
- **Asignaciones tutoriales (`Assignments.tsx`):** Vinculación entre estudiantes, trabajos de investigación y tutores principales, con visibilidad segmentada (*Mi Tutoría*, *Tutorías Asignadas*, *Asignaciones*).
- **Control de carga docente y perfiles de tutor (`TutorDetailModal.tsx`, `TutorAssignedWorksModal.tsx`):** Visualización de cupos, trabajos activos por tutor y distribución de carga académica.
- **Soporte a co-tutorías y comités:** Endpoints en `/server.ts` para asignación de co-tutores y conformación de comités evaluadores.

### 2.5 Gestión del Ciclo de Vida de Trabajos de Investigación (TI)
- **Catálogo y ficha integral (`TI.tsx`, `TIDetail.tsx`):** Registro de propuestas, anteproyectos y tesis con seguimiento por etapas y estados formales.
- **Planificación temporal (`GanttChart.tsx`):** Diagrama de Gantt interactivo para visualización de hitos, fechas planificadas, desviaciones y avance porcentual.
- **Hitos, bitácora de avances y alertas:** Registro cronológico de entregas parciales, observaciones del tutor, seguimiento de alertas tempranas y cambios de estado.
- **Exportación ejecutiva a PDF (`ExportPDFModal.tsx`):** Generación del lado del cliente con `jsPDF` y `jspdf-autotable` de informes consolidados de avance y seguimiento.

### 2.6 Repositorio Documental por TI y Versionado
- **Gestor documental integrado (`TIFilesManager.tsx`):** Organización estructurada en **6 carpetas normativas** por cada Trabajo de Investigación, con persistencia de metadatos en `.ti-folders.json` y `.ti-files.json`.
- **Versionado y restauración de entregables:** Carga de archivos físicos mediante `multer` en `uploads/ti-files/`, historial de versiones por documento, descarga y restauración de versiones anteriores.
- **Servicios documentales base (estado preliminar):** Endpoints dedicados para verificación de similitud documental y firma electrónica PKI (actualmente simulados a nivel de demostración).

### 2.7 Sesiones Tutoriales, Actas y Evaluaciones (Cobertura Backend)
- **Sesiones y actas:** Endpoints REST para programación de reuniones tutoriales, registro de asistencia y compromisos en actas.
- **Evaluaciones, rúbricas y dictámenes:** Endpoints REST para definición de rúbricas, registro de puntajes de evaluación y emisión de dictámenes académicos (pendientes de consolidación completa en flujos de interfaz y persistencia relacional).

### 2.8 Mensajería Institucional, Notificaciones y Administración del Sistema
- **Envío de correos con categorías y plantillas (`SendMessageModal.tsx`):**
  - 9 categorías institucionales de mensajes con plantillas predeterminadas seleccionables mediante lista desplegable y botones de acceso rápido.
  - Persistencia en `localStorage` (`sigtpi_last_message_category`) de la última categoría empleada.
  - Despacho real mediante SMTP configurado con `nodemailer`.
- **Configuración del sistema (`Settings.tsx`):**
  - Parámetros de servidor SMTP (host, puerto, TLS, credenciales) con prueba de conexión y persistencia en `.smtp-config.json`.
  - Gestión de perfil de usuario, MFA y preferencias de notificación (`NotificationPreferencesModal.tsx`).
  - Centro de documentación con acceso a manuales funcionales y técnicos en PDF servidos desde `/docs` y descarga de código fuente restringida exclusivamente al rol `ADM`.
- **Notificaciones Push y alertas críticas (`PushNotificationCenter.tsx`, `PushNotificationBanner.tsx`):** Vigilancia en segundo plano (`/api/notifications/push/critical-events`) y bandeja de notificaciones en barra superior.

---

## 3. Especificación de Nuevas Funcionalidades de Investigación (SIGTPI v3.0)

La versión **3.0** expande la frontera funcional de SIGTPI para convertirlo en un **CRIS (Current Research Information System)** institucional integrado con la gestión de postgrados. Esto elimina la desconexión habitual entre la formación de posgrado (tesis/tutorías) y la producción científica oficial de la universidad.

### 3.1 Módulo de Estructuras de Investigación (Grupos, Líneas y Semilleros)
**Objetivo:** Modelar la arquitectura investigativa de la institución y vincular cada trabajo de grado, docente y estudiante a una estructura formal.

- **Registro y gobernanza de Grupos de Investigación:** Código institucional/nacional, facultad/centro adscrito, líder de grupo, categorización (ej. A1, A, B, C o equivalente nacional), vigencia de aval institucional y plan estratégico.
- **Catálogo de Líneas y Sublíneas de Investigación:** Taxonomía jerárquica alineada con áreas OCDE / UNESCO y Objetivos de Desarrollo Sostenible (ODS), vinculable a programas de postgrado, tesis y proyectos.
- **Gestión de Semilleros de Investigación:** Inscripción de estudiantes de pregrado y postgrado, tutores de semillero, planes de formación investigativa, actas de reuniones y trazabilidad del paso de semillerista a maestrante/investigador.
- **Perfiles y trayectorias de investigadores:** Directorio público/interno con filiación, rol en grupos, áreas de experticia, disponibilidad de dirección y sincronización con identificadores persistentes.

### 3.2 Gestión Integral de Proyectos I+D+i y Convocatorias
**Objetivo:** Administrar el ciclo completo de proyectos de investigación, desarrollo tecnológico e innovación con financiación interna, externa o cofinanciada.

- **Gestor de Convocatorias:** Definición de términos de referencia, calendario (apertura, cierre, evaluación, elegibles, adjudicación), montos máximos, modalidades (investigación básica, aplicada, creación artística, innovación social) y requisitos documentales.
- **Formulación Estructurada de Propuestas:** Formulario multipaso con resumen ejecutivo, planteamiento del problema, marco metodológico, equipo investigador con dedicación horaria, cronograma tipo Gantt, productos comprometidos y matriz de riesgos.
- **Evaluación Externa por Pares (Peer Review):** Asignación de pares evaluadores anónimos, declaración de conflicto de intereses, rúbricas ponderadas por convocatoria, cálculo de puntaje consolidado y generación automática de listado de elegibles.
- **Gestión Presupuestal y Ejecución Financiera:**
  - Estructura de rubros presupuestales (talento humano, equipos, software, materiales, salidas de campo, publicaciones APC, movilidad académica, administración).
  - Desglose por fuente de financiación (efectivo interno, especie/horas docente, financiador externo, contrapartida empresarial).
  - Control de disponibilidad, solicitudes de ejecución/compras, traslados presupuestales entre rubros, prórrogas y cierre técnico-financiero.
- **Vinculación Tesis–Proyecto:** Asociación directa de uno o más Trabajos de Investigación de postgrado (v2.0) como productos comprometidos o subproyectos dentro de un Proyecto I+D+i mayor.

### 3.3 Comité de Ética, Bioética e Integridad Científica
**Objetivo:** Garantizar cumplimiento ético y legal auditable para toda investigación con seres humanos, datos personales sensibles, animales, material biológico o patrimonio ambiental/cultural.

- **Sometimiento de Protocolos Éticos:** Expediente digital vinculado a una Tesis (TI) o Proyecto I+D+i que incluye protocolo metodológico, formatos de consentimiento/asentimiento informado, instrumentos de recolección, plan de manejo de datos personales y pólizas si aplica.
- **Clasificación Automática de Nivel de Riesgo:** Cuestionario de tamizaje inicial (*Sin riesgo*, *Riesgo mínimo*, *Riesgo mayor que el mínimo*) que determina ruta de revisión expedita o revisión por sesión plenaria del comité.
- **Flujo Colegiado de Revisión:** Asignación de ponentes, deliberación, actas de sesión del comité y emisión de concepto formal (*Aprobado*, *Aprobado sujeto a ajustes menores*, *Diferido*, *No aprobado*).
- **Certificado de Aval Ético Verificable:** Emisión en PDF con código único, firma digital y **código QR de verificación pública** (útil para revistas científicas y entes financiadores), más alertas de renovación anual o cierre por eventos adversos.

### 3.4 Producción Científica, Bibliometría e Identificadores Persistentes
**Objetivo:** Consolidar, validar y medir la producción académica de docentes, estudiantes y grupos con datos interoperables a nivel internacional.

- **Catálogo Tipificado de Productos de Investigación:**
  - *Nuevo conocimiento:* Artículos en revistas indexadas, libros resultado de investigación, capítulos de libro, patentes, variedades vegetales, obras de creación artística.
  - *Desarrollo tecnológico e innovación:* Software registrado, prototipos industriales, secretos empresariales, normas técnicas, consultorías científico-tecnológicas.
  - *Apropiación social y formación:* Ponencias en congresos, eventos científicos, informes técnicos, tesis dirigidas y sustentadas (alimentadas automáticamente desde el módulo de TI).
- **Integración con Identificadores y APIs Bibliográficas:**
  - **ORCID:** Vinculación OAuth del investigador e importación/exportación bidireccional de publicaciones.
  - **DOI / Crossref & DataCite:** Autocompletado instantáneo de metadatos bibliográficos al ingresar un DOI.
  - **OpenAlex / Scopus / Web of Science (vía API institucional):** Captura periódica de conteo de citas, índice h, cuartiles (Q1–Q4) y redes de coautoría nacional e internacional.
- **Validación Institucional y Deduplicación:** Flujo de curaduría por Vicerrectoría/Dirección de Investigación para verificar filiación institucional correcta, evitar duplicados entre coautores internos y generar reportes de productividad e incentivos docentes.

### 3.5 Ciencia Abierta, Propiedad Intelectual y Repositorio Institucional FAIR
**Objetivo:** Asegurar visibilidad global, preservación a largo plazo y protección jurídica de los resultados de investigación.

- **Publicación Automatizada en Repositorio Institucional:** Cuando un Trabajo de Investigación alcanza estado *Aprobado y Sustentado* y completa la firma del acta de grado, el sistema prepara automáticamente el paquete de depósito (documento final PDF/A, metadatos Dublin Core/DataCite, licencia Creative Commons y autorización de publicación).
- **Gestión de Embargos y Acceso Restringido:** Reglas temporales de embargo (6, 12 o 24 meses) para tesis o datasets sujetos a trámite de patente o publicación en revista, con liberación programada automática.
- **Interoperabilidad OAI-PMH 2.0 y Principios FAIR:** Exposición de proveedor de metadatos OAI-PMH para cosecha por repositorios externos (DSpace, LA Referencia, OpenAIRE, Google Scholar) y soporte a planes de gestión de datos (DMP) y publicación de datasets con DOI.
- **Módulo de Propiedad Intelectual (PI):** Registro de declaraciones de invención, derechos de autor (software y obras), signos distintivos, acuerdos de confidencialidad (NDA), cesiones de derechos y alertas de vencimiento de anualidades ante oficinas de patentes.

### 3.6 Banco de Retos y Vinculación Universidad–Empresa–Estado (UEE)
**Objetivo:** Conectar las capacidades de postgrado e investigación con necesidades reales del entorno productivo, social y gubernamental.

- **Portal de Retos Externos:** Entidades aliadas (empresas, alcaldías, ONG, hospitales) publican problemáticas técnicas o sociales susceptibles de abordarse mediante tesis de maestría/doctorado o proyectos I+D+i.
- **Emparejamiento (Matching) de Capacidades:** Asociación entre retos publicados, líneas de investigación, grupos y estudiantes que buscan tema de Trabajo de Investigación.
- **Gestión de Convenios y Transferencia Tecnológica:** Repositorio de convenios marco/específicos, seguimiento a entregables de consultoría, acuerdos de licenciamiento y portafolio de tecnologías transferibles o *spin-offs* universitarias.

---

## 4. Mejoras Técnicas y Funcionales a Módulos Existentes (v2.0 → v3.0)

Además de los nuevos módulos de investigación, SIGTPI v3.0 debe modernizar la base tecnológica y completar los flujos existentes de la versión 2.0.

### 4.1 Migración de Persistencia y Almacenamiento Empresarial
| Componente v2.0 | Limitación Actual | Mejora Objetivo v3.0 |
|---|---|---|
| Datos en memoria + `.json` locales | Pérdida de cambios no persistidos al reiniciar; imposibilidad de replicación horizontal | **PostgreSQL 16+** con esquema normalizado, migraciones versionadas (Prisma/Drizzle), índices compuestos, *soft-delete* y respaldos automáticos PITR |
| Archivos en `uploads/ti-files/` | Acoplamiento al disco local del contenedor; riesgo de pérdida en entornos efímeros | **Almacenamiento de Objetos S3 / Google Cloud Storage** con URLs pre-firmadas de corta duración, cifrado en reposo (AES-256), control de cuotas y escaneo antimalware (ClamAV) en carga |
| Sesiones y caché en proceso | Estado ligado a una sola instancia Node.js | **Redis** para sesiones revocables, *rate limiting* distribuido, caché de analítica y colas de trabajo asíncronas |

### 4.2 Seguridad, Identidad Federada y Cumplimiento Normativo
- **Single Sign-On (SSO) Institucional:** Integración nativa con SAML 2.0 y OpenID Connect (Microsoft Entra ID / Azure AD, Google Workspace for Education, Keycloak) coexistiendo con autenticación local para jurados o evaluadores externos.
- **Gestión Avanzada de Sesiones y Credenciales:** *Access tokens* JWT de corta vida (15 min) + *Refresh tokens* rotativos en cookies `HttpOnly; SameSite=Strict`, revocación remota de sesiones activas, bloqueo progresivo ante fuerza bruta y política de contraseñas con Argon2id / bcrypt reforzado.
- **RBAC + ABAC (Control por Ámbito):** Evolución del RBAC plano actual a permisos granulares con alcance territorial (*scope*) por Facultad, Programa, Cohorte o Grupo de Investigación (un Coordinador solo administra los programas bajo su jurisdicción).
- **Auditoría Inmutable (Audit Trail):** Registro obligatorio de toda acción crítica (cambios de calificación, aprobación de hitos, asignación de roles, descarga de documentos confidenciales, cambios presupuestales) con usuario, rol, IP, marca de tiempo y verificación de integridad.
- **Firma Electrónica Real (X.509 / PAdES):** Reemplazo de la simulación PKI actual por firma digital certificada sobre PDF (PAdES) con sello cronológico (RFC 3161) y código QR de validación institucional para actas de sustentación, dictámenes y avales éticos.

### 4.3 Mejoras al Módulo de Trabajos de Investigación y Tutorías
- **Revisión Colaborativa de Documentos en Línea:** Visor PDF integrado sobre el gestor documental (`TIFilesManager`) que permite a tutores y jurados agregar anotaciones ancladas a página/párrafo, comparar versiones (`v1` vs `v2`) y marcar observaciones como resueltas antes de habilitar el siguiente hito.
- **Agenda Tutorial y Videoconferencia:** Sincronización bidireccional de sesiones tutoriales con Google Calendar y Microsoft Outlook, generación automática de enlace de reunión (Meet/Teams/Zoom), registro de asistencia y firma digital del acta de sesión por tutor y estudiante.
- **Antiplagio e Integridad Real:** Reemplazo del endpoint simulado de similitud por conector API/LTI hacia herramientas institucionales (Turnitin, iThenticate, Compilatio o Ouriginal) con almacenamiento del reporte de originalidad y umbrales configurables por programa.
- **Gantt Inteligente y Dependencias:** Evolución de `GanttChart.tsx` para soportar dependencias entre hitos (ej. *Trabajo de Campo* bloqueado hasta obtener *Aval de Ética*), ruta crítica y reprogramación con trazabilidad de solicitudes de prórroga.

### 4.4 Consolidación del Módulo de Evaluaciones, Jurados y Sustentación
- **Constructor de Rúbricas Configurables:** Interfaz completa para que coordinadores definan criterios, niveles de desempeño, pesos porcentuales y umbrales de aprobación diferenciados por modalidad (monografía, artículo publicable, tesis doctoral, proyecto aplicado).
- **Portal de Jurados y Pares Externos:** Acceso simplificado mediante enlaces seguros de vigencia controlada (sin requerir alta administrativa compleja) para que jurados nacionales/internacionales revisen el documento, diligencien la rúbrica y firmen el concepto en modalidad *simple* o *doble ciego*.
- **Programación y Acta de Sustentación:** Gestión de sala/enlace, convocatoria oficial automática, registro de calificación consolidada (Aprobado, Meritorio, Laureado, Aplazado) y emisión automática del Acta de Sustentación multifirma.

### 4.5 Analítica Avanzada, Alertas Predictivas y Reportes Regulatorios
- **Motor de Alerta Temprana de Rezago y Deserción:** Reglas configurables e indicadores de riesgo por estudiante basados en días sin sesiones tutoriales, vencimiento de hitos, entregas rechazadas consecutivas y proximidad del límite reglamentario de permanencia.
- **Tableros Ejecutivos Multicriterio:** Filtros cruzados por facultad, programa, cohorte, tutor, grupo de investigación y período académico; cálculo automático de tasa de graduación oportuna, tiempo medio a sustentación y carga tutorial balanceada.
- **Exportaciones Multiformato y Acreditación:** Además de PDF, exportación a Excel (`.xlsx`) y CSV con estructuras preconfiguradas para procesos de acreditación de alta calidad y reportes ante ministerios de educación o ciencia (ej. SNIES, Scienti/CvLAC/GrupLAC o equivalentes regionales).

### 4.6 Motor de Comunicaciones Omnicanal y Automatización
- **Colas Asíncronas y Observabilidad de Entregas:** Desacoplamiento del envío SMTP mediante cola de trabajos (BullMQ/Redis) con reintentos exponenciales, registro de estado (*encolado, enviado, rebotado, abierto*) y soporte a proveedores transaccionales (SMTP, Amazon SES, SendGrid, Microsoft Graph).
- **Gestor Administrativo de Plantillas:** Evolución de las plantillas estáticas de `SendMessageModal.tsx` a un editor administrativo persistido en base de datos con variables dinámicas (`{{estudiante}}`, `{{titulo_ti}}`, `{{fecha_limite}}`, `{{enlace_accion}}`), versiones por idioma y previsualización en vivo.
- **Notificaciones Web Push Reales y Programador (Scheduler):** Implementación de Service Worker + claves VAPID para notificaciones nativas incluso con la pestaña cerrada, y tareas programadas (*cron*) para recordatorios automáticos a 15, 7 y 1 día antes del vencimiento de hitos, prórrogas o informes de proyecto.
- **Correo Entrante Real:** Integración vía webhook (Inbound Parse) o poller IMAP seguro para registrar respuestas por correo electrónico directamente en el hilo de mensajería del Trabajo de Investigación o Proyecto correspondiente.

---

## 5. Arquitectura Objetivo v3.0 y Modelo de Datos Conceptual

### 5.1 Diagrama de Arquitectura Objetivo (v3.0)


![ ](ARQUITECTURA_v3.png)


```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                       CLIENTES Y PORTALES (FRONTEND SPA)                     │
│  React 19 / TypeScript / Tailwind / TanStack Query / PWA Service Worker      │
│  ┌──────────────────┐ ┌──────────────────────┐ ┌───────────────────────────┐ │
│  │ Portal Postgrado │ │ Portal Investigación │ │ Portal Jurados / Retos    │ │
│  │ (TI, Gantt, Actas│ │ (Grupos, Proyectos,  │ │ (Evaluación Externa,      │ │
│  │  Tutorías, PDF)  │ │  Ética, Bibliometría)│ │  Verificación QR, UEE)    │ │
│  └──────────────────┘ └──────────────────────┘ └───────────────────────────┘ │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │ HTTPS / TLS 1.3 / JWT + OIDC
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                 API GATEWAY & MODULAR MONOLITH (NODE.JS / TS)                │
│  AuthN (SSO/MFA) │ RBAC+ABAC │ Rate Limiter │ Audit Middleware │ OpenAPI 3.1 │
│  ──────────────────────────────────────────────────────────────────────────  │
│  [Identidad] [Académico/TI] [Evaluaciones] [Grupos/Semilleros]               │
│  [Proyectos/Presupuesto] [Comité Ética] [Producción/PI] [OAI-PMH / Reportes] │
└──────┬──────────────────────┬──────────────────────────┬─────────────────────┘
       │                      │                          │
       ▼                      ▼                          ▼
┌─────────────────┐  ┌─────────────────────┐  ┌────────────────────────────────┐
│   PostgreSQL    │  │   Redis + Workers   │  │  Object Storage (S3 / GCS)     │
│  (Datos ACID,   │  │  - Cola SMTP/Push   │  │  - Versiones de Tesis/Anexos   │
│   Audit Log,    │  │  - Sincronización   │  │  - Actas Firmadas (PDF/A)      │
│   Full-Text)    │  │    ORCID/Crossref   │  │  - Datasets Ciencia Abierta    │
│                 │  │  - Cron de Alertas  │  │  - Escaneo Antimalware         │
└─────────────────┘  └─────────────────────┘  └────────────────────────────────┘
                                       │
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     ECOSISTEMA DE INTEGRACIONES EXTERNAS                     │
│  IdP (SAML/OIDC) │ ORCID │ Crossref/OpenAlex │ Turnitin LTI │ PKI/TSA        │
│  SMTP/SES/Graph  │ Google/Outlook Calendar   │ OAI-PMH (DSpace/LA Referencia)│
└──────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Matriz Comparativa SIGTPI v2.0 vs SIGTPI v3.0

| Dimensión | SIGTPI v2.0 (Estado Actual) | SIGTPI v3.0 (Arquitectura Objetivo) |
|---|---|---|
| **Ámbito de dominio** | Tutorías y Trabajos de Grado de Postgrado | Ecosistema integrado de Postgrados + Investigación Institucional (CRIS) |
| **Persistencia de datos** | Memoria + archivos `.json` locales | PostgreSQL relacional ACID + migraciones versionadas |
| **Gestión documental** | Disco local (`uploads/ti-files/`) con 6 carpetas | Object Storage (S3/GCS), visor con anotaciones, PDF/A y preservación FAIR |
| **Seguridad e identidad** | Login local + JWT + MFA TOTP + RBAC plano | SSO institucional (SAML/OIDC) + MFA + RBAC/ABAC por ámbito + Audit Log inmutable |
| **Integridad y firma** | Endpoints simulados de similitud y PKI | Turnitin/iThenticate vía API/LTI + Firma digital PAdES X.509 con verificación QR |
| **Evaluación académica** | Endpoints base de rúbricas/dictámenes | Flujo integral de rúbricas dinámicas, evaluación doble ciego y actas multifirma |
| **Investigación I+D+i** | No contemplada | Grupos, semilleros, convocatorias, proyectos, presupuesto, ética y bibliometría |
| **Interoperabilidad** | SMTP saliente y descargas locales | ORCID, DOI/Crossref, OpenAlex, OAI-PMH 2.0, Calendarios y webhooks |
| **Comunicaciones** | Envío síncrono SMTP + plantillas en cliente | Colas asíncronas, editor de plantillas en BD, Web Push VAPID y correo entrante real |

### 5.3 Modelo de Datos Conceptual (Entidades Clave v3.0)

1. **Núcleo de Identidad y Gobernanza:**
   - `organizations_units` (facultades, departamentos, centros), `users`, `roles`, `permissions`, `user_role_scopes`, `mfa_devices`, `sessions`, `audit_logs`.
2. **Núcleo Académico y Tutorías (Evolución v2.0):**
   - `academic_programs`, `cohorts`, `enrollments`, `research_works` (TI), `work_participants` (estudiante, tutor, co-tutor, asesor), `milestones`, `milestone_dependencies`, `tutorial_sessions`, `session_minutes`, `document_folders`, `document_files`, `document_versions`, `document_annotations`, `similarity_reports`.
3. **Núcleo de Evaluación y Sustentación:**
   - `rubric_templates`, `rubric_criteria`, `evaluation_assignments`, `evaluations`, `evaluation_scores`, `defense_schedules`, `signed_certificates`.
4. **Núcleo de Investigación Institucional (Nuevo en v3.0):**
   - `research_groups`, `research_lines`, `research_seedbeds` (semilleros), `group_memberships`.
   - `funding_calls` (convocatorias), `research_projects`, `project_team_members`, `project_deliverables`, `budget_items`, `budget_transactions`, `project_work_links` (vínculo Proyecto ↔ Tesis).
   - `ethics_protocols`, `ethics_reviews`, `ethics_approvals`.
   - `research_outputs` (artículos, libros, software, patentes), `output_authors`, `bibliometric_snapshots`, `ip_assets` (propiedad intelectual), `repository_deposits` (OAI-PMH / embargos).
   - `external_partners`, `innovation_challenges` (banco de retos UEE), `agreements` (convenios).
5. **Núcleo de Comunicaciones y Automatización:**
   - `message_categories`, `message_templates`, `messages`, `delivery_events`, `notification_preferences`, `push_subscriptions`, `scheduled_jobs`.

### 5.4 Requisitos No Funcionales (RNF) de SIGTPI v3.0
- **Seguridad y Privacidad:** Cumplimiento de protección de datos personales (Habeas Data / Ley 1581 / GDPR según jurisdicción), cifrado TLS 1.3 en tránsito y AES-256 en reposo, prevención sistemática OWASP ASVS Nivel 2.
- **Disponibilidad y Continuidad:** Disponibilidad objetivo $\ge 99.5\%$, RPO $\le 15$ minutos, RTO $\le 2$ horas, despliegue contenerizado *stateless* con balanceo de carga y pruebas de respaldo periódicas.
- **Rendimiento:** Tiempo de respuesta p95 $< 300\text{ ms}$ en APIs transaccionales, soporte para carga de documentos de hasta 100 MB mediante carga directa firmada a Object Storage y paginación en servidor para todos los listados.
- **Accesibilidad y Usabilidad:** Cumplimiento WCAG 2.1 Nivel AA, diseño responsivo móvil/escritorio y soporte de internacionalización (`es`/`en`) para jurados e investigadores internacionales.
- **Observabilidad:** Logs estructurados JSON con *correlation ID*, métricas Prometheus/OpenTelemetry, monitoreo de colas de correo/sincronización y tablero técnico de salud (`/api/health` + `/api/ready`).

---

## 6. Hoja de Ruta por Fases, Riesgos y Criterios de Aceptación

### 6.1 Plan de Implementación Sugerido (4 Fases)

| Fase | Denominación | Entregables Principales | Valor Institucional |
|---|---|---|---|
| **Fase 1** | **Fundación de Datos y Seguridad Empresarial** | Migración completa a PostgreSQL + Object Storage (S3/GCS), Redis, SSO SAML/OIDC, RBAC/ABAC por ámbito y Audit Log inmutable. | Elimina volatilidad de datos de v2.0 y habilita despliegue productivo multi-facultad. |
| **Fase 2** | **Consolidación de Tutorías, Evaluaciones y Comunicaciones** | Interfaz completa de rúbricas dinámicas, portal de jurados externos, firma PAdES real, visor PDF con anotaciones, colas SMTP/Push VAPID y reportes regulatorios. | Cierra al 100% los flujos parciales de v2.0 y eleva la productividad tutorial. |
| **Fase 3** | **Núcleo de Investigación Institucional (I+D+i)** | Módulos de Grupos, Líneas, Semilleros, Convocatorias, Proyectos I+D+i, Presupuesto por rubros, Comité de Ética con aval QR y vínculo Tesis–Proyecto. | Extiende SIGTPI de postgrados a gestión formal de investigación universitaria. |
| **Fase 4** | **Bibliometría, Ciencia Abierta y Vinculación UEE** | Integraciones ORCID, Crossref/DOI, OpenAlex, Repositorio OAI-PMH FAIR, Propiedad Intelectual, Banco de Retos UEE y analítica predictiva de rezago. | Posiciona a la institución con trazabilidad científica internacional y transparencia abierta. |

### 6.2 Riesgos Principales y Estrategias de Mitigación
1. **Migración de datos históricos sin pérdida:** Diseñar scripts idempotentes de migración desde los archivos `.json` y `uploads/` actuales hacia PostgreSQL y Object Storage con validación de checksums SHA-256.
2. **Adopción por múltiples actores (docentes, jurados externos, comités):** Implementar vistas simplificadas sin fricción para externos, capacitación por roles y guías embebidas actualizadas por versión.
3. **Dependencia de APIs externas (ORCID, Crossref, Turnitin, SMTP):** Aplicar patrón *Circuit Breaker*, colas con reintentos y degradación elegante para que fallos de terceros nunca bloqueen procesos académicos internos.
4. **Complejidad normativa entre facultades:** Mantener catálogos parametrizables (estados, rúbricas, carpetas normativas, niveles de riesgo ético y rubros presupuestales) en lugar de reglas codificadas de forma rígida.

### 6.3 Criterios de Aceptación para Liberación de SIGTPI v3.0
- Cero persistencia crítica en memoria o archivos JSON locales; 100% de entidades críticas respaldadas en PostgreSQL y Object Storage.
- Trazabilidad auditable de extremo a extremo desde una **convocatoria/proyecto** o **trabajo de grado**, pasando por **aval ético**, **evaluación por pares/jurados**, **acta firmada** y **producto científico publicado con DOI/ORCID**.
- Pruebas automatizadas de integración y autorización RBAC/ABAC verificando aislamiento estricto de datos entre roles y programas.
- Validación exitosa de cosecha de metadatos vía **OAI-PMH 2.0** y verificación pública mediante **QR** de al menos un Aval de Ética y un Acta de Sustentación.
