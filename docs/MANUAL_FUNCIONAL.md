# SIGTPI v2.0 — Manual Funcional de Operación del Sistema por Roles

**Código:** `SIGTPI-MF-2026-v2.0`  
**Versión del Sistema:** 2.0.0 (Edición Oficial)  
**Fecha de Emisión:** Septiembre de 2026  
**Formato PDF Oficial:** [`docs/MANUAL_FUNCIONAL_SIGTPI_v2.0.pdf`](./MANUAL_FUNCIONAL_SIGTPI_v2.0.pdf)

---

## 1. Introducción y Misión de SIGTPI

El **Sistema Integral de Gestión de Tutorías de Postgrado y Trabajos de Investigación (SIGTPI)** versión 2.0 es la plataforma institucional concebida para articular, digitalizar y transparentar todo el ciclo formativo de investigación en programas de posgrado (Especializaciones, Maestrías y Doctorados).

SIGTPI centraliza la interacción entre estudiantes tesistas, docentes tutores, coordinadores académicos y directores de programa, erradicando la dispersión de entregables por correo electrónico y garantizando el cumplimiento riguroso de los cronogramas académicos.

### Mejoras de la Versión 2.0
- **Nueva Identidad Visual de Alto Contraste:** Menús, filtros de diagnóstico rápido y barras de herramientas con colores institucionales sólidos y legibilidad superior sin degradados confusos.
- **Seguridad Robusta:** Autenticación en dos factores (MFA / 2FA) opcional para cada usuario con claves de emergencia.
- **Carpeta Digital Avanzada:** Repositorio de archivos estructurado en subcarpetas con versionamiento histórico.
- **Acceso Directo a Manuales y Respaldo:** Botones para descarga de manuales en PDF y respaldo seguro de código.

---

## 2. Acceso al Sistema y Gestión de Seguridad

### 2.1 Inicio de Sesión
1. Ingrese a la plataforma desde su navegador.
2. Ingrese su correo institucional (ej: `estudiante@posgrados.edu.co` o `tutor@posgrados.edu.co`) y su contraseña.
3. Si tiene activado el doble factor (MFA), introduzca el código de 6 dígitos generado en su celular.

### 2.2 Cambio de Contraseña y Seguridad
- Ingrese al menú **Configuración** en la barra superior.
- En la pestaña **Configuración de Cuenta por Perfiles**, desplácese al bloque **Seguridad y Cambio de Contraseña**.
- Ingrese su contraseña actual y defina una nueva clave con al menos 8 caracteres, combinando mayúsculas, minúsculas, números y símbolos.

### 2.3 Activación de Autenticación en Dos Factores (MFA / TOTP)
1. En **Configuración**, haga clic en **Activar Autenticación en Dos Pasos (MFA)**.
2. Se abrirá una ventana con un **código QR** y la clave secreta en texto.
3. Abra su aplicación autenticadora favorita (**Google Authenticator**, **Microsoft Authenticator** o **Authy**) y escanee el código QR.
4. **Guarde los 8 códigos de respaldo (Backup Codes)** en un lugar seguro. Estos códigos le permitirán acceder al sistema en caso de extraviar su teléfono móvil.
5. Ingrese el código dinámico de 6 dígitos que muestra su teléfono y presione **Verificar y Activar**.

---

## 3. Tablero de Control y Menú de Diagnóstico Rápido

El **Tablero de Control (Dashboard)** proporciona una panorámica completa de las investigaciones en curso.

### Menú de Diagnóstico Inicial
Ubicado en la parte superior del tablero, permite filtrar con un solo clic los trabajos de investigación según su condición:
- **Todos:** Lista consolidada de todos los proyectos de investigación.
- **En Curso:** Trabajos que se encuentran en fase de desarrollo o redacción activa.
- **En Revisión:** Trabajos con entregables pendientes de revisión por parte del tutor o jurados.
- **Finalizados / Sustentados:** Investigaciones aprobadas con sustentación completada.
- **Alertas de Cronograma:** Proyectos identificados con retrasos o fechas límite próximas a vencer.

### Diagrama de Gantt Interactivo
Permite consultar las semanas programadas, el avance porcentual, los hitos clave (Propuesta, Anteproyecto, Trabajo de Campo, Informe Final, Sustentación) y la semaforización de avance.

---

## 4. Guía de Operación por Roles

### 4.1 Estudiante Tesista (EST)
- **Consulta de Asignación:** En la pestaña **Mi Tutoría**, visualice a su docente tutor director, sus datos de contacto y línea de investigación.
- **Carpeta Digital de Entregables:**
  - Cree subcarpetas para ordenar su trabajo (ej. *Capítulo 1*, *Metodología*, *Anexos*).
  - Suba sus avances en formato PDF, Word (DOCX) o ZIP (hasta 50 MB por archivo).
  - El sistema conserva automáticamente el historial de versiones de cada documento.
- **Mensajería con el Tutor:** Utilice el botón **Mensaje al Tutor** para enviar consultas formales con notificación inmediata por correo.

### 4.2 Docente Tutor / Director de Grado (TUT)
- **Control de Capacidad:** Monitoree su cupo de tesistas activos (máximo 5 tesistas simultáneos según reglamento institucional).
- **Expediente del Tesista:** Al hacer clic en **Ver Trabajos Asignados**, consulte los avances de cada alumno, descargue sus borradores y examine el porcentaje de avance.
- **Calificación y Retroalimentación:** Emita dictámenes sobre los hitos entregados (*Aprobado*, *Con Observaciones*, *Rechazado*) adjuntando observaciones detalladas.
- **Centro de Comunicaciones:** Envíe comunicados individuales o grupales a sus tesistas asignados.

### 4.3 Coordinador de Posgrados (COO)
- **Asignación de Tutores:** En el módulo **Asignaciones**, vincule a los nuevos estudiantes con sus tutores idóneos según la afinidad investigativa y la disponibilidad docente.
- **Supervisión de Plazos:** Detecte tempranamente casos de retraso mediante las alertas de cronograma.
- **Comités y Sustentaciones:** Programe las fechas de sustentación de grado, registre el enlace virtual o aula asignada y designe a los tres jurados evaluadores.

### 4.4 Director de Posgrados (DIR)
- **Métricas Institucionales:** Monitoree indicadores globales de eficiencia terminal, tasas de graduación por cohorte y cumplimiento de metas académicas.
- **Reportes Oficiales PDF:** Genere informes consolidados en PDF con un clic para su presentación ante vicerrectoría o acreditación institucional.

### 4.5 Administrador del Sistema (ADM)
- **Gestión de Usuarios:** Creación, edición, reseteo de claves y asignación de múltiples roles a docentes y funcionarios.
- **Punto de Control V 2.0:** Acceso exclusivo para la descarga directa del código fuente completo empaquetado en formato `.tar.gz`.
- **Descarga de Manuales:** Acceso a los manuales técnicos y funcionales en formato PDF.

---

## 5. Preguntas Frecuentes (FAQ)

**1. ¿Qué hago si perdí el teléfono con mi autenticador MFA?**  
Utilice uno de los códigos de respaldo que guardó durante la activación. Si no dispone de ellos, comuníquese con el Administrador del Sistema (`ADM`) para reiniciar el segundo factor de su cuenta.

**2. ¿Cómo reemplazo un archivo que subí con errores?**  
En la Carpeta Digital, suba la versión corregida. El sistema conservará la versión anterior como respaldo histórico y marcará la nueva subida como la versión vigente.

**3. ¿Quién puede descargar el código fuente del sistema?**  
Únicamente los usuarios con rol Administrador (`ADM`) tienen habilitada esta función en la pestaña *Punto de Control V 2.0 y Manuales*. Los demás roles reciben una restricción de acceso con código 403 Forbidden.
