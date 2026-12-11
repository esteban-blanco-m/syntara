# Syntara

**Comparador y seguimiento de precios para compradores y distribuidores**

Syntara permite buscar productos, comparar precios entre tiendas, ver su evolución en gráficas, armar un carrito y generar reportes de competencia y de distribución. Este monorepositorio reúne el frontend, el backend y los scripts de la base de datos, con el historial completo de cada parte.

## Arquitectura

```mermaid
flowchart LR
    U[Usuario] --> FE["frontend/<br/>Angular + Chart.js"]
    FE -->|REST + JWT :3000| BE["backend/<br/>Express · Controllers / Services / Repositories"]
    BE --> M[(MongoDB)]
    BE --> AI[OpenAI API]
    DB["database/<br/>scripts mongosh"] -.crea colecciones.-> M
```

## Módulos del frontend

```mermaid
flowchart TB
    L[Login / Registro] --> H[Inicio]
    H --> B[Búsqueda de productos]
    H --> W[Búsqueda mayorista]
    B --> C[Carrito] --> PG[Pago]
    H --> HI[Historial]
    H --> S[Suscripción]
    H --> RC[Reporte de competencia]
    H --> RD[Reporte de distribuidores]
```

## Estructura

```
syntara/
├── frontend/   Angular: componentes, guard e interceptor JWT, servicios de API y búsqueda
├── backend/    API REST en Express (src/: routes, controllers, services, repositories, models…)
└── database/   Scripts para crear la base y las colecciones en MongoDB
```

## Ejecución

Requisitos: Node.js LTS, Angular CLI y MongoDB.

```bash
# 1. Base de datos: ejecutar en mongosh los scripts de database/ (primero database_creation)

# 2. Backend
cd backend
cp .env.example .env   # completar JWT_SECRET y OPENAI_API_KEY
npm install
npm start              # http://localhost:3000

# 3. Frontend
cd frontend
npm install
ng serve               # http://localhost:4200
```

## Equipo

| Integrante | GitHub |
|------------|--------|
| Sophie Mejía | [@sophieMjs](https://github.com/sophieMjs) |
| David Santiago Calderón | [@calderonDavid](https://github.com/calderonDavid) |
| Santiago Ibáñez | [@nezsnt](https://github.com/nezsnt) |
| Esteban Blanco | [@esteban-blanco-m](https://github.com/esteban-blanco-m) |

---

Proyecto del curso de Fundamentos de Software, Pontificia Universidad Javeriana.
