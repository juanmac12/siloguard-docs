# Research: SiloGuard MVP

**Phase**: 0 — Outline & Research  
**Date**: 2026-05-10  
**Feature**: [spec.md](./spec.md)

---

## Decisiones Técnicas

### 1. Arquitectura del Backend

**Decision**: Clean Architecture con 4 proyectos .NET separados (API / Application / Domain / Infrastructure).

**Rationale**: El requisito académico exige demostrar arquitectura en capas. La separación en proyectos físicos (no solo carpetas) hace que las dependencias incorrectas sean un error de compilación, no solo una convención.

**Alternatives considered**:
- MVC simple en un único proyecto → descartado porque no cumple el requisito de demostrar Clean Architecture.
- 2 proyectos (API + Core) → descartado porque mezclaría Application con Domain.

---

### 2. ORM y Acceso a Datos

**Decision**: Entity Framework Core 8 con enfoque Code First + Migrations. Repositorio pattern con interfaces en Domain e implementaciones en Infrastructure.

**Rationale**: Obligatorio por la cátedra. Code First permite versionar el esquema junto con el código. Las interfaces de repositorio en Domain mantienen el principio de inversión de dependencias.

**Alternatives considered**:
- Dapper (micro-ORM) → descartado, la cátedra exige EF Core explícitamente.
- Database First → descartado, Code First es el enfoque estándar moderno en .NET.

---

### 3. Autenticación JWT

**Decision**: JWT con access token (15 min) + refresh token (7 días) almacenado en tabla RefreshTokens en SQL Server.

**Rationale**: Stateless, ideal para una API consumida por múltiples clientes (web + mobile). El refresh token en DB permite invalidación server-side (logout real).

**Alternatives considered**:
- Sessions/cookies → descartado, no funciona bien con clients móviles.
- Solo access token sin refresh → descartado, TTL de 15 min forzaría re-login frecuente en demo.

---

### 4. Cálculo de Score y Detección de Alertas

**Decision**: Clases de dominio puras (sin dependencias de EF ni de ningún framework): `ScoreCalculator`, `AlertaDetector`. Invocadas desde la capa Application.

**Rationale**: La lógica de negocio más crítica del sistema debe ser 100% testeable sin infraestructura. Un unit test puede instanciar `ScoreCalculator` y pasarle una `Lectura` sin levantar ninguna base de datos.

**Alternatives considered**:
- Lógica en el Controller → descartado, viola Clean Architecture.
- Stored Procedures en SQL Server → descartado, acopla la lógica de negocio a la DB y la hace intesteable.

---

### 5. Series Temporales en SQL Server

**Decision**: Tabla `Lecturas` con índice compuesto `(silo_id, timestamp DESC)` + particionado por mes mediante EF Core table splitting o vistas particionadas.

**Rationale**: Para el MVP académico con ~10.000 lecturas, SQL Server estándar con un buen índice es suficiente. No se necesita TimescaleDB todavía.

**Alternatives considered**:
- TimescaleDB (PostgreSQL) → descartado, la cátedra exige SQL Server.
- Sin índice especializado → descartado, las queries de historial serían lentas desde el primer día.

---

### 6. Simulador de Datos

**Decision**: Clase `SimuladorService` en la capa Infrastructure, invocable desde un endpoint admin protegido por rol `ADMIN`. Genera lecturas modeladas matemáticamente (ruido gaussiano + tendencias).

**Rationale**: El simulador necesita acceso al repositorio de Lecturas (Infrastructure), pero la lógica matemática de simulación puede vivir en Domain como funciones puras.

**Alternatives considered**:
- Script externo separado → descartado, complica el setup para la demo.
- Simulador en el frontend → descartado, viola API-First y el principio de lógica en el backend.

---

### 7. Frontend Web — Comunicación con la API

**Decision**: `fetch()` nativo del navegador con un módulo `api-client.js` que centraliza todas las llamadas, maneja el JWT y refresca el token automáticamente.

**Rationale**: Sin frameworks (requisito de cátedra). Un módulo centralizado evita duplicar la lógica de auth en cada página.

**Alternatives considered**:
- axios → descartado, es una dependencia externa y la cátedra pide Vanilla JS.
- Llamadas fetch dispersas en cada página → descartado, hace imposible el manejo consistente del JWT.

---

### 8. App Mobile — Navegación

**Decision**: Expo Router (file-based routing) con dos grupos de rutas: `(auth)` para login y `(tabs)` para las pantallas principales con navegación por tabs.

**Rationale**: Expo Router es el estándar actual de Expo SDK 51. File-based routing es más simple de mantener que React Navigation configurado manualmente.

**Alternatives considered**:
- React Navigation manual → descartado, Expo Router lo abstrae y es la recomendación oficial de Expo.

---

### 9. Pasaporte de Calidad — Verificación Pública

**Decision**: Endpoint `GET /api/v1/verify/{codigo}` completamente público (sin JWT). El código del certificado es un UUID + sufijo alfanumérico legible (ej: `SG-2026-1847`). El hash de integridad es SHA-256 del contenido serializado.

**Rationale**: Un banco o comprador no va a crear una cuenta para verificar un certificado. El endpoint público es la única excepción al principio de seguridad por defecto, y está explícitamente documentada en la constitución.

**Alternatives considered**:
- QR que abre la app mobile → descartado, el comprador no debería necesitar instalar nada.
- Verificación con firma digital asimétrica → descartado, agrega complejidad no necesaria en MVP académico.

---

### 10. Generación de PDF

**Decision**: Librería `QuestPDF` en el backend .NET para generar el PDF del Pasaporte de Calidad server-side.

**Rationale**: El PDF se genera en el servidor y se devuelve como `application/pdf`. Así el frontend y la mobile simplemente descargan el archivo. Es más confiable que generar el PDF en el cliente.

**Alternatives considered**:
- jsPDF en el frontend → descartado, el PDF debe ser generado server-side para garantizar integridad (el contenido no puede ser modificado por el cliente).
- html2pdf.js → descartado, misma razón.

---

## Resolución de Todos los NEEDS CLARIFICATION

No quedaron marcadores `[NEEDS CLARIFICATION]` en la especificación. Todas las decisiones técnicas estaban determinadas por los requisitos de la cátedra o por la arquitectura documentada.
