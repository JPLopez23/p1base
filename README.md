# 🍽️ Sistema de Gestión de Pedidos y Reseñas de Restaurantes

**Proyecto 01 - MongoDB | CC3089 Base de Datos 2 | UVG**

## Requisitos

- Docker y Docker Compose
- Una cuenta de MongoDB Atlas (tier gratuito funciona)
- Node.js 18+ (solo si quieres correr sin Docker)

## 🚀 Setup Rápido (con Docker)

### 1. Configurar MongoDB Atlas

1. Ve a [MongoDB Atlas](https://cloud.mongodb.com) y crea un cluster gratuito
2. Crea un usuario de base de datos (Database Access)
3. Permite acceso desde cualquier IP en Network Access (0.0.0.0/0)
4. Obtén tu connection string (Connect → Drivers → Node.js)

### 2. Configurar el archivo .env

```bash
cd backend
cp .env.example .env
```

Edita `backend/.env` y coloca tu connection string:

```
MONGODB_URI=mongodb+srv://TU_USUARIO:TU_PASSWORD@tu-cluster.mongodb.net/restaurantes?retryWrites=true&w=majority
DB_NAME=restaurantes
PORT=3000
NODE_ENV=development
```

### 3. Levantar con Docker

```bash
# Desde la raíz del proyecto
docker-compose up --build
```

Esto levanta:
- **Backend** en http://localhost:3000
- **Frontend** en http://localhost:5173

### 4. Setup de la Base de Datos

En otra terminal, ejecuta estos comandos en orden:

```bash
# Crear colecciones y validaciones JSON Schema
docker exec restaurantes-backend npm run setup

# Crear todos los índices (simples, compuestos, multikey, geoespaciales, texto, TTL)
docker exec restaurantes-backend npm run indexes

# Poblar datos de ejemplo (5 restaurantes, 8 usuarios, 30 menú items, 30 órdenes, 25 reseñas, 50,000 event logs)
docker exec restaurantes-backend npm run seed
```

### 5. ¡Listo!

Abre http://localhost:5173 para usar el frontend.

---

## 🚀 Setup sin Docker

```bash
# Backend
cd backend
npm install
cp .env.example .env  # Editar con tu connection string
npm run setup
npm run indexes
npm run seed
npm run dev

# Frontend (en otra terminal)
cd frontend
npm install
npm run dev
```

---

## 📁 Estructura del Proyecto

```
proyecto-restaurantes/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── index.js              # Entry point Express
│       ├── config/
│       │   └── database.js       # Conexión MongoDB Atlas + GridFS
│       ├── routes/
│       │   ├── restaurants.js    # CRUD + embebidos + arrays
│       │   ├── users.js          # CRUD + arrays ($push, $pull, $addToSet)
│       │   ├── menuItems.js      # CRUD referenciado + lookups
│       │   ├── orders.js         # CRUD + TRANSACCIÓN + $push statusHistory
│       │   ├── reviews.js        # CRUD + TRANSACCIÓN + embebido response
│       │   ├── analytics.js      # Aggregation pipelines + explain()
│       │   ├── files.js          # GridFS upload/download
│       │   └── bulk.js           # Operaciones bulkWrite (extra)
│       ├── middleware/
│       │   └── errorHandler.js
│       ├── utils/
│       │   └── gridfs.js         # Helpers GridFS
│       └── scripts/
│           ├── setupDatabase.js  # Crear colecciones + validaciones
│           ├── createIndexes.js  # Todos los índices
│           └── seedAll.js        # Datos de ejemplo + 50k eventLogs
└── frontend/
    ├── Dockerfile
    ├── package.json
    └── src/
        ├── App.jsx
        ├── services/api.js       # Cliente API
        └── pages/
            ├── Dashboard.jsx     # Resumen general
            ├── Restaurants.jsx   # CRUD restaurantes
            ├── UsersPage.jsx     # CRUD usuarios
            ├── MenuItems.jsx     # CRUD menú
            ├── Orders.jsx        # Órdenes + transacciones
            ├── Reviews.jsx       # Reseñas + embebidos
            ├── Analytics.jsx     # Agregaciones
            └── FilesPage.jsx     # GridFS
```

---

## 📋 Mapeo Rúbrica → Código

### ETAPA 01 - Modelado (20 pts)
| Criterio | Ubicación |
|----------|-----------|
| Documentación del diseño | Documento Fase 1 (PDF) |
| Modelado de datos | `scripts/setupDatabase.js` + Fase 1 |
| Índices (4+ tipos) | `scripts/createIndexes.js` |

### CRUD (45 pts)
| Criterio | Ubicación | Endpoints |
|----------|-----------|-----------|
| Crear embebido | `routes/restaurants.js` POST / | schedule, rating embebidos |
| Crear referenciado | `routes/menuItems.js` POST / | restaurantId referencia |
| Crear uno/varios | Todos tienen POST / y POST /many | |
| Lectura + lookup | `routes/orders.js` GET /:id/detail | $lookup users + restaurants |
| Filtros | Todos los GET / | query params |
| Proyecciones | Todos los GET / | ?fields=name,price |
| Ordenamiento | Todos los GET / | ?sortBy=createdAt&order=desc |
| Skip/Limit | Todos los GET / | ?page=1&limit=10 |
| Update 1 doc | Todos PUT /:id | |
| Update varios | Todos PATCH /batch/update | |
| Delete 1 doc | Todos DELETE /:id | |
| Delete varios | Todos DELETE /batch/delete | |

### GridFS y Archivos (5 pts)
| Criterio | Ubicación |
|----------|-----------|
| Upload a GridFS | `routes/files.js` POST /upload |
| Download de GridFS | `routes/files.js` GET /:fileId |
| 50,000 docs eventLogs | `scripts/seedAll.js` |

### Agregaciones (30 pts)
| Criterio | Ubicación | Endpoint |
|----------|-----------|----------|
| count | `routes/analytics.js` | GET /orders/count |
| distinct | `routes/analytics.js` | GET /restaurants/:id/categories, /allergens, /cities |
| Pipeline: Top restaurants | `routes/analytics.js` | GET /top-restaurants |
| Pipeline: Top items | `routes/analytics.js` | GET /top-items |
| Pipeline: Revenue/month | `routes/analytics.js` | GET /revenue-by-month |
| $facet | `routes/analytics.js` | GET /menu-facets |
| $bucket | `routes/analytics.js` | GET /rating-distribution/:id |
| $push | `routes/orders.js` PATCH /:id/status | statusHistory |
| $pull | `routes/restaurants.js` PATCH /:id/categories/remove | |
| $addToSet | `routes/restaurants.js` PATCH /:id/categories/add | |
| $pop | `routes/orders.js` PATCH /:id/status/pop | |
| $elemMatch | `routes/orders.js` GET /search/by-item | |
| Doc embebido update | `routes/restaurants.js` PATCH /:id/schedule | |

### Extras
| Criterio | Ubicación |
|----------|-----------|
| BulkWrite | `routes/bulk.js` |
| Frontend | `frontend/` (React + Tailwind) |

---

## 🔍 Índices Implementados

| Tipo | Colección | Campos |
|------|-----------|--------|
| **Simple** | users | `{ email: 1 }` (unique) |
| **Simple** | orders | `{ orderNumber: 1 }` (unique) |
| **Compuesto** | restaurants | `{ 'rating.average': -1, isActive: 1 }` |
| **Compuesto** | menuItems | `{ restaurantId: 1, category: 1, isAvailable: 1 }` |
| **Compuesto** | orders | `{ userId: 1, createdAt: -1 }` |
| **Compuesto** | orders | `{ restaurantId: 1, status: 1, createdAt: -1 }` |
| **Compuesto** | reviews | `{ targetType: 1, targetId: 1, createdAt: -1 }` |
| **Multikey** | restaurants | `{ categories: 1 }` |
| **Multikey** | menuItems | `{ allergens: 1 }` |
| **Multikey** | reviews | `{ tags: 1 }` |
| **Geoespacial** | restaurants | `{ 'address.location': '2dsphere' }` |
| **Texto** | restaurants | `{ name: 'text', description: 'text' }` |
| **Texto** | menuItems | `{ name: 'text', description: 'text' }` |
| **Texto** | reviews | `{ comment: 'text', title: 'text' }` |
| **TTL** | eventLogs | `{ timestamp: 1 }` (expira en 1 año) |

### Validación con explain()

Endpoint: `POST /api/analytics/explain`

```json
{
  "collection": "orders",
  "filter": { "status": "pendiente" },
  "sort": { "createdAt": -1 }
}
```

Esto retorna el plan de ejecución mostrando si usa IXSCAN (índice) o COLLSCAN.

---

## 🔄 Transacciones

1. **Crear Orden** (`POST /api/orders`): Inserta orden → Actualiza soldCount de menuItems → Actualiza totalOrders/totalSpent del usuario
2. **Publicar Reseña** (`POST /api/reviews`): Inserta reseña → Recalcula rating promedio del restaurante

---

## 👥 División de Trabajo Sugerida

- **Persona A (Arquitecto)**: restaurants, menuItems, GridFS, seed, validaciones, embebidos
- **Persona B (Consultas)**: analytics, indexes, explain, lookups, lecturas con filtros
- **Persona C (Consistencia + Frontend)**: orders, reviews, transacciones, arrays, frontend, extras
