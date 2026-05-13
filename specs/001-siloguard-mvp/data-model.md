# Data Model: SiloGuard MVP

**Phase**: 1 — Design  
**Date**: 2026-05-10  

---

## Entidades

### Productor

Representa al usuario principal del sistema. Es el propietario de los establecimientos y silos.

| Campo | Tipo | Restricciones |
|---|---|---|
| id | UUID | PK |
| nombre | string(100) | NOT NULL |
| email | string(150) | NOT NULL, UNIQUE |
| password_hash | string(60) | NOT NULL (bcrypt) |
| telefono | string(20) | NULL |
| nombre_establecimiento | string(150) | NOT NULL |
| localidad | string(100) | NOT NULL |
| provincia | string(100) | NOT NULL |
| rol | enum | NOT NULL (PRODUCTOR / ADMIN / VERIFICADOR) |
| activo | bool | NOT NULL, DEFAULT true |
| created_at | datetime | NOT NULL, auto |
| updated_at | datetime | NOT NULL, auto |

---

### Silo

Contenedor de almacenaje (fijo o silobolsa) perteneciente a un Productor.

| Campo | Tipo | Restricciones |
|---|---|---|
| id | UUID | PK |
| productor_id | UUID | FK → Productor, NOT NULL |
| nombre | string(100) | NOT NULL (ej: "Silo Norte 1") |
| tipo | enum | NOT NULL (SILO_FIJO / SILOBOLSA) |
| grano | enum | NOT NULL (SOJA / MAIZ / TRIGO / GIRASOL / SORGO) |
| capacidad_tn | decimal(10,2) | NOT NULL |
| stock_actual_tn | decimal(10,2) | NOT NULL |
| ubicacion_lat | decimal(10,7) | NULL |
| ubicacion_lng | decimal(10,7) | NULL |
| estado | enum | NOT NULL (ACTIVO / VACIO / EN_DESPACHO) |
| score_actual | int | NOT NULL, DEFAULT 100 (0-100) |
| fecha_carga | datetime | NULL |
| created_at | datetime | NOT NULL, auto |
| updated_at | datetime | NOT NULL, auto |

**Índice**: `(productor_id)` para listar silos por productor.

---

### Lectura

Registro puntual de parámetros ambientales de un silo en un momento dado. Es la entidad de mayor volumen (series temporales).

| Campo | Tipo | Restricciones |
|---|---|---|
| id | UUID | PK |
| silo_id | UUID | FK → Silo, NOT NULL |
| timestamp | datetime | NOT NULL |
| co2_ppm | decimal(8,2) | NOT NULL (0-5000) |
| temperatura_c | decimal(5,2) | NOT NULL (-10 a 60) |
| humedad_pct | decimal(5,2) | NOT NULL (0-100) |
| score_calidad | int | NOT NULL (0-100) |
| fuente | enum | NOT NULL (SENSOR_IOT / MANUAL / SIMULADO) |
| created_at | datetime | NOT NULL, auto |

**Índice**: `(silo_id, timestamp DESC)` — clave para las queries de historial y última lectura.

**Reglas de validación de dominio**:
- `co2_ppm` DEBE estar entre 0 y 5000 ppm
- `temperatura_c` DEBE estar entre -10 y 60 °C
- `humedad_pct` DEBE estar entre 0 y 100 %
- `timestamp` no puede ser futuro (> now + 5 minutos de tolerancia)

---

### Alerta

Notificación generada automáticamente por el sistema cuando una Lectura supera los umbrales de riesgo.

| Campo | Tipo | Restricciones |
|---|---|---|
| id | UUID | PK |
| silo_id | UUID | FK → Silo, NOT NULL |
| tipo | enum | NOT NULL (CRITICA / ADVERTENCIA / INFORMATIVA) |
| estado | enum | NOT NULL (ACTIVA / RECONOCIDA / RESUELTA / FALSA_ALARMA) |
| mensaje | string(500) | NOT NULL |
| accion_sugerida | string(500) | NULL |
| co2_al_momento | decimal(8,2) | NOT NULL |
| temperatura_al_momento | decimal(5,2) | NOT NULL |
| humedad_al_momento | decimal(5,2) | NOT NULL |
| grano_en_riesgo_tn | decimal(10,2) | NULL (solo alertas CRITICAS) |
| valor_en_riesgo_usd | decimal(12,2) | NULL (solo alertas CRITICAS) |
| fecha_creacion | datetime | NOT NULL, auto |
| fecha_reconocida | datetime | NULL |
| fecha_resuelta | datetime | NULL |
| created_at | datetime | NOT NULL, auto |
| updated_at | datetime | NOT NULL, auto |

**Transiciones de estado válidas**:
```
ACTIVA → RECONOCIDA → RESUELTA
ACTIVA → FALSA_ALARMA
RECONOCIDA → RESUELTA
RECONOCIDA → FALSA_ALARMA
```
Cualquier otra transición DEBE ser rechazada con error.

---

### Certificado (Pasaporte de Calidad)

Documento digital verificable que acredita el estado del grano durante un período monitoreado.

| Campo | Tipo | Restricciones |
|---|---|---|
| id | UUID | PK |
| silo_id | UUID | FK → Silo, NOT NULL |
| codigo | string(20) | NOT NULL, UNIQUE (ej: SG-2026-1847) |
| grano | string(50) | NOT NULL (snapshot del grano al momento) |
| toneladas | decimal(10,2) | NOT NULL |
| periodo_inicio | datetime | NOT NULL |
| periodo_fin | datetime | NOT NULL |
| dias_monitoreados | int | NOT NULL |
| score_final | int | NOT NULL (0-100) |
| co2_promedio | decimal(8,2) | NOT NULL |
| co2_maximo | decimal(8,2) | NOT NULL |
| temperatura_promedio | decimal(5,2) | NOT NULL |
| temperatura_maxima | decimal(5,2) | NOT NULL |
| humedad_promedio | decimal(5,2) | NOT NULL |
| humedad_maxima | decimal(5,2) | NOT NULL |
| alertas_criticas | int | NOT NULL |
| alertas_resueltas | int | NOT NULL |
| vida_util_estimada_meses | decimal(4,1) | NULL |
| hash_verificacion | string(64) | NOT NULL (SHA-256) |
| estado | enum | NOT NULL (VIGENTE / VENCIDO / REVOCADO) |
| fecha_emision | datetime | NOT NULL, auto |
| created_at | datetime | NOT NULL, auto |

**Restricción de negocio**: solo se puede emitir un Certificado si el silo tiene al menos 7 días de lecturas en el período seleccionado.

---

### RefreshToken

Almacena los tokens de refresco para permitir logout server-side.

| Campo | Tipo | Restricciones |
|---|---|---|
| id | UUID | PK |
| productor_id | UUID | FK → Productor, NOT NULL |
| token | string(256) | NOT NULL, UNIQUE |
| expires_at | datetime | NOT NULL |
| revoked_at | datetime | NULL |
| created_at | datetime | NOT NULL, auto |

---

### SuccessFee

Comisión calculada cuando el productor resuelve una alerta crítica.

| Campo | Tipo | Restricciones |
|---|---|---|
| id | UUID | PK |
| alerta_id | UUID | FK → Alerta, NOT NULL, UNIQUE |
| productor_id | UUID | FK → Productor, NOT NULL |
| grano_salvado_tn | decimal(10,2) | NOT NULL |
| valor_protegido_usd | decimal(12,2) | NOT NULL |
| porcentaje_fee | decimal(5,4) | NOT NULL, DEFAULT 0.02 |
| monto_fee_usd | decimal(12,2) | NOT NULL |
| estado | enum | NOT NULL (PENDIENTE / ACEPTADO / DISPUTADO) |
| fecha_calculo | datetime | NOT NULL, auto |
| created_at | datetime | NOT NULL, auto |
| updated_at | datetime | NOT NULL, auto |

---

### AuditoriaLog

Registro automático de todas las operaciones de escritura. Generado por el middleware de auditoría.

| Campo | Tipo | Restricciones |
|---|---|---|
| id | bigint | PK, IDENTITY |
| entidad | string(50) | NOT NULL (nombre de la tabla afectada) |
| entidad_id | string(36) | NOT NULL (UUID del registro afectado) |
| accion | enum | NOT NULL (INSERT / UPDATE / DELETE) |
| productor_id | UUID | NULL (null si es acción del sistema) |
| datos_anteriores | nvarchar(MAX) | NULL (JSON, solo en UPDATE/DELETE) |
| datos_nuevos | nvarchar(MAX) | NULL (JSON, solo en INSERT/UPDATE) |
| ip_address | string(45) | NULL |
| timestamp | datetime | NOT NULL, auto |

---

## Reglas de Negocio del Dominio

### Score de Calidad (`ScoreCalculator`)

```
score = 100
si co2_ppm > 500      → score -= 15
si co2_ppm > 1000     → score -= 30  (acumulado: -45)
si temperatura_c > 30 → score -= 10
si temperatura_c > 35 → score -= 25  (acumulado: -35)
si humedad_pct > 14   → score -= 10
si humedad_pct > 15   → score -= 20  (acumulado: -30)
si tendencia_co2_ascendente(ultimas_24h) → score -= 10
score = max(0, score)
```

### Detección de Alerta (`AlertaDetector`)

**CRÍTICA**: CO₂ > 800 ppm AND temperatura subió > 3°C en 24h AND humedad > 13.5%

**ADVERTENCIA**: CO₂ entre 500-800 ppm OR temperatura entre 28-30°C OR humedad entre 13-14%

**INFORMATIVA**: cualquier parámetro fuera del rango ideal pero sin riesgo inmediato

**Grano en riesgo** (solo alertas CRÍTICAS): `stock_actual_tn × 0.20`

**Valor en riesgo**: `grano_en_riesgo_tn × precio_referencia_usd` (configurado por ADMIN)

### Success Fee (`SuccessFeeCalculator`)

```
Condición: alerta.tipo == CRITICA AND alerta.estado == RESUELTA
grano_salvado = alerta.grano_en_riesgo_tn
valor_protegido = grano_salvado × precio_mercado
monto_fee = valor_protegido × 0.02  (2%)
```

---

---

### Suscripcion ⚠️ OUT OF SCOPE MVP

> Esta entidad representa el modelo de negocio de SiloGuard (planes STARTER / PROFESSIONAL / ENTERPRISE con tarifa dinámica por temporada). Está documentada aquí como referencia del dominio completo, pero **NO se implementa en el MVP académico**. Su implementación requiere integración con un gateway de pagos y lógica de facturación fuera del alcance del cuatrimestre.

---

## Relaciones

```
Productor (1) ──→ (N) Silo
Silo      (1) ──→ (N) Lectura
Silo      (1) ──→ (N) Alerta
Silo      (1) ──→ (N) Certificado
Alerta    (1) ──→ (0..1) SuccessFee
Productor (1) ──→ (N) RefreshToken
```
