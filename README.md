# WhatsUp Earth - Proyecto Web App

Plataforma de monitoreo de eventos naturales en tiempo real (incendios forestales, tormentas, terremotos, volcanes, etc.) con visualización interactiva en globo 3D, estadísticas, sistema de alertas, comentarios y notificaciones.

---

## Repositorios

| Componente | Repositorio |
|------------|-------------|
| **Frontend** | https://github.com/SinckCode/whatsup-earth |
| **Backend** | https://github.com/SinckCode/Whasup-earthBack |
| **Deploy (CI/CD + IaC)** | https://github.com/SinckCode/Whasup-earthDeploy |

---

## Links de Acceso

| Recurso | URL |
|---------|-----|
| **Frontend (Web App)** | https://whatsupearth.angelonesto.com |
| **Backend (API REST)** | https://api-whatsupearth.angelonesto.com |
| **Health Check** | https://api-whatsupearth.angelonesto.com/ |

---

## Credenciales de Acceso

### Usuarios de prueba

| Nombre | Email | Contraseña | País |
|--------|-------|------------|------|
| Angelonesto | Angelonesto@prueba.com | *(cuenta existente)* | MX |
| María García | maria@test.com | Test1234 | MX |
| Carlos López | carlos@test.com | Test1234 | CO |
| Ana Rodríguez | ana@test.com | Test1234 | ES |

Todos los usuarios tienen notificaciones de ejemplo precargadas (6 por usuario).

Se puede crear una cuenta nueva desde `/register` con email, nombre, contraseña (mínimo 8 caracteres con mayúsculas) y país.

---

## Stack Tecnológico

### Frontend (TypeScript)
- **Framework:** React 19 + Vite 7
- **Lenguaje:** TypeScript 6
- **Routing:** React Router DOM 6
- **State Management:** Zustand 5 + TanStack React Query 5
- **Visualización 3D:** Three.js + React Three Fiber + React Globe GL
- **Mapas:** MapLibre GL
- **Gráficas:** Recharts 3
- **Validación:** Zod 4
- **Estilos:** SCSS (tema oscuro)
- **Desktop:** Electron 37 (empaquetado opcional)

### Backend (TypeScript)
- **Runtime:** Node.js 20 (Alpine)
- **Framework:** Express 5
- **Lenguaje:** TypeScript 6 (compilado con `tsc` → `dist/`)
- **ORM SQL:** Sequelize 6 + PostgreSQL (pg 8)
- **ODM NoSQL:** Mongoose 9 + MongoDB
- **Autenticación:** JWT (jsonwebtoken 9) + bcrypt 6
- **Validación:** Zod 4
- **Seguridad:** Helmet 7, CORS, Rate Limiting

### Infraestructura
- **Contenedores:** Docker + Docker Compose (multi-stage build para TS)
- **CI/CD:** GitHub Actions → Deploy API → Rebuild automático
- **Servidor Web:** Apache (SPA routing con .htaccess)
- **Túnel HTTPS:** Cloudflare Tunnel
- **Gestión de Procesos:** PM2 (deploy API)
- **IaC:** Terraform (provisión VM en Proxmox) + Ansible (configuración automatizada)

---

## CI/CD y Deploy (Whasup-earthDeploy)

Repositorio: https://github.com/SinckCode/Whasup-earthDeploy

API de deploy que se ejecuta en el servidor de producción (PM2, puerto 4001). GitHub Actions llama a `POST /deploy` con un token secreto cada vez que se hace push a `main` en el repositorio del frontend.

### Flujo de CI/CD

```
Push a main (Frontend o Backend)
        │
        ▼
GitHub Actions (ci-cd.yml)
        │
        ▼
POST /deploy → Deploy API (PM2, puerto 4001)
        │
        ├── Frontend: git pull → npm install → vite build → copy a Apache
        │   (preserva .htaccess para SPA routing)
        │
        └── Backend: git pull → docker compose build → up → migrate
```

### Estructura del repositorio Deploy

```
Whasup-earthDeploy/
├── src/
│   ├── app.js                      # Entry point Express (puerto 4001)
│   ├── controllers/
│   │   └── mainController.js       # Lógica de deploy completo
│   └── routes/
│       └── index.js                # POST /deploy
├── terraform/
│   ├── main.tf                     # Provisión de VM en Proxmox
│   ├── variables.tf                # Variables de Terraform
│   └── terraform.tfvars            # Valores (secrets como placeholders)
├── ansible/
│   ├── playbook.yml                # Setup completo del servidor
│   ├── inventory.yml               # Hosts y variables
│   ├── ansible.cfg                 # Configuración
│   └── templates/                  # Jinja2 templates
│       ├── docker-compose.yml.j2   # Docker Compose para producción
│       ├── .env.j2                 # Variables de entorno
│       ├── cloudflare_config.yml.j2
│       └── cloudflare_credentials.j2
└── package.json
```

### Terraform — Provisión de Infraestructura

Crea una VM en Proxmox VE con las especificaciones definidas:
- **Proveedor:** Proxmox (`telmate/proxmox`)
- **VM:** 4 vCPU, 8 GB RAM, 50 GB disco
- **Red:** IP estática en la LAN (192.168.100.x)
- **Template:** Ubuntu Server (cloud-init)

### Ansible — Configuración del Servidor

Playbook que automatiza la configuración completa:
1. Actualización del sistema y dependencias
2. Instalación de Docker y Docker Compose
3. Clonación de los repositorios (frontend + backend)
4. Generación de `docker-compose.yml` y `.env` desde templates
5. Login a Docker Hub y levantamiento del stack
6. Ejecución de migraciones y seeders de BD
7. Instalación y configuración de Cloudflare Tunnel
8. Verificación del despliegue

---

## Arquitectura del Proyecto

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENTE (Browser)                     │
│         React 19 + TypeScript + Vite + Globe 3D         │
│     whatsupearth.angelonesto.com (Apache + .htaccess)   │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS (Cloudflare Tunnel)
                       ▼
┌──────────────────────────────────────────────────────────┐
│              BACKEND API REST (Express 5)                │
│        api-whatsupearth.angelonesto.com:5000             │
│              TypeScript → compilado a JS                 │
│                   (Docker Container)                     │
├──────────────────────┬───────────────────────────────────┤
│                      │                                   │
│   ┌──────────────────▼──────────────┐                    │
│   │         Middlewares             │                    │
│   │  Auth (JWT) · CORS · Helmet    │                    │
│   │  Rate Limiter · Zod Validate   │                    │
│   └──────────────────┬──────────────┘                    │
│                      │                                   │
│   ┌──────────────────▼──────────────┐                    │
│   │      12 Rutas API REST          │                    │
│   │  /api/auth · /api/users         │                    │
│   │  /api/favorites · /api/alerts   │                    │
│   │  /api/notifications · etc.      │                    │
│   └──────────┬──────────┬───────────┘                    │
│              │          │                                │
└──────────────┼──────────┼────────────────────────────────┘
               │          │
    ┌──────────▼──┐  ┌────▼─────────┐
    │ PostgreSQL  │  │   MongoDB    │
    │  (Docker)   │  │  (Docker)    │
    │  6 tablas   │  │ 6 colecciones│
    └─────────────┘  └──────────────┘
```

---

## Base de Datos Relacional — PostgreSQL (6 tablas)

| # | Tabla | Descripción | Campos principales |
|---|-------|-------------|-------------------|
| 1 | `users` | Usuarios registrados | id, email, passwordHash, name, country, role, avatar, bio, isVerified, lastLoginAt |
| 2 | `user_preferences` | Preferencias de UI por usuario | id, userId (FK), theme, defaultCategory, defaultView, defaultTimeRange |
| 3 | `alerts` | Alertas configuradas por el usuario | id, userId (FK), categorySlug, regions[], countries[], severityMin, isActive, notifyByEmail |
| 4 | `regions` | Regiones geográficas personalizadas | id, userId (FK), name, minLat, maxLat, minLon, maxLon, isDefault, color |
| 5 | `activity_logs` | Registro de actividad del usuario | id, userId (FK), action, meta (JSON), ip |
| 6 | `notifications` | Notificaciones del sistema | id, userId (FK), type (ENUM), title, message, eventId, alertId, isRead, readAt |

**Relaciones:**
- `users` 1:1 → `user_preferences`
- `users` 1:N → `alerts`, `regions`, `activity_logs`, `notifications`

---

## Base de Datos No-Relacional — MongoDB (6 colecciones)

| # | Colección | Descripción | Campos principales |
|---|-----------|-------------|-------------------|
| 7 | `categories` | Categorías de eventos EONET | name, slug, description, icon |
| 8 | `events` | Eventos naturales (cache de EONET) | eonetId, title, category, geometry, sources, dates |
| 9 | `favorites` | Eventos guardados como favoritos | userId, eventId, title, category, link, coordinates, note |
| 10 | `savedviews` | Vistas guardadas del mapa | userId, name, filters, mapState, chartConfig |
| 11 | `comments` | Comentarios en eventos/estadísticas | userId, userName, eventId, content, parentId, isEdited |
| 12 | `eventstats` | Estadísticas de interacción por evento | eventId (unique), viewCount, favoriteCount, commentCount, lastViewedAt |

**Total: 6 PostgreSQL + 6 MongoDB = 12 tablas/colecciones**

---

## Endpoints de la API REST

### Autenticación (`/api/auth`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| POST | `/api/auth/register` | No | Registrar usuario nuevo |
| POST | `/api/auth/login` | No | Iniciar sesión (devuelve JWT) |

### Usuarios (`/api/users`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/users` | Admin | Listar usuarios |
| GET | `/api/users/:id` | Admin | Obtener usuario por ID |

### Perfil (`/api/me`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/me` | Sí | Obtener perfil actual |
| PATCH | `/api/me` | Sí | Actualizar perfil |

### Favoritos (`/api/favorites`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/favorites` | Sí | Listar favoritos del usuario |
| POST | `/api/favorites` | Sí | Guardar un evento como favorito |
| DELETE | `/api/favorites/:id` | Sí | Eliminar un favorito |

### Vistas Guardadas (`/api/saved-views`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/saved-views` | Sí | Listar vistas guardadas |
| POST | `/api/saved-views` | Sí | Crear vista guardada |
| PUT | `/api/saved-views/:id` | Sí | Actualizar vista |
| DELETE | `/api/saved-views/:id` | Sí | Eliminar vista |

### Alertas (`/api/alerts`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/alerts` | Sí | Listar alertas del usuario |
| POST | `/api/alerts` | Sí | Crear alerta |
| PUT | `/api/alerts/:id` | Sí | Actualizar alerta |
| DELETE | `/api/alerts/:id` | Sí | Eliminar alerta |

### Regiones (`/api/regions`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/regions` | Sí | Listar regiones del usuario |
| POST | `/api/regions` | Sí | Crear región personalizada |
| PUT | `/api/regions/:id` | Sí | Actualizar región |
| DELETE | `/api/regions/:id` | Sí | Eliminar región |

### Notificaciones (`/api/notifications`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/notifications` | Sí | Listar notificaciones (paginado) |
| GET | `/api/notifications/unread-count` | Sí | Contar no leídas |
| PUT | `/api/notifications/read-all` | Sí | Marcar todas como leídas |
| PUT | `/api/notifications/:id` | Sí | Marcar una como leída |
| DELETE | `/api/notifications/:id` | Sí | Eliminar notificación |

### Comentarios (`/api/comments`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/comments?eventId=xxx` | No | Listar comentarios de un evento |
| POST | `/api/comments` | Sí | Crear comentario |
| PUT | `/api/comments/:id` | Sí | Editar comentario propio |
| DELETE | `/api/comments/:id` | Sí | Eliminar comentario propio |

### Eventos (`/api/events`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/events` | No | Listar eventos naturales |

### Categorías (`/api/categories`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/categories` | No | Listar categorías EONET |

### Estadísticas de Eventos (`/api/event-stats`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/event-stats/:eventId` | No | Obtener stats de un evento |
| POST | `/api/event-stats/:eventId/view` | No | Registrar una vista |

### Actividad (`/api/activity`)
| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/activity` | Sí | Historial de actividad del usuario |

---

## Notificaciones Automáticas

El sistema crea notificaciones automáticamente en los siguientes casos:

| Evento | Tipo | Destinatario |
|--------|------|-------------|
| Responder a un comentario | `system` | Autor del comentario padre |
| Nuevo comentario en evento | `event_update` | Otros usuarios que comentaron en el mismo evento |
| Guardar un favorito | `system` | El propio usuario (confirmación) |
| Alerta sísmica/volcánica | `alert_triggered` | Usuarios con alertas configuradas |
| Estadísticas semanales | `system` | Todos los usuarios |

---

## Funcionalidades Principales

1. **Globo 3D interactivo** — Visualización de eventos naturales en tiempo real sobre un globo terrestre con Three.js
2. **Mapa 2D** — Vista alternativa con MapLibre GL
3. **Estadísticas por desastre** — Gráficas de barras por año o por país/región con Recharts
4. **Sistema de alertas** — Configurar alertas por categoría, región y severidad
5. **Favoritos** — Guardar eventos o vistas de estadísticas
6. **Vistas guardadas** — Persistir configuraciones de filtros del mapa
7. **Comentarios** — Comentar en eventos y estadísticas con soporte de respuestas (1 nivel)
8. **Notificaciones** — Centro de notificaciones con badge de no leídas
9. **Perfil de usuario** — Editar nombre, país, bio, avatar
10. **Regiones personalizadas** — Definir áreas geográficas de interés
11. **Registro de actividad** — Historial de acciones del usuario
12. **App de escritorio** — Empaquetado con Electron (opcional)

---

## Estructura de Carpetas

### Frontend
```
whatsup-earth/
├── src/
│   ├── api/            # Clientes HTTP y endpoints
│   ├── app/            # AuthContext, Router, Store, Constants
│   ├── components/     # Componentes React organizados por feature
│   │   ├── common/     # TopBar, SideRail, NotificationBell
│   │   ├── stats/      # StatsBarChart, ChartShell, EventList
│   │   ├── comments/   # CommentSection, CommentItem
│   │   └── account/    # UserAreaNav
│   ├── hooks/          # Custom hooks (useWildfires, useComments, etc.)
│   ├── pages/          # Páginas: Home, Stats, Login, Register, Account, etc.
│   ├── styles/         # SCSS modularizado por componente/página
│   └── types/          # Interfaces TypeScript
├── electron/           # Main process de Electron
├── vite.config.js      # Config Electron
├── vite.config.web.js  # Config Web (producción)
└── tsconfig.json
```

### Backend
```
whatsup-earth-Backend/
├── src/
│   ├── config/         # postgres.ts, db.ts (Mongo), sequelize-config.js
│   ├── controllers/    # Lógica de negocio (12 controllers)
│   ├── middlewares/     # authMiddleware, validate, errorHandler, rateLimiter
│   ├── models/
│   │   ├── sql/        # User, UserPreference, Alert, Region, ActivityLog, Notification
│   │   └── mongo/      # Category, Event, Favorite, SavedView, Comment, EventStats
│   ├── routes/         # 12 archivos de rutas
│   ├── schemas/        # Validaciones Zod
│   ├── types/          # Interfaces TypeScript
│   └── app.ts          # Entry point
├── migrations/         # Migraciones Sequelize (JS)
├── seeders/            # Seed de categorías EONET
├── scripts/            # seed-test-users.js
├── Dockerfile          # Multi-stage build (tsc → node)
└── tsconfig.json
```

---

## Cómo ejecutar localmente

### Backend
```bash
cd whatsup-earth-Backend
cp .env.example .env  # Configurar PG_URI, MONGO_URI, JWT_SECRET
npm install
npm run dev            # Arranca con tsx watch
```

### Frontend
```bash
cd whatsup-earth
npm install
npm run dev            # Vite dev server en localhost:3000
```

### Con Docker (producción)
```bash
docker compose up -d   # Levanta PostgreSQL, MongoDB y Backend
```

---

## Diagrama de Base de Datos

### PostgreSQL (Relacional)
```
┌──────────────┐     ┌───────────────────┐
│    users     │────<│  user_preferences  │  (1:1)
│──────────────│     └───────────────────┘
│ id (PK)      │
│ email        │────<┌──────────────┐
│ passwordHash │     │    alerts    │  (1:N)
│ name         │     └──────────────┘
│ country      │
│ role         │────<┌──────────────┐
│ avatar       │     │   regions    │  (1:N)
│ bio          │     └──────────────┘
│ isVerified   │
│ lastLoginAt  │────<┌────────────────┐
└──────────────┘     │ activity_logs  │  (1:N)
       │             └────────────────┘
       │
       └────────<┌─────────────────┐
                 │  notifications  │  (1:N)
                 └─────────────────┘
```

### MongoDB (No-Relacional)
```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  categories  │  │    events    │  │  favorites   │
│ (slug-based) │  │ (EONET cache)│  │ (per user)   │
└──────────────┘  └──────────────┘  └──────────────┘

┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  savedviews  │  │   comments   │  │  eventstats  │
│ (per user)   │  │ (threaded)   │  │ (per event)  │
└──────────────┘  └──────────────┘  └──────────────┘
```

---

**Desarrollado por:** Angel Onesto (SinckCode)
**Materia:** Administración de Proyectos de Tecnología — Semestre 5
**Fecha:** Mayo 2026
