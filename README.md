# 🧪 Backend — LabGuardian AI

\<p align="center">   \<strong>API REST para la gestión inteligente, segura y centralizada de laboratorios clínicos.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)" alt="Node.js"/>   \<img src="[https://img.shields.io/badge/Express-4-000000?style=for-the-badge&logo=express&logoColor=white](https://img.shields.io/badge/Express-4-000000?style=for-the-badge\&logo=express\&logoColor=white)" alt="Express"/>   \<img src="[https://img.shields.io/badge/TypeScript-7-3178C6?style=for-the-badge&logo=typescript&logoColor=white](https://img.shields.io/badge/TypeScript-7-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)" alt="TypeScript"/>   \<img src="[https://img.shields.io/badge/Zod-Validation-3E67B1?style=for-the-badge](https://img.shields.io/badge/Zod-Validation-3E67B1?style=for-the-badge)" alt="Zod"/>   \<img src="[https://img.shields.io/badge/Groq-AI-orange?style=for-the-badge](https://img.shields.io/badge/Groq-AI-orange?style=for-the-badge)" alt="Groq"/> \</p>

\<p align="center">   \<a href="[https://github.com/isairey/Backend-LabGuardian](https://github.com/isairey/Backend-LabGuardian)">     \<strong>Repositorio del Backend\</strong>   \</a>   ·   \<a href="[https://github.com/isairey/FrontEnd-LabGuardianIA](https://github.com/isairey/FrontEnd-LabGuardianIA)">     \<strong>Frontend\</strong>   \</a> \</p>

---

## 📌 Descripción

**LabGuardian AI** es una plataforma orientada a la administración y supervisión de operaciones de laboratorios clínicos.

Este repositorio contiene el backend encargado de centralizar la lógica de negocio, gestionar las solicitudes del frontend, controlar el acceso a los recursos y proporcionar servicios de análisis y asistencia mediante inteligencia artificial.

La API REST está desarrollada con Node.js, Express y TypeScript, siguiendo una arquitectura modular que separa autenticación, validación, persistencia, analítica y servicios especializados.

El sistema también incorpora mecanismos de trazabilidad y auditoría para facilitar el seguimiento de las operaciones realizadas.

## 🎯 Objetivos

- Centralizar la lógica de negocio del sistema.
- Proporcionar una API REST para la comunicación con el frontend.
- Gestionar usuarios, sesiones y permisos.
- Administrar información y operaciones del laboratorio.
- Procesar métricas e indicadores operativos.
- Incorporar asistencia mediante inteligencia artificial.
- Mantener trazabilidad de las operaciones.
- Aplicar controles de privacidad y validación de datos.

## ✨ Funcionalidades principales

### 🔐 Autenticación y control de acceso

- Autenticación de personal y pacientes.
- Verificación de sesiones.
- Control de acceso basado en roles.
- Middleware de autorización.
- Gestión de usuarios.

### 🧑‍⚕️ Gestión de pacientes y órdenes

- Administración de pacientes.
- Gestión de órdenes de laboratorio.
- Consulta de información operativa.
- Validación de solicitudes.

### 📦 Inventario y equipamiento

- Gestión de inventario.
- Control de equipos.
- Administración de proveedores.
- Seguimiento de operaciones relacionadas con recursos del laboratorio.

### 📊 Analítica y métricas

- Procesamiento de indicadores operativos.
- Cálculo de métricas.
- Análisis de riesgos.
- Generación de información para los paneles de control.

### 🤖 AI Copilot

Integración con servicios de inteligencia artificial mediante Groq para proporcionar asistencia contextual dentro de la plataforma.

Incluye:

- Procesamiento de consultas operativas.
- Obtención de información contextual del sistema.
- Respuestas estructuradas.
- Controles de privacidad.
- Motor alternativo determinista cuando el servicio externo de IA no está disponible.

### 🔎 Auditoría y trazabilidad

- Registro de operaciones.
- Seguimiento de entidades.
- Consulta de trazas.
- Historial de acciones relevantes.

## 🏗️ Arquitectura

El backend utiliza una arquitectura modular basada en servicios y responsabilidades independientes.

```text
                    FRONTEND
                       │
                       ▼
                 HTTP / REST API
                       │
                       ▼
                EXPRESS SERVER
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
      AUTH LAYER   VALIDATION   API ROUTES
          │          (ZOD)          │
          │            │            │
          └────────────┼────────────┘
                       │
                       ▼
                 BUSINESS LOGIC
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
   DATA ENGINE     ANALYTICS      TRACE / AUDIT
        │              │              │
        └──────────────┼──────────────┘
                       │
                       ▼
                  AI SERVICE
                       │
                       ▼
                   GROQ API
```

### Principios de diseño

- Separación de responsabilidades.
- Validación centralizada de solicitudes.
- Control de acceso basado en roles.
- Servicios independientes.
- Persistencia de información en el servidor.
- Analítica determinista.
- Trazabilidad de operaciones.
- Privacidad en el procesamiento de información.

## ⚙️ Tecnologías utilizadas

| Tecnología   | Aplicación                              |
| ------------ | --------------------------------------- |
| Node.js      | Entorno de ejecución del backend.       |
| Express 4    | Framework para la API REST.             |
| TypeScript 7 | Tipado estático.                        |
| Zod 4        | Validación de datos y estructuras.      |
| Groq API     | Integración de inteligencia artificial. |
| dotenv       | Administración de variables de entorno. |
| tsx          | Ejecución de TypeScript.                |
| Render       | Plataforma de despliegue.               |

## 🔄 Flujo de procesamiento

Las solicitudes siguen un flujo centralizado para mantener el control sobre la información y las operaciones.

1. El frontend realiza una solicitud HTTP.
2. Express recibe y procesa la petición.
3. Se verifica la sesión y los permisos del usuario.
4. Zod valida los datos recibidos.
5. Se ejecuta la lógica de negocio correspondiente.
6. Se consulta o actualiza la información persistente.
7. Se calculan métricas cuando corresponde.
8. Se registra la operación para su trazabilidad.
9. El servidor devuelve una respuesta JSON.

## 🤖 Integración de inteligencia artificial

El servicio AI Copilot utiliza Groq como proveedor externo de inteligencia artificial.

El procesamiento se realiza desde el servidor para evitar exponer las credenciales del proveedor en el frontend.

Flujo general:

```text
Usuario
   │
   ▼
Consulta al AI Copilot
   │
   ▼
Validación de sesión y permisos
   │
   ▼
Controles de privacidad
   │
   ▼
Obtención de información operativa
   │
   ▼
¿Groq está disponible?
   │
   ├── Sí ──► Procesamiento con Groq
   │
   └── No ──► Motor alternativo determinista
                  │
                  ▼
             Respuesta estructurada
                  │
                  ▼
             Registro de trazabilidad
                  │
                  ▼
                Frontend
```

El modelo configurado por defecto es `openai/gpt-oss-120b`.

## 📡 API REST

La API expone sus endpoints bajo el prefijo:

```text
/api
```

### Autenticación

| Método | Endpoint                  | Descripción                          |
| ------ | ------------------------- | ------------------------------------ |
| POST   | `/api/auth/send-otp`      | Solicitud de código de verificación. |
| POST   | `/api/auth/verify-otp`    | Verificación del código.             |
| POST   | `/api/auth/staff-login`   | Inicio de sesión del personal.       |
| POST   | `/api/auth/patient-login` | Inicio de sesión de pacientes.       |
| GET    | `/api/auth/me`            | Consulta de la sesión actual.        |
| GET    | `/api/auth/users`         | Consulta de usuarios.                |

### Operaciones

| Método | Endpoint               | Descripción                      |
| ------ | ---------------------- | -------------------------------- |
| GET    | `/api/dashboard`       | Información del panel principal. |
| GET    | `/api/analytics`       | Información analítica.           |
| GET    | `/api/patients`        | Consulta de pacientes.           |
| POST   | `/api/patients`        | Registro de pacientes.           |
| GET    | `/api/trace/:entityId` | Consulta de trazabilidad.        |

La API también incorpora operaciones relacionadas con órdenes de laboratorio, inventario, equipamiento, facturación, proveedores, sincronización y AI Copilot.

## 📁 Estructura del proyecto

```text
Backend-LabGuardian/
│
├── server/
│   ├── auth/
│   │   ├── middleware.ts
│   │   └── ...
│   │
│   ├── aiService.ts
│   ├── analytics.ts
│   ├── db.ts
│   ├── externalSync.ts
│   ├── seeds.ts
│   ├── traceService.ts
│   ├── types.ts
│   └── validation.ts
│
├── data/                   # Datos persistentes
├── server.ts               # Punto de entrada del servidor
├── package.json            # Dependencias y scripts
├── package-lock.json       # Bloqueo de dependencias
├── tsconfig.json           # Configuración TypeScript
└── README.md
```

## 🚀 Instalación y ejecución

### Requisitos previos

- Node.js 24 o compatible con las dependencias del proyecto.
- npm.
- Git.
- Una clave de API de Groq para habilitar la integración de IA.

### 1. Clonar el repositorio

```bash
git clone https://github.com/isairey/Backend-LabGuardian.git
```

### 2. Acceder al proyecto

```bash
cd Backend-LabGuardian
```

### 3. Instalar dependencias

```bash
npm install
```

### 4. Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto.

```env
PORT=3000
GROQ_API_KEY=tu_clave_de_groq
```

La configuración exacta debe coincidir con las variables utilizadas por el servidor. No compartas credenciales ni subas el archivo `.env` al repositorio.

### 5. Iniciar el servidor

```bash
npm run dev
```

El servidor quedará disponible en el puerto configurado.

## 📦 Scripts disponibles

| Comando         | Descripción                                             |
| --------------- | ------------------------------------------------------- |
| `npm run dev`   | Inicia el entorno de desarrollo.                        |
| `npm run build` | Genera la compilación de producción.                    |
| `npm run lint`  | Ejecuta las comprobaciones configuradas en el proyecto. |

## 🔒 Seguridad y privacidad

La plataforma contempla diferentes mecanismos para proteger las operaciones y la información:

- Autenticación y validación de sesiones.
- Control de acceso basado en roles.
- Validación de solicitudes mediante Zod.
- Controles de privacidad para el AI Copilot.
- Procesamiento de credenciales de IA exclusivamente en el servidor.
- Trazabilidad de operaciones.
- Separación de responsabilidades entre servicios.

**Importante:** para pruebas y demostraciones públicas deben utilizarse datos ficticios. No se deben introducir datos reales de pacientes ni información clínica sensible en entornos de demostración sin las medidas de seguridad, autorización y cumplimiento correspondientes.

## 🌐 Integración con el frontend

Este backend está diseñado para trabajar junto con el frontend de LabGuardian AI.

- **Frontend:** [FrontEnd-LabGuardianIA](https://github.com/isairey/FrontEnd-LabGuardianIA)
- **Backend:** [Backend-LabGuardian](https://github.com/isairey/Backend-LabGuardian)

La comunicación se realiza mediante solicitudes HTTP a los endpoints REST.

## ☁️ Despliegue

El proyecto contempla despliegue mediante Render.

Para desplegarlo se deben configurar:

- Repositorio conectado.
- Versión de Node.js compatible.
- Instalación de dependencias.
- Comando de compilación.
- Comando de inicio.
- Variables de entorno.
- Configuración de persistencia adecuada al entorno de producción.

La persistencia debe utilizar almacenamiento duradero en producción; no debe asumirse que el sistema de archivos temporal de una instancia de despliegue conserva los datos.

## 👨‍💻 Desarrollador

**Isaí Reyes Peña**

- GitHub: [@isairey](https://github.com/isairey)
- Proyecto: [LabGuardian AI](https://github.com/isairey/FrontEnd-LabGuardianIA)

## 📄 Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo [`LICENSE`](./LICENSE) para conocer los términos de uso, modificación y distribución.

---

\<p align="center">
&#x20; \<strong>LABGUARDIAN AI\</strong>
\</p>

\<p align="center">
&#x20; Inteligencia artificial · Gestión clínica · Seguridad · Trazabilidad
\</p>
