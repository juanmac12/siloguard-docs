# Tasks: SiloGuard MVP

**Input**: `specs/001-siloguard-mvp/` (plan.md, spec.md, data-model.md, contracts/api-rest.md)  
**Stack**: ASP.NET Core .NET 8 · SQL Server 2022 · HTML/CSS/JS Vanilla · React Native + Expo SDK 51  
**Equipo**: Juan (frontend web + mobile + parte del backend) · Lucas (parte del backend)

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Paralelizable — archivos distintos, sin dependencias entre sí
- **[Story]**: User Story a la que pertenece la tarea (US1–US6)
- **Sin etiqueta de story**: tarea de Setup o Foundational

---

## Phase 1: Setup — Estructura del Proyecto

**Propósito**: Crear la estructura física de carpetas y proyectos desde cero.

- [x] T001 Crear la .NET Solution `SiloGuard.sln` en `backend/` con los 4 proyectos: `SiloGuard.API`, `SiloGuard.Application`, `SiloGuard.Domain`, `SiloGuard.Infrastructure`
- [x] T002 [P] Configurar referencias entre proyectos .NET: API → Application → Domain; Infrastructure → Domain; API → Infrastructure
- [x] T003 [P] Instalar paquetes NuGet base en cada proyecto: `Microsoft.EntityFrameworkCore.SqlServer`, `Microsoft.AspNetCore.Authentication.JwtBearer`, `BCrypt.Net-Next`, `QuestPDF` en los proyectos que correspondan
- [x] T004 [P] Crear la estructura de carpetas del proyecto mobile en `mobile/`: `app/(auth)/`, `app/(tabs)/`, `app/verificar/`, `components/`, `services/`, `hooks/`
- [x] T005 [P] Inicializar proyecto Expo en `mobile/` con `expo init` (SDK 51), configurar TypeScript y Expo Router
- [x] T006 [P] Renombrar `prototype/` a `frontend/` y verificar que los archivos HTML, CSS y JS existentes mantienen sus rutas relativas
- [x] T007 Crear `.env.example` en `backend/` con variables: `ConnectionStrings__DefaultConnection`, `Jwt__Secret`, `Jwt__Issuer`, `Jwt__Audience`

**Checkpoint**: Estructura de directorios lista. Los 3 componentes (backend, frontend, mobile) existen.

---

## Phase 2: Foundational — Infraestructura Base

**Propósito**: Capa compartida que BLOQUEA el inicio de cualquier user story.

**⚠️ CRÍTICO**: Ninguna user story puede comenzar hasta completar esta fase.

- [x] T008 Crear todas las entidades de dominio en `backend/SiloGuard.Domain/Entities/`: `Productor.cs`, `Silo.cs`, `Lectura.cs`, `Alerta.cs`, `Certificado.cs`, `RefreshToken.cs`, `SuccessFee.cs`, `AuditoriaLog.cs` con sus campos y enums según `data-model.md`
- [x] T009 [P] Crear enums en `backend/SiloGuard.Domain/Enums/`: `TipoSilo.cs`, `TipoGrano.cs`, `EstadoSilo.cs`, `TipoAlerta.cs`, `EstadoAlerta.cs`, `FuenteLectura.cs`, `EstadoCertificado.cs`, `RolUsuario.cs`
- [x] T010 [P] Crear interfaces de repositorio en `backend/SiloGuard.Domain/Interfaces/`: `IProductorRepository.cs`, `ISiloRepository.cs`, `ILecturaRepository.cs`, `IAlertaRepository.cs`, `ICertificadoRepository.cs`
- [x] T011 Crear `SiloGuardDbContext.cs` en `backend/SiloGuard.Infrastructure/Data/` con DbSets para todas las entidades, índice compuesto `(SiloId, Timestamp DESC)` en Lecturas, y configuraciones de EF Core
- [x] T012 Crear la migración inicial con EF Core Code First en `backend/SiloGuard.Infrastructure/Data/Migrations/` y verificar que genera el esquema completo en SQL Server
- [x] T013 [P] Implementar `AuditoriaMiddleware.cs` en `backend/SiloGuard.API/Middlewares/` que intercepta todas las respuestas de escritura (POST/PUT/DELETE) y escribe en `AuditoriaLog`
- [x] T014 [P] Implementar `ErrorHandlingMiddleware.cs` en `backend/SiloGuard.API/Middlewares/` con el formato de error estándar definido en `contracts/api-rest.md`
- [x] T015 Configurar inyección de dependencias en `backend/SiloGuard.API/Program.cs`: registrar DbContext, repositorios, servicios, JWT Bearer y middlewares
- [x] T016 [P] Crear `api-client.js` en `frontend/js/` como módulo centralizado para todas las llamadas HTTP al backend — maneja JWT en headers y refresco automático del token
- [x] T017 [P] Crear `ApiService.ts` en `mobile/services/` como módulo centralizado de llamadas HTTP para la app mobile — equivalente al api-client del frontend
- [x] T066 Escribir tests unitarios en `backend/SiloGuard.Tests/Unit/` para `ScoreCalculator.cs`, `AlertaDetector.cs` y `SuccessFeeCalculator.cs` — cubrir todos los casos definidos en `data-model.md` (estas clases se implementan en Phase 4 y 5, pero los tests deben estar listos como contrato antes)

**Checkpoint**: Base de datos creada, middlewares activos, DI configurado, clientes HTTP listos en frontend y mobile, tests de reglas de negocio escritos.

---

## Phase 3: US1 — Registro y Acceso al Sistema (Priority: P1) 🎯 MVP mínimo

**Goal**: Un productor puede registrarse, iniciar sesión y ver su panel vacío.

**Independent Test**: Crear una cuenta, iniciar sesión, recibir JWT válido, acceder al dashboard y ver la lista de silos (vacía). Todo sin otros módulos implementados.

### Backend — Juan

- [x] T018 [P] [US1] Crear `ProductorRepository.cs` en `backend/SiloGuard.Infrastructure/Repositories/` implementando `IProductorRepository` con métodos: `GetByEmail`, `GetById`, `Add`, `Update`
- [x] T019 [P] [US1] Crear `RefreshTokenRepository.cs` en `backend/SiloGuard.Infrastructure/Repositories/` con métodos: `Add`, `GetByToken`, `Revoke`
- [x] T020 [US1] Implementar `AuthService.cs` en `backend/SiloGuard.Application/Services/` con métodos: `Register(dto)`, `Login(dto)`, `RefreshToken(token)`, `Logout(token)` — usa bcrypt para passwords y genera JWT
- [x] T021 [US1] Crear `AuthController.cs` en `backend/SiloGuard.API/Controllers/` con endpoints: `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`
- [x] T022 [US1] Crear DTOs en `backend/SiloGuard.Application/DTOs/Auth/`: `RegisterRequest.cs`, `LoginRequest.cs`, `AuthResponse.cs` con validaciones DataAnnotations

### Frontend Web — Juan

- [x] T023 [P] [US1] Crear `frontend/index.html` como página de login/registro — formulario de registro y formulario de login, consumiendo `POST /api/v1/auth/register` y `POST /api/v1/auth/login` via `api-client.js`
- [x] T024 [P] [US1] Agregar lógica de almacenamiento de JWT en `frontend/js/api-client.js`: guardar `accessToken` y `refreshToken` en `localStorage`, redirigir a dashboard al autenticar
- [x] T025 [US1] Actualizar `frontend/dashboard.html` con guard JWT al cargar — redirige a index.html si no hay sesión activa, agrega botón de logout

**Checkpoint**: Un productor puede registrarse, iniciar sesión y llegar al dashboard. El flujo de auth completo funciona en frontend web.

---

## Phase 4: US2 — Monitoreo en Tiempo Real (Priority: P1)

**Goal**: El productor puede agregar silos, registrar lecturas y ver el score calculado.

**Independent Test**: Crear un silo, registrar 3 lecturas con distintos valores, verificar que el score se calcula correctamente y el historial muestra las lecturas en orden.

### Backend — Juan

- [x] T026 [P] [US2] Crear `SiloRepository.cs` en `backend/SiloGuard.Infrastructure/Repositories/` con métodos: `GetByProductorId`, `GetById`, `Add`, `Update`, `Delete`
- [x] T027 [P] [US2] Crear `LecturaRepository.cs` en `backend/SiloGuard.Infrastructure/Repositories/` con métodos: `Add`, `GetBySiloId` (paginado, con rango de fechas), `GetUltima`
- [x] T028 [P] [US2] Implementar `ScoreCalculator.cs` en `backend/SiloGuard.Application/Services/Domain/` — clase estática pura con el algoritmo de score definido en `data-model.md`. Sin dependencias de EF ni de ningún framework
- [x] T029 [US2] Implementar `SiloService.cs` en `backend/SiloGuard.Application/Services/` con métodos: `GetByProductor`, `GetById`, `Create`, `Update`, `Delete`
- [x] T030 [US2] Implementar `LecturaService.cs` en `backend/SiloGuard.Application/Services/` con método `RegistrarLectura(dto)` que: valida rangos de CO₂/temp/humedad, valida que el timestamp no sea futuro (tolerancia +5 min), calcula score via `ScoreCalculator`, actualiza `scoreActual` del silo, guarda la lectura
- [x] T031 [US2] Crear `SilosController.cs` en `backend/SiloGuard.API/Controllers/` con: `GET /productores/{id}/silos`, `POST /productores/{id}/silos`, `GET /silos/{id}`, `PUT /silos/{id}`, `DELETE /silos/{id}`
- [x] T032 [US2] Crear `LecturasController.cs` en `backend/SiloGuard.API/Controllers/` con: `GET /silos/{id}/lecturas`, `POST /silos/{id}/lecturas`, `GET /silos/{id}/lecturas/ultima`

### Frontend Web — Juan

- [x] T033 [P] [US2] Actualizar `frontend/dashboard.html` para mostrar la lista de silos del productor autenticado — llamar `GET /api/v1/productores/{id}/silos` al cargar, renderizar cards con nombre, grano, score y estado
- [x] T034 [P] [US2] Crear formulario modal de alta de silo en `frontend/dashboard.html` consumiendo `POST /api/v1/productores/{id}/silos` — con fallback a modo demo si no hay backend
- [x] T035 [US2] Integrar historial de lecturas con Chart.js desde API en `frontend/js/dashboard-api.js` consumiendo `GET /api/v1/silos/{id}/lecturas`
- [x] T036 [US2] Registrar lectura manual via `DashboardApi.registrarLectura()` en `frontend/js/dashboard-api.js` consumiendo `POST /api/v1/silos/{id}/lecturas` con `fuente: "MANUAL"`

**Checkpoint**: El productor puede gestionar silos y registrar lecturas. El score se actualiza y se visualiza en el dashboard.

---

## Phase 5: US3 — Alertas Automáticas (Priority: P1)

**Goal**: El sistema detecta anomalías y el productor puede gestionar el ciclo de vida de cada alerta.

**Independent Test**: Registrar una lectura con CO₂=850, temperatura con tendencia alcista y humedad=14% — verificar que se crea una alerta CRÍTICA automáticamente. Luego reconocerla y resolverla, verificando que se calcula el SuccessFee.

### Backend — Juan

- [x] T037 [P] [US3] Implementar `AlertaDetector.cs` en `backend/SiloGuard.Application/Services/Domain/` — clase estática pura. Sin dependencias de EF
- [x] T038 [P] [US3] Implementar `SuccessFeeCalculator.cs` en `backend/SiloGuard.Application/Services/Domain/` con la lógica: `grano_salvado × precio × 0.02`
- [x] T039 [P] [US3] Crear `AlertaRepository.cs` en `backend/SiloGuard.Infrastructure/Repositories/` con métodos: `Add`, `GetByProductorId` (filtrado y paginado), `GetById`, `Update`
- [x] T040 [US3] Implementar `AlertaService.cs` en `backend/SiloGuard.Application/Services/` con métodos: `EvaluarLecturaAsync`, `ReconocerAsync`, `ResolverAsync`, `FalsaAlarmaAsync` — valida transiciones de estado definidas en data-model.md
- [x] T041 [US3] Actualizar `LecturaService.RegistrarLectura()` para invocar `AlertaService.EvaluarLecturaAsync()` después de guardar cada lectura
- [x] T042 [US3] Crear `AlertasController.cs` con: `GET /productores/{id}/alertas`, `PUT /alertas/{id}/reconocer`, `PUT /alertas/{id}/resolver`, `PUT /alertas/{id}/falsa-alarma`

### Frontend Web — Juan

- [x] T043 [P] [US3] Actualizar `frontend/alertas.html` — carga alertas reales de la API, ordena activas primero, colores por tipo (CRÍTICA=rojo, ADVERTENCIA=amarillo)
- [x] T044 [P] [US3] Badge de alertas activas actualizado desde API en `frontend/js/dashboard-api.js`
- [x] T045 [US3] Botones Reconocer/Resolver/Falsa Alarma en `frontend/alertas.html` — llaman endpoints reales y actualizan UI sin recargar
- [x] T046 [US3] Modal SuccessFee en `frontend/alertas.html` al resolver alerta crítica — muestra grano salvado, valor protegido y monto del fee (2%)

**Checkpoint**: El sistema detecta anomalías automáticamente, las alerta son visibles y gestionables. El flujo completo monitoreo → alerta → resolución → success fee funciona end-to-end.

---

## Phase 6: US4 — Pasaporte de Calidad (Priority: P2)

**Goal**: El productor emite un certificado verificable y cualquier tercero puede verificarlo sin cuenta.

**Independent Test**: Emitir un certificado para un silo con 7+ días de lecturas simuladas. Copiar el código generado. Acceder a `GET /api/v1/verify/{codigo}` sin JWT. Verificar que retorna los datos del certificado y el campo `valido: true`.

### Backend — Juan

- [x] T047 [P] [US4] Crear `CertificadoRepository.cs` en `backend/SiloGuard.Infrastructure/Repositories/` con métodos: `Add`, `GetByProductorId`, `GetById`, `GetByCodigo`, `Update`
- [x] T048 [US4] Implementar `CertificadoService.cs` en `backend/SiloGuard.Application/Services/` con métodos: `Emitir(siloId, periodoInicio, periodoFin)` — valida 7 días mínimos de lecturas, calcula estadísticas del período, genera código único, calcula hash SHA-256, guarda el certificado
- [x] T049 [US4] Implementar generación de PDF con QuestPDF en `backend/SiloGuard.Infrastructure/Services/PdfService.cs` — genera el documento del Pasaporte de Calidad con todos los datos del certificado
- [x] T050 [US4] Crear `CertificadosController.cs` en `backend/SiloGuard.API/Controllers/` con: `GET /productores/{id}/certificados`, `POST /silos/{id}/certificados`, `GET /certificados/{id}`, `GET /certificados/{id}/pdf`, `GET /verify/{codigo}` (público, sin [Authorize])

### Frontend Web — Lucas

- [x] T051 [P] [US4] Crear sección "Pasaporte de Calidad" en `frontend/pasaporte.html` — formulario para seleccionar silo y período, botón "Emitir certificado", consumir `POST /api/v1/silos/{id}/certificados`
- [x] T052 [US4] Mostrar el certificado emitido en `frontend/pasaporte.html` con código QR generado client-side (librería `qrcode.js`) apuntando a la URL pública de verificación, y botón "Descargar PDF"

**Checkpoint**: Los certificados se emiten, se descargan como PDF y son verificables públicamente via código o QR.

---

## Phase 7: US5 — Simulador de Datos (Priority: P2)

**Goal**: Un administrador genera lecturas realistas para demostrar el sistema sin sensores físicos.

**Independent Test**: Ejecutar el simulador en modo DETERIORO para un silo durante 30 días. Verificar que se generan lecturas, que entre los días 20-25 aparece una alerta CRÍTICA, y que el score del silo refleja el deterioro progresivo.

### Backend — Juan

- [x] T053 [P] [US5] Implementar `SimuladorService.cs` en `backend/SiloGuard.Infrastructure/Simulador/` con el modelo matemático definido en `docs/siloguard_arquitectura_software.md` — genera lecturas con ruido gaussiano en modo NORMAL y tendencia de deterioro en modo DETERIORO
- [x] T054 [US5] Crear `AdminController.cs` en `backend/SiloGuard.API/Controllers/` con endpoints protegidos por rol ADMIN: `POST /api/v1/admin/simular/lecturas`, `POST /api/v1/admin/simular/reset` — disponibles solo en `Development` y `Staging` environments
- [x] T055 [US5] Agregar guard de entorno en `backend/SiloGuard.API/Program.cs` para que los endpoints `/admin/*` solo se registren cuando `ASPNETCORE_ENVIRONMENT != "Production"`

### Frontend Web — Lucas

- [x] T056 [US5] Crear panel de administración en `frontend/dashboard.html` (visible solo para rol ADMIN) con formulario para ejecutar el simulador — campos: silo, días, intervalo, modo (NORMAL/DETERIORO), día de inicio del deterioro

**Checkpoint**: El simulador genera datos realistas, el sistema detecta la anomalía automáticamente y la demo completa funciona sin hardware.

---

## Phase 8: US6 — App Mobile (Priority: P2)

**Goal**: El productor accede al dashboard, gestiona alertas y escanea QR desde su smartphone.

**Independent Test**: Iniciar sesión en la app, ver el dashboard con los silos (los mismos que en web), navegar a alertas, gestionar una alerta, y escanear el QR de un certificado previamente generado.

### Mobile — Lucas

- [x] T057 [P] [US6] Crear pantalla de login en `mobile/app/(auth)/login.tsx` — formulario email/password, consume `POST /api/v1/auth/login` via `ApiService`, guarda tokens con `expo-secure-store`
- [x] T058 [P] [US6] Crear pantalla de dashboard en `mobile/app/(tabs)/dashboard.tsx` — lista de silos con cards que muestran nombre, grano, score y estado; consume `GET /api/v1/productores/{id}/silos`
- [x] T059 [P] [US6] Crear pantalla de alertas en `mobile/app/(tabs)/alertas.tsx` — lista de alertas ordenadas por severidad, con swipe actions para reconocer/resolver; consume `GET /api/v1/productores/{id}/alertas`
- [x] T060 [US6] Crear pantalla de detalle de silo en `mobile/app/(tabs)/silos.tsx` — score actual, últimas lecturas, estado; consumir `GET /api/v1/silos/{id}`
- [x] T061 [US6] Implementar escáner QR en `mobile/app/verificar/[codigo].tsx` — usa `expo-camera` para escanear el QR del certificado, llama `GET /api/v1/verify/{codigo}` y muestra los datos del Pasaporte de Calidad

**Checkpoint**: La app mobile replica las funcionalidades core del dashboard web y agrega el escaneo de QR nativo.

---

## Phase 9: Polish y Aspectos Transversales

**Propósito**: Completar detalles que afectan a múltiples user stories.

- [x] T062 [P] Habilitar y configurar Swagger/Scalar UI en `backend/SiloGuard.API/Program.cs` — documentar todos los endpoints con descripciones, ejemplos y esquemas de request/response
- [x] T063 [P] Implementar rate limiting en `backend/SiloGuard.API/Program.cs` usando `AspNetCoreRateLimit` — 100 req/min por IP
- [x] T064 [P] Aplicar sistema de diseño al frontend: actualizar `frontend/css/variables.css` con paleta de colores definitiva, tipografía y spacing 8pt (resultado del Ejercicio 4 de la materia)
- [x] T065 [P] Agregar validación de inputs en todos los formularios del frontend con feedback visual de errores en `frontend/js/utils.js`
- [x] T067 [P] Generar seed data en `backend/SiloGuard.Infrastructure/Data/SeedData.cs` — un productor ADMIN demo con 3 silos y lecturas de los últimos 30 días (modo NORMAL) para la demo
- [x] T068 Actualizar `docs/` con el DER final, Diagrama de Clases UML, normalización de tablas y manual de usuario para la entrega académica

---

## Dependencies & Execution Order

### Dependencias entre Fases

```
Phase 1 (Setup)         → sin dependencias, empezar inmediatamente
Phase 2 (Foundational)  → depende de Phase 1 — BLOQUEA todas las user stories
Phase 3 (US1)           → depende de Phase 2
Phase 4 (US2)           → depende de Phase 2 + Phase 3 (usa auth del US1)
Phase 5 (US3)           → depende de Phase 4 (usa lecturas del US2)
Phase 6 (US4)           → depende de Phase 5 (usa lecturas para calcular stats)
Phase 7 (US5)           → depende de Phase 4 (el simulador usa LecturaService)
Phase 8 (US6)           → depende de Phase 3 (auth) + Phase 4 (silos) + Phase 5 (alertas)
Phase 9 (Polish)        → depende de todas las user stories
```

### Dependencias entre User Stories

- **US1** (auth): base de todo — todas las demás dependen de ella
- **US2** (monitoreo): depende de US1 para autenticación
- **US3** (alertas): depende de US2 porque evalúa las lecturas
- **US4** (certificados): depende de US2 para tener lecturas sobre las que calcular estadísticas
- **US5** (simulador): depende de US2 porque usa `LecturaService` internamente
- **US6** (mobile): depende de US1 + US2 + US3 para tener datos que mostrar

### Oportunidades de Paralelismo (Juan + Lucas)

Una vez completada **Phase 2 (Foundational)**:

```
Juan (frontend + mobile + backend parcial) │ Lucas (backend)
───────────────────────────────────────────┼──────────────────────────
T023-T025 (US1 frontend)                   │ T018-T022 (US1 backend)
T033-T036 (US2 frontend)                   │ T026-T032 (US2 backend)
T043-T046 (US3 frontend)                   │ T037-T042 (US3 backend)
T051-T052 (US4 frontend)                   │ T047-T050 (US4 backend)
T056      (US5 frontend)                   │ T053-T055 (US5 backend)
T057-T061 (US6 mobile)                     │
```

> **Nota**: La distribución exacta de tareas de backend entre Juan y Lucas se define
> al arrancar cada fase según la disponibilidad y avance del momento.

---

## Implementation Strategy

### MVP Mínimo (solo US1 + US2 funcionando)

1. Completar **Phase 1** — Setup
2. Completar **Phase 2** — Foundational ← bloqueo
3. Completar **Phase 3** — US1 (auth)
4. Completar **Phase 4** — US2 (monitoreo)
5. **VALIDAR**: un productor puede registrarse, agregar silos y registrar lecturas con score calculado
6. Demo mínima funcional ✅

### Entrega Académica Completa

Continuar secuencialmente:
- Agregar **US3** (alertas) → demo de detección de anomalías
- Agregar **US4** (certificados) → demo del Pasaporte de Calidad
- Agregar **US5** (simulador) → demo sin hardware IoT
- Agregar **US6** (mobile) → demo en smartphone
- **Phase 9** (polish) → documentación y tests para entrega final

---

## Resumen

| | |
|---|---|
| **Total tareas** | 68 |
| **Phase 1 (Setup)** | 7 tareas |
| **Phase 2 (Foundational)** | 10 tareas |
| **Phase 3 (US1 — Auth)** | 8 tareas |
| **Phase 4 (US2 — Monitoreo)** | 11 tareas |
| **Phase 5 (US3 — Alertas)** | 10 tareas |
| **Phase 6 (US4 — Certificados)** | 6 tareas |
| **Phase 7 (US5 — Simulador)** | 4 tareas |
| **Phase 8 (US6 — Mobile)** | 5 tareas |
| **Phase 9 (Polish)** | 7 tareas |
| **Tareas paralelizables [P]** | 36 |
| **MVP mínimo (US1+US2)** | ~35 tareas |
