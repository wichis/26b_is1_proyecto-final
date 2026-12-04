
# Módulo 2: Inscripciones

> Equipo 2 · Documentación de arquitectura de nivel 1

## Información del equipo

- **Equipo:** 2
- **Módulo:** Inscripciones
- **Integrantes:**
  - Pamela Concepción Abasolo Díaz
  - Héctor Jesús García Monroy
  - Kevin Alejandro Nabor Matías
  - Santiago Cuevas Sánchez

---

# Tabla de contenido

- [1. Resumen](#1-resumen)
- [2. Objetivo y alcance](#2-objetivo-y-alcance)
- [3. Actores y permisos](#3-actores-y-permisos)
- [4. Requerimientos funcionales](#4-requerimientos-funcionales)
- [5. Diagramas UML](#5-diagramas-uml)
- [6. Requerimientos no funcionales](#6-requerimientos-no-funcionales)
- [7. Diccionario de datos](#7-diccionario-de-datos)
- [8. Catálogos y reglas de negocio](#8-catálogos-y-reglas-de-negocio)
- [9. Integración con otros módulos](#9-integración-con-otros-módulos)
- [10. Glosario y abreviaturas](#10-glosario-y-abreviaturas)

---

# 1. Resumen

El **Módulo 2: Inscripciones** se encarga de gestionar los procesos de inscripción y reinscripción de alumnos dentro del Sistema de Control Escolar.

Permite consultar la oferta académica disponible, seleccionar materias y grupos, validar los requisitos necesarios para una inscripción, verificar la disponibilidad de cupos, evitar traslapes de horarios y registrar las inscripciones confirmadas.

Asimismo, permite generar comprobantes, consultar el estado de una inscripción o reinscripción y proporcionar reportes de alumnos inscritos a los usuarios autorizados.

El módulo se relaciona con Periodos escolares, Alumnos, Asignaturas, Aulas/Grupos, Calificaciones y Calendario de Exámenes.

Inscripciones administra sus registros propios y consulta información de otros módulos sin asumir responsabilidades que no le corresponden.

---

# 2. Objetivo y alcance

## 2.1. Objetivo general

Automatizar el proceso de inscripción y reinscripción de alumnos, garantizando que el registro de materias y grupos se realice de manera organizada, segura, consistente y sin duplicidades.

## 2.2. Objetivos específicos

- Permitir la consulta de la oferta académica disponible.
- Facilitar la selección preliminar de materias y grupos.
- Verificar las fechas y condiciones habilitadas para la inscripción.
- Validar los requisitos académicos de las materias seleccionadas.
- Comprobar la disponibilidad de cupos por grupo.
- Detectar conflictos de horario.
- Registrar y confirmar las inscripciones.
- Generar comprobantes de inscripción.
- Permitir consultar el estado de inscripciones y reinscripciones.
- Proporcionar reportes de alumnos inscritos a usuarios autorizados.

## 2.3. Alcance

El módulo comprende las siguientes funcionalidades:

| ID | Funcionalidad |
|---|---|
| CU01 | Consultar oferta académica |
| CU02 | Seleccionar materias |
| CU03 | Confirmar inscripción |
| CU04 | Verificar ventana y turno de inscripción |
| CU05 | Validar requisitos académicos |
| CU06 | Validar cupo disponible |
| CU07 | Validar traslape de horario |
| CU08 | Descargar comprobante |
| CU09 | Consultar estado de inscripción o reinscripción |
| CU10 | Consultar reporte de inscritos |

### Funcionalidades fuera del alcance

El módulo no es responsable de:

- Registrar alumnos o modificar sus expedientes.
- Crear o administrar asignaturas y planes de estudio.
- Crear periodos escolares.
- Configurar ventanas de inscripción.
- Asignar aulas, profesores u horarios.
- Registrar o modificar calificaciones.
- Administrar usuarios, roles o permisos.
- Programar exámenes.
- Cancelar inscripciones confirmadas, mientras no exista un requisito que defina esta operación.

## 2.4. Datos y metadatos

| Dato | Descripción | Responsable |
|---|---|---|
| ID de inscripción | Identificador interno del trámite | Inscripciones |
| Folio | Identificador único de la inscripción | Inscripciones |
| Matrícula | Identificador del alumno | Alumnos |
| Periodo escolar | Ciclo académico correspondiente | Periodos escolares |
| Tipo de inscripción | Inscripción o reinscripción | Inscripciones |
| Fecha de registro | Fecha y hora de confirmación | Inscripciones |
| Estado de inscripción | Situación del registro formal | Inscripciones |
| Grupos inscritos | Grupos asociados a una inscripción | Inscripciones |
| Cupos y horarios | Capacidad y horarios de grupos | Módulo responsable de grupos |
| Requisitos académicos | Prerrequisitos y seriación | Asignaturas |

La matrícula, el periodo y los grupos se utilizan mediante referencias lógicas a otros módulos.

---

# 3. Actores y permisos

## 3.1. Actores

| Actor | Descripción | Participación |
|---|---|---|
| Alumno | Estudiante registrado en el sistema | Consulta oferta, selecciona materias, confirma su inscripción y consulta comprobantes |
| Personal de control escolar | Personal administrativo autorizado | Consulta reportes de alumnos inscritos |
| Coordinador académico | Responsable de actividades de coordinación académica | Consulta información y reportes según sus permisos |

## 3.2. Validaciones automáticas

Durante el proceso de inscripción, el sistema realiza las siguientes verificaciones:

- Consulta de la vigencia del periodo escolar.
- Verificación de la ventana de inscripción.
- Validación del turno cuando exista una política institucional.
- Comprobación de requisitos académicos.
- Verificación de cupos disponibles.
- Identificación de traslapes de horario.
- Prevención de inscripciones duplicadas.
- Registro consistente de la inscripción y sus grupos.

Estas validaciones representan responsabilidades internas del sistema y no actores humanos adicionales.

## 3.3. Roles y permisos

El acceso a las funcionalidades debe considerar los permisos proporcionados por el módulo responsable de Usuarios.

Se distinguen los siguientes tipos de autorización:

| Permiso | Significado |
|---|---|
| R | Lectura o consulta de información |
| W | Escritura o modificación autorizada |
| X | Acceso o ejecución de funciones |

El permiso X no concede automáticamente permisos de lectura o escritura.

La siguiente matriz describe los permisos funcionales previstos.

| Caso de uso | Alumno | Control Escolar | Coordinador Académico |
|---|---|---|---|
| CU01 Consultar oferta | R | Condicional | Condicional |
| CU02 Seleccionar materias | W, propias | No | No |
| CU03 Confirmar inscripción | W, propia | No | No |
| CU04 Verificar ventana y turno | Interno | No directo | No directo |
| CU05 Validar requisitos | Interno | No directo | No directo |
| CU06 Validar cupo | Interno | No directo | No directo |
| CU07 Validar traslape | Interno | No directo | No directo |
| CU08 Descargar comprobante | R, propio | Condicional | No definido |
| CU09 Consultar estado | R, propio | Condicional | Condicional |
| CU10 Consultar reportes | No | R, autorizado | R, autorizado |

**Condicional:** operación sujeta a autorización institucional y al ámbito de acceso correspondiente.

### Reglas de autorización

1. El Alumno únicamente puede seleccionar y confirmar materias correspondientes a su matrícula.
2. El Alumno únicamente puede consultar sus propios comprobantes y registros.
3. Personal de Control Escolar y Coordinación Académica requieren permisos para consultar reportes.
4. Las validaciones CU04, CU05, CU06 y CU07 se ejecutan como parte del proceso de confirmación.
5. El sistema debe verificar la sesión y los permisos antes de ejecutar operaciones protegidas.
6. La administración de cuentas, roles y permisos pertenece al módulo correspondiente y no a Inscripciones.

---

# 4. Requerimientos funcionales

Cada requerimiento funcional se relaciona con un caso de uso del mismo número.

## RF01. Consultar oferta académica

El sistema debe permitir que el Alumno consulte las materias y grupos ofertados durante el periodo escolar correspondiente.

La consulta debe mostrar, cuando estén disponibles:

- Clave y nombre de la materia.
- Grupo.
- Profesor asignado.
- Días y horarios.
- Cupo total y disponibilidad.
- Periodo escolar correspondiente.

La información se obtiene de los módulos responsables de la oferta académica.

## RF02. Seleccionar materias

El sistema debe permitir que el Alumno agregue o elimine materias y grupos de una selección preliminar.

Debe impedir que se agregue dos veces el mismo grupo o que se seleccione una misma materia en grupos diferentes cuando las reglas académicas lo prohíban.

La selección preliminar no representa una inscripción confirmada ni garantiza la reserva definitiva de cupo.

### Estados de la selección preliminar

El modelo de clases define los siguientes estados:

| Estado | Descripción |
|---|---|
| EN_PREPARACION | La selección puede modificarse agregando o eliminando grupos |
| CONFIRMADA | La selección dio origen a una inscripción registrada correctamente mediante CU03 |

La selección permanece en preparación mientras el Alumno modifica las materias y grupos seleccionados.

Solo cambia a CONFIRMADA cuando el proceso de confirmación concluye correctamente.

Si alguna validación falla, la selección no se convierte en una inscripción confirmada.

No se contempla un estado DESCARTADA porque el requisito no define una operación independiente para descartar la selección completa.

## RF03. Confirmar inscripción

El sistema debe permitir que el Alumno confirme su selección de materias y grupos siempre que se cumplan las validaciones correspondientes.

El sistema debe:

1. Comprobar que el periodo y la ventana permitan realizar el trámite.
2. Validar el turno cuando corresponda.
3. Verificar los requisitos académicos.
4. Validar los cupos disponibles.
5. Comprobar que no existan conflictos de horario.
6. Evitar registros duplicados.
7. Registrar los datos de inscripción.
8. Asociar los grupos seleccionados.
9. Generar un folio de identificación.
10. Mostrar el resultado al Alumno.

La confirmación debe ejecutarse de forma consistente y sin registros parcialmente confirmados.

Una inscripción registrada correctamente queda en estado CONFIRMADA.

## RF04. Verificar ventana y turno de inscripción

El sistema debe verificar que la solicitud se realice durante una ventana de inscripción habilitada por Periodos escolares.

Cuando exista una política institucional de turnos, también deberá comprobar que el Alumno pueda realizar su inscripción en el momento solicitado.

La VentanaInscripcion es distinta de la VentanaCaptura utilizada para registrar calificaciones.

## RF05. Validar requisitos académicos

El sistema debe verificar que el Alumno cumpla los requisitos necesarios para inscribir las materias seleccionadas.

La validación considera:

- Prerrequisitos del plan de estudios.
- Seriación de materias.
- Resultados académicos oficiales del Alumno.

Cuando un requisito no se cumpla, el sistema debe mostrar la materia correspondiente y el motivo del incumplimiento.

## RF06. Validar cupo disponible

El sistema debe comprobar que los grupos seleccionados cuenten con disponibilidad.

La cantidad de alumnos inscritos no debe superar la capacidad establecida para cada grupo.

Durante la confirmación debe evitarse que operaciones simultáneas provoquen sobrecupos.

## RF07. Validar traslape de horario

El sistema debe verificar que los horarios de los grupos seleccionados no presenten conflictos.

Existe traslape cuando dos clases se programan el mismo día y sus intervalos coinciden parcial o totalmente.

Cuando se detecte un conflicto, el sistema debe informar qué grupos presentan el traslape.

## RF08. Descargar comprobante

El sistema debe permitir que el Alumno descargue el comprobante de una inscripción confirmada.

El comprobante debe contener:

- Folio.
- Matrícula del Alumno.
- Periodo escolar.
- Materias y grupos registrados.
- Fecha del registro.

La descarga debe estar disponible para el titular o para usuarios expresamente autorizados.

## RF09. Consultar estado de inscripción o reinscripción

El sistema debe permitir que el Alumno consulte el estado de su inscripción o reinscripción.

La consulta debe mostrar:

- Folio.
- Fecha de registro.
- Tipo de inscripción.
- Estado.
- Grupos asociados.

Cuando no exista una inscripción para el periodo consultado, el sistema debe informar que no se encontró un registro.

El modelo actual contempla CONFIRMADA como estado persistente de Inscripcion.

## RF10. Consultar reporte de inscritos

El sistema debe permitir que los usuarios autorizados consulten reportes de alumnos inscritos.

Los reportes podrán filtrarse por:

- Periodo escolar.
- Materia.
- Grupo.

El sistema debe verificar los permisos correspondientes antes de mostrar información.

## 4.1. Trazabilidad de requerimientos

| Requerimiento | Caso de uso | Evidencia |
|---|---|---|
| RF01 | CU01 | Secuencia y actividad CU01 |
| RF02 | CU02 | Secuencia y actividad CU02; clases |
| RF03 | CU03 | Secuencia y actividad CU03; clases y DER |
| RF04 | CU04 | Secuencia y actividad CU04 |
| RF05 | CU05 | Secuencia y actividad CU05 |
| RF06 | CU06 | Secuencia y actividad CU06 |
| RF07 | CU07 | Secuencia y actividad CU07 |
| RF08 | CU08 | Secuencia y actividad CU08 |
| RF09 | CU09 | Secuencia y actividad CU09 |
| RF10 | CU10 | Secuencia y actividad CU10 |

---

# 5. Diagramas UML

Los diagramas representan las funcionalidades, interacciones, procesos, componentes y estructuras de datos del Módulo de Inscripciones.

El código fuente se almacena de forma independiente en archivos `.wsd` y se acompaña de imágenes `.png`.

## 5.1. Diagrama de casos de uso

Representa los diez casos de uso y los actores que participan en las funcionalidades del módulo.

Muestra las relaciones de inclusión entre CU03 y las validaciones necesarias para confirmar una inscripción.

**Código fuente:**

[n1-m2-inscripciones-dcu.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dcu.wsd)

**Diagrama:**

![Diagrama de casos de uso de Inscripciones](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dcu.png)

---

## 5.2. Diagrama de contexto de nivel 1

Representa la interacción del Módulo de Inscripciones con los actores y módulos externos del Sistema de Control Escolar.

Incluye:

- Interfaz Web.
- API REST.
- Consulta y selección.
- Verificación de acceso.
- Validación académica, cupos y horarios.
- Confirmación de inscripción.
- Consultas, reportes y comprobantes.
- Base de datos propia.

El diagrama identifica las dependencias necesarias para consultar información académica y registrar inscripciones.

**Código fuente:**

[n1-m2-inscripciones-contexto.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-contexto.wsd)

**Diagrama:**

![Diagrama de contexto nivel 1 de Inscripciones](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-contexto.png)

---

## 5.3. Diagrama de componentes

Representa la organización interna del módulo y sus dependencias con otros componentes del sistema.

Contempla la selección preliminar, validaciones académicas, control de inscripciones, consultas de estado y generación de reportes y comprobantes.

**Código fuente:**

[n1-m2-inscripciones-dco.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dco.wsd)

**Diagrama:**

![Diagrama de componentes de Inscripciones](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dco.png)

---

## 5.4. Diagramas de actividades

Representan los flujos de trabajo, decisiones y resultados correspondientes a cada caso de uso.

### 5.4.1. CU01 — Consultar oferta académica

Representa la consulta del periodo escolar y la recuperación de materias, grupos y horarios disponibles.

**Código fuente:**

[n1-m2-inscripciones-dac-cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu01.wsd)

**Diagrama:**

![Diagrama de actividades CU01](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu01.png)

### 5.4.2. CU02 — Seleccionar materias

Representa la selección preliminar de grupos y la verificación de duplicados.

**Código fuente:**

[n1-m2-inscripciones-dac-cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu02.wsd)

**Diagrama:**

![Diagrama de actividades CU02](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu02.png)

### 5.4.3. CU03 — Confirmar inscripción

Representa las validaciones necesarias para registrar definitivamente los grupos seleccionados y generar el folio.

**Código fuente:**

[n1-m2-inscripciones-dac-cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu03.wsd)

**Diagrama:**

![Diagrama de actividades CU03](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu03.png)

### 5.4.4. CU04 — Verificar ventana y turno

Representa la validación del periodo vigente, la ventana habilitada y el turno cuando corresponda.

**Código fuente:**

[n1-m2-inscripciones-dac-cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu04.wsd)

**Diagrama:**

![Diagrama de actividades CU04](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu04.png)

### 5.4.5. CU05 — Validar requisitos académicos

Representa la consulta del historial académico y la comprobación de prerrequisitos.

**Código fuente:**

[n1-m2-inscripciones-dac-cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu05.wsd)

**Diagrama:**

![Diagrama de actividades CU05](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu05.png)

### 5.4.6. CU06 — Validar cupo disponible

Representa la consulta de la capacidad de los grupos y la verificación de disponibilidad.

**Código fuente:**

[n1-m2-inscripciones-dac-cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu06.wsd)

**Diagrama:**

![Diagrama de actividades CU06](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu06.png)

### 5.4.7. CU07 — Validar traslape de horario

Representa la comparación de días y horarios para identificar conflictos.

**Código fuente:**

[n1-m2-inscripciones-dac-cu07.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu07.wsd)

**Diagrama:**

![Diagrama de actividades CU07](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu07.png)

### 5.4.8. CU08 — Descargar comprobante

Representa la verificación de una inscripción confirmada y la generación del comprobante.

**Código fuente:**

[n1-m2-inscripciones-dac-cu08.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu08.wsd)

**Diagrama:**

![Diagrama de actividades CU08](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu08.png)

### 5.4.9. CU09 — Consultar estado

Representa la búsqueda de una inscripción y la consulta de su estado, folio y grupos registrados.

**Código fuente:**

[n1-m2-inscripciones-dac-cu09.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu09.wsd)

**Diagrama:**

![Diagrama de actividades CU09](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu09.png)

### 5.4.10. CU10 — Consultar reporte de inscritos

Representa la validación de permisos y la generación del reporte.

**Código fuente:**

[n1-m2-inscripciones-dac-cu10.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu10.wsd)

**Diagrama:**

![Diagrama de actividades CU10](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dac-cu10.png)

---

## 5.5. Diagramas de secuencia

Representan las interacciones entre actores, interfaces del sistema, componentes de control y módulos externos.

### 5.5.1. CU01 — Consultar oferta académica

Muestra la consulta del periodo escolar y la recuperación de materias, grupos y cupos.

**Código fuente:**

[n1-m2-inscripciones-dse-cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu01.wsd)

**Diagrama:**

![Diagrama de secuencia CU01](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu01.png)

### 5.5.2. CU02 — Seleccionar materias

Representa el proceso mediante el cual el Alumno agrega o elimina grupos de su selección preliminar.

**Código fuente:**

[n1-m2-inscripciones-dse-cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu02.wsd)

**Diagrama:**

![Diagrama de secuencia CU02](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu02.png)

### 5.5.3. CU03 — Confirmar inscripción

Representa las validaciones de ventana, requisitos, cupos y horarios, así como el registro y generación del folio.

**Código fuente:**

[n1-m2-inscripciones-dse-cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu03.wsd)

**Diagrama:**

![Diagrama de secuencia CU03](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu03.png)

### 5.5.4. CU04 — Verificar ventana y turno

Representa la consulta del periodo escolar, la ventana de inscripción y las condiciones de acceso.

**Código fuente:**

[n1-m2-inscripciones-dse-cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu04.wsd)

**Diagrama:**

![Diagrama de secuencia CU04](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu04.png)

### 5.5.5. CU05 — Validar requisitos académicos

Representa la consulta de resultados académicos oficiales y prerrequisitos.

**Código fuente:**

[n1-m2-inscripciones-dse-cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu05.wsd)

**Diagrama:**

![Diagrama de secuencia CU05](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu05.png)

### 5.5.6. CU06 — Validar cupo disponible

Representa la consulta y verificación de disponibilidad de los grupos seleccionados.

**Código fuente:**

[n1-m2-inscripciones-dse-cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu06.wsd)

**Diagrama:**

![Diagrama de secuencia CU06](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu06.png)

### 5.5.7. CU07 — Validar traslape de horario

Representa la comparación de los horarios de los grupos seleccionados.

**Código fuente:**

[n1-m2-inscripciones-dse-cu07.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu07.wsd)

**Diagrama:**

![Diagrama de secuencia CU07](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu07.png)

### 5.5.8. CU08 — Descargar comprobante

Representa la búsqueda de la inscripción confirmada y la generación del comprobante.

**Código fuente:**

[n1-m2-inscripciones-dse-cu08.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu08.wsd)

**Diagrama:**

![Diagrama de secuencia CU08](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu08.png)

### 5.5.9. CU09 — Consultar estado

Representa la recuperación de la información y el estado del trámite solicitado.

**Código fuente:**

[n1-m2-inscripciones-dse-cu09.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu09.wsd)

**Diagrama:**

![Diagrama de secuencia CU09](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu09.png)

### 5.5.10. CU10 — Consultar reporte de inscritos

Representa la validación de permisos y la recuperación de la información para elaborar el reporte.

**Código fuente:**

[n1-m2-inscripciones-dse-cu10.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu10.wsd)

**Diagrama:**

![Diagrama de secuencia CU10](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dse-cu10.png)

---

## 5.6. Diagramas de estados

Los diagramas de estados representan los cambios de estado de una entidad o de un proceso.

### 5.6.1. Estados del proceso de confirmación

El diagrama existente representa las etapas del proceso asociado con CU03 — Confirmar inscripción:

- Solicitada.
- En validación.
- Registrando.
- Rechazada.
- Confirmada.

La confirmación solo se completa cuando se registran correctamente los grupos y se genera el folio.

Si alguna validación falla o existe un error de registro, la operación se rechaza y no debe dejar registros parcialmente confirmados.

Estos estados representan etapas del proceso, no necesariamente estados persistentes de la entidad Inscripcion.

**Código fuente:**

[n1-m2-inscripciones-des-confirmacion.wsd](../docs/architecture/diagrams/n1-m2-inscripciones-des-confirmacion.wsd)

**Diagrama:**

![Estados del proceso de confirmación](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-des-confirmacion.png)

### 5.6.2. Estados de la selección preliminar

El modelo de clases establece los estados EN_PREPARACION y CONFIRMADA.

Durante CU02, el Alumno agrega o elimina grupos y mantiene la selección en preparación.

La selección cambia a CONFIRMADA únicamente cuando CU03 concluye correctamente.

El diagrama específico de estados de la selección preliminar queda pendiente de incorporación al repositorio.

---

## 5.7. Diagrama de clases

El diagrama de clases representa las entidades y responsabilidades internas del Módulo de Inscripciones.

### 5.7.1. Clases principales

| Clase | Responsabilidad |
|---|---|
| Inscripcion | Representa el registro formal confirmado |
| DetalleInscripcion | Representa los grupos inscritos |
| SeleccionPreliminar | Gestiona la selección temporal de grupos |
| DetalleSeleccion | Representa cada grupo seleccionado |
| ServicioInscripciones | Coordina las operaciones del módulo |
| ValidadorInscripcion | Coordina las validaciones académicas y administrativas |

### 5.7.2. Enumeraciones

El modelo utiliza:

- TipoInscripcion.
- EstadoInscripcion.
- EstadoSeleccion.

### 5.7.3. Relaciones

Una Inscripcion contiene uno o más registros DetalleInscripcion.

Una SeleccionPreliminar contiene cero o más registros DetalleSeleccion.

Una selección preliminar puede originar una inscripción confirmada.

ServicioInscripciones utiliza las responsabilidades de validación y registro del módulo.

**Código fuente:**

[n1-m2-inscripciones-dcl.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dcl.wsd)

**Diagrama:**

![Diagrama de clases de Inscripciones](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-dcl.png)

---

## 5.8. Diagrama entidad-relación

El diagrama entidad-relación representa la estructura lógica de los datos propios del módulo.

Incluye las entidades:

- INSCRIPCION.
- DETALLE_INSCRIPCION.
- SELECCION_PRELIMINAR.
- DETALLE_SELECCION.

La entidad INSCRIPCION almacena el registro formal y sus datos generales.

DETALLE_INSCRIPCION almacena los grupos asociados.

SELECCION_PRELIMINAR representa la selección temporal.

DETALLE_SELECCION contiene los grupos seleccionados antes de confirmar.

Las referencias a Alumno, PeriodoEscolar y Grupo se mantienen mediante identificadores externos.

**Código fuente:**

[n1-m2-inscripciones-der.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-der.wsd)

**Diagrama:**

![Diagrama entidad-relación de Inscripciones](../docs/architecture/diagrams/nivel-1-modulos/n1-m2-inscripciones-der.png)

---

# 6. Requerimientos no funcionales

## RNF01. Usabilidad

La interfaz debe permitir que el Alumno realice su inscripción mediante pasos claros y organizados.

## RNF02. Rendimiento

El sistema debe proporcionar tiempos de respuesta adecuados durante la consulta de oferta, validaciones y confirmación.

## RNF03. Integridad de datos

El sistema debe evitar registros duplicados, inconsistencias y sobrecupos por operaciones simultáneas.

## RNF04. Disponibilidad

El módulo debe encontrarse disponible durante las ventanas oficiales de inscripción.

## RNF05. Compatibilidad

La interfaz debe funcionar en navegadores web modernos, como Google Chrome, Mozilla Firefox y Microsoft Edge.

## RNF06. Seguridad

El sistema debe verificar la identidad y los permisos de los usuarios antes de realizar operaciones protegidas.

---

# 7. Diccionario de datos

El diccionario describe los atributos persistentes que aparecen en el diagrama entidad-relación del Módulo de Inscripciones.

Los tipos y restricciones corresponden al modelo lógico y no representan una implementación definitiva de base de datos.

**Convenciones:**

- PK: clave primaria.
- FK: clave foránea.
- UK: clave única.
- N/A: no aplica o no definido.
- Referencia externa: identificador administrado por otro módulo.

## 7.1. INSCRIPCION

**Descripción:** almacena el registro formal de una inscripción o reinscripción confirmada.

| Nombre del campo | Tipo | Longitud | Restricción | Valor por defecto | Descripción |
|---|---|---|---|---|---|
| idInscripcion | INT | N/A | PK, obligatorio | Por definir | Identificador único de inscripción |
| folio | String | Por definir | UK, obligatorio | Generado al confirmar | Folio del trámite |
| matricula | String | Por definir | Referencia externa, obligatorio | N/A | Matrícula del alumno |
| idPeriodo | INT | N/A | Referencia externa, obligatorio | N/A | Periodo escolar |
| tipoInscripcion | String | Por definir | Catálogo, obligatorio | N/A | Inscripción o reinscripción |
| fechaRegistro | DateTime | N/A | Obligatorio | Fecha de confirmación | Momento del registro |
| estado | String | Por definir | Catálogo, obligatorio | CONFIRMADA al registrar | Estado de inscripción |

**Reglas:**

- El folio debe ser único.
- La inscripción debe corresponder a un alumno y periodo válidos.
- Una inscripción confirmada debe contener al menos un detalle.
- El modelo actual define CONFIRMADA como estado persistente.
- No deben existir inscripciones parcialmente confirmadas.

## 7.2. DETALLE_INSCRIPCION

**Descripción:** almacena los grupos asociados a una inscripción.

| Nombre del campo | Tipo | Longitud | Restricción | Valor por defecto | Descripción |
|---|---|---|---|---|---|
| idDetalle | INT | N/A | PK, obligatorio | Por definir | Identificador del detalle |
| idInscripcion | INT | N/A | FK a INSCRIPCION | N/A | Inscripción relacionada |
| idGrupo | INT | N/A | Referencia externa, obligatorio | N/A | Grupo registrado |
| fechaRegistro | DateTime | N/A | Obligatorio | Fecha de registro | Momento del registro |

**Reglas:**

- Cada detalle pertenece a una sola inscripción.
- No debe repetirse el mismo grupo en una inscripción.
- Los grupos deben cumplir los requisitos académicos.
- La cantidad de inscritos no debe superar el cupo autorizado.

## 7.3. SELECCION_PRELIMINAR

**Descripción:** representa la selección temporal de materias y grupos del alumno antes de confirmar su inscripción.

| Nombre del campo | Tipo | Longitud | Restricción | Valor por defecto | Descripción |
|---|---|---|---|---|---|
| idSeleccion | INT | N/A | PK, obligatorio | Por definir | Identificador de selección |
| matricula | String | Por definir | Referencia externa, obligatorio | N/A | Matrícula del alumno |
| idPeriodo | INT | N/A | Referencia externa, obligatorio | N/A | Periodo de selección |
| estado | String | Por definir | Catálogo, obligatorio | EN_PREPARACION | Estado de selección |

**Reglas:**

- La selección preliminar no constituye una inscripción confirmada.
- No reserva cupos.
- Puede contener cero o más grupos.
- Sus estados son EN_PREPARACION y CONFIRMADA.
- Su almacenamiento persistente es una propuesta del modelo entidad-relación.

## 7.4. DETALLE_SELECCION

**Descripción:** contiene los grupos incluidos en una selección preliminar.

| Nombre del campo | Tipo | Longitud | Restricción | Valor por defecto | Descripción |
|---|---|---|---|---|---|
| idDetalleSeleccion | INT | N/A | PK, obligatorio | Por definir | Identificador del detalle |
| idSeleccion | INT | N/A | FK a SELECCION_PRELIMINAR | N/A | Selección correspondiente |
| idGrupo | INT | N/A | Referencia externa, obligatorio | N/A | Grupo seleccionado |

**Reglas:**

- Cada detalle corresponde a una selección.
- No debe repetirse el mismo grupo.
- La selección puede estar vacía mientras se prepara.

## 7.5. Relaciones entre entidades

| Entidad origen | Relación | Entidad destino |
|---|---|---|
| INSCRIPCION | 1 a 1..N | DETALLE_INSCRIPCION |
| SELECCION_PRELIMINAR | 1 a 0..N | DETALLE_SELECCION |
| SELECCION_PRELIMINAR | Relación lógica opcional | INSCRIPCION |

La relación de origen entre selección preliminar e inscripción no implica una clave foránea física adicional en el DER actual.

## 7.6. Referencias externas

| Identificador | Entidad relacionada | Módulo responsable |
|---|---|---|
| matricula | Alumno | Alumnos |
| idPeriodo | PeriodoEscolar | Periodos escolares |
| idGrupo | Grupo | Módulo responsable de grupos/oferta |

Estas referencias no implican que Inscripciones administre los datos maestros de otros módulos.

---

# 8. Catálogos y reglas de negocio

## 8.1. Catálogo TipoInscripcion

| Valor | Descripción |
|---|---|
| INSCRIPCION | Registro inicial de materias y grupos del periodo |
| REINSCRIPCION | Registro de continuidad académica en un nuevo periodo |

## 8.2. Catálogo EstadoInscripcion

| Valor | Descripción |
|---|---|
| CONFIRMADA | La inscripción se registró correctamente |

El modelo actual no contempla CANCELADA como estado persistente.

Para incorporar cancelaciones deberá definirse previamente el requisito funcional, el caso de uso y las reglas de autorización correspondientes.

## 8.3. Catálogo EstadoSeleccion

| Valor | Descripción |
|---|---|
| EN_PREPARACION | Selección temporal que permite agregar o eliminar grupos |
| CONFIRMADA | Selección que originó una inscripción registrada correctamente |

## 8.4. Reglas de negocio

| ID | Regla |
|---|---|
| RN01 | La selección preliminar no reserva cupos. |
| RN02 | La confirmación requiere un periodo activo y una ventana vigente. |
| RN03 | La validación del turno aplica solo cuando existe una política institucional. |
| RN04 | El alumno debe cumplir los requisitos académicos. |
| RN05 | Los grupos deben contar con disponibilidad. |
| RN06 | No se permiten traslapes de horarios. |
| RN07 | No deben existir grupos duplicados en una selección. |
| RN08 | La confirmación debe ejecutarse de forma atómica. |
| RN09 | Toda inscripción confirmada debe generar un folio único. |
| RN10 | Los comprobantes y reportes requieren autorización. |

---

# 9. Integración con otros módulos

El Módulo de Inscripciones depende de otros módulos para obtener la información necesaria durante la selección y confirmación de grupos.

| Módulo | Información que proporciona | Información que recibe de Inscripciones |
|---|---|---|
| Periodos escolares | Periodo activo y ventanas habilitadas | Referencia al periodo de inscripción |
| Alumnos | Matrícula, estatus y situación académica | Inscripción vigente y carga académica |
| Asignaturas | Materias, características y prerrequisitos | Materias inscritas |
| Aulas/Grupos | Grupos, horarios, profesores y cupos | Grupos ocupados y alumnos inscritos |
| Calificaciones | Resultados académicos oficiales, según integración acordada | Alumnos inscritos por grupo |
| Calendario de Exámenes | No es dependencia directa de los CU principales | Carga académica y grupos inscritos |
| Usuarios / Inicio de Sesión | Identidad, sesión y permisos | No administra datos de Inscripciones |

## 9.1. Dependencias funcionales

**Periodos escolares:** define el periodo vigente y las ventanas de inscripción. Inscripciones consulta esta información antes de permitir la confirmación.

**Alumnos:** proporciona la matrícula, el estatus académico y la información necesaria para identificar al titular del trámite.

**Asignaturas:** define materias, planes de estudio, seriación y prerrequisitos.

**Aulas/Grupos:** proporciona la oferta de grupos, horarios, capacidad y disponibilidad.

**Calificaciones:** aporta información académica oficial para validar los requisitos, conforme a la integración acordada.

**Calendario de Exámenes:** puede consumir la carga académica confirmada del alumno para identificar los grupos y evaluaciones correspondientes.

## 9.2. Consideraciones de integración

- Inscripciones no crea ni administra los periodos escolares.
- No modifica directamente la definición de asignaturas.
- No administra la asignación de aulas, profesores u horarios.
- No registra ni modifica calificaciones.
- No administra roles ni permisos.
- Debe evitar inconsistencias durante la actualización de cupos.

La propiedad de Grupo, la consulta de acreditaciones oficiales y el mecanismo de actualización de ocupación deben mantenerse coordinados entre módulos.

---

# 10. Glosario y abreviaturas

| Término | Descripción |
|---|---|
| Alumno | Usuario que realiza una inscripción o reinscripción |
| Materia | Unidad académica que puede cursarse |
| Grupo | Oferta específica de una materia con horario y capacidad |
| Inscripción | Registro formal del alumno en uno o más grupos |
| Reinscripción | Inscripción de continuidad en un periodo posterior |
| Selección preliminar | Conjunto temporal de materias y grupos seleccionados |
| Detalle de inscripción | Registro de un grupo asociado a una inscripción |
| Periodo escolar | Intervalo académico establecido por la institución |
| Ventana de inscripción | Intervalo habilitado para realizar inscripciones |
| Ventana de captura | Intervalo destinado a registrar calificaciones |
| Cupo | Capacidad máxima permitida de un grupo |
| Traslape de horario | Coincidencia parcial o total de horarios |
| Folio | Identificador único del trámite |
| RF | Requerimiento funcional |
| RNF | Requerimiento no funcional |
| CU | Caso de uso |
| UML | Lenguaje Unificado de Modelado |
| DER | Diagrama entidad-relación |
| PK | Clave primaria |
| FK | Clave foránea |
| UK | Clave única |
| API | Interfaz de programación de aplicaciones |
| BD | Base de datos |
| UI | Interfaz de usuario |
