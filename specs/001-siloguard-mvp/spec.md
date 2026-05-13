# Feature Specification: SiloGuard MVP

**Feature Branch**: `001-siloguard-mvp`  
**Created**: 2026-05-10  
**Status**: Draft  

## Descripción general

SiloGuard es un sistema de monitoreo en tiempo real del estado de almacenamiento de granos en silos y silobolsas. Los productores agropecuarios reciben alertas automáticas cuando los parámetros ambientales (temperatura, humedad relativa y CO₂) indican riesgo de deterioro, y pueden emitir certificados digitales verificables que acreditan la calidad del grano durante un período de almacenaje.

---

## User Scenarios & Testing

### User Story 1 — Registro y acceso al sistema (Priority: P1)

Un productor agropecuario crea su cuenta, inicia sesión y accede a su panel de control personal donde ve el estado de todos sus silos.

**Why this priority**: Sin acceso autenticado no existe ninguna otra funcionalidad. Es la puerta de entrada al sistema.

**Independent Test**: Se puede testear completamente creando una cuenta, iniciando sesión y verificando que el dashboard carga con el panel del productor.

**Acceptance Scenarios**:

1. **Given** que soy un productor nuevo, **When** completo el formulario de registro con mis datos y los de mi establecimiento, **Then** recibo confirmación y puedo iniciar sesión de inmediato.
2. **Given** que tengo una cuenta, **When** ingreso mis credenciales correctas, **Then** accedo a mi panel personal con la lista de mis silos.
3. **Given** que ingreso credenciales incorrectas, **When** intento iniciar sesión, **Then** recibo un mensaje de error claro y no accedo al sistema.
4. **Given** que mi sesión expiró, **When** intento realizar cualquier acción, **Then** soy redirigido al login y mi progreso no se pierde.

---

### User Story 2 — Monitoreo en tiempo real de silos (Priority: P1)

Un productor registra sus silos, ingresa lecturas de parámetros ambientales y ve el estado actualizado de cada contenedor con un score de calidad calculado automáticamente.

**Why this priority**: Es el núcleo del producto. Sin monitoreo, SiloGuard no tiene valor.

**Independent Test**: Se puede testear creando un silo, ingresando lecturas manuales y verificando que el score se calcula y muestra correctamente.

**Acceptance Scenarios**:

1. **Given** que estoy en mi panel, **When** agrego un nuevo silo con tipo, grano y capacidad, **Then** el silo aparece en mi lista con estado "activo" y score inicial.
2. **Given** que tengo un silo registrado, **When** ingreso una lectura con valores de CO₂, temperatura y humedad, **Then** el sistema calcula el score automáticamente y actualiza el estado del silo.
3. **Given** que un silo tiene múltiples lecturas registradas, **When** accedo al detalle del silo, **Then** veo el historial de lecturas con gráficos de evolución temporal.
4. **Given** que ingreso valores fuera de rango (negativos, extremos), **When** guardo la lectura, **Then** el sistema rechaza los datos con un mensaje descriptivo del error.

---

### User Story 3 — Alertas automáticas de anomalías (Priority: P1)

El sistema detecta condiciones de riesgo en el grano y notifica al productor con el tipo de anomalía, la severidad y una acción sugerida. El productor puede gestionar el ciclo de vida de cada alerta.

**Why this priority**: La detección temprana es la propuesta de valor central de SiloGuard. Sin alertas, el sistema es solo un registro de datos.

**Independent Test**: Se puede testear inyectando lecturas con valores anómalos (CO₂ alto + temperatura en ascenso + humedad elevada) y verificando que el sistema genera la alerta correcta con el tipo y severidad esperados.

**Acceptance Scenarios**:

1. **Given** que se registra una lectura con CO₂ > 800 ppm, temperatura con tendencia alcista y humedad > 13.5%, **When** el sistema evalúa los datos, **Then** genera automáticamente una alerta CRÍTICA con el grano en riesgo estimado.
2. **Given** que tengo una alerta activa, **When** la marco como "reconocida", **Then** el estado cambia a RECONOCIDA y queda registrado el timestamp.
3. **Given** que tomé acciones correctivas, **When** marco la alerta como "resuelta", **Then** el sistema calcula el grano salvado y el success fee correspondiente.
4. **Given** que una alerta fue generada por error, **When** la marco como "falsa alarma", **Then** el sistema la archiva sin calcular success fee.
5. **Given** que tengo varias alertas, **When** accedo al panel de alertas, **Then** veo las activas primero, ordenadas por severidad.

---

### User Story 4 — Pasaporte de Calidad (Priority: P2)

Un productor genera un certificado digital verificable que acredita el estado del grano almacenado durante un período. El certificado puede ser validado por terceros (compradores, bancos) mediante un código único o QR sin necesidad de tener cuenta en el sistema.

**Why this priority**: Diferenciador competitivo clave. Agrega valor económico real al grano certificado, pero depende de que el monitoreo (P1) funcione primero.

**Independent Test**: Se puede testear emitiendo un certificado para un silo con historial de lecturas y luego accediendo al endpoint público de verificación con el código generado.

**Acceptance Scenarios**:

1. **Given** que un silo tiene al menos 7 días de lecturas registradas, **When** solicito emitir un Pasaporte de Calidad, **Then** el sistema genera un certificado con código único, score promedio del período, estadísticas de parámetros y QR verificable.
2. **Given** que tengo un código de certificado, **When** accedo a la URL de verificación pública, **Then** veo los datos del certificado sin necesidad de iniciar sesión.
3. **Given** que el certificado fue emitido, **When** solicito descargarlo, **Then** obtengo un PDF con todos los datos del período certificado.
4. **Given** que un certificado fue revocado, **When** intento verificarlo públicamente, **Then** el sistema indica claramente que el certificado no es válido.

---

### User Story 5 — Simulador de datos (Priority: P2)

Un administrador o desarrollador genera lecturas realistas para demostrar el sistema sin necesidad de sensores físicos. El simulador puede inyectar escenarios normales o de deterioro.

**Why this priority**: Necesario para la demo académica y para desarrollo. Sin sensores reales, el simulador es el mecanismo de prueba del sistema completo.

**Independent Test**: Se puede testear ejecutando el simulador en modo "anomalía" y verificando que el sistema genera las alertas correspondientes automáticamente.

**Acceptance Scenarios**:

1. **Given** que estoy en el entorno de desarrollo, **When** ejecuto el simulador para un silo durante 30 días virtuales, **Then** se generan lecturas con variación natural realista y el score se mantiene en rango normal.
2. **Given** que activo el simulador con modo "deterioro", **When** el sistema procesa las lecturas, **Then** detecta la anomalía entre el día 3 y 5 y genera la alerta correspondiente.
3. **Given** que ejecuto el simulador, **When** accedo al panel del productor, **Then** veo los datos simulados exactamente igual que si fueran de sensores reales.

---

### User Story 6 — App Mobile (Priority: P2)

Un productor accede a SiloGuard desde su smartphone para ver el estado de sus silos, revisar alertas y escanear el QR de un Pasaporte de Calidad con la cámara del dispositivo.

**Why this priority**: Complementa al frontend web. El productor en el campo necesita acceso mobile, pero el núcleo del negocio puede funcionar solo con web.

**Independent Test**: Se puede testear navegando el dashboard mobile, revisando una alerta y escaneando un QR de certificado previamente generado.

**Acceptance Scenarios**:

1. **Given** que abro la app, **When** inicio sesión con mis credenciales, **Then** veo el dashboard con el estado actual de mis silos.
2. **Given** que tengo alertas activas, **When** accedo a la sección de alertas en la app, **Then** veo las alertas ordenadas por severidad con posibilidad de gestionarlas.
3. **Given** que tengo un código QR de un Pasaporte de Calidad, **When** uso el escáner de la app, **Then** la app muestra los datos del certificado validado.

---

### Edge Cases

- ¿Qué pasa si se registran múltiples lecturas simultáneas para el mismo silo (race condition)?
- ¿Qué pasa si un productor intenta emitir un certificado para un silo sin lecturas?
- ¿Qué pasa si el simulador genera un volumen masivo de lecturas y sobrecarga la evaluación de alertas?
- ¿Qué pasa si un certificado emitido corresponde a un silo que luego fue eliminado?
- ¿Qué pasa si un productor intenta resolver una alerta que ya fue marcada como falsa alarma?
- ¿Qué pasa si se ingresa una lectura con timestamp en el pasado o en el futuro?

---

## Requirements

### Functional Requirements

**Autenticación y Usuarios**
- **FR-001**: El sistema DEBE permitir el registro de productores con nombre, email, teléfono, nombre del establecimiento, localidad y provincia.
- **FR-002**: El sistema DEBE autenticar a los usuarios mediante credenciales email + contraseña, devolviendo un token de sesión válido.
- **FR-003**: El sistema DEBE soportar los roles PRODUCTOR, ADMIN y VERIFICADOR con permisos diferenciados.
- **FR-004**: El sistema DEBE invalidar sesiones expiradas y requerir re-autenticación.

**Gestión de Silos**
- **FR-005**: El sistema DEBE permitir al productor crear, editar y eliminar silos asociados a su cuenta.
- **FR-006**: Cada silo DEBE registrar tipo (fijo o silobolsa), grano almacenado, capacidad en toneladas y stock actual.
- **FR-007**: El sistema DEBE calcular y actualizar el score de calidad del silo cada vez que se registra una nueva lectura.

**Lecturas y Monitoreo**
- **FR-008**: El sistema DEBE aceptar lecturas con valores de CO₂ (ppm), temperatura (°C) y humedad relativa (%) para un silo específico.
- **FR-009**: El sistema DEBE identificar y rechazar lecturas con valores fuera de rangos físicamente posibles.
- **FR-010**: El sistema DEBE registrar el origen de cada lectura: sensor IoT, ingreso manual o simulador.
- **FR-011**: El sistema DEBE mantener el historial completo de lecturas por silo disponible para consulta.

**Alertas**
- **FR-012**: El sistema DEBE evaluar cada lectura recibida contra las reglas de detección de anomalías y generar alertas cuando corresponda.
- **FR-013**: Las alertas DEBEN clasificarse en CRÍTICA, ADVERTENCIA e INFORMATIVA según la severidad de los parámetros.
- **FR-014**: El sistema DEBE calcular el estimado de grano en riesgo y su valor económico al generar una alerta crítica.
- **FR-015**: El productor DEBE poder cambiar el estado de una alerta: ACTIVA → RECONOCIDA → RESUELTA o ACTIVA → FALSA_ALARMA.
- **FR-016**: El sistema DEBE calcular el grano salvado y el success fee correspondiente cuando una alerta crítica es marcada como resuelta.

**Pasaporte de Calidad**
- **FR-017**: El sistema DEBE permitir emitir un Pasaporte de Calidad para un silo con al menos 7 días de lecturas registradas.
- **FR-018**: Cada certificado DEBE contener un código único, score del período, estadísticas de parámetros y un hash de integridad.
- **FR-019**: El sistema DEBE exponer un endpoint público (sin autenticación) para verificar un certificado por su código único.
- **FR-020**: El sistema DEBE permitir descargar el certificado en formato PDF.

**Simulador**
- **FR-021**: El sistema DEBE proveer un simulador que genere lecturas realistas para un silo durante un período configurado.
- **FR-022**: El simulador DEBE soportar al menos dos modos: normal (grano sano) y deterioro (anomalía progresiva).
- **FR-023**: El simulador DEBE estar disponible únicamente en entornos de desarrollo y pruebas, no en producción.

**App Mobile**
- **FR-024**: La app mobile DEBE permitir al productor ver el dashboard con el estado actual de sus silos.
- **FR-025**: La app mobile DEBE mostrar y permitir gestionar las alertas activas.
- **FR-026**: La app mobile DEBE permitir escanear el QR de un Pasaporte de Calidad y mostrar sus datos.

### Key Entities

- **Productor**: representa al usuario principal del sistema; tiene establecimientos con silos registrados.
- **Silo**: contenedor de almacenaje (fijo o silobolsa) asociado a un productor; almacena un tipo de grano y tiene un score de calidad actual.
- **Lectura**: registro puntual de CO₂, temperatura y humedad en un momento dado; pertenece a un silo y tiene un origen identificado.
- **Alerta**: notificación generada automáticamente cuando una lectura supera los umbrales de riesgo; tiene un ciclo de vida gestionable por el productor.
- **Pasaporte de Calidad (Certificado)**: documento digital verificable que certifica el estado del grano durante un período; tiene un código único y un hash de integridad.
- **Success Fee**: comisión calculada automáticamente sobre el valor del grano salvado cuando el productor resuelve una alerta crítica.
- **Suscripción**: plan del productor que determina la tarifa mensual según el período del año (mantenimiento, activo, crítico).

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: Un productor nuevo puede completar el registro, agregar su primer silo y registrar su primera lectura en menos de 5 minutos.
- **SC-002**: El sistema detecta y genera una alerta ante una anomalía dentro de los 30 segundos siguientes al ingreso de la lectura anómala.
- **SC-003**: El score de calidad se actualiza y es visible en el dashboard dentro de los 5 segundos posteriores a registrar una lectura.
- **SC-004**: Un tercero puede verificar la autenticidad de un Pasaporte de Calidad sin tener cuenta en el sistema, en menos de 10 segundos.
- **SC-005**: El simulador puede generar 30 días de lecturas para un silo en menos de 10 segundos.
- **SC-006**: El 100% de los endpoints protegidos rechazan correctamente las solicitudes sin token válido.
- **SC-007**: Los certificados emitidos son verificables indefinidamente, incluso si el productor elimina el silo asociado.
- **SC-008**: La app mobile carga el dashboard en menos de 3 segundos en una conexión 4G estándar.

---

## Assumptions

- Los productores tienen acceso a internet desde sus dispositivos (computadora o smartphone).
- El MVP utiliza un simulador para reemplazar los sensores IoT físicos; los datos simulados son tratados exactamente igual que datos reales.
- La tarifa dinámica (success fee) se documenta en el sistema pero el cobro real está fuera del alcance del MVP.
- El módulo de notificaciones push mobile está fuera del alcance del MVP; las alertas se consultan manualmente en la app.
- La publicación en Google Play / App Store está fuera del alcance del MVP; la app se distribuye en servidor de pruebas.
- El sistema opera con un único idioma: español.
- Los precios de referencia de granos para el cálculo del success fee son configurados por el administrador del sistema, no obtenidos de APIs externas en el MVP.
