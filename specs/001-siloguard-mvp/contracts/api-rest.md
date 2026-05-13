# API Contract: SiloGuard REST API

**Base URL**: `/api/v1`  
**Auth**: JWT Bearer Token (excepto endpoints marcados como `[PUBLIC]`)  
**Format**: JSON request/response  
**Docs**: Swagger UI en `/swagger` (solo entornos Development/Staging)

---

## Auth

### POST /auth/register
Registrar un nuevo productor.

**Request**:
```json
{
  "nombre": "Juan Pérez",
  "email": "juan@campo.com",
  "password": "string (min 8 chars)",
  "telefono": "string (opcional)",
  "nombreEstablecimiento": "Establecimiento El Pampero",
  "localidad": "Resistencia",
  "provincia": "Chaco"
}
```
**Response 201**:
```json
{ "id": "uuid", "email": "juan@campo.com", "nombre": "Juan Pérez" }
```
**Response 409**: email ya registrado.

---

### POST /auth/login
Iniciar sesión.

**Request**:
```json
{ "email": "string", "password": "string" }
```
**Response 200**:
```json
{
  "accessToken": "jwt_string",
  "refreshToken": "string",
  "expiresIn": 900
}
```
**Response 401**: credenciales incorrectas.

---

### POST /auth/refresh
Renovar access token.

**Request**:
```json
{ "refreshToken": "string" }
```
**Response 200**: mismo esquema que login.
**Response 401**: refresh token inválido o expirado.

---

### POST /auth/logout
Invalidar refresh token. Requiere JWT válido.

**Request**:
```json
{ "refreshToken": "string" }
```
**Response 204**: sin cuerpo.

---

## Silos

### GET /productores/{id}/silos
Listar silos del productor autenticado.

**Response 200**:
```json
[
  {
    "id": "uuid",
    "nombre": "Silo Norte 1",
    "tipo": "SILO_FIJO",
    "grano": "SOJA",
    "capacidadTn": 500.0,
    "stockActualTn": 430.0,
    "estado": "ACTIVO",
    "scoreActual": 87,
    "ultimaLectura": "2026-05-10T14:30:00Z"
  }
]
```

---

### POST /productores/{id}/silos
Crear nuevo silo.

**Request**:
```json
{
  "nombre": "string",
  "tipo": "SILO_FIJO | SILOBOLSA",
  "grano": "SOJA | MAIZ | TRIGO | GIRASOL | SORGO",
  "capacidadTn": 500.0,
  "stockActualTn": 430.0,
  "ubicacionLat": -27.451,
  "ubicacionLng": -58.986,
  "fechaCarga": "2026-05-01T00:00:00Z"
}
```
**Response 201**: objeto Silo completo.
**Response 400**: validación fallida.

---

### GET /silos/{id}
Detalle de un silo con última lectura y alertas activas.

**Response 200**:
```json
{
  "id": "uuid",
  "nombre": "string",
  "tipo": "string",
  "grano": "string",
  "capacidadTn": 500.0,
  "stockActualTn": 430.0,
  "estado": "ACTIVO",
  "scoreActual": 87,
  "ultimaLectura": { "co2Ppm": 210, "temperaturaC": 22.5, "humedadPct": 12.8, "timestamp": "..." },
  "alertasActivas": 0
}
```

---

### PUT /silos/{id}
Actualizar datos del silo.

**Response 200**: objeto Silo actualizado.
**Response 404**: silo no encontrado.

---

### DELETE /silos/{id}
Eliminar silo. Los certificados emitidos se conservan.

**Response 204**: sin cuerpo.

---

## Lecturas

### GET /silos/{id}/lecturas
Historial de lecturas paginado.

**Query params**: `?desde=datetime&hasta=datetime&page=1&limit=50`

**Response 200**:
```json
{
  "total": 1440,
  "page": 1,
  "data": [
    {
      "id": "uuid",
      "timestamp": "2026-05-10T14:30:00Z",
      "co2Ppm": 210.5,
      "temperaturaC": 22.5,
      "humedadPct": 12.8,
      "scoreCalidad": 87,
      "fuente": "SIMULADO"
    }
  ]
}
```

---

### POST /silos/{id}/lecturas
Registrar una nueva lectura (manual, IoT, o desde simulador).

**Request**:
```json
{
  "co2Ppm": 210.5,
  "temperaturaC": 22.5,
  "humedadPct": 12.8,
  "fuente": "MANUAL | SENSOR_IOT | SIMULADO",
  "timestamp": "2026-05-10T14:30:00Z"
}
```
**Response 201**:
```json
{
  "lectura": { ... },
  "scoreCalculado": 87,
  "alertaGenerada": null
}
```
Si se genera una alerta: `"alertaGenerada": { "id": "uuid", "tipo": "CRITICA", ... }`

**Response 400**: valores fuera de rango.

---

### GET /silos/{id}/lecturas/ultima
Última lectura registrada del silo.

**Response 200**: objeto Lectura.
**Response 404**: silo sin lecturas.

---

## Alertas

### GET /productores/{id}/alertas
Listar alertas del productor. Activas primero, luego por fecha descendente.

**Query params**: `?estado=ACTIVA&tipo=CRITICA&page=1&limit=20`

**Response 200**:
```json
{
  "total": 3,
  "data": [
    {
      "id": "uuid",
      "siloId": "uuid",
      "siloNombre": "Silo Norte 1",
      "tipo": "CRITICA",
      "estado": "ACTIVA",
      "mensaje": "Fermentación detectada. CO₂ 850 ppm, temperatura en ascenso.",
      "accionSugerida": "Activar sistema de aireación inmediatamente.",
      "granoEnRiesgoTn": 86.0,
      "valorEnRiesgoUsd": 30100.0,
      "fechaCreacion": "2026-05-10T12:00:00Z"
    }
  ]
}
```

---

### PUT /alertas/{id}/reconocer
Marcar alerta como RECONOCIDA.

**Response 200**: objeto Alerta actualizado.
**Response 409**: la alerta ya está en estado RESUELTA o FALSA_ALARMA.

---

### PUT /alertas/{id}/resolver
Marcar alerta como RESUELTA. Dispara cálculo del SuccessFee.

**Response 200**:
```json
{
  "alerta": { ... },
  "successFee": {
    "granoSalvadoTn": 86.0,
    "valorProtegidoUsd": 30100.0,
    "montoFeeUsd": 602.0
  }
}
```

---

### PUT /alertas/{id}/falsa-alarma
Marcar alerta como FALSA_ALARMA. No genera SuccessFee.

**Response 200**: objeto Alerta actualizado.

---

## Certificados (Pasaporte de Calidad)

### POST /silos/{id}/certificados
Emitir un Pasaporte de Calidad.

**Request**:
```json
{
  "periodoInicio": "2026-04-01T00:00:00Z",
  "periodoFin": "2026-05-10T00:00:00Z"
}
```
**Response 201**: objeto Certificado completo con `codigo` y `hashVerificacion`.
**Response 422**: el silo no tiene suficientes lecturas en el período (mínimo 7 días).

---

### GET /certificados/{id}/pdf
Descargar el certificado en PDF.

**Response 200**: `Content-Type: application/pdf`

---

### GET /verify/{codigo} `[PUBLIC]`
Verificar un certificado sin autenticación. Acceso público.

**Response 200**:
```json
{
  "valido": true,
  "codigo": "SG-2026-1847",
  "grano": "Soja",
  "toneladas": 430.0,
  "periodoInicio": "2026-04-01",
  "periodoFin": "2026-05-10",
  "diasMonitoreados": 39,
  "scoreFinal": 92,
  "estado": "VIGENTE",
  "emisor": "Juan Pérez — Establecimiento El Pampero"
}
```
**Response 404**: código inválido.
**Response 200** con `"valido": false` y `"estado": "REVOCADO"` si fue revocado.

---

## Simulador (solo Development/Staging)

### POST /admin/simular/lecturas `[Rol: ADMIN]`
Generar lecturas simuladas para un silo.

**Request**:
```json
{
  "siloId": "uuid",
  "diasSimulados": 30,
  "intervaloMinutos": 30,
  "modo": "NORMAL | DETERIORO",
  "diaInicioDeterioro": 20
}
```
**Response 200**:
```json
{
  "lecturasGeneradas": 1440,
  "alertasGeneradas": 3,
  "scoreFinal": 45
}
```

---

### POST /admin/simular/reset `[Rol: ADMIN]`
Limpiar datos simulados de un silo.

**Request**:
```json
{ "siloId": "uuid" }
```
**Response 204**: sin cuerpo.

---

## Códigos de Error Estándar

| Status | Significado |
|---|---|
| 400 | Validación fallida — body con lista de errores |
| 401 | Sin autenticación o token inválido |
| 403 | Sin permiso para este recurso |
| 404 | Recurso no encontrado |
| 409 | Conflicto de estado (ej: transición de alerta inválida) |
| 422 | Error de regla de negocio (ej: insuficientes lecturas para certificado) |
| 429 | Rate limit excedido |
| 500 | Error interno del servidor |

**Formato de error**:
```json
{
  "error": "VALIDATION_FAILED",
  "mensaje": "Los datos enviados no son válidos",
  "detalle": [
    { "campo": "co2Ppm", "mensaje": "El valor debe estar entre 0 y 5000" }
  ]
}
```
