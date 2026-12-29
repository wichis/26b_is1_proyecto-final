# Módulo 1: Alumnos

>
> Equipo 1
>

## Índice

- [Resumen](#resumen)
- [Objetivo y Alcance](#objetivo-y-alcance)
- [Requerimientos funcionales](#requerimientos-funcionales)
- [Actores](#actores)
- [Diagrama de casos de uso](#diagrama-de-casos-de-uso)
- [Diagrama de componentes](#diagrama-de-componentes)
- [Diagrama de secuencia](#diagrama-de-secuencia)
- [Diagrama de actividades](#diagrama-de-actividades)
- [Diagrama de estados](#diagrama-de-estados)
- [Diagrama de clases](#diagrama-de-clases)
- [Datos, metadatos y reglas](#datos-metadatos-y-reglas)
- [Relación con otros módulos](#relación-con-otros-módulos)
- [Coherencia del diseño](#coherencia-del-diseño)
- [Glosario y Abreviaturas](#glosario-y-abreviaturas)
- [Requerimientos No funcionales](#requerimientos-no-funcionales)

# Resumen

El **Módulo de Alumnos** funciona como el catálogo maestro estudiantil del **Sistema Integral de Control Escolar**. Administra el expediente institucional de cada estudiante desde su alta hasta su egreso, y ofrece al Alumno un espacio de autogestión para revisar su información, consultar su Kárdex y descargar constancias en PDF.

> [!NOTE]
> El módulo separa lo que hace el **Personal de control escolar** (registrar alumnos, generar matrícula, modificar datos académicos y aplicar cambios de estatus o bajas lógicas) de lo que hace el **Alumno** por su cuenta (ver su perfil, actualizar contacto y domicilio, consultar su Kárdex y descargar constancias oficiales). El **Administrador escolar** supervisa las operaciones desde el Módulo 11: Usuarios; no opera directamente.

> [!NOTE]
> Este módulo **no administra cuentas, roles ni permisos**. Esa responsabilidad pertenece al **Módulo 11: Usuarios** (Equipo 4). Alumnos consume `Usuario` (`idUsuario`, `correo`, `estado`) y expone `id_alumno` y `matricula` como claves del Alumno.

> [!NOTE]
> `Usuario.estado` (Módulo 11) es distinto de `Alumno.estatus` (Alumnos). `Usuario.estado` identifica el estado de acceso de la cuenta; la habilitación y deshabilitación son administrativas (`Habilitada`, `Deshabilitada`); `Alumno.estatus` indica la situación académica del alumno (`ACTIVO`, `BAJA_TEMPORAL`, `BAJA_DEFINITIVA`, `EGRESADO`). Alumnos **no** cambia `Usuario.estado`; solo lo consulta.

# Objetivo y Alcance

## Objetivo general

Mantener centralizado y confiable el padrón estudiantil y los expedientes académicos de la institución, dando al Personal de control escolar las herramientas para administrar el ciclo del alumno y a los estudiantes un punto único para consultar su avance y tramitar constancias.

## Objetivos específicos

- Registrar alumnos de nuevo ingreso y asignarles una matrícula institucional única.
- Consultar y actualizar los datos académicos y el estatus escolar (`ACTIVO`, `BAJA_TEMPORAL`, `BAJA_DEFINITIVA` o `EGRESADO`).
- Permitir al Alumno ver su perfil y actualizar su teléfono, correo alterno y domicilio.
- Consolidar el historial académico (**Kárdex**) con calificaciones oficializadas para calcular promedio general, créditos acumulados y porcentaje de avance.
- Emitir y descargar constancias de estudios en PDF con folio único cuando el alumno esté activo y tenga inscripción vigente.

## Delimitación del alcance

| Dentro del alcance (Módulo Alumnos) | Fuera del alcance (Delegado a otros módulos) |
| :--- | :--- |
| Alta de alumnos de nuevo ingreso y generación de matrícula única (`UC-01`). | Login, cierre de sesión por inactividad y cambio de contraseña *(Módulo 1: Inicio de Sesión, Equipo 1)*. |
| Consulta de expedientes y edición de datos académicos por el Personal de control escolar (`UC-02`, `UC-03`). | Selección de grupos, reinscripción y horario vigente *(Módulo 2: Inscripciones, Equipo 2)*. |
| Cambio de estatus y baja lógica conservando el historial en bitácora (`UC-04`). | Definición del mapa curricular y seriación *(Módulo 4: Asignaturas, Equipo 4)*. |
| Consulta de perfil y actualización de contacto/domicilio por el Alumno (`UC-05`, `UC-06`). | Captura de asistencias y calificaciones por grupo *(Módulo 6: Registro de Calificaciones, Equipo 6)*. |
| Consulta de Kárdex y descarga de constancia en PDF (`UC-07`, `UC-08`). | Apertura de periodos escolares y ventanas de tiempo *(Módulo 10: Periodo, Equipo 2)*. |

> [!NOTE]
> Alumnos **no** administra `Usuario.estado`, `Rol`, `Permiso`, `UsuarioRol`, `RolPermiso` (Módulo 11), **no** administra `Sesion`, `Credencial`, `IntentoFallido`, `TokenRecuperacion`, `BitacoraAcceso` (Inicio de Sesión), **no** administra `VentanaInscripcion` (Módulo 10: Periodo), **no** administra `Inscripcion` (Módulo 2: Inscripciones), **no** administra `Calificacion` ni `Acta` (Módulo 6: Calificaciones). Alumnos **consume** esa información y administra únicamente `Alumno`, `BitacoraEstatus`, `ConstanciaEstudios` y `EstatusAlumno`.

## Diagramas de contexto

### Contexto de nivel 1 - Alumnos

**Código fuente:** [`n1-m1-alumnos-contexto.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-contexto.wsd)

![Contexto de nivel 1 - Alumnos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-contexto.png)

# Requerimientos funcionales

| ID | Requerimiento |
| :--- | :--- |
| **RF-01** | Registrar alumno y generar matrícula: el Personal de control escolar puede dar de alta a un alumno de nuevo ingreso con sus datos personales y académicos, validando campos obligatorios y que la CURP no esté duplicada, para asignarle una matrícula institucional única con estatus `ACTIVO`. **Alumnos solicita al Módulo 11: Usuarios la vinculación del usuario y recibe su `idUsuario`; no crea ni administra cuentas directamente.** |
| **RF-02** | Consultar alumnos: el Personal de control escolar puede buscar y ver el listado o detalle de alumnos filtrando por matrícula, nombre o carrera. |
| **RF-03** | Modificar datos académicos: el Personal de control escolar puede actualizar carrera, plan de estudios o semestre del alumno, previa validación de consistencia de los datos y del plan de estudios. |
| **RF-04** | Cambiar estatus / Dar de baja alumno: el Personal de control escolar puede cambiar el estatus del alumno (`ACTIVO`, `BAJA_TEMPORAL`, `BAJA_DEFINITIVA` o `EGRESADO`) indicando un motivo, validando si la transición está permitida y asentando el movimiento en `BitacoraEstatus` sin borrar el historial. **Para `EGRESADO`, el sistema comprueba los créditos durante UC-04 y propone el egreso; el Personal de control escolar valida y registra el egreso.** |
| **RF-05** | Consultar datos personales y académicos: el Alumno puede consultar su información institucional (matrícula, nombre, apellidos, CURP, carrera, plan de estudios, semestre y estatus) junto con sus datos de contacto. |
| **RF-06** | Editar datos de contacto y domicilio: el Alumno puede modificar únicamente su teléfono, correo electrónico alterno y domicilio, validando el formato antes de guardar y manteniendo bloqueados sus datos institucionales. |
| **RF-07** | Consultar historial académico: el Alumno puede ver su Kárdex ordenado por periodo con materias cursadas, calificaciones oficializadas, créditos acumulados, porcentaje de avance y promedio general. |
| **RF-08** | Descargar constancia de estudios: el sistema genera y permite descargar una constancia oficial en PDF con folio único, verificando estatus `ACTIVO`, periodo escolar activo e inscripción vigente. |

### Trazabilidad de requerimientos y casos de uso

| Requerimiento | Caso de uso | Actor principal | Resultado verificable |
| :--- | :--- | :--- | :--- |
| RF-01 | UC-01: Registrar alumno y generar matrícula | Personal de control escolar | Expediente con matrícula única, estatus ACTIVO y alta en bitácora. |
| RF-02 | UC-02: Consultar alumnos | Personal de control escolar | Listado o detalle sin modificación de datos. |
| RF-03 | UC-03: Modificar datos académicos | Personal de control escolar | Carrera, plan y semestre válidos actualizados. |
| RF-04 | UC-04: Cambiar estatus / Dar de baja alumno | Personal de control escolar | Transición permitida con motivo e historial preservado. |
| RF-05 | UC-05: Consultar datos personales y académicos | Alumno | Solo se muestra su expediente vinculado. |
| RF-06 | UC-06: Editar datos de contacto y domicilio | Alumno | Solo se actualizan teléfono, correo alterno y domicilio. |
| RF-07 | UC-07: Consultar historial académico | Alumno | Kárdex oficial o aviso sin historial. |
| RF-08 | UC-08: Descargar constancia de estudios | Alumno | PDF con folio único tras validar los tres requisitos. |

### Reglas de negocio y precondiciones

Las reglas aplicables a los casos de uso se detallan en la [tabla de reglas de negocio](#reglas-de-negocio), junto con los criterios de validación y los permisos de captura.

## Actores

| Actor | ¿Qué representa? | Funciones dentro del módulo |
| :--- | :--- | :--- |
| **Personal de control escolar** | Personal administrativo que valida y registra actos académicos oficiales. Rol oficial del sistema (Módulo 11: Usuarios). | **Opera** UC-01–UC-04: registrar alumnos, generar matrícula, consultar expedientes, editar datos académicos, cambiar estatus y dar de baja lógica. |
| **Administrador escolar** | Usuario responsable de las cuentas y autorizaciones. Rol oficial del sistema (Módulo 11: Usuarios). | **Supervisa** las operaciones del Personal de control escolar desde el Módulo 11: Usuarios, donde se gestionan los permisos R/W/X. La supervisión del Administrador escolar no es un paso obligatorio de cada operación; el servidor siempre verifica sesión y permisos. |
| **Alumno** | Estudiante registrado en la institución con matrícula asignada y sesión iniciada. Rol oficial del sistema (Módulo 11: Usuarios). | **Opera** UC-05–UC-08: ver su perfil, actualizar teléfono, correo alterno y domicilio, revisar su Kárdex y solicitar/descargar su constancia de estudios en PDF. |

## Diagrama de casos de uso

**Código fuente:** [`n1-m1-alumnos-dcu.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dcu.wsd)

![Casos de Uso - Módulo Alumnos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dcu.png)

## Diagrama de componentes

### UC-01: Registrar alumno y generar matrícula

**Código fuente:** [`n1-m1-alumnos-dco-cu01.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu01.wsd)

![Componentes UC-01: Registrar alumno y generar matrícula](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu01.png)

### UC-02: Consultar alumnos

**Código fuente:** [`n1-m1-alumnos-dco-cu02.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu02.wsd)

![Componentes UC-02: Consultar alumnos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu02.png)

### UC-03: Modificar datos académicos del alumno

**Código fuente:** [`n1-m1-alumnos-dco-cu03.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu03.wsd)

![Componentes UC-03: Modificar datos académicos del alumno](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu03.png)

### UC-04: Cambiar estatus / Dar de baja alumno

**Código fuente:** [`n1-m1-alumnos-dco-cu04.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu04.wsd)

![Componentes UC-04: Cambiar estatus / Dar de baja alumno](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu04.png)

### UC-05: Consultar datos personales y académicos

**Código fuente:** [`n1-m1-alumnos-dco-cu05.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu05.wsd)

![Componentes UC-05: Consultar datos personales y académicos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu05.png)

### UC-06: Editar datos de contacto y domicilio

**Código fuente:** [`n1-m1-alumnos-dco-cu06.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu06.wsd)

![Componentes UC-06: Editar datos de contacto y domicilio](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu06.png)

### UC-07: Consultar historial académico (Kárdex)

**Código fuente:** [`n1-m1-alumnos-dco-cu07.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu07.wsd)

![Componentes UC-07: Consultar historial académico (Kárdex)](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu07.png)

### UC-08: Descargar constancia de estudios (PDF)

**Código fuente:** [`n1-m1-alumnos-dco-cu08.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu08.wsd)

![Componentes UC-08: Descargar constancia de estudios (PDF)](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dco-cu08.png)

## Diagrama de secuencia

### UC-01: Registrar alumno y generar matrícula

**Código fuente:** [`n1-m1-alumnos-dse-cu01.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu01.wsd)

![Secuencia UC-01: Registrar alumno y generar matrícula](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu01.png)

### UC-02: Consultar alumnos

**Código fuente:** [`n1-m1-alumnos-dse-cu02.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu02.wsd)

![Secuencia UC-02: Consultar alumnos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu02.png)

### UC-03: Modificar datos académicos del alumno

**Código fuente:** [`n1-m1-alumnos-dse-cu03.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu03.wsd)

![Secuencia UC-03: Modificar datos académicos del alumno](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu03.png)

### UC-04: Cambiar estatus / Dar de baja alumno

**Código fuente:** [`n1-m1-alumnos-dse-cu04.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu04.wsd)

![Secuencia UC-04: Cambiar estatus / Dar de baja alumno](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu04.png)

### UC-05: Consultar datos personales y académicos

**Código fuente:** [`n1-m1-alumnos-dse-cu05.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu05.wsd)

![Secuencia UC-05: Consultar datos personales y académicos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu05.png)

### UC-06: Editar datos de contacto y domicilio

**Código fuente:** [`n1-m1-alumnos-dse-cu06.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu06.wsd)

![Secuencia UC-06: Editar datos de contacto y domicilio](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu06.png)

### UC-07: Consultar historial académico (Kárdex)

**Código fuente:** [`n1-m1-alumnos-dse-cu07.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu07.wsd)

![Secuencia UC-07: Consultar historial académico (Kárdex)](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu07.png)

### UC-08: Descargar constancia de estudios (PDF)

**Código fuente:** [`n1-m1-alumnos-dse-cu08.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu08.wsd)

![Secuencia UC-08: Descargar constancia de estudios (PDF)](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dse-cu08.png)

## Diagrama de actividades

### UC-01: Registrar alumno y generar matrícula

**Código fuente:** [`n1-m1-alumnos-dac-cu01.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu01.wsd)

![Actividad UC-01: Registrar alumno y generar matrícula](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu01.png)

### UC-02: Consultar alumnos

**Código fuente:** [`n1-m1-alumnos-dac-cu02.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu02.wsd)

![Actividad UC-02: Consultar alumnos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu02.png)

### UC-03: Modificar datos académicos del alumno

**Código fuente:** [`n1-m1-alumnos-dac-cu03.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu03.wsd)

![Actividad UC-03: Modificar datos académicos del alumno](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu03.png)

### UC-04: Cambiar estatus / Dar de baja alumno

**Código fuente:** [`n1-m1-alumnos-dac-cu04.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu04.wsd)

![Actividad UC-04: Cambiar estatus / Dar de baja alumno](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu04.png)

### UC-05: Consultar datos personales y académicos

**Código fuente:** [`n1-m1-alumnos-dac-cu05.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu05.wsd)

![Actividad UC-05: Consultar datos personales y académicos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu05.png)

### UC-06: Editar datos de contacto y domicilio

**Código fuente:** [`n1-m1-alumnos-dac-cu06.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu06.wsd)

![Actividad UC-06: Editar datos de contacto y domicilio](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu06.png)

### UC-07: Consultar historial académico (Kárdex)

**Código fuente:** [`n1-m1-alumnos-dac-cu07.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu07.wsd)

![Actividad UC-07: Consultar historial académico (Kárdex)](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu07.png)

### UC-08: Descargar constancia de estudios (PDF)

**Código fuente:** [`n1-m1-alumnos-dac-cu08.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu08.wsd)

![Actividad UC-08: Descargar constancia de estudios (PDF)](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dac-cu08.png)

## Diagrama de estados

### Estados del Alumno

**Código fuente:** [`n1-m1-alumnos-des-alumno.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-des-alumno.wsd)

![Estados del Alumno](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-des-alumno.png)

### Estados del proceso de emisión de constancia

**Código fuente:** [`n1-m1-alumnos-des-constancia.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-des-constancia.wsd)

![Estados del proceso de emisión de constancia](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-des-constancia.png)

## Diagrama de clases

**Código fuente:** [`n1-m1-alumnos-dcl.wsd`](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dcl.wsd)

![Diagrama de Clases - Módulo Alumnos](../docs/architecture/diagrams/nivel-1-modulos/n1-m1-alumnos-dcl.png)

### Relaciones y cardinalidades

Las asociaciones se interpretan según el diagrama de clases del módulo. Las dependencias de consulta (flecha discontinua) no establecen cardinalidades de almacenamiento.

| Relación | Cardinalidad indicada | Significado |
| :--- | :--- | :--- |
| `Usuario` — `Alumno` | 1 a 0..1 | Cada expediente corresponde a un usuario de M11; un usuario puede tener como máximo un expediente de alumno. |
| `Alumno` — `BitacoraEstatus` | 1 a 0..N | Los movimientos de estatus pertenecen a un alumno; el historial conserva cada registro. |
| `Alumno` — `ConstanciaEstudios` | 1 a 0..N | Un alumno puede obtener varias constancias, cada una con su folio. |
| `Usuario` — `BitacoraEstatus` | 1 a 0..N | Cada movimiento tiene un usuario responsable; un responsable puede registrar varios movimientos autorizados. |
| `PlanEstudios` — `Alumno` | 1 a 0..N | Cada alumno se vincula con un plan vigente; un plan puede corresponder a varios alumnos. |
| `Alumno` → `EstatusAlumno` | Enumeración; sin multiplicidad de asociación | El expediente utiliza uno de los cuatro estados académicos definidos. |
| `Alumno` → `Calificacion` | Dependencia de consulta | Se consultan calificaciones oficiales para integrar el Kárdex y comprobar el egreso. |
| `ConstanciaEstudios` → `PeriodoEscolar`, `Inscripcion` | Dependencias de consulta | Se comprueba el periodo activo y la inscripción vigente antes de emitir el PDF. |

## Datos, metadatos y reglas

Los datos se documentan a partir del diagrama de clases y los requerimientos del Módulo 1: Alumnos. Es un modelo de diseño, no un esquema SQL implementado. Los nombres de campos y tipos se conservan tal como aparecen en el UML; no se agregan entidades ajenas al módulo.

### Datos propios y referencias

| Entidad | Responsabilidad | Origen |
| :--- | :--- | :--- |
| `Alumno` | Expediente institucional, contacto, situación escolar y datos derivados del Kárdex. | Módulo 1: Alumnos |
| `BitacoraEstatus` | Historial de altas y cambios de estatus con motivo, fecha y responsable. | Módulo 1: Alumnos |
| `ConstanciaEstudios` | Registro de constancias emitidas con folio y ciclo escolar. | Módulo 1: Alumnos |
| `EstatusAlumno` | Enumeración del estatus académico. | Módulo 1: Alumnos |
| `Usuario` | Identidad, correo y estado administrativo; responsable de movimientos. | Módulo 11: Usuarios |
| `PlanEstudios` | Plan curricular y créditos requeridos. | Módulo 4: Asignaturas |
| `Calificacion` | Calificaciones oficializadas. | Módulo 6: Calificaciones |
| `PeriodoEscolar` | Periodo y estado de vigencia. | Módulo 10: Periodo |
| `Inscripcion` | Inscripción y situación vigente del alumno. | Módulo 2: Inscripciones |

### Diccionario de datos

**Alumno**

| Campo | Tipo indicado | Restricción documentada |
| :--- | :--- | :--- |
| `id_alumno` | INT | Clave primaria (PK); identifica el expediente. |
| `idUsuario` | INT | Referencia a Usuario (FK), única (UK); vinculación gestionada por M11. |
| `matricula` | VARCHAR | Única (UK); asignada en UC-01. |
| `nombre` | VARCHAR | Dato institucional consultable. |
| `apellidos` | VARCHAR | Dato institucional consultable. |
| `curp` | VARCHAR | Única (UK); se valida en el alta. |
| `carrera` | VARCHAR | Dato académico modificable por personal de control escolar. |
| `idPlan` | INT | Referencia al plan de estudios; debe corresponder a la carrera. |
| `semestre` | INT | Validado según el plan de estudios. |
| `estatus` | EstatusAlumno | ACTIVO, BAJA_TEMPORAL, BAJA_DEFINITIVA o EGRESADO; inicial ACTIVO. |
| `telefono` | VARCHAR | Dato de contacto editable por su titular; validar formato. |
| `correo_alterno` | VARCHAR | Dato de contacto editable por su titular; validar formato. |
| `domicilio` | VARCHAR | Dato de contacto editable por su titular. |
| `promedio_general` | DECIMAL | Atributo derivado del Kárdex, indicado con `/` en UML. |
| `creditos_acumulados` | INT | Atributo derivado de los créditos aprobados. |
| `porcentaje_avance` | DECIMAL | Atributo derivado de los créditos acumulados y requeridos. |

**BitacoraEstatus**

| Campo | Tipo indicado | Restricción documentada |
| :--- | :--- | :--- |
| `id_movimiento` | INT | PK; identifica el movimiento. |
| `id_alumno` | INT | FK al expediente correspondiente. |
| `estatus_anterior` | EstatusAlumno | Opcional (0..1); nulo exclusivamente en el alta. |
| `estatus_nuevo` | EstatusAlumno | Estado resultante del movimiento. |
| `motivo` | VARCHAR | Motivo del registro o cambio de estatus; obligatorio en UC-04. |
| `fecha_movimiento` | DATETIME | Fecha y hora del movimiento. |
| `idUsuarioResponsable` | INT | Referencia al usuario autorizado que registra el movimiento. |

**ConstanciaEstudios**

| Campo | Tipo indicado | Restricción documentada |
| :--- | :--- | :--- |
| `id_constancia` | INT | PK; identifica la constancia emitida. |
| `id_alumno` | INT | FK al alumno titular. |
| `folio` | VARCHAR | Único (UK); asignado al generar la constancia oficial. |
| `fecha_emision` | DATETIME | Fecha y hora de emisión. |
| `ciclo_vigente` | VARCHAR | Clave del ciclo activo comprobado mediante M10. |

### Metadatos y criterios de validación

| Elemento | Definición en el diseño |
| :--- | :--- |
| Identificadores | Enteros (INT) en las entidades propias; matrícula y CURP son identificadores de negocio únicos. |
| Referencias externas | `idUsuario` e `idUsuarioResponsable` identifican usuarios; `idPlan` identifica el plan. No se gestionan los catálogos propietarios. |
| Estado académico | `EstatusAlumno` se distingue de `Usuario.estado`; Alumnos no habilita ni deshabilita cuentas. |
| Historial | Los movimientos registran estatus previo, nuevo, motivo, fecha y responsable. |
| Datos calculados | Promedio, créditos y avance se derivan al consolidar el Kárdex con información oficial. |
| Emisión documental | Folio único, fecha y ciclo vigente; el estado del proceso de emisión se representa en su diagrama de estados, no como un campo adicional de la clase. |
| Integridad y privacidad | Los cambios se validan en servidor; el alumno accede exclusivamente a su expediente. |

### Reglas de negocio

| ID | Regla basada en requerimientos y diagramas | Casos de uso |
| :--- | :--- | :--- |
| RN-01 | Toda operación exige sesión activa y autorización del rol correspondiente en servidor. | UC-01 a UC-08 |
| RN-02 | El alta exige campos obligatorios válidos, CURP y matrícula únicas y vinculación a un usuario sin otro expediente. | UC-01 |
| RN-03 | El alta en ACTIVO y su asiento en BitacoraEstatus se confirman en una transacción. | UC-01 |
| RN-04 | Solo se modifica un expediente existente con carrera, plan y semestre compatibles. | UC-03 |
| RN-05 | Las transiciones admitidas son ACTIVO → BAJA_TEMPORAL, BAJA_DEFINITIVA o EGRESADO; BAJA_TEMPORAL → ACTIVO o BAJA_DEFINITIVA. Se exige motivo; el egreso requiere el 100% de créditos y validación del personal. | UC-04 |
| RN-06 | Todo cambio de estatus y su asiento de bitácora se confirman juntos. Las bajas y egresos conservan el expediente y su historial. | UC-04 |
| RN-07 | En las operaciones de autogestión, el servidor resuelve el expediente mediante el identificador de la sesión; no acepta expedientes ajenos aportados por el cliente. | UC-05 a UC-08 |
| RN-08 | El alumno modifica únicamente teléfono, correo alterno y domicilio, previa validación de formato. | UC-06 |
| RN-09 | El Kárdex se integra con calificaciones oficializadas y créditos del plan; si no hay historial oficial se muestra un aviso. | UC-07 |
| RN-10 | La constancia exige estatus ACTIVO, periodo activo e inscripción vigente; solo una emisión válida genera un folio único. Los intentos rechazados no generan constancia oficial. | UC-08 |

### Captura y permisos

| Operación / datos de entrada | Personal de control escolar | Alumno | Administrador escolar |
| :--- | :--- | :--- | :--- |
| UC-01: datos personales y académicos de alta | Registra | — | Supervisión externa en M11 |
| UC-02: matrícula, nombre o carrera como filtros | Consulta expedientes | — | Supervisión externa en M11 |
| UC-03: carrera, plan y semestre | Modifica previa validación | — | Supervisión externa en M11 |
| UC-04: nuevo estatus y motivo | Valida y registra | — | Supervisión externa en M11 |
| UC-05: expediente propio | — | Consulta | — |
| UC-06: teléfono, correo alterno y domicilio propios | — | Modifica | — |
| UC-07: Kárdex propio | — | Consulta | — |
| UC-08: solicitud de constancia propia | — | Solicita y descarga | — |

**—** indica que el caso de uso no concede operación directa al actor. La supervisión del Administrador escolar se realiza desde M11 y no es una autorización manual para cada operación. Véase también la [tabla de actores](#actores).

## Relación con otros módulos

Las dependencias representan intercambios de información del modelo, no APIs implementadas ni autorización para alterar datos de otros equipos.

| Módulo relacionado | Información intercambiada | Responsabilidad de Alumnos | Casos vinculados |
| :--- | :--- | :--- | :--- |
| M1: Inicio de Sesión | Identidad y sesión vigente. | Verificar sesión y acceso antes de operar. | UC-01 a UC-08 |
| M11: Usuarios | Identidad, estado administrativo, roles y permisos; vinculación del `idUsuario`. | Solicitar vinculación y consumir identidad y autorización, sin crear cuentas. | UC-01 a UC-08 |
| M4: Asignaturas | Plan vigente y créditos requeridos. | Validar datos académicos, comprobar avance y egreso. | UC-03, UC-04, UC-07 |
| M6: Calificaciones | Calificaciones oficializadas y créditos aprobados. | Consultar el historial e integrar el Kárdex; comprobar egreso. | UC-04, UC-07 |
| M10: Periodo | Periodo escolar activo y clave de ciclo. | Validar la vigencia al emitir constancia. | UC-08 |
| M2: Inscripciones | Estado de la inscripción vigente. | Validar si procede emitir constancia. | UC-08 |

## Coherencia del diseño

- **Requerimientos y casos de uso:** ocho RF se corresponden con ocho UC, con su actor y resultado verificable.
- **Permisos:** UC-01 a UC-04 corresponden al personal de control escolar; UC-05 a UC-08 al alumno titular. El Administrador escolar supervisa desde M11.
- **Clases y estados:** el ciclo de `Alumno` emplea los cuatro valores de `EstatusAlumno`. Las transiciones registran movimientos en `BitacoraEstatus`.
- **Constancias:** el proceso de emisión valida requisitos antes de generar el PDF y registrar `ConstanciaEstudios`; su estado de proceso no se incorpora como atributo inexistente en el diccionario.
- **Datos derivados:** el Kárdex se consolida a partir de fuentes oficiales; los indicadores no son campos de captura independiente.
- **Integración:** las referencias externas se consultan, sin duplicar sus catálogos ni modificar estados de cuentas.
- **Alcance:** los archivos documentan el diseño UML y sus restricciones; no acreditan pruebas de una implementación.

## Glosario y Abreviaturas

| Término / Abreviatura | Definición |
| :--- | :--- |
| Alumno | Estudiante registrado en la institución con matrícula asignada. |
| Baja lógica | Cambio de estatus a BAJA_TEMPORAL o BAJA_DEFINITIVA asentado en bitácora sin eliminar el expediente ni su historial. |
| BitacoraEstatus | Registro histórico de cambios de estatus del alumno con motivo y fecha. |
| Constancia de estudios | Documento oficial en PDF con folio único que acredita el estatus activo y la inscripción vigente del alumno en el periodo actual. |
| EstatusAlumno | Enumeración del estatus académico del alumno (ACTIVO, BAJA_TEMPORAL, BAJA_DEFINITIVA, EGRESADO). |
| Kárdex | Resumen del historial académico del estudiante con calificaciones oficializadas, créditos acumulados, porcentaje de avance y promedio general. |
| Matrícula | Identificador único asignado al alumno al registrarlo en el sistema. Clave pública del Alumno hacia otros módulos. |
| Personal de control escolar | Rol oficial del sistema que valida y registra actos académicos oficiales. |
| Administrador escolar | Rol oficial del sistema responsable de las cuentas y autorizaciones. Supervisa las operaciones desde el Módulo 11: Usuarios. |
| CURP | Clave Única de Registro de Población. |
| PDF | Portable Document Format. |
| PK / FK / UK | Llave Primaria / Llave Foránea / Restricción de Unicidad. |
| RN | Regla de Negocio. |
| RF | Requerimiento Funcional. |
| RNF | Requerimiento No Funcional. |
| UC | Caso de Uso. |
| UML | Unified Modeling Language. |

## Requerimientos No funcionales

| ID | Categoría | Requerimiento |
| :--- | :--- | :--- |
| RNF-01 | Control de acceso por rol | Solo el Personal de control escolar puede dar de alta alumnos, editar datos académicos o cambiar estatus; el Alumno solo consulta su propio expediente y edita sus datos de contacto. El Administrador escolar supervisa las operaciones desde el Módulo 11: Usuarios, donde se gestionan los permisos R/W/X. La supervisión del Administrador escolar no es un paso obligatorio de cada operación; el servidor siempre verifica sesión y permisos. |
| RNF-02 | Unicidad e integridad | El sistema debe impedir el registro de matrículas o CURP duplicadas en el padrón estudiantil. |
| RNF-03 | Conservación histórica / Baja lógica | Ningún expediente estudiantil se elimina físicamente; toda baja queda asentada en BitacoraEstatus. |
| RNF-04 | Tiempo de respuesta en consultas | La búsqueda de expedientes y la carga del Kárdex deben responder en menos de 3 segundos en condiciones normales de carga acordadas con el equipo; medir desde la solicitud hasta que la respuesta esté disponible. |
| RNF-05 | Generación rápida de PDF | La emisión y descarga de constancias oficiales en PDF no debe exceder los 3 segundos. |
| RNF-06 | Disponibilidad | El módulo debe garantizar una disponibilidad mínima del 99% durante periodos de inscripción y trámites escolares, medida como tiempo disponible entre el tiempo programado de servicio. |
| RNF-07 | Diseño responsivo | Las vistas deben ser operables en escritorio, tableta y teléfono, sin pérdida de funciones ni desplazamiento horizontal de la página; se permiten tablas con desplazamiento propio. |
| RNF-08 | Usabilidad y accesibilidad | Los campos institucionales deben indicarse como solo lectura, los campos editables deben tener etiquetas y los errores de validación deben señalar el campo y la corrección requerida; no depender solo del color. |
