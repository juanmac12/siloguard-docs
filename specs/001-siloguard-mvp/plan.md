# Implementation Plan: SiloGuard MVP

**Branch**: `main` | **Date**: 2026-05-10 | **Spec**: [spec.md](./spec.md)

## Summary

SiloGuard es un sistema de monitoreo de granos en tiempo real compuesto por tres capas: una API REST en ASP.NET Core (backend), un frontend web en HTML/CSS/JS Vanilla y una app mobile en React Native + Expo. La arquitectura sigue el patrón Clean Architecture con separación estricta de capas. El MVP usa un simulador para reemplazar los sensores IoT físicos, conectando el mismo endpoint REST que usarán los sensores reales en producción.

## Technical Context

**Language/Version**: C# / .NET 8 (backend) · JavaScript ES2022 (frontend web) · TypeScript / React Native SDK 51 (mobile)  
**Primary Dependencies**: ASP.NET Core Web API · Entity Framework Core 8 · SQL Server 2022 · Chart.js 4.4 · React Native + Expo SDK 51  
**Storage**: SQL Server 2022 Developer — tablas relacionales en 3FN, particionado por fecha en tabla Lecturas  
**Testing**: xUnit (unit tests backend) · Supertest equivalente en .NET (integration tests) · Jest / React Native Testing Library (mobile)  
**Target Platform**: Windows/Linux server (backend) · Navegador web moderno (frontend) · Android (mobile — prioridad demo)  
**Project Type**: Web service + Web application + Mobile app  
**Performance Goals**: Detección y generación de alerta en < 30 segundos desde la lectura · Dashboard carga en < 3 segundos (4G) · Verificación de certificado en < 10 segundos  
**Constraints**: Stack obligatorio por cátedra UTN · Sin frameworks de frontend (Vanilla JS únicamente) · EF Core Code First Migrations obligatorio · 3FN obligatoria en todas las tablas  
**Scale/Scope**: MVP académico · ~10 usuarios concurrentes en demo · ~50 silos · ~10.000 lecturas (30 días simulados × varios silos)

## Constitution Check

*GATE: debe pasar antes de Phase 0. Re-verificado después de Phase 1.*

| Principio | ¿Se cumple? | Notas |
|---|---|---|
| I. Clean Architecture | ✅ | Controllers → Services → Repositories → DbContext. Dominio sin refs a EF/SQL. |
| II. Software First / Adapter IoT | ✅ | El simulador usa el mismo `POST /api/v1/silos/:id/lecturas` que usará el ESP32. Campo `fuente` registra el origen. |
| III. API-First | ✅ | Todo frontend consume la API REST. Cero lógica de negocio en frontend/mobile. Swagger habilitado. |
| IV. Seguridad por Defecto | ✅ | JWT en todos los endpoints excepto `GET /verify/:codigo`. RBAC implementado con roles. bcrypt en passwords. |
| V. Normalización 3FN + Auditoría | ✅ | Todas las tablas en 3FN. Middleware de auditoría registra cada write con usuario y timestamp. |

**Resultado**: ✅ Sin violaciones. Listo para Phase 1.

## Project Structure

### Documentation (this feature)

```text
specs/001-siloguard-mvp/
├── plan.md              ← este archivo
├── research.md          ← Phase 0 (generado)
├── data-model.md        ← Phase 1 (generado)
├── contracts/           ← Phase 1 (generado)
│   └── api-rest.md
├── checklists/
│   └── requirements.md
└── tasks.md             ← Phase 2 (/speckit-tasks — aún no generado)
```

### Source Code (repository root)

```text
SiloGuard/
├── backend/                          ← ASP.NET Core Web API (.NET 8)
│   ├── SiloGuard.API/                ← Capa Presentación (Controllers, Middlewares, Program.cs)
│   │   ├── Controllers/
│   │   ├── Middlewares/              ← Auth, Auditoría, Error handling
│   │   └── Program.cs
│   ├── SiloGuard.Application/        ← Capa Aplicación (Services, DTOs, Interfaces)
│   │   ├── Services/
│   │   ├── DTOs/
│   │   └── Interfaces/
│   ├── SiloGuard.Domain/             ← Capa Dominio (Entidades, Reglas de Negocio)
│   │   ├── Entities/
│   │   ├── Enums/
│   │   └── Rules/                    ← ScoreCalculator, AlertaDetector, TarifaCalculator
│   ├── SiloGuard.Infrastructure/     ← Capa Infraestructura (EF Core, Repositorios, Simulador)
│   │   ├── Data/                     ← DbContext, Migrations, Configurations
│   │   ├── Repositories/
│   │   └── Simulador/
│   └── SiloGuard.Tests/              ← Tests (xUnit)
│       ├── Unit/
│       └── Integration/
│
├── frontend/                         ← HTML/CSS/JS Vanilla (ex prototype/)
│   ├── index.html
│   ├── dashboard.html
│   ├── alertas.html
│   ├── pasaporte.html
│   ├── suscripcion.html
│   ├── css/
│   │   ├── variables.css
│   │   ├── base.css
│   │   └── components.css
│   └── js/
│       ├── app.js                    ← API client + auth
│       ├── dashboard.js
│       ├── alertas.js
│       └── utils.js
│
├── mobile/                           ← React Native + Expo SDK 51
│   ├── app/                          ← Expo Router (file-based routing)
│   │   ├── (auth)/
│   │   │   └── login.tsx
│   │   ├── (tabs)/
│   │   │   ├── dashboard.tsx
│   │   │   ├── alertas.tsx
│   │   │   └── silos.tsx
│   │   └── verificar/
│   │       └── [codigo].tsx          ← Verificación QR
│   ├── components/
│   ├── services/                     ← API client
│   └── hooks/
│
├── docs/                             ← Documentación del proyecto
├── assets/
├── iot/                              ← Material de referencia IoT
├── specs/                            ← Especificaciones spec-kit
└── .specify/                         ← Config spec-kit
```

**Structure Decision**: Multi-proyecto con tres capas bien separadas. El frontend web existente en `prototype/` se renombra a `frontend/` para alinear con la nomenclatura del plan. El backend se organiza como una Solution de .NET con 4 proyectos siguiendo Clean Architecture. La app mobile usa Expo Router para navegación file-based.

## Complexity Tracking

> No hay violaciones a la constitución que justificar. Esta sección queda vacía.
