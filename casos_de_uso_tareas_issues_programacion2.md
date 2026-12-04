# Plan de casos de uso, tareas e issues --- Proyecto Integrador 2026

**Repositorios:** `app-kmp`, `catalogo`, `turnos`, `documentacion`\
**Objetivo:** convertir el enunciado de Programación 2 y el contrato de
integración en trabajo implementable y verificable.

> El enunciado describe tres repositorios de código (KMP y dos
> backends). Se contempla `documentacion` como cuarto repositorio
> separado porque ya lo tenés creado. Los issues deben vivir
> preferentemente en el repositorio dueño de cada cambio; en
> `documentacion` se registran tareas documentales y decisiones
> transversales.

## 1. Arquitectura y límites de responsabilidad

-   **KMP:** interfaz Android, registro/login de usuario final,
    búsqueda, filtros, selección de turno, ingreso de teléfono y
    consulta/cancelación de reservas.
-   **Catálogo:** copia local de categorías, profesionales y agendas;
    sincronización snapshot/incremental; filtros locales; API propia
    para KMP y turnos.
-   **Turnos:** registro e inicio de sesión de usuarios finales, emisión
    de sus JWT, disponibilidad, holds, procesos de reserva, integración
    REST/Kafka, reservas propias por usuario y cancelaciones.
-   **Documentación:** README general, diagramas, contratos internos,
    modelos, decisiones, evidencias y guía de ejecución.

El servicio central de la cátedra no es uno de tus cuatro repositorios y
no debe implementarse. Se consume mediante REST, Redis y Kafka.

## 2. Casos de uso

### CU-01 --- Registrar usuario final

**Actor:** visitante.\
**Repositorio principal:** `app-kmp` + `turnos` (identidad de usuario).\
**Flujo:** completa login, contraseña, nombre, apellido, email y
opcionalmente imageUrl; KMP envía los datos; backend valida, almacena
contraseña con hashing y activa la cuenta.\
**Alternativas:** datos inválidos o login/email duplicados; informar
error sin crear cuenta.\
**Aceptación:** el usuario puede iniciar sesión luego del registro y la
contraseña nunca se almacena ni devuelve en texto plano.

### CU-02 --- Iniciar sesión

**Actor:** usuario registrado.\
**Repositorio principal:** `app-kmp` + `turnos`.\
**Flujo:** ingresa credenciales; backend autentica y emite JWT; KMP
conserva la sesión de forma segura y lo envía en solicitudes
protegidas.\
**Alternativas:** credenciales incorrectas, token vencido o backend no
disponible.\
**Aceptación:** APIs protegidas rechazan solicitudes anónimas y KMP
presenta errores comprensibles.

### CU-03 --- Configurar integración técnica con cátedra

**Actor:** desarrollador/alumno (operación inicial).\
**Repositorio:** `catalogo`, `turnos`, `documentacion`.\
**Flujo:** registrar una única cuenta técnica con Postman; obtener JWT e
integración; configurar ambos backends con los mismos valores mediante
variables/secretos.\
**Aceptación:** credenciales no están en Git, logs, documentación
pública ni KMP. `groupId` identifica la integración técnica, no al
usuario final.

### CU-04 --- Sincronizar catálogo completo

**Actor:** proceso de sincronización.\
**Repositorio:** `catalogo`.\
**Flujo:** si no hay copia local o se requiere reconstrucción, obtiene
`GET /api/synchronization/snapshot`; aplica categorías, profesionales y
horarios consistentemente; actualiza la versión local solo cuando las
tres colecciones se aplicaron correctamente.\
**Alternativas:** REST falla o transacción no completa; no avanzar
versión.\
**Aceptación:** snapshot inicial persistido y versión correspondiente
consistente con los datos.

### CU-05 --- Sincronizar catálogo incremental

**Actor:** consumidor Kafka.\
**Repositorio:** `catalogo`.\
**Flujo:** recibe `CatalogUpdated`; deduplica `eventId`; consulta
metadata/versiones Redis; aplica cada versión en orden leyendo IDs
afectados y entidades vigentes; avanza versión solo tras aplicar
correctamente.\
**Alternativas:** notificación duplicada, cambio ya aplicado, versión
perdida o fuera de ventana.\
**Aceptación:** duplicados no repiten efectos y la versión local nunca
avanza antes de persistir los cambios.

### CU-06 --- Reconstruir catálogo ante discontinuidad

**Actor:** proceso de sincronización.\
**Repositorio:** `catalogo`.\
**Flujo:** detecta que la versión local es menor que
`oldestAvailableVersion`, que falta continuidad o que no puede verificar
el estado; obtiene snapshot y reemplaza la copia consistentemente.\
**Aceptación:** la versión y las tres colecciones quedan alineadas; una
falla no deja una versión nueva con datos parciales.

### CU-07 --- Buscar y filtrar profesionales

**Actor:** usuario autenticado.\
**Repositorios:** `catalogo`, `app-kmp`.\
**Flujo:** KMP solicita búsqueda al servicio de catálogo; se filtra
usando exclusivamente la copia local por categoría, nombre, habilitado y
disponibilidad.\
**Aceptación:** las búsquedas no consultan al servicio central por cada
interacción; se contemplan resultados vacíos y errores.

### CU-08 --- Consultar disponibilidad

**Actor:** usuario autenticado.\
**Repositorios:** `turnos`, `catalogo`, `app-kmp`.\
**Flujo:** usuario elige profesional y fecha; turnos obtiene agenda
vigente del catálogo y ocupaciones REST; combina horarios semanales y
ocupaciones `CONFIRMED`/`HELD`; presenta slots libres.\
**Alternativas:** profesional deshabilitado, fecha inválida,
catálogo/servicio central no disponible.\
**Aceptación:** no se ofrece un slot ocupado ni fuera de agenda; si
catálogo no está disponible, no se inicia una operación que requiera
validar vigencia.

### CU-09 --- Iniciar reserva y crear hold

**Actor:** usuario autenticado.\
**Repositorio:** `turnos`.\
**Flujo:** KMP envía selección; turnos verifica disponibilidad y crea
`POST /api/appointment-holds` con `externalPatientId` estable del
usuario; persiste `holdId`, `reservationProcessId`, vencimiento y
estado.\
**Alternativas:** slot reservado/held, inválido, hold vencido o
timeout.\
**Aceptación:** proceso local queda asociado al usuario autenticado; no
se confía en un ID de usuario enviado libremente por KMP.

### CU-10 --- Confirmar inicialmente hold

**Actor:** usuario autenticado/proceso de turnos.\
**Repositorio:** `turnos`.\
**Flujo:** turnos invoca `POST /api/appointment-holds/{holdId}/confirm`
con `externalPatientId` y nombre/apellido; persiste
`WAITING_FOR_PHONE`.\
**Aceptación:** se conserva el `expiresAt`; un hold local no extiende el
TTL externo.

### CU-11 --- Solicitar y enviar teléfono

**Actor:** usuario autenticado.\
**Repositorio:** `turnos` + `app-kmp`.\
**Flujo:** consumidor recibe `AdditionalInformationRequested`; registra
`eventId` como `requestEventId`; KMP solicita teléfono; backend publica
`AdditionalInformationSubmitted` en el topic asignado, con
`reservationProcessId` como message key.\
**Alternativas:** teléfono inválido; permitir reintento mientras no
venza el proceso.\
**Aceptación:** payload cumple contrato, `schemaVersion=1`, `eventType`
correcto e idempotencia por `eventId`.

### CU-12 --- Procesar resultado de reserva

**Actor:** consumidor Kafka.\
**Repositorio:** `turnos`.\
**Flujo:** procesa `AppointmentConfirmed`,
`AdditionalInformationRejected`, `AppointmentProcessExpired`,
`AppointmentProcessInvalid` y `AppointmentCancelled`; actualiza estado
local sin retroceder estados finales.\
**Aceptación:** mensajes duplicados no repiten efectos; rechazo permite
reintento válido hasta `expiresAt`; expiración/invalidez cierra el
proceso.

### CU-13 --- Consultar reservas propias

**Actor:** usuario autenticado.\
**Repositorios:** `turnos`, `app-kmp`.\
**Flujo:** KMP solicita sus reservas; turnos consulta REST con
`externalPatientId` y además aplica asociación local por usuario
autenticado.\
**Aceptación:** un usuario no puede ver reservas de otro aunque manipule
parámetros o IDs.

### CU-14 --- Cancelar reserva propia

**Actor:** usuario autenticado.\
**Repositorios:** `turnos`, `app-kmp`.\
**Flujo:** usuario solicita cancelar; backend verifica propiedad y
estado confirmado; invoca endpoint REST de cancelación; procesa
resultado/evento y persiste estado.\
**Aceptación:** solo el dueño puede cancelar; cancelar nuevamente no
genera efectos duplicados; estados no cancelables se informan.

### CU-15 --- Recuperarse de fallos

**Actor:** sistema.\
**Repositorios:** ambos backends.\
**Flujo:** ante timeout, caída, reinicio, evento duplicado o tardío,
aplica reintentos limitados y reconciliación REST cuando corresponda.\
**Aceptación:** no hay ciclos ilimitados, duplicación funcional ni
retroceso desde estado final; procesos pendientes se recuperan después
de reiniciar.

## 3. Milestones sugeridos

  -----------------------------------------------------------------------
  Milestone               Fecha objetivo          Alcance
  ----------------------- ----------------------- -----------------------
  M1 --- Base,            08/11                   Infraestructura,
  arquitectura y                                  contratos internos,
  seguridad                                       usuarios, JWT, KMP
                                                  login.

  M2 --- Catálogo         15/11                   Snapshot, Redis, Kafka
  sincronizado                                    incremental,
                                                  recuperación, filtros
                                                  locales.

  M3 --- Reserva          22/11                   Disponibilidad, hold,
  end-to-end                                      confirmación, teléfono
                                                  y resultado Kafka.

  M4 --- Funcionalidad    24/11                   Mis reservas,
  completa                                        cancelación,
                                                  integración KMP
                                                  completa.

  M5 --- Calidad y        29/11                   Robustez, pruebas,
  entrega                                         documentación,
                                                  evidencias y ensayo.
  -----------------------------------------------------------------------

## 4. Issues para GitHub

Copiá cada bloque como issue en el repositorio indicado. Los IDs son
etiquetas de referencia para ordenar el trabajo; GitHub asignará sus
propios números.

### Repositorio `catalogo`

#### CAT-01 --- \[Infra\] Configurar persistencia y migraciones del catálogo

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M1\
**Estado (04/12/2026):** implementación verificada con H2 y PostgreSQL real
en Docker Compose; Flyway aplica la migración v2.
**Tareas** - \[x\] Definir entidades categoría, profesional, agenda
semanal y versión local. - \[x\] Configurar base de datos servidor y
migraciones propias. - \[x\] Configurar Docker Compose y variables
externas. - \[x\] Verificar que no se comparten tablas ni migraciones
con turnos.

**Aceptación:** servicio arranca en entorno limpio y persiste sus datos
en su propia base/esquema.

#### CAT-02 --- \[Integración\] Cliente REST y configuración técnica de cátedra

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M1\
**Estado (29/11/2026):** cliente y pruebas simuladas implementados; falta
configurar el JWT técnico y probar contra el servicio real.
**Tareas** - \[x\] Cargar URL y JWT técnico desde configuración
segura. - \[x\] Implementar cliente autenticado para snapshot y
ocupaciones si corresponde a este servicio. - \[x\] Definir timeout y
traducción de errores. - \[x\] Evitar registrar tokens o contraseñas en
logs.

**Aceptación:** puede invocar endpoints protegidos con Bearer token sin
secretos hardcodeados.

#### CAT-03 --- \[Sync\] Implementar snapshot completo

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M2\
**Estado (04/12/2026):** sincronización completa con inicialización
automática cuando la versión local está en cero, disparador manual protegido
y consulta de estado protegida. Reemplazo transaccional verificado con H2 y
contra PostgreSQL/Compose usando el snapshot real de la cátedra (versión 730:
8 categorías, 24 profesionales y 44 agendas).
**Tareas** - \[x\] Consumir `GET /api/synchronization/snapshot`. - \[x\]
Mapear las tres colecciones. - \[x\] Aplicar cambios
transaccionalmente/consistentemente. - \[x\] Guardar `snapshotVersion`
al final, nunca antes.

**Aceptación:** snapshot inicial y reconstrucción dejan las colecciones
y versión alineadas.

#### CAT-04 --- \[Redis\] Leer metadata, versiones y entidades

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M2\
**Estado (29/11/2026):** adaptador de lectura implementado y probado con
Redis simulado y con la instancia de la cátedra; la ACL del usuario
técnico permitió las lecturas contractuales.
**Tareas** - \[x\] Configurar conexión autenticada con los valores
entregados por la integración. - \[x\] Leer `catedra:sync:metadata` y
versiones. - \[x\] Leer `catedra:sync:changes:{version}`. - \[x\] Leer
entidades afectadas desde los Hash correspondientes. - \[x\] No acceder
a `catedra:holds:*`.

**Aceptación:** puede reconstruir los cambios de una versión respetando
namespaces y permisos.

#### CAT-05 --- \[Kafka\] Consumir CatalogUpdated e implementar incremental

**Prioridad:** P0 · **Estimación:** 5 h · **Milestone:** M2\
**Estado:** implementación local completa; pruebas unitarias y de persistencia H2 ejecutadas. No se verificó conexión al broker Kafka real.
**Tareas** - \[x\] Suscribirse al topic y grupo externos configurados. - \[x\] Validar `schemaVersion`, `eventType`, campos obligatorios y key. - \[x\] Deduplicar persistentemente por `eventId`. - \[x\] Aplicar versiones consecutivas en una transacción y actualizar la versión al final. - \[x\] Confirmar offset después de persistir; ante errores, reintentar sin límite y no confirmar.

**Aceptación:** una notificación duplicada no repite efectos y los
cambios se aplican ordenados.

#### CAT-06 --- \[Recovery\] Recuperar catálogo con snapshot ante discontinuidad

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M2\
**Estado:** recuperación integrada al consumidor CAT-05; pruebas unitarias y de persistencia H2 ejecutadas. No se verificó REST/Kafka real.
**Tareas** - \[x\] Comparar versión local, `currentVersion` y `oldestAvailableVersion`. - \[x\] Detectar huecos y cambios Redis faltantes. - \[x\] Descargar snapshot y reemplazar catálogo, versión e `eventId` en una transacción. - \[x\] Mantener el evento sin confirmar si el snapshot todavía no alcanza su versión.

**Aceptación:** ante discontinuidad no intenta aplicar un historial
incompleto.

#### CAT-07 --- \[API\] Exponer consultas y filtros locales

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M2\
**Estado:** implementado; pruebas de persistencia H2 y API autenticada ejecutadas.
**Endpoint:** `GET /api/professionals?categoryId=1&name=ana&enabled=true&availableOn=2026-11-30&page=0&size=20`.
**Tareas** - \[x\] Definir DTOs y endpoint de búsqueda local paginada. - \[x\] Filtrar por categoría, nombre (sin distinguir mayúsculas), habilitado y agenda semanal activa para la fecha indicada. - \[x\] Proteger con JWT `ROLE_USER` y validar filtros/paginación. - \[x\] Resolver búsqueda desde la copia local, sin llamada al servicio central.

`availableOn` significa que existe una franja semanal activa ese día; no representa que un horario concreto esté libre de turnos/holds. La consulta de disponibilidad real corresponde al flujo de Turnos.

**Aceptación:** filtros se resuelven sobre la copia local y son
consumibles desde KMP y turnos.

#### CAT-08 --- \[Test\] Pruebas de sincronización y búsqueda

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M5\
**Estado (04/12/2026):** **46 pruebas pasan** con H2 y mocks. PostgreSQL/Compose,
snapshot REST real e incremental por Kafka/Redis también fueron verificados;
el fallback CAT-06 ante discontinuidad no se ha forzado contra servicios reales.
**Tareas** - \[x\] Probar snapshot, reemplazo y rollback. - \[x\] Probar incremental, evento duplicado y notificación atrasada. - \[x\] Probar discontinuidad, snapshot de recuperación y snapshot insuficiente. - \[x\] Probar validación Kafka, ausencia de ACK ante fallas y filtros/resultados vacíos.

**Aceptación:** pruebas automatizadas reproducibles para los escenarios
principales.

### Repositorio `turnos`

#### TUR-00 --- \[Auth\] Registro, inicio de sesión y emisión de JWT

**Prioridad:** P0 · **Estimación:** 5 h · **Milestone:** M1\
**Responsable de identidad:** `turnos`. El JWT de usuario final será
emitido por este servicio y validado por los dos backends; es
independiente del JWT técnico de la cátedra.

**Tareas**
- [ ] Implementar `POST /api/register` con `login`, `password`,
  `firstName`, `lastName`, `email`, `imageUrl` opcional y `langKey`
  opcional con valor predeterminado `es`.
- [ ] Validar los campos según el modelo compatible con JHipster,
  activar la cuenta al registrarla y rechazar login/email duplicados.
- [ ] Guardar contraseñas mediante hashing BCrypt; nunca exponerlas en
  respuestas ni logs.
- [ ] Implementar `POST /api/authenticate` con credenciales, firmar JWT
  de usuario final con expiración y responder `id_token`.
- [ ] Persistir usuarios y roles en la base de `turnos` mediante una
  migración propia; no compartir cuentas con la cátedra.

**Aceptación:** un usuario válido puede registrarse e iniciar sesión;
la respuesta no contiene contraseña; datos inválidos y credenciales
incorrectas se rechazan; los usuarios quedan activos y las credenciales
técnicas de cátedra no participan de este flujo.

#### TUR-01 --- \[Infra\] Modelo de datos y persistencia propia

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M1\
**Tareas**
- [x] Modelar proceso, reserva, estado, IDs externos y vencimiento.
- [x] Asociar cada proceso/reserva al usuario final autenticado.
- [x] Generar y persistir un `externalPatientId` estable por usuario,
  distinto del ID interno.
- [x] Configurar persistencia PostgreSQL y migraciones independientes.
- [x] Mantener la base PostgreSQL de Turnos en Docker Compose.

**Aceptación:** no depende de tablas/repositorios de catálogo y puede
identificar al dueño de cada proceso; los identificadores y el
vencimiento externos quedan persistidos junto con los datos del turno.

#### TUR-02 --- \[Security\] JWT y autorización por propietario

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M1\
**Tareas** - \[ \] Proteger endpoints de ambos backends, dejando públicos
solo registro e inicio de sesión. - \[ \] Validar en Catálogo los JWT
emitidos por Turnos con la clave/configuración compartida por entorno.
- \[ \] Obtener la identidad y el ID del usuario desde el contexto
autenticado, nunca desde un ID libre del cliente. - \[ \] Usar esa
identidad como propietario al implementar consultas y cancelaciones de
reservas.

**Aceptación:** endpoints protegidos rechazan solicitudes anónimas,
tokens inválidos o vencidos; ambos servicios aceptan JWT válidos emitidos
por Turnos; pruebas verifican que la identidad autenticada no se puede
suplantar enviando otro ID. El aislamiento de reservas se prueba al
implementar sus operaciones en `TUR-08` y `TUR-09`.

#### TUR-03 --- \[Integration\] Cliente del servicio de catálogo

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M1\
**Estado:** cliente REST implementado y probado localmente con MockRestServiceServer.
**Tareas** - \[x\] Definir contrato explícito mediante profesional, categoría y agendas semanales. - \[x\] Consultar `GET /api/professionals/{id}` del servicio local. - \[x\] Reenviar el JWT emitido por Turnos para mantener autenticación entre servicios. - \[x\] Manejar timeout, 404, 401/403, 4xx, 5xx y respuesta inválida.

**Aceptación:** turnos obtiene datos vigentes sin leer la base de
catálogo.

#### TUR-04 --- \[Availability\] Calcular slots disponibles

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M3\
**Estado:** implementado localmente; pruebas de generación, ocupaciones, rango y profesional deshabilitado pasan.
**Endpoint:** `GET /api/availability?professionalId=15&from=2026-12-07&to=2026-12-07`.
**Tareas** - \[x\] Generar slots desde horario semanal y duración. - \[x\] Consultar `GET /api/appointment-occupancies` con el JWT técnico. - \[x\] Excluir slots `CONFIRMED` y `HELD`. - \[x\] Validar rango, profesional, existencia y habilitación.

**Aceptación:** solo se ofrecen slots habilitados y no ocupados.

#### TUR-05 --- \[Reservation\] Crear hold y confirmar inicialmente

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M3\
**Estado:** implementado localmente; pruebas REST simulada y persistencia de estados implementadas.
**Endpoint:** `POST /api/reservations` con JWT de usuario y datos `professionalId`, `date`, `startTime`, `patientFirstName`, `patientLastName`.
**Tareas** - \[x\] Crear proceso local asociado al usuario autenticado. - \[x\] Validar el slot disponible y derivar el `externalPatientId` estable del usuario, nunca desde el cliente. - \[x\] Invocar `POST /api/appointment-holds` con JWT técnico y persistir `holdId`, `reservationProcessId`, `expiresAt`. - \[x\] Invocar la confirmación inicial y persistir `WAITING_FOR_PHONE`.

**Aceptación:** proceso queda recuperable y respeta vencimiento externo.

#### TUR-06 --- \[Kafka\] Consumir solicitud de teléfono

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M3\
**Estado:** consumidor Kafka implementado localmente y probado con mocks; no probado contra el broker real.
**Tareas** - \[x\] Suscribirse al topic configurado de acciones y validar key `reservationProcessId`. - \[x\] Validar `eventType`, `requiredField`, campos obligatorios y `schemaVersion=1`. - \[x\] Deduplicar persistentemente por `eventId` y guardar `request_event_id` en el proceso. - \[x\] Confirmar offset únicamente después de persistir; un fallo no confirma y permite reintento.

**Aceptación:** solicitud queda persistida y disponible para KMP sin
duplicar efectos.

#### TUR-07 --- \[Kafka\] Publicar teléfono y procesar resultado

**Prioridad:** P0 · **Estimación:** 5 h · **Milestone:** M3\
**Estado:** publicación y procesamiento local implementados y probados con mocks.
**Endpoint:** `POST /api/reservations/{reservationProcessId}/phone`.
**Tareas** - \[x\] Validar y normalizar teléfono según el contrato antes de publicar. - \[x\] Publicar `AdditionalInformationSubmitted` con campos obligatorios y key `reservationProcessId`. - \[x\] Procesar confirmación, rechazo, expiración e invalidez en el topic de acciones. - \[x\] Deduplicar persistemente por `eventId` y converger estado/reservationId.

**Aceptación:** se completa el flujo asincrónico y el estado local
converge correctamente.

#### TUR-08 --- \[Reservations\] Consultar reservas propias

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M4\
**Estado:** consulta local protegida implementada y probada; reconciliación REST central lista como adaptador.
**Endpoint:** `GET /api/reservations?status=CONFIRMED&from=2026-12-01&to=2026-12-31&page=0&size=20`.
**Tareas** - \[x\] Consultar `GET /api/appointments` con el `externalPatientId` derivado del usuario autenticado. - \[x\] Aplicar además la asociación local por `ownerUserId` y `reservationProcessId`. - \[x\] Mapear paginación, estados y datos centrales. - \[x\] Nunca aceptar `externalPatientId` del cliente ni devolver reservas ajenas.

**Aceptación:** el usuario solo visualiza sus reservas.

#### TUR-09 --- \[Reservations\] Cancelar reserva propia

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M4\
**Estado:** implementación local y pruebas de propietario, estado y idempotencia completadas.
**Endpoint:** `POST /api/reservations/{reservationProcessId}/cancel`, body opcional con `reason` de hasta 500 caracteres.
**Tareas** - \[x\] Verificar propietario y estado local antes de llamar a la cátedra. - \[x\] Invocar el endpoint REST de cancelación con JWT técnico. - \[x\] Procesar `AppointmentCancelled` mediante el flujo Kafka existente y persistir estado/fecha de cancelación. - \[x\] Repetir una cancelación ya localmente cancelada sin volver a llamar al servicio central.

**Aceptación:** solo se cancela una reserva propia confirmada;
repetición no duplica efectos.

#### TUR-10 --- \[Recovery\] Recuperación de procesos y reintentos

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M5\
**Estado:** recuperación local implementada y probada con mocks.
**Tareas** - \[x\] Definir estados locales y bloquear retrocesos desde estados finales. - \[x\] Expirar procesos pendientes al alcanzar `expiresAt`. - \[x\] Limitar reconciliaciones REST a tres intentos por proceso. - \[x\] Ejecutar reconciliación al arrancar y periódicamente. - \[x\] Reconciliar confirmación, cancelación, teléfono pendiente e invalidez desde la respuesta central.

**Aceptación:** no hay reintentos infinitos ni retrocesos de estado.

#### TUR-11 --- \[Test\] Pruebas de reservas, autorización e idempotencia

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M5\
**Estado:** matriz de pruebas ampliada y ejecutada con H2 y mocks; **46 pruebas pasan**.
**Tareas** - \[x\] Probar hold y confirmación inicial. - \[x\] Probar confirmación, rechazo, expiración e invalidez. - \[x\] Probar evento duplicado y bloqueo de retrocesos desde estados finales. - \[x\] Probar consulta/cancelación por propietario y aislamiento de usuarios. - \[x\] Probar recuperación, límite de intentos y reconciliación de proceso pendiente.

**Aceptación:** escenarios principales automatizados y reproducibles.

### Repositorio `app-kmp`

#### KMP-01 --- \[UI\] Navegación y estructura de pantallas

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M1\
**Tareas** - \[ \] Definir navegación. - \[ \] Crear pantallas de
registro, login, búsqueda, detalle/disponibilidad y mis reservas. - \[
\] Definir estados de carga, vacío y error.

**Aceptación:** navegación Android ejecutable y coherente.

#### KMP-02 --- \[Auth\] Registro e inicio de sesión

**Prioridad:** P0 · **Estimación:** 5 h · **Milestone:** M1\
**Tareas** - \[ \] Implementar formularios y validaciones. - \[ \]
Consumir endpoints del backend. - \[ \] Guardar JWT de usuario final de
forma segura. - \[ \] Adjuntar Bearer token a APIs protegidas. - \[ \]
Manejar credenciales inválidas y sesión no válida.

**Aceptación:** registro e inicio de sesión funcionales desde Android.

#### KMP-03 --- \[Catalog\] Buscar y filtrar profesionales

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M2\
**Tareas** - \[ \] Consumir API propia de catálogo. - \[ \] Agregar
filtros por categoría, nombre, habilitado y disponibilidad. - \[ \]
Mostrar resultados vacíos y errores. - \[ \] Mostrar información
descriptiva del profesional.

**Aceptación:** búsqueda completa desde la interfaz, sin consulta
directa a cátedra.

#### KMP-04 --- \[Appointments\] Ver disponibilidad y seleccionar horario

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M3\
**Tareas** - \[ \] Elegir profesional y fecha. - \[ \] Consultar slots
al backend turnos. - \[ \] Mostrar horarios disponibles/no
disponibles. - \[ \] Permitir seleccionar un slot válido.

**Aceptación:** la interfaz no permite enviar una selección fuera de los
slots presentados.

#### KMP-05 --- \[Appointments\] Completar reserva y teléfono

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M3\
**Tareas** - \[ \] Iniciar reserva. - \[ \] Mostrar estado de espera de
información adicional. - \[ \] Solicitar teléfono. - \[ \] Enviar
teléfono y mostrar resultado final. - \[ \] Mostrar
rechazo/expiración/invalidez.

**Aceptación:** el usuario puede completar el flujo sin operaciones
manuales externas.

#### KMP-06 --- \[Appointments\] Mis reservas y cancelación

**Prioridad:** P0 · **Estimación:** 4 h · **Milestone:** M4\
**Tareas** - \[ \] Listar reservas propias. - \[ \] Mostrar fecha, hora,
profesional y estado. - \[ \] Permitir cancelar las confirmadas. - \[ \]
Actualizar vista luego del resultado.

**Aceptación:** consulta y cancelación funcionales desde Android.

#### KMP-07 --- \[Quality\] Manejo de errores y pruebas de flujo

**Prioridad:** P1 · **Estimación:** 3 h · **Milestone:** M5\
**Tareas** - \[ \] Manejar desconexión y respuestas de error. - \[ \]
Evitar dobles envíos por taps repetidos. - \[ \] Verificar expiración y
estados finales. - \[ \] Probar flujo completo en dispositivo/emulador
Android.

**Aceptación:** los errores se comunican claramente y no dejan la UI en
un estado inconsistente.

### Repositorio `documentacion`

#### DOC-01 --- \[Docs\] README general y ejecución reproducible

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M5\
**Tareas** - \[ \] Describir componentes y requisitos previos. - \[ \]
Documentar variables de entorno sin incluir secretos. - \[ \] Explicar
Docker Compose y orden de arranque. - \[ \] Explicar cómo ejecutar
Android fuera de contenedores. - \[ \] Documentar pruebas.

**Aceptación:** otra persona puede levantar el proyecto siguiendo el
README.

#### DOC-02 --- \[Docs\] Diagrama de arquitectura y límites de datos

**Prioridad:** P0 · **Estimación:** 2 h · **Milestone:** M1\
**Tareas** - \[ \] Mostrar KMP, catálogo, turnos y bases separadas. - \[
\] Mostrar REST, Redis y Kafka de cátedra. - \[ \] Mostrar autenticación
y contratos entre servicios. - \[ \] Indicar qué servicio es dueño de
cada dato.

**Aceptación:** el diagrama refleja la arquitectura implementada y la
separación exigida.

#### DOC-03 --- \[Docs\] Contratos entre catálogo y turnos

**Prioridad:** P0 · **Estimación:** 2 h · **Milestone:** M1\
**Tareas** - \[ \] Documentar endpoints, DTO, autenticación y errores. -
\[ \] Incluir ejemplos de request/response. - \[ \] Documentar timeouts
y comportamiento ante indisponibilidad.

**Aceptación:** ambos servicios pueden integrarse sin depender de clases
internas del otro.

#### DOC-04 --- \[Docs\] Modelo de datos y propiedad

**Prioridad:** P0 · **Estimación:** 2 h · **Milestone:** M5\
**Tareas** - \[ \] Documentar modelo de catálogo. - \[ \] Documentar
modelo de turnos. - \[ \] Explicar separación de bases/esquemas y
migraciones.

**Aceptación:** queda claro qué servicio crea, modifica y consulta cada
dato.

#### DOC-05 --- \[Docs\] Sincronización, idempotencia y recuperación

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M5\
**Tareas** - \[ \] Explicar snapshot e incremental. - \[ \] Explicar
deduplicación y commit de offsets. - \[ \] Explicar recuperación ante
discontinuidad. - \[ \] Explicar máquina de estados, vencimientos y
reconciliación.

**Aceptación:** documentación coincide con implementación y pruebas.

#### DOC-06 --- \[Docs\] Seguridad y evidencias de entrega

**Prioridad:** P0 · **Estimación:** 3 h · **Milestone:** M5\
**Tareas** - \[ \] Documentar JWT de usuario y JWT técnico por
separado. - \[ \] Explicar autorización por propietario y comunicación
entre servicios. - \[ \] Preparar evidencias de snapshot, incremental,
recuperación, búsqueda y reserva. - \[ \] Documentar cómo ejecutar
pruebas automatizadas.

**Aceptación:** se puede verificar el cumplimiento de los requisitos de
seguridad y evidencias mínimas.

## 5. Issues transversales de integración

Crear estos issues en el repositorio `documentacion` o como issues
vinculados en los repositorios afectados.

#### INT-01 --- \[Integration\] Levantar los cuatro componentes en entorno local

**Prioridad:** P0 · **Milestone:** M1\
- \[ \] Docker Compose levanta ambos backends y bases de datos. - \[ \]
Android se ejecuta fuera de contenedores. - \[ \] Configuración externa
y secretos documentados. - \[ \] Health checks y orden de arranque
definidos.

#### INT-02 --- \[Integration\] Verificar flujo completo de catálogo

**Prioridad:** P0 · **Milestone:** M2\
- \[ \] Snapshot inicial. - \[ \] Evento incremental. - \[ \] Duplicado
de evento. - \[ \] Discontinuidad y snapshot de recuperación. - \[ \]
Búsqueda local desde KMP.

#### INT-03 --- \[Integration\] Verificar reserva end-to-end

**Prioridad:** P0 · **Milestone:** M3\
- \[ \] Disponibilidad desde agenda y ocupaciones. - \[ \] Hold y
confirmación inicial. - \[ \] Solicitud de teléfono. - \[ \] Publicación
de teléfono. - \[ \] Confirmación/rechazo/expiración reflejados en KMP.

#### INT-04 --- \[Integration\] Verificar aislamiento y cancelación

**Prioridad:** P0 · **Milestone:** M4\
- \[ \] Crear dos usuarios de prueba. - \[ \] Comprobar que no pueden
consultar reservas ajenas. - \[ \] Comprobar que no pueden cancelar
reservas ajenas. - \[ \] Cancelar una reserva propia confirmada.

#### INT-05 --- \[Release\] Preparar entrega y defensa

**Prioridad:** P0 · **Milestone:** M5\
- \[ \] Ejecutar desde un entorno limpio. - \[ \] Verificar los cuatro
repositorios y su historial de commits. - \[ \] Cerrar o etiquetar
issues pendientes. - \[ \] Revisar README, diagramas y pruebas. - \[ \]
Ensayar explicación de arquitectura, sincronización, idempotencia,
seguridad y flujo de reserva.

## 5. Orden recomendado de ejecución

1.  M1: `CAT-01`, `TUR-00`, `TUR-01`, `TUR-02`, `KMP-01`, `KMP-02`, `DOC-02`,
    `DOC-03`, `INT-01`.
2.  M2: `CAT-02` a `CAT-07`, `KMP-03`, `INT-02`.
3.  M3: `TUR-03` a `TUR-07`, `KMP-04`, `KMP-05`, `INT-03`.
4.  M4: `TUR-08`, `TUR-09`, `KMP-06`, `INT-04`.
5.  M5: `CAT-08`, `TUR-10`, `TUR-11`, `KMP-07`, `DOC-01`, `DOC-04` a
    `DOC-06`, `INT-05`.

Las dependencias importan: no conviene comenzar la pantalla final de
reservas antes de que estén definidos y probados los contratos de turnos
y catálogo.

## 6. Etiquetas recomendadas

-   `priority:P0` --- obligatorio para cumplir la entrega.
-   `priority:P1` --- importante, pero posterior a los requisitos P0.
-   `type:feature` --- funcionalidad.
-   `type:bug` --- comportamiento incorrecto.
-   `type:docs` --- documentación.
-   `type:test` --- pruebas.
-   `type:integration` --- integración entre componentes.
-   `blocked` --- depende de una tarea externa o de la cátedra.

## 7. Definition of Done (criterio común para cerrar un issue)

Un issue se cierra solamente cuando: - \[ \] El cambio está implementado
en el repositorio correcto. - \[ \] Cumple sus criterios de
aceptación. - \[ \] Tiene pruebas acordes al comportamiento
modificado. - \[ \] No contiene secretos, tokens ni datos reales. - \[
\] La documentación afectada está actualizada. - \[ \] Hay commit/push
identificable y el issue referencia el cambio. - \[ \] La integración
con los otros componentes no quedó rota.

## 8. Riesgos y recortes permitidos

**No recortar:** seguridad, aislamiento por usuario,
snapshot/incremental/recuperación, flujo REST+Kafka, expiración,
idempotencia, pruebas backend obligatorias, Docker Compose y
documentación mínima.

**Dejar para el final o excluir si falta tiempo:** recuperación de
contraseña (opcional), rol administrador (opcional), plataforma KMP
adicional a Android (no obligatoria), mejoras visuales no funcionales y
filtros adicionales a los cuatro mínimos.

**Dependencia externa importante:** la cátedra entrega URL REST,
host/puerto Redis y bootstrap servers Kafka por otro canal. Hasta
tenerlos, desarrollar clientes contra configuración externa y pruebas
controladas; no inventar direcciones ni credenciales.
