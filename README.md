<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=header&animation=fadeIn" />
</div>

<h1 align="center">🏛️ Sysmicon - Monorepo & Despliegue Continuo (CI/CD)</h1>

<h3 align="center">🚀 Plataforma Web para Arquitectura y Construcción con Pipeline Automatizado a Hostinger</h3>

<p align="center">
  Monorepo corporativo full‑stack para la firma de ingeniería y diseño arquitectónico <b>Sysmicon</b>.<br>
  Frontend en Angular 18 (PWA), Backend API REST en PHP 8.3 con API Bridge privado y despliegue continuo vía GitHub Actions.
</p>

---

## 📋 **Pendiente de subir ultimas modificaciones y diseño del dashboard para movil**

---

## 📋 **Descripción del Proyecto**

**Sysmicon** es una plataforma digital integral orientada al sector del diseño arquitectónico, planificación de obras civiles, remodelaciones residenciales y consultoría de construcción.

El repositorio está organizado bajo un esquema **Monorepo** con dos subsistemas desacoplados:
1. **`frontend/`**: Aplicación web de página única (SPA) y Progressive Web App (PWA) con cotizador inteligente, catálogo de proyectos y panel administrativo.
2. **`backend/`**: API REST en PHP 8.3 con autenticación JWT, integración con Cloudinary, base de datos MySQL y arquitectura **API Bridge**, asegurando que el código y las credenciales operen **fuera del directorio público `public_html`**.

> 🔒 **Seguridad y Confidencialidad:** Este repositorio no expone credenciales, contraseñas ni claves privadas en el código versionado. Toda la configuración de producción se inyecta mediante secretos de GitHub Actions y variables de entorno protegidas (`600`).

---

## 🏗️ **Dashboard Administrativo**

El **Dashboard de Sysmicon** (`/admin`) permite a la dirección de la empresa:
- **Gestión Dinámica de Obras:** Crear, actualizar y clasificar proyectos con imágenes de alta resolución optimizadas en CDN.
- **Cotizador & Métricas:** Monitorear el flujo de cotizaciones generadas y descargadas por clientes en formato PDF.
- **Seguridad de Usuarios:** Administración de accesos con regla estricta de autoprotección (un administrador no puede eliminarse ni desactivarse a sí mismo).
- **Telemetría en Vivo:** Estadísticas de tráfico, dispositivos de acceso y consultas recibidas.

---

## 🔧 **Stack Tecnológico**

### **Frontend (SPA & PWA)**
<div align="center">
  <img src="https://img.shields.io/badge/Angular-18.2-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/TypeScript-5.5-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/TailwindCSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/PWA-Ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" />
</div>

### **Backend (API REST)**
<div align="center">
  <img src="https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/Composer-2.x-885630?style=for-the-badge&logo=composer&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/JWT-Firebase-000000?style=for-the-badge&logo=JSON%20web%20tokens&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/Cloudinary-Media_CDN-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" />
</div>

### **Base de Datos**
<div align="center">
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/PDO-Prepared_Statements-005C84?style=for-the-badge&logo=database&logoColor=white" />
</div>

### **DevOps, CI/CD & Infraestructura**
<div align="center">
  <img src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/Hostinger-Production-673DE6?style=for-the-badge&logo=hostinger&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/SSH-Encrypted_Pipeline-000000?style=for-the-badge&logo=gnubash&logoColor=white" />
  <img width="8" />
  <img src="https://img.shields.io/badge/Rsync-Protected_Sync-4EAA25?style=for-the-badge&logo=linux&logoColor=white" />
</div>

---

## 🚀 **Estado Actual de Despliegue**

| Componente | Plataforma / Hosting | Estado | URL / Detalles |
| :--- | :--- | :--- | :--- |
| **Frontend (Angular)** | Hostinger (`public_html/`) | ✅ Desplegado | Portal institucional y PWA activa |
| **Backend (PHP Core)** | Hostinger Privado (`sysmicon-backend/`) | ✅ Aislado | Fuera de `public_html` (Permisos 600/755) |
| **API Bridge** | Hostinger (`public_html/backend_php/`) | ✅ Operativo | Delegación interna hacia el backend aislado |
| **Base de Datos** | MySQL en Hostinger (`localhost`) | ✅ Conectado | Conexión optimizada sin latencia externa |
| **Dominio** | Producción SSL | 🌐 En línea | `sysmicon.com` |

---

## 🔄 **Arquitectura de Despliegue Continuo (CI/CD)**

El monorepo cuenta con una canalización modular basada en **GitHub Actions**:

```
GitHub Push / Workflow Dispatch
               │
               ├──► [backend-ci.yml]   ─── Validar composer.json + Lint de sintaxis PHP 8.3
               ├──► [frontend-ci.yml]  ─── Instalación npm ci + Build de producción Angular
               │
               └──► [deploy.yml]       ─── Detección de cambios (paths-filter)
                                                  │
                       ┌──────────────────────────┴──────────────────────────┐
                       ▼                                                     ▼
              [deploy-frontend]                                     [deploy-backend]
           Compilación de Angular                                 Composer optimizado
       Rsync seguro a public_html/                          Rsync a sysmicon-backend/ (privado)
   Filtros: protect /api & /backend_php                    Generación automática de API Bridge
                                                           Migraciones CLI & permisos 600
```

### **1. Detección Inteligente de Cambios (`dorny/paths-filter`)**
- Si solo se modifica el frontend, únicamente se construye y sincroniza el cliente web.
- Si solo cambia el backend, el frontend no se recompila innecesariamente.

### **2. Despliegue con Aislamiento (API Bridge)**
- El núcleo PHP vive en una carpeta privada al mismo nivel que `public_html` (`$BASE_PATH/sysmicon-backend/`).
- En la zona pública solo existen puentes ligeros (`index.php` y `.htaccess`) que invocan el código privado.
- El comando `rsync` del frontend incluye reglas `--filter='protect /backend_php'` para garantizar que la actualización del cliente web nunca sobreescriba o elimine el puente del backend.

### **3. Ejecución Segura vía Script Remoto**
- El proceso de despliegue remoto se ejecuta a través de [`.github/scripts/remote-deploy.sh`](file:///c:/Users/Santiago/OneDrive/Escritorio/Repositorios/Sysmicon/.github/scripts/remote-deploy.sh), aislando la lógica bash de la sintaxis YAML.

---

## 📂 **Estructura del Monorepo**

```text
Sysmicon/
├── .github/
│   ├── scripts/
│   │   └── remote-deploy.sh    # Script bash ejecutado vía SSH en Hostinger
│   └── workflows/
│       ├── backend-ci.yml      # CI de calidad y linting para PHP
│       ├── frontend-ci.yml     # CI de compilación y verificación de Angular
│       └── deploy.yml          # Workflow principal de despliegue continuo
├── backend/
│   ├── config/                 # Configuración de base de datos, CORS y Cloudinary
│   ├── controllers/            # Controladores REST (Auth, Proyectos, Usuarios, etc.)
│   ├── database/               # Esquema SQL y script de migraciones automáticas
│   ├── helpers/                # Utilidades de respuesta JSON y validación
│   ├── middleware/             # Middlewares de autenticación y privilegios de admin
│   ├── composer.json           # Dependencias PHP (JWT, Cloudinary, Dotenv)
│   ├── index.php               # Enrutador principal de la API
│   └── README.md               # Documentación técnica del Backend
├── frontend/
│   ├── public/                 # Assets públicos y reglas .htaccess para SPA
│   ├── src/                    # Código fuente Angular (Componentes, Servicios, Guards)
│   ├── angular.json            # Configuración del CLI de Angular
│   ├── package.json            # Dependencias Node.js
│   └── README.md               # Documentación técnica del Frontend
├── .gitignore                  # Exclusión de .env, vendor/, node_modules/ y dist/
└── README.md                   # Documentación general y arquitectura CI/CD
```

---

## 🚀 **Cómo ejecutar el proyecto en Local**

### **Paso 1: Clonar el repositorio**
```bash
git clone https://github.com/santiagoarbelaezc/Sysmicon.git
cd Sysmicon
```

### **Paso 2: Iniciar el Backend**
```bash
cd backend
composer install
cp .env.example .env
# Ajustar credenciales locales en .env
php -S localhost:8000
```

### **Paso 3: Iniciar el Frontend**
En una terminal secundaria:
```bash
cd frontend
npm ci
ng serve
```
Navega a `http://localhost:4200/` para explorar el portal web.

---

## 👨💻 **Desarrollador**

<div align="center">
<b>Santiago Arbelaez Contreras</b><br>
Junior Full Stack Developer<br>
Estudiante de Ingeniería de Sistemas – Universidad del Quindío

<br>
<a href="https://github.com/santiagoarbelaezc" target="_blank">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>
<img width="10" />
<a href="https://www.linkedin.com/in/santiago-arbelaez-contreras-9830b5290/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<img width="10" />
<a href="https://portfolio-santiagoa.web.app/portfolio" target="_blank">
  <img src="https://img.shields.io/badge/Portfolio-6C63FF?style=for-the-badge&logo=sparkles&logoColor=white" />
</a>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=90&section=footer&animation=fadeIn" />
</div>
