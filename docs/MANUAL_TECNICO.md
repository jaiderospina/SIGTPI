# SIGTPI v2.0 — Manual Técnico de Instalación, Configuración y Arquitectura

**Código:** `SIGTPI-MT-2026-v2.0`  
**Versión del Sistema:** 2.0.0 (Edición Oficial)  
**Fecha de Emisión:** Septiembre de 2026  
**Formato PDF Oficial:** [`docs/MANUAL_TECNICO_INSTALACION_ARQUITECTURA_SIGTPI_v2.0.pdf`](./MANUAL_TECNICO_INSTALACION_ARQUITECTURA_SIGTPI_v2.0.pdf)

---

## 1. Resumen Ejecutivo e Información del Sistema

El presente documento técnico constituye la especificación canónica y el manual oficial de ingeniería para el despliegue, aprovisionamiento, arquitectura y configuración del sistema **SIGTPI versión 2.0** (*Sistema Integral de Gestión de Tutorías de Postgrado y Trabajos de Investigación*).

SIGTPI ha sido concebido como una plataforma de misión crítica para instituciones de educación superior que gestionan programas de especialización, maestría y doctorado. Su propósito es garantizar la trazabilidad integral del proceso tutorial, desde la inscripción y formulación del anteproyecto hasta la sustentación pública ante jurados calificadores y emisión del dictamen de grado.

### Aspectos Clave de la Versión 2.0
- **Accesibilidad y Legibilidad Visual:** Eliminación de degradados oscuros y confusos en menús, filtros de diagnóstico y barras superiores en favor de tonos sólidos institucionales de alto contraste y legibilidad óptima (cumplimiento WCAG AA).
- **Control de Acceso Basado en Roles Estricto (RBAC):** Protección a nivel de endpoints y componentes; descarga de código fuente restringida exclusivamente al perfil Administrador (`ADM`).
- **Autenticación en Dos Factores (MFA / 2FA TOTP):** Estándar RFC 6238 compatible con Google Authenticator, Authy y Microsoft Authenticator, con generación de códigos QR y claves de respaldo.
- **Centro de Descargas y Documentación Integrada:** Generación de manuales técnicos y funcionales en formato PDF accesibles desde el repositorio y la interfaz web.

---

## 2. Arquitectura del Sistema

SIGTPI 2.0 implementa una arquitectura desacoplada basada en capas bien definidas que interactúan mediante contratos de API RESTful en formato JSON.

### 2.1 Diagrama Arquitectónico

```
┌────────────────────────────────────────────────────────────────────────┐
│                        CAPA DE PRESENTACIÓN (SPA)                      │
│                                                                        │
│   React 18  │  Vite 6  │  TypeScript  │  Tailwind CSS  │  TanStack Q5  │
│   ───────────────────────────────────────────────────────────────────  │
│   Tablero Ejecutivo  │  Gantt  │  Carpeta Digital  │  Gestor de RBAC   │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Peticiones HTTPS / JSON / Bearer JWT
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                 CAPA DE NEGOCIO Y API GATEWAY (EXPRESS)                │
│                                                                        │
│   Middleware de Autenticación JWT  │  Middlewares de Roles (RBAC)      │
│   ───────────────────────────────────────────────────────────────────  │
│   /api/auth/*       │  /api/users/*      │  /api/programs/*            │
│   /api/assignments  │  /api/ti/*         │  /api/system/*              │
│   Validador Zod     │  Multer Uploads    │  Generador PDF (jsPDF)      │
└───────────────────┬───────────────────────────────┬────────────────────┘
                    │                               │
                    ▼                               ▼
┌───────────────────────────────────────┐ ┌──────────────────────────────┐
│        CAPA DE ALMACENAMIENTO         │ │     CAPA DE PERSISTENCIA     │
│                                       │ │                              │
│   Directorio /uploads                 │ │   Base de Datos Relacional   │
│   - Versionamiento de entregables     │ │   - Usuarios, Roles y MFA    │
│   - Aislamiento por proyecto TI       │ │   - Tesis, Hitos y Rúbricas  │
│   - Subcarpetas y metadatos JSON      │ │   - Tareas y Notificaciones  │
└───────────────────────────────────────┘ └──────────────────────────────┘
```

### 2.2 Stack Tecnológico Detallado

| Componente | Tecnología | Versión | Rol en el Ecosistema |
|---|---|---|---|
| **Runtime** | Node.js (LTS) / Bun | >= 20.x | Entorno de ejecución de backend y herramientas |
| **Lenguaje** | TypeScript | 5.6.3 | Tipado estático transversal (frontend y servidor) |
| **Frontend Core** | React + ReactDOM | 18.3.1 | Biblioteca de componentes de interfaz de usuario |
| **Build Tool** | Vite | 6.0.5 | Compilador y servidor de desarrollo HMR ultrarrápido |
| **Backend Framework** | Express.js | 4.21.2 | Servidor de endpoints REST y middleware de seguridad |
| **Estilizado** | Tailwind CSS | 3.4.17 | Framework CSS utilitario con paleta corporativa Navy |
| **Gestión de Estado** | TanStack Query + Zustand | 5.62 / 5.0 | Cache de servidor asíncrono y estado de sesión |
| **Seguridad Criptográfica** | jsonwebtoken + bcryptjs | 9.0.2 / 2.4.3 | Generación de tokens JWT y hashing con salt 10 |
| **MFA / 2FA** | qrcode + TOTP RFC 6238 | 1.5.4 | Algoritmo TOTP dinámico y renderizado de QR |
| **Manejo de Archivos** | Multer | 1.4.5-lts | Almacenamiento multipart/form-data de entregables |
| **Generación de PDFs** | jsPDF + autoTable | 4.2.1 / 5.0.8 | Generación de reportes y manuales en PDF |

---

## 3. Requisitos del Sistema

### 3.1 Requisitos de Hardware
- **Entorno de Desarrollo:**
  - CPU: 2 núcleos a 2.0 GHz o superior
  - RAM: 4 GB mínimo disponible
  - Disco: 2 GB de espacio libre
- **Entorno de Producción:**
  - CPU: 4 núcleos a 2.5 GHz o superior (Intel Xeon, AMD EPYC o ARM64)
  - RAM: 8 GB a 16 GB RAM
  - Disco: 50 GB+ SSD NVMe (según volumen estimado de documentos de tesis)
  - Red: Conexión de 100 Mbps+ con certificado TLS (HTTPS)

### 3.2 Requisitos de Software
- Node.js versión **20.x LTS** o superior
- npm versión **10.x** o Bun **1.1+**
- Git versión **2.30+**
- Navegadores soportados: Google Chrome 110+, Mozilla Firefox 110+, Microsoft Edge 110+, Safari 16+

---

## 4. Guía de Instalación y Configuración Paso a Paso

### Paso 1: Clonar el Repositorio
```bash
git clone https://github.com/institucion/sigtpi.git
cd sigtpi
```

### Paso 2: Configurar Variables de Entorno
```bash
cp .env.example .env
nano .env
```

### Paso 3: Instalar Dependencias
```bash
npm install
```

### Paso 4: Ejecutar en Modo Desarrollo
```bash
npm run dev
```
El servidor arrancará en `http://localhost:3000`.

### Paso 5: Compilación y Puesta en Marcha en Producción
```bash
# 1. Compilar aplicación para producción
npm run build

# 2. Iniciar servidor Express en modo producción
npm start
```

---

## 5. Matriz de Seguridad y Control de Acceso (RBAC)

El sistema discrimina estrictamente las operaciones permitidas por cada perfil:

| Operación / Endpoint | Administrador (ADM) | Coordinador (COO) | Director (DIR) | Tutor (TUT) | Estudiante (EST) |
|---|---|---|---|---|---|
| **Descarga de Código Fuente (.tar.gz)** | **SÍ (Exclusivo)** | NO (403) | NO (403) | NO (403) | NO (403) |
| **Gestión de Usuarios y Roles** | **SÍ** | NO | NO | NO | NO |
| **Creación de Programas Académicos** | **SÍ** | **SÍ** | **SÍ** | NO | NO |
| **Asignación de Tutores a Tesistas** | **SÍ** | **SÍ** | NO | NO | NO |
| **Subida de Entregables a Carpeta Digital** | **SÍ** | **SÍ** | NO | **SÍ** | **SÍ (Propio)** |
| **Evaluación y Aprobación de Hitos** | **SÍ** | **SÍ** | **SÍ** | **SÍ** | NO |
| **Configuración de Cuenta y 2FA TOTP** | **SÍ** | **SÍ** | **SÍ** | **SÍ** | **SÍ** |

---

## 6. Endpoints Principales de la API REST

### Autenticación y Cuentas
- `POST /api/auth/login`: Autenticación institucional con soporte para segundo factor TOTP.
- `GET /api/auth/me`: Retorna los datos del usuario en sesión y sus roles activos.
- `POST /api/auth/change-password`: Actualización de contraseña institucional.
- `POST /api/auth/mfa/setup`: Generación de secreto TOTP Base32 y código QR.
- `POST /api/auth/mfa/verify`: Confirmación del código de 6 dígitos y activación de MFA.
- `POST /api/auth/mfa/disable`: Desactivación de MFA.

### Gestión de Investigaciones y Documentos
- `GET /api/ti/dashboard-stats`: Métricas del tablero y diagnóstico inicial.
- `GET /api/ti/files/list`: Árbol jerárquico de carpetas y archivos.
- `POST /api/ti/files/upload`: Subida multipart con preservación de versiones históricas.
- `GET /api/ti/files/download/:id`: Descarga de entregable.

### Sistema y Mantenimiento
- `GET /api/system/download-code`: Generación y descarga directa del archivo `.tar.gz` del código fuente (protegido por RBAC ADM).
- `GET /docs/*`: Acceso a manuales técnicos y funcionales en formato PDF.

---

## 7. Mantenimiento y Resolución de Problemas

- **Puerto ocupado (EADDRINUSE):** Configure un puerto alternativo en `.env` mediante `PORT=3001`.
- **Acceso Denegado 403 en descarga de código:** Verifique que el usuario autenticado cuente con el rol `ADM` (`is_superuser` o rol administrativo asignado).
- **Ajuste de límite de tamaño de archivos:** Configure `MAX_FILE_SIZE_MB` en `.env` y ajuste el proxy inverso institucional si aplica.
