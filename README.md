# Syntara

**Comparador y seguimiento de precios para compradores y distribuidores**

Syntara permite buscar productos, comparar precios entre tiendas, ver su evolución en gráficas, armar un carrito y generar reportes de competencia y de distribución. Este repositorio contiene el **frontend en Angular**; el backend y la base de datos están en repositorios del equipo.

| Pieza | Repositorio |
|-------|-------------|
| Frontend (Angular) | este repositorio |
| Backend (Node.js + Express) | [sophieMjs/syntara-backend](https://github.com/sophieMjs/syntara-backend) |
| Base de datos (MongoDB) | [calderonDavid/Base-de-Datos-MongoDB-Syntara](https://github.com/calderonDavid/Base-de-Datos-MongoDB-Syntara) |

## Arquitectura

```mermaid
flowchart LR
    U[Usuario] --> FE["Frontend<br/>Angular + Chart.js"]
    FE -->|REST + JWT| BE["Backend<br/>Express · Controllers / Services / Repositories"]
    BE --> M[(MongoDB)]
    BE --> P[(PostgreSQL)]
    BE --> AI[OpenAI API]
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

Autenticación con guard e interceptor JWT (`auth.guard.ts`, `auth.interceptor.ts`) y servicios para la API y la búsqueda (`api.service.ts`, `search.service.ts`).

## Ejecución

```bash
npm install
ng serve        # http://localhost:4200
```

Necesita el backend corriendo para las búsquedas y la autenticación.

---

Proyecto del curso de Fundamentos de Ingeniería de Software, Pontificia Universidad Javeriana.
