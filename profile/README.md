# Bocado

**Descuentos reales en restaurantes, bares y heladerías de Santa Cruz de la Sierra, Bolivia.**

Bocado conecta a la gente con las promociones de los comercios de su ciudad: buscás cerca tuyo, ves qué está vigente ahora y lo canjeás desde el celular. Para el usuario es gratis, y durante la etapa de validación también lo es para los comercios.

## Qué estamos construyendo

| Para quién | Producto |
|---|---|
| Personas | App móvil para Android e iPhone: restaurantes cercanos en el mapa, promociones por horario, favoritos, canjes y compra anticipada con pago por QR |
| Restaurantes | Panel web para dueños y mozos: menú, promociones, cupos y validación de canjes |
| Equipo de Bocado | Panel de administración de la plataforma: alta y aprobación de comercios |

## Repositorios

El código de Bocado es privado. Estos son los repositorios del equipo:

| Repo | Qué es | Stack |
|---|---|---|
| `bocado-docs` | Specs de producto, constitución del proyecto y plan de negocio | Markdown, GitHub Spec Kit |
| `bocado-mobile-frontend` | App móvil | Expo, React Native, TypeScript, NativeWind |
| `bocado-mobile-backend` | API de la app móvil | Python, FastAPI, SQLAlchemy async, PostgreSQL + PostGIS |
| `bocado-web-frontend` | Panel web de restaurantes y administradores | Vite, React, TypeScript, TanStack Query, shadcn/ui |
| `bocado-web-backend` | API del panel web | Python, FastAPI, SQLAlchemy async, PostgreSQL |

```mermaid
flowchart LR
    App[bocado-mobile-frontend] --> API[bocado-mobile-backend]
    Panel[bocado-web-frontend] --> PAPI[bocado-web-backend]
    API --> DB[(PostgreSQL + PostGIS)]
    PAPI --> DB
```

## Cómo trabajamos

- **Primero la spec, después el código.** Cada funcionalidad se especifica en `bocado-docs` con Spec-Driven Development y los repos de código la toman como contrato.
- **Arquitectura limpia** en los backends: dominio, casos de uso e infraestructura separados, con un módulo por cada área del negocio.
- **Tests como red de seguridad**: unitarios sin base de datos e integración contra PostgreSQL real.

---

Hecho en Santa Cruz de la Sierra 🇧🇴
