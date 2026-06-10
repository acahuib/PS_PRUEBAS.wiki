# BABYBUDDY - DISEÑO CASOS DE PRUEBAS V1.5

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Manuel M. Champi Sanchez | Versión inicial del documento | 04/06/2026 |
| 2.0 | Manuel M. Champi Sanchez | Documento Completo | 09/06/2026 |

---

## Índice
1. [Introducción](#1-introducción)
   - 1.1. [Proposito](#11-proposito)
   - 1.2. [Alcance](#12-alcance)
   - 1.3. [Referencias](#13-referencias)
2. [Requisitos funcionales a cubrir](#2-requisitos-funcionales-a-cubrir)
3. [Metodologia de diseño](#3-metodologia-de-diseño)
   - 3.1. [Tecnicas de Caja Negra utilizadas](#31-tecnicas-de-caja-negra-utilizadas)
     - 3.1.1. [Particion de Equivalencia](#311-particion-de-equivalencia)
     - 3.1.2. [Análisis de Valores Límite](#312-Análisis-de-Valores-Límite)
     - 3.1.3. [Tabla de Decisión](#313-Tabla-de-Decisión)
     - 3.1.4. [Transición de Estados](#314-Transición-de-Estados)
4. [Casos de Prueba](#4-Casos-de-Prueba)
   - 4.1. [Estructura de Casos de Prueba](#41-Estructura-de-Casos-de-Prueba)
   - 4.2. [Desarrollo de los Casos de Prueba](#42-Desarrollo-de-los-Casos-de-Prueba)
     - 4.2.1. [Visualización del estado actual](#421-Visualización-del-estado-actual)
     - 4.2.2. [Gestion de accesos rapidos](#422-Gestion-de-accesos-rapidos)
     - 4.2.3. [Creación y autenticación de usuarios](#423-Creación-y-autenticación-de-usuarios)
     - 4.2.4. [Configuración de preferencias regionales](#424-Configuración-de-preferencias-regionales)
     - 4.2.5. [Configuración del panel principal (Dashboard)](#425-Configuración-del-panel-principal-Dashboard)
     - 4.2.6. [Listar, editar y eliminar usuarios](#426-Listar-editar-y-eliminar-usuarios)
     - 4.2.7. [Añadir perfil de bebe](#427-Añadir-perfil-de-bebe)
     - 4.2.8. [Editar perfil de bebe](#428-Editar-perfil-de-bebe)
     - 4.2.9. [Eliminar perfil de bebe](#429-Eliminar-perfil-de-bebe)
     - 4.2.10. [Listar y ver perfil de bebe](#4210-Listar-y-ver-perfil-de-bebe)
     - 4.2.11. [Registrar Sesión de Sueño Manual](#4211-Registrar-Sesión-de-Sueño-Manual)
     - 4.2.12. [Registrar Sueño con Temporizador](#4212-Registrar-Sueño-con-Temporizador)
     - 4.2.13. [Registrar Alimentación](#4213-Registrar-Alimentación)
     - 4.2.14. [Registrar Alimentación con Temporizador](#4214-Registrar-Alimentación-con-Temporizador)
     - 4.2.15. [Registrar Extracción de Leche](#4215-Registrar-Extracción-de-Leche)
     - 4.2.16. [Registrar Cambio de Pañal](#4216-Registrar-Cambio-de-Pañal)
     - 4.2.17. [Registrar Sesion de Tummy Time](#4217-Registrar-Sesion-de-Tummy-Time)
     - 4.2.18. [Registrar Peso, Altura, Perímetro Cefálico e IMC](#4218-Registrar-Peso-Altura-Perímetro-Cefálico-e-IMC)
     - 4.2.19. [Administración de medicamentos](#4219-Administración-de-medicamentos)
     - 4.2.20. [Registro de temperatura](#4220-Registro-de-temperatura)
     - 4.2.21. [Gestión de temporizadores en vivo](#4221-Gestión-de-temporizadores-en-vivo)
     - 4.2.22. [Gestión de notas diarias](#4222-Gestión-de-notas-diarias)
     - 4.2.23. [Sistema de etiquetado (Tags)](#4223-Sistema-de-etiquetado-Tags)
     - 4.2.24. [Generar gráficas de actividades y salud](#4224-Generar-gráficas-de-actividades-y-salud)
5. [Matriz de Trazabilidad](#5-Matriz-de-Trazabilidad)
  
6. [Conclusiones](#6-Conclusiones)
   

---

## 1. Introducción
### 1.1 Proposito
El propósito de este documento es definir y estructurar el diseño de casos de prueba para la plataforma Baby Buddy, con el fin de asegurar la calidad funcional del sistema mediante la aplicación de técnicas de prueba de caja negra. Se busca validar que las funcionalidades críticas operen conforme a los requerimientos establecidos desde la perspectiva del usuario final.

Entre los objetivos específicos se incluyen: establecer casos de prueba basados en los requisitos funcionales, aplicar técnicas como partición de equivalencia, análisis de valores límite, tablas de decisión y transición de estados, desarrollar una matriz de trazabilidad entre requisitos y pruebas, proporcionar una guía de referencia para la ejecución, seguimiento y mejora continua del proceso de pruebas.

### 1.2 Alcance
El alcance de este documento se limita al diseño de casos de prueba utilizando exclusivamente técnicas de caja negra aplicadas a los requerimientos funcionales identificados , son mostrados mas adelante. Se consideran únicamente cuatro tipos de pruebas: Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados. No se incluyen pruebas de caja blanca, pruebas de rendimiento ni validaciones internas del código.

### 1.3 Referencias
- Documento de Requisitos de Software (v1.0)
- Documento de Plan de Pruebas (v1.0)
- Baby Buddy Documentación Oficial
- Repositorio GitHub de Baby Buddy

## 2. Requisitos funcionales a cubrir
A continuación, se detallan los requisitos funcionales cubiertos por el conjunto de pruebas elaborado:

| Cód. | Nombre | Descripción resumida | Caso de uso asociado | Prioridad | Criterios de aceptación | Requisito(s) asociado(s) |
|-------|---------|----------------------|----------------------|-----------|-------------------------|--------------------------|
| RF001 | Dashboard | Ver resumen y accesos directos. | Consultar estado actual | Alta | Actualización en tiempo real, mostrar última actividad. | RF-004.1, RF-004.2, RF-004.3, RF-004.4, RF-004.6, RF-004.9, RF-004.10, RF-004.11 |
| RF002 | Gestión de Cuentas | Registro, login, preferencias y API Keys. | Administrar perfil de usuario | Alta | Validación de credenciales, configuración de dashboard y zona horaria. | RF-001.1, RF-004.1 |
| RF003 | Gestión de Bebés | Crear y modificar perfiles de bebés. | Administrar bebés | Alta | Validación de nombre y fecha de nacimiento. | RF-003.1, RF-003.2 |
| RF004 | Registros Core | Registrar sueño, comida, pañales y salud. | Registrar actividad diaria | Alta, Media, Baja | Validación de fechas/horas, manejo dinámico según tipo de registro. | RF-001.1, RF-005.1 |
| RF005 | Reportes | Visualizar gráficas de tendencias y patrones. | Visualizar estadísticas | Media | Gráficas y cálculo de percentiles (OMS). | RF-004.1, RF-004.3, RF-004.5, RF-004.6, RF-004.7, RF-004.8, RF-004.9, RF-004.10 |
| RF006 | Config. Sistema | Configuración global de cálculos. | Administrar sistema | Media | Reglas para comidas y siestas. | RF-004.1, RF-004.3 |

## 3. Metodologia de diseño
### 3.1 Tecnicas de Caja negra utlizadas
Para garantizar una cobertura eficaz de las funcionalidades críticas de Beaby Buddy, se emplean las siguientes técnicas:

#### 3.1.1 Particion de Equivalencia
Justificación: Se utiliza la técnica de Partición de Equivalencia para validar las funcionalidades que involucran entradas estructuradas, como el registro de actividades, la creación de perfiles de bebés o el ingreso de cantidades de alimento. Esta técnica permite dividir los datos de entrada en clases válidas e inválidas, reduciendo así la cantidad de casos necesarios para lograr una cobertura significativa. Por ejemplo, al probar la creación de un perfil de bebé, se considera como clase válida el ingreso de todos los campos correctamente, y como clase inválida, una fecha de nacimiento en el futuro.

#### 3.1.2 Análisis de Valores Límite
Justificación: El sistema Baby Buddy contiene múltiples campos con restricciones específicas en longitud, formato y lógica numérica (como peso del infante, estatura, volumen de alimentación, duración de temporizadores, etc.). Por ello, se aplica la técnica de Análisis de Valores Límite para validar que dichos campos cumplan con sus restricciones justo en los extremos permitidos. Por ejemplo, se evalúa que una cantidad de alimento ingresada de -1 ml sea rechazada si el límite mínimo permitido es de 0 ml. Esta técnica garantiza que el sistema reaccione correctamente frente a entradas críticas y evita vulnerabilidades comunes relacionadas con límites de validación.

#### 3.1.3 Tabla de Decisión
Justificación: Baby Buddy permite configuraciones avanzadas como el registro de pañales con múltiples combinaciones de tipos o la selección de fuentes de alimentación, lo cual depende de múltiples condiciones que interactúan. La técnica de Tabla de Decisión se aplica para modelar y verificar esas combinaciones de reglas. Por ejemplo, se valida que al seleccionar que un cambio de pañal sea de tipo "Ambos" (húmedo y sólido), se activen correctamente las opciones de color, consistencia y humedad, y se reflejen en el historial. Esta técnica ayuda a representar y evaluar de manera sistemática decisiones complejas dentro del sistema, asegurando que cada combinación de opciones produzca el resultado esperado.

#### 3.1.4 Transición de Estados
Justificación: En Baby Buddy, varias entidades (como los temporizadores de actividades o registros de sueño) tienen estados definidos como “activo”, “pausado” o “detenido”. La técnica de Transición de Estados se implementa para garantizar que los cambios de estado ocurran correctamente ante acciones del usuario. Por ejemplo, al pausar un temporizador activo, este debe detener el conteo en tiempo real y conservar el tiempo acumulado. También se valida que, si se descarta el temporizador, este regrese a su estado inicial sin generar un registro en el historial. Esta técnica es clave para verificar la coherencia en el flujo de trabajo y la integridad del ciclo de vida de los elementos.

## 4. Casos de Prueba
### 4.1 Estructura de Casos de Prueba
Cada caso de prueba será descrito siguiendo una estructura estandarizada que facilite su comprensión, ejecución y trazabilidad dentro del proceso de pruebas de software. La estructura adoptada es la siguiente:

| Campo | Descripción |
|---------|---------|
| **ID** | Código identificador único del caso de prueba (ejemplo: CP-001). |
| **Funcionalidad** | Breve título que indique el propósito de la prueba. |
| **Descripción** | Explicación clara y concisa del objetivo del caso de prueba. |
| **Requisito Asociado** | Código o referencia del requerimiento funcional o no funcional relacionado con la prueba. |
| **Precondiciones** | Condiciones que deben cumplirse antes de ejecutar la prueba, tales como estado del sistema, usuario autenticado o datos previamente registrados. |
| **Datos de Entrada** | Información, valores o parámetros necesarios para ejecutar el caso de prueba. |
| **Pasos de Ejecución** | Secuencia detallada de acciones que debe seguir el evaluador para realizar la prueba. |
| **Resultado Esperado** | Comportamiento o salida que el sistema debe presentar si la prueba se ejecuta correctamente. |
| **Técnica de Prueba** | Técnica de caja negra utilizada para diseñar el caso de prueba (Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión, Transición de Estados, etc.). |
| **Prioridad** | Nivel de importancia del caso de prueba (Alta, Media o Baja), determinado según el impacto y la probabilidad de ocurrencia de fallos. |

### 4.2 Desarrollo de los Casos de Prueba
En esta sección se documentarán los casos de prueba específicos organizados por módulo, empleando la estructura definida. Cada conjunto de pruebas utilizará la técnica de caja negra más apropiada según la naturaleza del módulo y sus funcionalidades:

#### 4.2.1. Visualización del estado actual

| Campo | Valor |
|---------|---------|
| **ID** | CPF-001 |
| **Funcionalidad** | Visualización del estado actual del bebé en el dashboard |
| **Descripción** | Verifica que el dashboard muestre correctamente el resumen de actividades recientes y el estado de las actividades en curso. |
| **Requisito Asociado** | RF-001.1 |
| **Precondiciones** | El usuario debe estar autenticado, debe existir un bebé seleccionado y el sistema debe tener acceso a los registros de actividades. |
| **Datos de Entrada** | Registros de sueño, alimentación, cambio de pañal y estado de temporizadores activos o inactivos. |
| **Pasos de Ejecución** | 1. Ingresar al sistema.<br>2. Autenticarse con un usuario válido.<br>3. Seleccionar un bebé.<br>4. Acceder al dashboard.<br>5. Revisar el resumen de actividades y temporizadores.<br>6. Recargar la página para validar la actualización. |
| **Resultado Esperado** | El dashboard muestra correctamente el resumen de actividades recientes, el estado de los temporizadores y la información actualizada del bebé seleccionado sin errores ni inconsistencias. |
| **Técnicas de Prueba** | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión y Transición de Estados. |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase valida | Clase no valida |
|-------|--------|--------------|-----------------|
| FN1.1-PE-001 | Registro de sueño | Existe al menos un registro de sueño para el bebe seleccionado. | No existe registro de sueño o pertenece a otro bebe. |
| FN1.1-PE-002 | Registro de alimentación | Existe al menos un registro de alimentación para el bebe seleccionado. | No existe registro de alimentación o pertenece a otro bebe. |
| FN1.1-PE-003 | Registro de panal | Existe al menos un registro de cambio de pañal para el bebe seleccionado. | No existe registro de panal o pertenece a otro bebe. |
| FN1.1-PE-004 | Temporizador | Existe una actividad en curso con temporizador activo. | No existe temporizador activo. |

**Analisis de valores limite**

| Cod. | Campo | Limite valido | Limite no valido | Observacion |
|-------|--------|---------------|------------------|-------------|
| FN1.1-VL-001 | Tiempo desde última actividad | 0 minutos transcurridos | Tiempo negativo | El sistema no debe mostrar tiempos negativos. |
| FN1.1-VL-002 | Cantidad de registros para resumen | 1 registro disponible | 0 registros disponibles | Con 1 registro debe mostrarse la última actividad; con 0 debe mostrarse estado vacío. |
| FN1.1-VL-003 | Actualización al recargar | Recarga inmediata con datos actualizados | Recarga sin datos disponibles | El dashboard debe reflejar el estado actual tras recargar. |

**Tabla de decisión**

| Cod. | Sueño | Alimentacion | Panal | Temporizador activo | Accion del sistema |
|-------|-------|--------------|-------|---------------------|--------------------|
| FN1.1-TD-001 | Si | Si | Si | No | Muestra las tres últimas actividades y no muestra actividad en curso. |
| FN1.1-TD-002 | Si | Si | Si | Si | Muestra las tres últimas actividades e indica actividad en curso. |
| FN1.1-TD-003 | Si | No | Si | No | Muestra sueño y panal; alimentación queda como vacía/no registrada. |
| FN1.1-TD-004 | No | No | No | No | Muestra estado vacío o mensaje de sin registros. |
| FN1.1-TD-005 | No | No | No | Si | Muestra actividad en curso aunque no existan registros finalizados. |

**Transición de estados**

| Cod. | Estado inicial | Evento | Estado final | Resultado esperado |
|-------|----------------|---------|--------------|-------------------|
| FN1.1-TS-001 | Sin registros | Se registra una actividad | Con resumen disponible | El dashboard muestra la última actividad registrada. |
| FN1.1-TS-002 | Con resumen disponible | Se inicia temporizador | Actividad en curso | El dashboard indica temporizador activo. |
| FN1.1-TS-003 | Actividad en curso | Se detiene temporizador y se guarda registro | Con resumen actualizado | El dashboard actualiza el último registro. |
| FN1.1-TS-004 | Con resumen disponible | Se recarga la página | Con resumen actualizado | El dashboard conserva y actualiza la información. |

**Catálogo de pruebas**

| #CP | Codigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN1.1-CP-001 | FN1.1-PE-001, FN1.1-PE-002, FN1.1-PE-003, FN1.1-TD-001, FN1.1-VL-002 | Sueño: 08:00-09:00; Alimentación: 10:00; Panal: 11:00; Temporizador: inactivo | El dashboard muestra las últimas actividades y el tiempo transcurrido. | f+ |
| FN1.1-CP-002 | FN1.1-PE-004, FN1.1-TD-002, FN1.1-TS-002 | Actividades registradas y temporizador de sueño activo | El dashboard muestra resumen e indica actividad en curso. | f+ |
| FN1.1-CP-003 | FN1.1-TD-004, FN1.1-VL-002 | Sin registros de sueño, alimentación ni panal | El dashboard muestra estado vacío o mensaje de sin registros. | f- |
| FN1.1-CP-004 | FN1.1-TD-003 | Sueño y panal registrados; alimentación sin registro | El dashboard muestra sueño y panal, y alimentación como no registrada. | f+ |
| FN1.1-CP-005 | FN1.1-VL-001 | Última actividad con hora igual a la actual | El dashboard muestra 0 minutos o recién registrado, nunca tiempo negativo. | f+ |
| FN1.1-CP-006 | FN1.1-TS-004, FN1.1-VL-003 | Resumen visible; luego recargar página | El dashboard mantiene la información actualizada después de recargar. | f+ |

#### 4.2.2. Gestion de accesos rapidos

| Campo | Valor |
|---------|---------|
| **ID** | CPF-002 |
| **Funcionalidad** | Gestión de accesos rápidos desde el dashboard |
| **Descripcion** | Verifica que los botones de acceso rápido permiten abrir formularios o iniciar temporizadores de actividades comunes desde el dashboard. |
| **Requisito asociado** | RF-001.2 |
| **Precondiciones** | El usuario debe estar autenticado, debe existir un bebe seleccionado y el usuario debe estar ubicado en el dashboard. |
| **Datos de entrada** | Selección de botones rápidos: registrar sueño, registrar alimentación, registrar panal, iniciar temporizador de sueño o alimentación. |
| **Pasos de ejecucion** | 1. Ingresar al sistema.<br>2. Autenticarse con usuario válido.<br>3. Seleccionar un bebe.<br>4. Ingresar al dashboard.<br>5. Presionar un botón de acceso rápido.<br>6. Verificar formulario abierto o temporizador iniciado. |
| **Tecnicas de prueba** | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión y Transición de Estados. |
| **Prioridad** | Media |

**Partición de equivalencia**

| Cod. | Campo | Clase valida | Clase no valida |
|-------|--------|--------------|-----------------|
| FN1.2-PE-001 | Botón registrar sueño | Botón visible y habilitado con bebe seleccionado. | Boton no disponible o sin bebe seleccionado. |
| FN1.2-PE-002 | Botón registrar alimentación | Botón visible y habilitado con bebe seleccionado. | Boton no disponible o sin bebe seleccionado. |
| FN1.2-PE-003 | Botón registrar panal | Botón visible y habilitado con bebe seleccionado. | Boton no disponible o sin bebe seleccionado. |
| FN1.2-PE-004 | Boton iniciar temporizador | El temporizador inicia correctamente con un clic. | Temporizador no inicia o inicia sin asociarse al bebe. |

**Analisis de valores limite**

| Cod. | Campo | Limite valido | Limite no valido | Observacion |
|-------|--------|---------------|------------------|-------------|
| FN1.2-VL-001 | Cantidad de clics | 1 click | 0 clicks | El acceso rápido debe ejecutarse con un solo clic. |
| FN1.2-VL-002 | Bebe seleccionado | 1 bebe seleccionado | 0 bebés seleccionados | Sin bebe seleccionado no debe crearse registro asociado. |
| FN1.2-VL-003 | Temporizadores activos | 1 temporizador iniciado | 0 temporizadores iniciados tras clic válido | Tras el clic válido debe existir temporizador activo. |

**Tabla de decisión**

| Cod. | Bebe seleccionado | Boton habilitado | Tipo de acceso | Accion del sistema |
|-------|-------------------|------------------|----------------|--------------------|
| FN1.2-TD-001 | Si | Si | Formulario | Abre el formulario correspondiente. |
| FN1.2-TD-002 | Si | Si | Temporizador | Inicia el temporizador correspondiente. |
| FN1.2-TD-003 | No | Si | Formulario | No abre formulario y solicita seleccionar bebe o muestra restricción. |
| FN1.2-TD-004 | Si | No | Formulario | No ejecuta acción porque el acceso no está disponible. |
| FN1.2-TD-005 | No | No | Temporizador | No inicia temporizador. |

**Transición de estados**

| Cod. | Estado inicial | Evento | Estado final | Resultado esperado |
|-------|----------------|---------|--------------|-------------------|
| FN1.2-TS-001 | Dashboard initial | Clic en registrar actividad | Formulario abierto | Se muestra el formulario correspondiente. |
| FN1.2-TS-002 | Dashboard initial | Clic en iniciar temporizador | Temporizador activo | Se inicia el conteo en pantalla. |
| FN1.2-TS-003 | Temporizador activo | Clic en detener/guardar | Registro generado | El temporizador se convierte en registro de actividad. |
| FN1.2-TS-004 | Formulario abierto | Cancelar o volver | Dashboard initial | El usuario retorna al dashboard sin crear registro. |

**Catálogo de pruebas**

| #CP | Codigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN1.2-CP-001 | FN1.2-PE-001, FN1.2-TD-001, FN1.2-VL-001, FN1.2-TS-001 | Bebe seleccionado; clic en acceso rápido de sueño | Se abre el formulario para registrar sueño. | f+ |
| FN1.2-CP-002 | FN1.2-PE-002, FN2-TD-001, FN1.2-VL-001 | Bebe seleccionado; clic en acceso rápido de alimentación | Se abre el formulario para registrar alimentación. | f+ |
| FN1.2-CP-003 | FN1.2-PE-003, FN1.2-TD-001, FN1.2-VL-001 | Bebe seleccionado; clic en acceso rápido de panal | Se abre el formulario para registrar cambio de pañal. | f+ |
| FN1.2-CP-004 | FN1.2-PE-004, FN1.2-TD-002, FN1.2-VL-003, FN1.2-TS-002 | Bebe seleccionado; clic en iniciar temporizador de sueño | El temporizador inicia y muestra conteo en vivo. | f+ |
| FN1.2-CP-005 | FN1.2-TD-003, FN1.2-VL-002 | Sin bebe seleccionado; clic en registrar alimentación | No se crea registro y se solicita seleccionar un bebe. | f- |
| FN1.2-CP-006 | FN1.2-TD-004 | Bebe seleccionado; botón deshabilitado | No se ejecuta acción hasta que el botón esté habilitado. | f- |
| FN1.2-CP-007 | FN1.2-TS-003 | Temporizador activo; detener y guardar | Se genera el registro asociado al bebe seleccionado. | f+ |

#### 4.2.3. Creación y autenticación de usuarios

| Campo | Valor |
|---------|---------|
| **ID** | CPF-003 |
| **Funcionalidad** | Creación y autenticación de usuarios |
| **Descripción** | Permite a los administradores registrar nuevas cuentas y a los usuarios cambiar su contraseña o recuperar su acceso. |
| **Requisito Asociado** | RF-002 |
| **Precondiciones** | Para creación, requiere acceso de Administrador. Para login y reset, base de datos activa. |
| **Datos de Entrada** | Username<br>correo<br>apellido<br>contraseña<br>Staff (1\|0)<br>Activo (1\|0)<br>Lectura (1\|0) |
| **Pasos de Ejecución** | 1. Navegar a la pantalla correspondiente.<br><br>**User Add**<br>2. Como administrador, dar clic en admin.<br>3. Sección “Users”.<br><br>**Login**<br>4. Si no está dentro del sistema, Login será la primera página mostrada.<br>5. Si está dentro del sistema seleccionar “Admin”.<br>6. Seleccionar “Logout”.<br><br>**Change Password**<br>7. Como usuario seleccionar su panel de usuario.<br>8. Dar clic en “Password”.<br><br>**Recuperación**<br>9. En el menú de Login seleccionar “olvido su contraseña?”.<br>10. Completar los campos requeridos respetando las restricciones de seguridad.<br>11. Hacer clic en el botón de envío (Submit / Iniciar Sesión / Reset).<br>12. Verificar si el sistema otorga acceso, crea el recurso, o alerta de un error. |
| **Técnicas de Pruebas** | Partición de Equivalencia, Valores Limite |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
|-------|--------|--------------|-------------------|
| FN2.1-PE-001 | username | Credenciales correctas y cuenta activa | Usuario inexistente, Clave incorrecta, Cuenta inactiva |
| FN2.1-PE-002 | login:<br>username<br>password | Usuario existente con clave correcta | Usuario no existe y/o clave incorrecta |
| FN2.1-PE-003 | Crear/Reset:<br>password | alfanumérica | totalmente numérica, común (username incluido) |
| FN2.1-PE-004 | Reset/Crear:<br>password | primer password igual al colocado en la confirmación | Ambos no coinciden, tanto el primero y/o el segundo |
| FN2.1-PE-005 | Reset:<br>-password antiguo | coincide con BBDD | No coincide con BBDD |
| FN2.1-PE-006 | Recuperación:<br>- correo | contiene “@” | no contiene “@” |

**Valores Limite**

| Cod. | Campo | Límite Inferior No Válido | Límite Inferior Válido | Límite Superior Válido | Límite Superior No Válido |
|-------|--------|--------------------------|------------------------|------------------------|---------------------------|
| FN2.1-VL-001 | username | 0 caracteres | 1 carácter | 150 caracteres | 151 caracteres |
| FN2.1-VL-002 | password | 7 caracteres | 8 caracteres | 8 caracteres | - |
| FN2.1-VL-003 | nombre | - | 0 caracteres | 150 caracteres | 151 caracteres |
| FN2.1-VL-004 | apellido | - | 0 caracteres | 150 caracteres | 151 caracteres |
| FN2.1-VL-005 | email | - | 0 caracteres | 254 caracteres | 255 caracteres |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
|------|------------------|------------------|-------------------|-----|
| FN2.1-CP-001 | FN2.1-VL-001 | creación:<br>username: 151 caracteres | error: debe tener máximo 150 caracteres | f- |
| FN2.1-CP-002 | FN2.1-VL-001 | creación:<br>username: 1 caracteres | exito: creación de usuario exitosa | f+ |
| FN2.1-CP-003 | FN2.1-VL-003 | creación:<br>nombre : 151 caracteres | error: debe tener máximo 150 caracteres | f- |
| FN2.1-CP-004 | FN2.1-VL-003 | creación:<br>nombre : 0 caracteres | exito: creación de usuario exitosa | f+ |
| FN2.1-CP-005 | FN2.1-VL-004 | creación:<br>apellido: 151 caracteres | error: debe tener máximo 150 caracteres | f- |
| FN2.1-CP-006 | FN2.1-VL-004 | creación:<br>apellido : 0 caracteres | exito: creación de usuario exitosa | f+ |
| FN2.1-CP-007 | FN2.1-VL-005 | creación:<br>email : 255 caracteres | error: debe tener máximo 150 caracteres | f- |
| FN2.1-CP-008 | FN2.1-VL-005 | creación:<br>email : 0 caracteres | exito: creación de usuario exitosa | f+ |
| FN2.1-CP-009 | FN2.1-PE-001 | creación:<br>username: con espacios “juan perez” | error: introduzca un username válido | f- |
| FN2.1-CP-010 | FN2.1-PE-002 | login:<br>credenciales correctas | exito: inicio de sesion exitoso | f+ |
| FN2.1-CP-011 | FN2.1-PE-002 | login:<br>username: válido<br>password : invalido | error: muestra mensaje de credenciales no válidas | f- |
| FN2.1-CP-012 | FN2.1-VL-002 | cambiar password:<br>password : Claved7 | Error: el número mínimo de longitud de la clave es 8. | f- |
| FN2.1-CP-013 | FN2.1-PE-003 | cambiar password:<br>password: 12345678 | Error el numero no debe ser totalmente numérico | f- |
| FN2.1-CP-014 | FN2.1-PE-004 | cambiar password:<br>password 1 : Abc12345<br>password 2: Abc1234 | Error: las contraseñas no coinciden. | f- |
| FN2.1-CP-015 | FN2.1-PE-005 | cambiar password:<br>clave antigua falsa | Error: la contraseña original no coincide. | f- |
| FN2.1-CP-016 | FN2.1-PE-006 | correo invalido:<br>juandotcom | Error alertando que no tiene formato de email. | f- |
| FN2.1-CP-017 |  | recuperación:<br>correo que NO existe | Envía mensaje de recuperación para prevenir enumeración. | f- |

#### 4.2.4. Configuración de preferencias regionales

| Campo | Valor |
|---------|---------|
| **ID** | CPF-004 |
| **Funcionalidad** | Preferencia Regionales |
| **Descripción** | Permite al usuario configurar el idioma de la interfaz y la zona horaria en la que se registran y muestran los eventos. |
| **Requisito Asociado** | RF-002 |
| **Precondiciones** | El usuario debe estar logueado y tener acceso a la vista de Settings. |
| **Datos de Entrada** | Idioma<br>Zona horaria |
| **Pasos de Ejecución** | 1. Ingresar a su panel de usuario.<br>2. Seleccionar “Settings”. |
| **Técnicas de Pruebas** | Partición de Equivalencia |
| **Prioridad** | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
|-------|--------|--------------|-------------------|
| FN2.2-PE-001 | idioma | La lista completa de códigos soportados en la opción desplegable | Todo aquello que esté fuera de la lista. |
| FN2.2-PE-002 | zona horaria | La lista completa de zonas válidas del catálogo. | Usuario no existe y/o clave incorrecta |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
|------|------------------|------------------|-------------------|-----|
| FN2.2-CP-001 | FN2.2-PE-001 | lenguaje : válido | formulario válido, se cambia el idioma | f+ |
| FN2.2-CP-002 | FN2.2-PE-001 | lenguaje : no válido | error: seleccione una opción válida | f- |
| FN2.2-CP-003 | FN2.2-PE-002 | zona horaria: válida | exito: zona horaria válida, se actualiza | f+ |
| FN2.2-0 CP-004 | FN2.2-PE-002 | zona horaria: no válida | error: error selecciona una opción válida | f- |

#### 4.2.5. Configuración del panel principal (Dashboard)

| Campo | Valor |
|---------|---------|
| **ID** | CPF-005 |
| **Funcionalidad** | Configuración del Dashboard |
| **Descripción** | Permite personalizar la tasa de refresco automático de la pantalla principal, ocultar las tarjetas vacías y limitar qué tan antiguos son los datos que se visualizan. |
| **Requisito Asociado** | RF-002 |
| **Precondiciones** | El usuario debe estar logueado y tener acceso a la vista de Settings. |
| **Datos de Entrada** | tiempo de refresco<br>Hide empty dashboard (1\|0)<br>Ocultar información antigua |
| **Pasos de Ejecución** | 1. Ir a los ajustes de usuario.<br>2. En la sección dashboard.<br>3. Ajustar.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Refresh rate.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Hide Empty Dashboard Cards.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Hide data older than.<br>4. Dar clic en SUBMIT. |
| **Técnicas de Pruebas** | Partición de Equivalencia |
| **Prioridad** | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
|-------|--------|--------------|-------------------|
| FN2.3-PE-001 | Tasa de refresco | Todas las opciones disponibles en el menú seleccionable | Todas las opciones FUERA del menú seleccionable |
| FN2.3-PE-002 | Ocultar cartas vacias | Booleano (True/False) | Cadena de texto, no valida como “Si” |
| FN2.3-PE-003 | Ocultar data antigua | Todas las opciones disponibles en el menú seleccionable. | Todas las opciones FUERA del menú seleccionable |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
|------|------------------|------------------|-------------------|-----|
| FN2.3-CP-001 | FN2.3-PE-001 | refresco: 1 minuto | éxito: formulario válido | f+ |
| FN2.3-CP-002 | FN2.3-PE-001 | refresco: 99 minutos | Error: Opción inválida | f- |
| FN2.3-CP-003 | FN2.3-PE-002 | Ocultar Cartas Vacías: Marcado (True) | éxito: formulario válido | f+ |
| FN2.3-CP-004 | FN2.3-PE-003 | Edad de datos: 4 semanas | exito: formulario válido | f+ |
| FN2.3-CP-005 | FN2.3-PE-003 | Edad de Datos : 999 semanas | Error: Opción inválida | f- |

#### 4.2.6. Listar, editar y eliminar usuarios

| Campo | Valor |
|---------|---------|
| **ID** | CPF-006 |
| **Funcionalidad** | Gestión de Usuarios Registrados |
| **Descripción** | Permite visualizar la lista de usuarios, actualizar su perfil y eliminarlos, protegiendo siempre al último superusuario. |
| **Requisito Asociado** | RF-002 |
| **Precondiciones** | Acceso como Administrador<br>Existencia de usuarios previos en la BBDD. |
| **Datos de Entrada** | username<br>first name<br>last name<br>email<br>staff (1\|0)<br>read only (1\|0)<br>active (1\|0) |
| **Pasos de Ejecución** | 1. Seleccionar “admin”.<br>2. Seleccionar “users”.<br>3. Seleccionar símbolo “editar”.<br>4. Seleccionar “guardar”.<br>5. Seleccionar símbolo “eliminar”.<br>6. Verificar que el usuario se elimina. |
| **Técnicas de Pruebas** | Partición de Equivalencia<br>Valores Limite |
| **Prioridad** | Alta |

**Partición de Equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
|-------|--------|--------------|-------------------|
| FN2.4-PE-001 | username | alfanumérico | cadenas vacias, espacios o símbolos |
| FN2.4-PE-002 | primer nombre | texto vacío o alfanumérico máximo de 150 caracteres | texto mayor a 150 caracteres |
| FN2.4-PE-003 | apellido | texto vacío o alfanumérico máximo de 150 caracteres | texto mayor a 150 caracteres |
| FN2.4-PE-004 | email | cadena vacía o formato email máximo de 254 caracteres. | texto pero sin formato email o mayor de 254 caracteres. |
| FN2.4-PE-005 | staff | True o False | textos inyectados que rompan el tipo Boolean |
| FN2.4-PE-006 | read only | True o False | textos inyectados que rompan el tipo Boolean |
| FN2.4-PE-007 | active | True o False | textos inyectados que rompan el tipo Boolean |

**Valores Limite**

| Cod. | Campo | Límite Inferior No Válido | Límite Inferior Válido | Límite Superior Válido | Límite Superior No Válido |
|-------|--------|--------------------------|------------------------|------------------------|---------------------------|
| FN2.4-VL-001 | username | 0 caracteres | 1 carácter | 150 caracteres | 151 caracteres |
| FN2.4-VL-002 | nombre | - | 0 caracteres | 150 caracteres | 151 caracteres |
| FN2.4-VL-003 | apellido | - | 0 caracteres | 150 caracteres | 151 caracteres |
| FN2.4-VL-004 | email | - | 0 caracteres | 254 caracteres | 255 caracteres |

**Catálogo de pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
|------|------------------|------------------|-------------------|-----|
| FN2.4-CP-001 | FN2.4-VL-001 | edición:<br>username : 151 caracteres | error: debe tener máximo 150 caracteres | f- |
| FN2.4-CP-002 | FN2.4-VL-001 | edición:<br>username : 0 caracteres | error: campo requerido | f- |
| FN2.4-CP-003 | FN2.4-VL-001 | edición:<br>username : 1 caracteres | éxito: usuario actualizado | f+ |
| FN2.4-CP-004 | FN2.3-PE-002 | edición:<br>nombre : 151 caracteres | error: debe tener máximo 150 caracteres | f- |
| FN2.4-CP-005 | FN2.4-VL-002 | edición:<br>nombre: 0 caracteres | éxito: usuario actualizado | f+ |
| FN2.4-CP-006 | FN2.4-VL-003 | edición: apellido: 151 caracteres | error: debe tener máximo 150 caracteres | f- |
| FN2.4-CP-007 | FN2.4-VL-003 | edición: apellido: 0 caracteres | éxito: usuario actualizado | f+ |
| FN2.4-CP-008 | FN2.4-VL-004 | edición: email: 255 caracteres | error: debe tener máximo 150 caracteres | f- |
| FN2.4-CP-009 | FN2.4-VL-004 | edición: email: 0 caracteres | éxito: usuario actualizado | f+ |
| FN2.4-CP-010 | FN2.4-PE-001 | edición: username: con espacios "juan p" | error: caracteres inválidos | f- |
| FN2.4-CP-011 | FN2.4-PE-003 | edición: email: falso "correosinarroba" | error: caracteres inválidos | f- |
| FN2.4-CP-012 | FN2.4-PE-004 | edición:<br>staff : True/False<br>lectura : True/False<br>inactivo : True/False | éxito: Los booleanos pasan el filtro | f+ |

#### 4.2.7. Añadir perfil de bebe

| Campo | Valor |
|---------|---------|
| **ID** | CPF-007 |
| **Funcionalidad** | Añadir perfil de bebe |
| **Descripción** | Permite al cuidador registrar a un nuevo bebé en el sistema con su información básica. |
| **Requisito Asociado** | RF-003 |
| **Precondiciones** | Acceder a la página estando autenticado en el sistema. |
| **Datos de Entrada** | Nombre<br>Apellido<br>Fecha de Nacimiento<br>Hora de Nacimiento<br>Foto |
| **Pasos de Ejecución** | 1. Ingresar a la página principal.<br>2. Hacer click en botón “Children”.<br>3. Se selecciona la opción “+ Child”.<br>4. Ingresar los datos mencionados anteriormente.<br>5. Presionar el botón para crear. |
| **Técnicas de Pruebas** | Partición de equivalencia<br>Valores Límites |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
|-------|--------|--------------|-------------------|
| FN3.1-PE-001 | Nombre | Texto alfanumérico, no vacío | Vacío, solo espacios |
| FN3.1-PE-002 | Apellido | Texto alfanumérico, vacío | N/A, debido a que es un campo OPCIONAL |
| FN3.1-PE-003 | Fecha de Nacimiento | Formato de fecha válido | Vacío, formato incorrecto (letras) |
| FN3.1-PE-004 | Hora de Nacimiento | Formato de hora válido (HH:MM), Vacío | Formato incorrecto (letras) |
| FN3.1-PE-005 | Foto | formato archivo de imagen | Archivos que no son imagen |

**Valores Limite**

| Cod. | Campo | Límite Inferior No Válido | Límite Inferior Válido | Límite Superior Válido | Límite Superior No Válido |
|-------|--------|--------------------------|------------------------|------------------------|---------------------------|
| FN3.1-VL-001 | Nombre | 0 caracteres | 1 carácter | 255 caracteres | 256 caracteres |
| FN3.1-VL-002 | Fecha de Nacimiento | Fechas ilógicas | Fecha antigua lógica | Día de Hoy | Día de Mañana (Futuro) |
| FN3.1-VL-003 | Hora de Nacimiento | N/A | 00:00 (Inicio del día) | Hora actual (Si nació Hoy) | Hora en el futuro (Si nació Hoy) |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
|------|------------------|------------------|-------------------|-----|
| FN3.1-CP-001 | FN3.1-PE-001, FN3.1-PE-002, FN3.1-PE-003, FN3.1-VL-001, FN3.1-VL-002 | Nombre: "Lucas", Apellido: "Perez", Fecha: "Hoy" | Bebé agregado correctamente | f+ |
| FN3.1-CP-002 | FN3.1-PE-001, FN3.1-VL-001 | Nombre: "" (vacío), Fecha: "Hoy" | Error: El nombre es obligatorio | f- |
| FN3.1-CP-003 | FN3.1-VL-001 | Nombre: (256 caracteres), Fecha: "Hoy" | Error: El nombre es demasiado largo | f- |
| FN3.1-CP-004 | FN3.1-PE-003 | Nombre: "Lucas", Fecha: "trece de marzo" | Error: Formato de fecha incorrecto (Evadiendo UI) | f- |
| FN3.1-CP-005 | FN3.1-VL-002 | Nombre: "Lucas", Fecha: "Día de Mañana" | Error: La fecha no puede ser en el futuro | f- |
| FN3.1-CP-006 | FN3.1-PE-005 | Nombre: "Lucas", Fecha: "Hoy", Foto: "documento.pdf" | Error: El archivo debe ser una imagen | f- |
| FN3.1-CP-007 | FN3.1-VL-002 | Nombre: "Adulto", Fecha: "01/01/1970" | Error: Edad superior a límite lógico para un bebé | f- |
| FN3.1-CP-008 | FN3.1-VL-003 | Nombre: "Lucas", Fecha: "Hoy", Hora: "Dentro de 2 horas" | Error: La hora no puede ser en el futuro si nació hoy | f- |
| FN3.1-CP-009 | FN3.1-PE-004 | Nombre: "Lucas", Fecha: "Hoy", Hora: "mediodia" | Error: Formato de hora incorrecto | f- |
| FN3.1-CP-010 |  | Nombre: "Lucas" (Ya existe otro "Lucas") | Bebé guardado con éxito, genera URL única autoincremental (/lucas-1/) | f+ |

#### 4.2.8. Editar perfil de bebe 

| Campo | Valor |
|---------|---------|
| **ID** | CPF-008 |
| **Funcionalidad** | Editar perfil de bebe |
| **Descripción** | Permite modificar la información existente de un bebé registrado. |
| **Requisito Asociado** | RF-003 |
| **Precondiciones** | Acceder a la página estando autenticado en el sistema.<br>Debe existir al menos un bebé registrado previamente. |
| **Datos de Entrada** | Nombre<br>Apellido<br>Fecha de Nacimiento<br>Hora de Nacimiento<br>Foto |
| **Pasos de Ejecución** | 1. Seleccionar CHILDREN de la barra horizontal.<br>2. Seleccionar el perfil del bebe existente.<br>3. Hacer clic en “Editar”.<br>4. Modificar los datos deseados.<br>5. Presionar el botón para guardar los cambios. |
| **Técnicas de Pruebas** | Partición de equivalencia<br>Valores Límites |
| **Prioridad** | Media |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
|-------|--------|--------------|-------------------|
| FN3.2-PE-001 | Nombre | Texto modificado, no vacío | Vacío, solo espacios |
| FN3.2-PE-002 | Apellido | Texto modificado, borrado | N/A, debido a que es un campo OPCIONAL |
| FN3.2-PE-003 | Fecha de Nacimiento | Fecha modificada válida | Fecha borrada, formato incorrecto |
| FN3.2-PE-004 | Hora de Nacimiento | Hora modificada válida, borrada | Formato incorrecto, letras |
| FN3.2-PE-005 | Foto | Reemplazo por imagen válida | Archivo que no es imagen |

**Valores Limite**

| Cod. | Campo | Límite Inferior No Válido | Límite Inferior Válido | Límite Superior Válido | Límite Superior No Válido |
|-------|--------|--------------------------|------------------------|------------------------|---------------------------|
| FN3.2-VL-001 | Nombre | 0 caracteres | 1 carácter | 255 caracteres | 256 caracteres |
| FN3.2-VL-002 | Fecha de Nacimiento | Fechas ilógicas | Fecha antigua lógica | Dia de hoy | Dia de mañana |
| FN3.2-VL-003 | Hora de Nacimiento | N/A | 00:00 | Hora actual | Hora en el futuro |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
|------|------------------|------------------|-------------------|-----|
| FN3.2-CP-001 | FN3.2-PE-001 | Nombre : “Mateo” | Datos actualizados correctamente | f+ |
| FN3.2-CP-002 | FN3.2-VL-001 | Nombre : “” | Error: El nombre es obligatorio | f- |
| FN3.2-CP-003 | FN3.2-VL-003 | Fecha Nacimiento: “unodemarzo” | Error: Formato de fecha incorrecto | f- |
| FN3.2-CP-004 | FN3.2-VL-001 | Nombre: Actual + 255 caracteres | Error: El nombre es demasiado largo | f- |
| FN3.2-CP-005 | FN3.2-VL-002 | Fecha nacimiento: Fecha actual + 1 día | Error: La fecha no puede ser en el futuro. | f- |
| FN3.2-CP-006 | FN3.2-VL-005 | Foto : archivo.pdf | Error: El archivo debe ser una imagen | f- |
| FN3.2-CP-007 | FN3.2-VL-002 | Fecha de Nacimiento : “01/01/1970” | Error: Edad superior al limite lógico para un bebe | f- |
| FN3.2-CP-008 | FN3.2-VL-003 | F. nacimiento:<br>HOY<br>Hora nacimiento:<br>Hora actual + 2 horas | Error: La hora no puede ser en el futuro si nació hoy | f- |
| FN3.2-CP-009 | FN3.2-VL-004 | Hora de nacimiento: “mediodia” | Error: Formato de hora incorrecto | f- |
| FN3.2-CP-010 |  | Cambiar nombre a uno ya existente | Datos actualizados, genera URL nueva única. | f+ |

#### 4.2.9. Eliminar perfil de bebe

| Campo | Valor |
|---------|---------|
| **ID** | CPF-009 |
| **Funcionalidad** | Eliminar perfil de bebé |
| **Descripción** | Formulario de confirmación que permite eliminar de forma permanente el registro de un bebé. |
| **Requisito Asociado** | RF-003 |
| **Precondiciones** | Acceder a la página estando autenticado en el sistema.<br>Debe existir al menos un bebé registrado previamente. |
| **Datos de Entrada** | Nombre |
| **Pasos de Ejecución** | 1. Seleccionar CHILDREN de la barra horizontal.<br>2. En la lista de bebés existentes, seleccionar “Eliminar”.<br>3. Seleccionar la opción de "Eliminar".<br>4. Leer la advertencia y teclear el nombre exacto del bebé.<br>5. Presionar el botón rojo de confirmación de borrado. |
| **Técnicas de Pruebas** | Partición de equivalencia |
| **Prioridad** | Alta |

**Partición de equivalencia**

| Cod. | Campo | Clase Válida | Clases No Válidas |
|-------|--------|--------------|-------------------|
| FN3.3-PE-001 | Nombre (confirmación) | Texto coincide con el nombre registrado | Texto vacío, texto que no coincide, errores tipográficos |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de Entrada | Resultado Esperado | Obs |
|------|------------------|------------------|-------------------|-----|
| FN3.3-CP-001 | FN3.3-PE-001 | Nombre: “Juan Perez” | Bebe eliminado correctamente. | f+ |
| FN3.3-CP-002 | FN3.3-PE-001 | Nombre: “” | Error: Confirmación obligatoria. | f- |
| FN3.3-CP-003 | FN3.3-PE-001 | Nombre: “NombreFalso” | Error: El nombre no coincide con el bebe a eliminar. | f- |
| FN3.3-CP-004 | FN3.3-PE-001 | Nombre: “juaN pereZ” | Error: El sistema es sensible a mayúsculas/minúsculas | f- |
| FN3.3-CP-005 |  | Nombre: “Juan Perez”<br>revisar tablas | Todos los registros asociados al bebe desaparecen. | f+ |

#### 4.2.10. Listar y ver perfil de bebe

| Campo | Valor |
|---------|---------|
| **ID** | CPF-010 |
| **Funcionalidad** | Listar y ver perfil de bebe |
| **Descripción** | Permite visualizar la lista general de bebés y acceder a la vista detallada de la información de cada uno. |
| **Requisito Asociado** | RF-003 |
| **Precondiciones** | Acceder a la página estando autenticado en el sistema. |
| **Datos de Entrada** | N/A (navegacion) |
| **Pasos de Ejecución** | N/A |
| **Técnicas de Pruebas** | N/A |
| **Prioridad** | Baja |

#### 4.2.11. Registrar Sesión de Sueño Manual

| Campo | Valor |
|---------|---------|
| **ID** | CPF-011 |
| **Funcionalidad** | Registro manual de sesión de sueño |
| **Descripcion** | Verifica que el usuario pueda registrar manualmente una sesión de sueño completada con hora de inicio y fin, validando que la hora de fin sea posterior a la de inicio, permitiendo agregar notas y asociando correctamente el registro al bebé seleccionado. |
| **Requisito asociado** | RF-004.1 |
| **Precondiciones** | El usuario debe estar autenticado, debe existir un bebé seleccionado, y acceso al formulario de registro de sueño. |
| **Datos de entrada** | Hora de inicio, hora de fin, notas opcionales. |
| **Pasos de ejecucion** | 1. Ingresar al sistema.<br>2. Autenticarse.<br>3. Seleccionar un bebé.<br>4. Acceder al formulario de registro de sueño manual.<br>5. Ingresar hora de inicio y fin.<br>6. Añadir notas si aplica.<br>7. Guardar registro.<br>8. Verificar que se asocia al bebé seleccionado. |
| **Tecnicas de prueba** | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión. |
| **Prioridad** | Alta |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.1-PE-001 | Hora de inicio | Hora válida (00:00 - 23:59) | Hora fuera de rango o formato inválido |
| FN4.1-PE-002 | Hora de fin | Hora válida posterior a hora inicio | Hora anterior o igual a inicio, o fuera de rango |
| FN4.1-PE-003 | Notas | Campo vacío u opcional con texto (0-500 caracteres) | Más de 500 caracteres |
| FN4.1-PE-004 | Bebé seleccionado | Un bebé válido seleccionado | Sin bebé seleccionado |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.1-VL-001 | Duración mínima | 1 minuto | 0 minutos | Debe haber al menos 1 minuto de diferencia |
| FN4.1-VL-002 | Duración máxima | 24 horas | Mayor a 24 horas | Sueño no debe exceder 24 horas |
| FN4.1-VL-003 | Hora inicio mínima | 00:00 | Anterior a 00:00 | Válido desde medianoche |
| FN4.1-VL-004 | Hora fin máxima | 23:59 | Posterior a 23:59 | Válido hasta antes de medianoche |
| FN4.1-VL-005 | Longitud de notas | 0-500 caracteres | Más de 500 caracteres | Limitar para no afectar base de datos |

**Tabla de Decisión**

| Cod. | Hora inicio válida | Hora fin válida | Fin > Inicio | Bebé seleccionado | Acción del sistema |
|-------|-------------------|-----------------|--------------|-------------------|-------------------|
| FN4.1-TD-001 | Sí | Sí | Sí | Sí | Guarda registro de sueño asociado al bebé |
| FN4.1-TD-002 | No | Sí | N/A | Sí | Muestra error "Hora de inicio inválida" |
| FN4.1-TD-003 | Sí | No | N/A | Sí | Muestra error "Hora de fin inválida" |
| FN4.1-TD-004 | Sí | Sí | No | Sí | Muestra error "Hora de fin debe ser posterior a inicio" |
| FN4.1-TD-005 | Sí | Sí | Sí | No | Muestra error "Debe seleccionar un bebé" |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.1-CP-001 | FN4.1-PE-001, FN4.1-PE-002, FN4.1-PE-004, FN4.1-VL-001, FN4.1-TD-001 | Inicio: 20:00, Fin: 21:30, Bebé seleccionado | Se registra sueño de 1.5 horas asociado al bebé correctamente | f+ |
| FN4.1-CP-002 | FN4.1-PE-001, FN4.1-PE-002, FN4.1-PE-003, FN4.1-PE-004, FN4.1-TD-001 | Inicio: 22:00, Fin: 08:00, Notas: "Durmió bien", Bebé seleccionado | Se registra sueño con nota asociada al bebé | f+ |
| FN4.1-CP-003 | FN4.1-PE-001, FN4.1-VL-005, FN4.1-PE-004, FN4.1-TD-001 | Inicio: 21:00, Fin: 22:00, Notas: texto de 500 caracteres, Bebé seleccionado | Se registra con nota completa dentro del límite | f+ |
| FN4.1-CP-004 | FN4.1-PE-001, FN4.1-PE-002, FN4.1-TD-004 | Inicio: 10:00, Fin: 09:00 | Muestra error "Hora de fin debe ser posterior a inicio" | f- |
| FN4.1-CP-005 | FN4.1-VL-001, FN4.1-PE-001, FN4.1-PE-002, FN4.1-TD-001 | Inicio: 15:00, Fin: 15:01 (duración 1 minuto) | Se registra duración mínima de 1 minuto correctamente | f+ |
| FN4.1-CP-006 | FN4.1-VL-002, FN4.1-PE-001, FN4.1-PE-002, FN4.1-TD-001 | Inicio: 00:00, Fin: 23:59 (duración 24 horas) | Se registra duración máxima válida de 24 horas | f+ |
| FN4.1-CP-007 | FN4.1-PE-001, FN4.1-TD-002 | Hora inicio: 25:00 (inválida) | Muestra error de formato de hora inválido | f- |
| FN4.1-CP-008 | FN4.1-PE-004, FN4.1-TD-005 | Sin bebé seleccionado; intenta registrar sueño | Muestra error "Debe seleccionar un bebé" | f- |
| FN4.1-CP-009 | FN4.1-VL-005, FN4.1-PE-003, FN4.1-TD-001 | Notas con más de 500 caracteres | Rechaza o trunca nota con mensaje de límite | f- |
| FN4.1-CP-010 | FN4.1-PE-001, FN4.1-PE-002, FN4.1-PE-004, FN4.1-TD-001 | Dos bebés; registra sueño en bebé A | Registro se asocia solo a bebé A, no afecta bebé B | f+ |

#### 4.2.12. Registrar Sueño con Temporizador

| Campo | Valor |
|---------|---------|
| **ID** | CPF-012 |
| **Funcionalidad** | Registro de sueño con temporizador en tiempo real |
| **Descripcion** | Verifica que el temporizador inicie, muestre tiempo transcurrido en vivo, se guarde automáticamente al detener, y funcione correctamente aunque se cierre y abra la sesión web. |
| **Requisito asociado** | RF-004.2 |
| **Precondiciones** | El usuario debe estar autenticado, debe existir un bebé seleccionado, acceso a la interfaz de temporizador de sueño. |
| **Datos de entrada** | Selección de iniciar temporizador, duración variable hasta detener. |
| **Pasos de ejecucion** | 1. Ingresar al sistema.<br>2. Autenticarse.<br>3. Seleccionar un bebé.<br>4. Acceder a temporizador de sueño.<br>5. Iniciar temporizador.<br>6. Verificar que muestra tiempo en vivo.<br>7. Detener temporizador.<br>8. Verificar que se guarda registro automáticamente.<br>9. Cerrar sesión y reabrir para verificar persistencia. |
| **Tecnicas de prueba** | Análisis de Valores Límite, Tabla de Decisión, Transición de Estados. |
| **Prioridad** | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.2-PE-001 | Estado del temporizador | Detenido, en curso, pausado | Estado indefinido |
| FN4.2-PE-002 | Bebé seleccionado | Un bebé válido seleccionado | Sin bebé seleccionado |
| FN4.2-PE-003 | Sesión web | Sesión activa y válida | Sesión expirada o no autenticado |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.2-VL-001 | Duración mínima | 1 segundo | 0 segundos | Debe iniciar conteo |
| FN4.2-VL-002 | Duración máxima | 24 horas | Mayor a 24 horas | Sueño no debe exceder 24 horas |
| FN4.2-VL-003 | Precisión de tiempo | Segundos (resolución 1 seg) | Menor que 1 segundo | Mostrar con precisión suficiente |
| FN4.2-VL-004 | Intervalo de actualización | Actualiza cada 1 segundo | Actualización mayor a 2 segundos | Tiempo transcurrido debe ser visible |

**Tabla de Decisión**

| Cod. | Temporizador iniciado | Sesión web activa | Bebé seleccionado | Detener temporizador | Acción del sistema |
|-------|----------------------|-------------------|-------------------|---------------------|-------------------|
| FN4.2-TD-001 | No | Sí | Sí | N/A | Permite iniciar temporizador |
| FN4.2-TD-002 | Sí | Sí | Sí | No (en curso) | Muestra tiempo transcurrido actualizándose |
| FN4.2-TD-003 | Sí | Sí | Sí | Sí | Guarda registro con tiempo capturado |
| FN4.2-TD-004 | Sí | No | Sí | N/A | Gestiona recuperación de sesión |
| FN4.2-TD-005 | No | Sí | No | N/A | Muestra error "Debe seleccionar bebé" |

**Transición de Estados**

| Cod. | Estado inicial | Evento | Estado final | Resultado esperado |
|-------|---------------|---------|--------------|-------------------|
| FN4.2-TS-001 | Temporizador detenido | Clic en iniciar | Temporizador corriendo | Comienza a contar desde 00:00 |
| FN4.2-TS-002 | Temporizador corriendo | Espera 5 segundos | Temporizador actualizado | Muestra 00:05 |
| FN4.2-TS-003 | Temporizador corriendo | Clic en pausar | Temporizador pausado | Detiene conteo, mantiene valor |
| FN4.2-TS-004 | Temporizador pausado | Clic en reanudar | Temporizador corriendo | Continúa conteo desde valor anterior |
| FN4.2-TS-005 | Temporizador corriendo | Clic en detener/guardar | Registro guardado | Se crea registro de sueño con duración |
| FN4.2-TS-006 | Temporizador corriendo | Cierra navegador/sesión | Sesión recuperada | Al reabrir, opción para recuperar temporizador |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.2-CP-001 | FN4.2-PE-001, FN4.2-PE-002, FN4.2-TD-001, FN4.2-TS-001 | Bebé seleccionado; clic en iniciar temporizador | Temporizador inicia contando desde 00:00 | f+ |
| FN4.2-CP-002 | FN4.2-PE-001, FN4.2-VL-003, FN4.2-VL-004, FN4.2-TS-002 | Temporizador en curso durante 10 segundos | Muestra 00:10 con actualizaciones cada segundo | f+ |
| FN4.2-CP-003 | FN4.2-PE-001, FN4.2-TD-003, FN4.2-TS-005 | Temporizador en curso 2 minutos; detiene | Se guarda registro de sueño de 120 segundos/2 minutos | f+ |
| FN4.2-CP-004 | FN4.2-VL-001, FN4.2-TD-003, FN4.2-TS-005 | Temporizador corriendo 1 segundo; detiene | Se registra duración mínima de 1 segundo | f+ |
| FN4.2-CP-005 | FN4.2-VL-002, FN4.2-TD-003, FN4.2-TS-005 | Temporizador en curso 24 horas; detiene | Se guarda registro de 24 horas sin error | f+ |
| FN4.2-CP-006 | FN4.2-PE-001, FN4.2-TS-003, FN4.2-TS-004 | Temporizador en curso; pausa y reanuda | El temporizador se pausa y continúa desde el mismo punto | f+ |
| FN4.2-CP-007 | FN4.2-PE-002, FN4.2-TD-005 | Sin bebé seleccionado; intenta iniciar temporizador | Muestra error "Debe seleccionar un bebé" | f- |
| FN4.2-CP-008 | FN4.2-PE-003, FN4.2-TS-006 | Temporizador en curso; cierra sesión web | Al reabrir sesión, ofrece recuperar temporizador | f+ |
| FN4.2-CP-009 | FN4.2-PE-001, FN4.2-TD-003, FN4.2-TS-005 | Dos bebés; registra sueño con temporizador en bebé A | Registro se asocia solo a bebé A | f+ |
| FN4.2-CP-010 | FN4.2-PE-001, FN4.2-VL-004, FN4.2-TS-002 | Temporizador corriendo; verifica actualización visual | El display actualiza en tiempo real sin lag perceptible | f+ |

#### 4.2.13. Registrar Alimentación

| Campo | Valor |
|---------|---------|
| **ID** | CPF-013 |
| **Funcionalidad** | Registro de alimentación con tipo dinámico |
| **Descripcion** | Verifica que el sistema permita registrar una toma de alimento con tipo dinámico (pecho, biberón, fórmula, sólidos), mostrando campos específicos según el tipo, permitiendo especificar hora y añadir notas opcionales. |
| **Requisito asociado** | RF-004.3 |
| **Precondiciones** | El usuario debe estar autenticado, debe existir un bebé seleccionado, acceso al formulario de registro de alimentación. |
| **Datos de entrada** | Tipo de alimentación, hora de toma, cantidad (si aplica), lado/duración (si aplica), notas opcionales. |
| **Pasos de ejecucion** | 1. Ingresar al sistema.<br>2. Autenticarse.<br>3. Seleccionar un bebé.<br>4. Acceder a formulario de alimentación.<br>5. Seleccionar tipo de alimentación.<br>6. Verificar que aparecen campos dinámicos según tipo.<br>7. Completar formulario según tipo.<br>8. Añadir hora y notas si aplica.<br>9. Guardar registro. |
| **Tecnicas de prueba** | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión. |
| **Prioridad** | Alta |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.3-PE-001 | Tipo de alimentación | Pecho, Biberón, Fórmula, Sólidos | Tipo no válido o no soportado |
| FN4.3-PE-002 | Cantidad (biberón/fórmula) | Número positivo en ml (0.1 - 999 ml) | Cantidad negativa o cero |
| FN4.3-PE-003 | Lado (pecho) | Izquierdo, Derecho, Ambos | Lado no definido |
| FN4.3-PE-004 | Duración (pecho) | Minutos válidos (1 - 120 minutos) | Duración fuera de rango |
| FN4.3-PE-005 | Hora de toma | Hora válida (00:00 - 23:59) | Hora fuera de rango |
| FN4.3-PE-006 | Notas | Campo vacío u opcional (0-500 caracteres) | Más de 500 caracteres |
| FN4.3-PE-007 | Bebé seleccionado | Un bebé válido | Sin bebé seleccionado |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.3-VL-001 | Cantidad mínima (biberón) | 0.1 ml | 0 ml o negativo | Debe haber al menos una cantidad mínima |
| FN4.3-VL-002 | Cantidad máxima (biberón) | 999 ml | Mayor a 999 ml | Limitar cantidad razonable por toma |
| FN4.3-VL-003 | Duración mínima (pecho) | 1 minuto | 0 minutos | Debe haber duración mínima |
| FN4.3-VL-004 | Duración máxima (pecho) | 120 minutos | Mayor a 120 minutos | Duración máxima razonable |
| FN4.3-VL-005 | Hora válida | 00:00 - 23:59 | Fuera de rango | Validar rango de 24 horas |

**Tabla de Decisión**

| Cod. | Tipo alimentación | Campos dinámicos | Hora válida | Bebé seleccionado | Acción del sistema |
|-------|------------------|------------------|-------------|-------------------|-------------------|
| FN4.3-TD-001 | Pecho | Sí (lado, duración) | Sí | Sí | Muestra campos lado y duración; guarda registro |
| FN4.3-TD-002 | Biberón | Sí (cantidad) | Sí | Sí | Muestra campo cantidad; guarda registro |
| FN4.3-TD-003 | Fórmula | Sí (cantidad) | Sí | Sí | Muestra campo cantidad; guarda registro |
| FN4.3-TD-004 | Sólidos | No (solo hora y notas) | Sí | Sí | Solo hora y notas; guarda registro |
| FN4.3-TD-005 | Cualquiera | Sí | No | Sí | Muestra error "Hora inválida" |
| FN4.3-TD-006 | Cualquiera | Sí | Sí | No | Muestra error "Debe seleccionar bebé" |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.3-CP-001 | FN4.3-PE-001, FN4.3-PE-003, FN4.3-PE-004, FN4.3-PE-005, FN4.3-PE-007, FN4.3-TD-001 | Tipo: Pecho, Lado: Izquierdo, Duración: 15 min, Hora: 10:00, Bebé seleccionado | Muestra campos de lado y duración; se guarda registro de pecho | f+ |
| FN4.3-CP-002 | FN4.3-PE-001, FN4.3-PE-002, FN4.3-PE-005, FN4.3-PE-007, FN4.3-TD-002 | Tipo: Biberón, Cantidad: 150 ml, Hora: 12:00, Bebé seleccionado | Muestra campo cantidad; se guarda registro de biberón | f+ |
| FN4.3-CP-003 | FN4.3-PE-001, FN4.3-PE-002, FN4.3-PE-005, FN4.3-PE-006, FN4.3-PE-007, FN4.3-TD-004 | Tipo: Sólidos, Hora: 14:00, Notas: "Comió avena", Bebé seleccionado | No muestra cantidad; guarda con hora y notas | f+ |
| FN4.3-CP-004 | FN4.3-PE-001, FN4.3-PE-002, FN4.3-VL-001, FN4.3-TD-002 | Tipo: Biberón, Cantidad: 0.1 ml (mínimo) | Acepta cantidad mínima de 0.1 ml | f+ |
| FN4.3-CP-005 | FN4.3-PE-001, FN4.3-PE-002, FN4.3-VL-002, FN4.3-TD-002 | Tipo: Biberón, Cantidad: 999 ml (máximo) | Acepta cantidad máxima de 999 ml | f+ |
| FN4.3-CP-006 | FN4.3-PE-001, FN4.3-PE-002, FN4.3-VL-002, FN4.3-TD-002 | Tipo: Biberón, Cantidad: 1500 ml | Rechaza cantidad fuera de rango máximo | f- |
| FN4.3-CP-007 | FN4.3-PE-001, FN4.3-PE-004, FN4.3-VL-003, FN4.3-TD-001 | Tipo: Pecho, Duración: 1 minuto (mínima) | Acepta duración mínima de 1 minuto | f+ |
| FN4.3-CP-008 | FN4.3-PE-001, FN4.3-PE-004, FN4.3-VL-004, FN4.3-TD-001 | Tipo: Pecho, Duración: 120 minutos (máxima) | Acepta duración máxima de 120 minutos | f+ |
| FN4.3-CP-009 | FN4.3-PE-005, FN4.3-TD-005 | Tipo: Biberón, Hora: 25:00 (inválida) | Muestra error de hora inválida | f- |
| FN4.3-CP-010 | FN4.3-PE-001, FN4.3-PE-005, FN4.3-PE-007, FN4.3-TD-006 | Sin bebé seleccionado; intenta registrar alimentación | Muestra error "Debe seleccionar un bebé" | f- |

#### 4.2.14. Registrar Alimentación con Temporizador

| Campo | Valor |
|---------|---------|
| **ID** | CPF-014 |
| **Funcionalidad** | Registro de alimentación con temporizador en tiempo real |
| **Descripcion** | Verifica que el temporizador inicie y muestre tiempo transcurrido, pre-llene hora de inicio y fin al detener, y soporte reinicio del temporizador para interrupciones. |
| **Requisito asociado** | RF-004.4 |
| **Precondiciones** | El usuario debe estar autenticado, debe existir un bebé seleccionado, acceso a la interfaz de temporizador de alimentación. |
| **Datos de entrada** | Tipo de alimentación, selección de iniciar temporizador, duración variable hasta detener. |
| **Pasos de ejecucion** | 1. Ingresar al sistema.<br>2. Autenticarse.<br>3. Seleccionar un bebé.<br>4. Acceder a temporizador de alimentación.<br>5. Seleccionar tipo (idealmente pecho).<br>6. Iniciar temporizador.<br>7. Verificar muestra tiempo en vivo.<br>8. Detener temporizador.<br>9. Verificar que formula se pre-llena con horas capturadas.<br>10. Verificar opción de reiniciar temporizador. |
| **Tecnicas de prueba** | Análisis de Valores Límite, Tabla de Decisión, Transición de Estados. |
| **Prioridad** | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.4-PE-001 | Tipo de alimentación | Pecho, Biberón, Fórmula | Tipo no aplicable a temporizador o inválido |
| FN4.4-PE-002 | Estado temporizador | Detenido, corriendo, pausado, reiniciado | Estado indefinido |
| FN4.4-PE-003 | Bebé seleccionado | Un bebé válido | Sin bebé seleccionado |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.4-VL-001 | Duración mínima | 1 segundo | 0 segundos | Debe iniciar conteo |
| FN4.4-VL-002 | Duración máxima | 120 minutos | Mayor a 120 minutos | Alimentación no debe exceder 2 horas |
| FN4.4-VL-003 | Precisión de tiempo | Segundos (resolución 1 seg) | Menor que 1 segundo | Mostrar con precisión suficiente |
| FN4.4-VL-004 | Reinicio permitido | Ilimitado durante la sesión | N/A | Usuario puede reiniciar cuantas veces necesite |

**Tabla de Decisión**

| Cod. | Temporizador iniciado | Hora pre-llenada | Reinicio solicitado | Tipo de alimentación | Acción del sistema |
|-------|----------------------|------------------|---------------------|---------------------|-------------------|
| FN4.4-TD-001 | No | N/A | N/A | Pecho/Biberón | Permite iniciar temporizador |
| FN4.4-TD-002 | Sí | N/A | No | Pecho/Biberón | Muestra tiempo transcurrido en vivo |
| FN4.4-TD-003 | Sí | Sí (hora inicio/fin) | No | Pecho/Biberón | Al detener, pre-llena campo de hora en formulario |
| FN4.4-TD-004 | Sí | N/A | Sí | Pecho/Biberón | Reinicia temporizador desde cero |
| FN4.4-TD-005 | Cualquiera | N/A | N/A | Tipo no aplicable | No muestra opción de temporizador |

**Transición de Estados**

| Cod. | Estado inicial | Evento | Estado final | Resultado esperado |
|-------|---------------|---------|--------------|-------------------|
| FN4.4-TS-001 | Temporizador detenido | Clic en iniciar | Temporizador corriendo | Comienza a contar desde 00:00 |
| FN4.4-TS-002 | Temporizador corriendo | Espera 3 minutos | Temporizador actualizado | Muestra 03:00 |
| FN4.4-TS-003 | Temporizador corriendo | Clic en pausar | Temporizador pausado | Detiene conteo, mantiene valor |
| FN4.4-TS-004 | Temporizador pausado | Clic en reanudar | Temporizador corriendo | Continúa conteo desde valor anterior |
| FN4.4-TS-005 | Temporizador corriendo | Clic en detener/guardar | Formulario pre-llenado | Hora inicio y fin se auto-completan |
| FN4.4-TS-006 | Temporizador detenido (ya con tiempo) | Clic en reiniciar | Temporizador resetea | Vuelve a cero para nueva sesión |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.4-CP-001 | FN4.4-PE-001, FN4.4-PE-002, FN4.4-PE-003, FN4.4-TD-001, FN4.4-TS-001 | Tipo: Pecho, Bebé seleccionado; clic iniciar | Temporizador inicia desde 00:00 | f+ |
| FN4.4-CP-002 | FN4.4-PE-002, FN4.4-VL-003, FN4.4-TS-002 | Temporizador corriendo durante 3 minutos 15 segundos | Muestra 03:15 con actualizaciones cada segundo | f+ |
| FN4.4-CP-003 | FN4.4-PE-001, FN4.4-TD-003, FN4.4-TS-005 | Temporizador: 5 minutos; detiene | Formulario pre-llena hora inicio y hora fin con diferencia de 5 min | f+ |
| FN4.4-CP-004 | FN4.4-VL-001, FN4.4-TD-003, FN4.4-TS-005 | Temporizador: 1 segundo; detiene | Se pre-llena hora con duración mínima de 1 segundo | f+ |
| FN4.4-CP-005 | FN4.4-VL-002, FN4.4-TD-003, FN4.4-TS-005 | Temporizador: 120 minutos; detiene | Se pre-llena hora con duración máxima de 120 minutos | f+ |
| FN4.4-CP-006 | FN4.4-PE-002, FN4.4-TS-003, FN4.4-TS-004 | Temporizador: pausa en 2 min, reanuda | Temporizador pausa y continúa desde mismo punto | f+ |
| FN4.4-CP-007 | FN4.4-PE-002, FN4.4-VL-004, FN4.4-TS-006 | Temporizador: 10 minutos, detiene; clic reiniciar | Temporizador reset a 00:00 para nueva sesión | f+ |
| FN4.4-CP-008 | FN4.4-PE-001, FN4.4-PE-003, FN4.4-TD-001 | Bebé seleccionado; tipo pecho; inicia temporizador | Temporizador inicia correctamente para tipo pecho | f+ |
| FN4.4-CP-009 | FN4.4-PE-001, FN4.4-PE-003, FN4.4-TD-005 | Tipo: Sólidos (no aplicable a temporizador) | Opción de temporizador no disponible para este tipo | f- |
| FN4.4-CP-010 | FN4.4-PE-002, FN4.4-TD-002, FN4.4-VL-004 | Múltiples reinicios durante sesión | Sistema permite reiniciar ilimitadamente sin errores | f+ |

#### 4.2.15. Registrar Extracción de Leche

| Campo | Valor |
|--------|--------|
| ID | CPF-015 |
| Funcionalidad | Registro de sesión de extracción de leche |
| Descripcion | Verifica que el usuario pueda registrar una sesión de extracción de leche materna especificando hora de inicio, hora de fin y cantidad extraída, validando que la hora de fin sea posterior a la de inicio, que la cantidad no sea negativa y que el registro quede correctamente asociado al bebé seleccionado. |
| Requisito asociado | RF-004.5 |
| Precondiciones | El usuario debe estar autenticado, debe existir al menos un bebé registrado en el sistema y el usuario debe tener acceso al formulario de registro de extracción. |
| Datos de entrada | Hora de inicio, hora de fin, cantidad extraída (ml u oz). |
| Pasos de ejecucion | 1. Ingresar al sistema.<br>2. Autenticarse.<br>3. Seleccionar un bebé.<br>4. Acceder al formulario de registro de extracción.<br>5. Ingresar hora de inicio y hora de fin.<br>6. Ingresar cantidad extraída.<br>7. Guardar registro.<br>8. Verificar que el registro queda asociado al bebé seleccionado. |
| Tecnicas de prueba | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión. |
| Prioridad | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.5-PE-001 | Hora de inicio | Fecha/hora válida anterior a la hora de fin | Formato inválido o campo vacío |
| FN4.5-PE-002 | Hora de fin | Fecha/hora válida posterior a la hora de inicio | Hora anterior o igual a la de inicio |
| FN4.5-PE-003 | Cantidad | Número decimal mayor o igual a cero | Número negativo o valor no numérico |
| FN4.5-PE-004 | Bebé seleccionado | Un bebé válido seleccionado | Sin bebé seleccionado |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.5-VL-001 | Cantidad mínima | 0 (cero exacto) | Cualquier valor negativo | El sistema permite cero como valor mínimo absoluto |
| FN4.5-VL-002 | Duración mínima | Fin = Inicio + 1 minuto | Fin = Inicio (misma hora exacta) | El fin debe ser estrictamente posterior al inicio |
| FN4.5-VL-003 | Hora de inicio mínima | 00:00 | Anterior a 00:00 | Válido desde medianoche |
| FN4.5-VL-004 | Hora de fin máxima | 23:59 del mismo día o posterior | Anterior al inicio | Sin tope máximo de duración definido por el sistema |
| FN4.5-VL-005 | Solapamiento | Sesiones con bloques de tiempo no coincidentes | Dos sesiones del mismo bebé solapadas en el mismo instante | El sistema rechaza solapamientos exactos |

**Tabla de Decisión**

| Cod. | Inicio válido | Fin válido | Fin > Inicio | Cantidad ≥ 0 | Bebé seleccionado | Acción del sistema |
|-------|--------------|------------|--------------|--------------|-------------------|-------------------|
| FN4.5-TD-001 | Sí | Sí | Sí | Sí | Sí | Guarda el registro de extracción asociado al bebé |
| FN4.5-TD-002 | No | Sí | N/A | Sí | Sí | Muestra error de formato en hora de inicio |
| FN4.5-TD-003 | Sí | No | N/A | Sí | Sí | Muestra error de formato en hora de fin |
| FN4.5-TD-004 | Sí | Sí | No | Sí | Sí | Muestra error "Hora de fin debe ser posterior a inicio" |
| FN4.5-TD-005 | Sí | Sí | Sí | No | Sí | Muestra error "La cantidad no puede ser negativa" |
| FN4.5-TD-006 | Sí | Sí | Sí | Sí | No | Muestra error "Debe seleccionar un bebé" |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.5-CP-001 | FN4.5-PE-001, FN4.5-PE-002, FN4.5-PE-003, FN4.5-PE-004, FN4.5-TD-001 | Inicio: 08:00, Fin: 08:20, Cantidad: 120, Bebé seleccionado | Se registra la sesión de extracción correctamente asociada al bebé | f+ |
| FN4.5-CP-002 | FN4.5-PE-003, FN4.5-VL-001, FN4.5-TD-001 | Inicio: 09:00, Fin: 09:15, Cantidad: 0 | Se registra la sesión con cantidad cero sin error | f+ |
| FN4.5-CP-003 | FN4.5-VL-002, FN4.5-TD-001 | Inicio: 10:00, Fin: 10:01 (duración 1 minuto) | Se registra la duración mínima válida correctamente | f+ |
| FN4.5-CP-004 | FN4.5-PE-002, FN4.5-TD-004 | Inicio: 10:00, Fin: 09:00 | Muestra error "Hora de fin debe ser posterior a inicio" | f- |
| FN4.5-CP-005 | FN4.5-VL-002, FN4.5-TD-004 | Inicio: 10:00, Fin: 10:00 (misma hora exacta) | Muestra error "Hora de fin debe ser posterior a inicio" | f- |
| FN4.5-CP-006 | FN4.5-PE-003, FN4.5-TD-005 | Inicio: 08:00, Fin: 08:20, Cantidad: -10 | Muestra error "La cantidad no puede ser negativa" | f- |
| FN4.5-CP-007 | FN4.5-PE-001, FN4.5-TD-002 | Hora de inicio con formato inválido (texto libre) | Muestra error de formato en hora de inicio | f- |
| FN4.5-CP-008 | FN4.5-PE-004, FN4.5-TD-006 | Sin bebé seleccionado; intenta registrar extracción | Muestra error "Debe seleccionar un bebé" | f- |
| FN4.5-CP-009 | FN4.5-VL-005, FN4.5-TD-001 | Dos sesiones del mismo bebé con bloques solapados en el mismo instante | El sistema rechaza el registro y muestra error de solapamiento | f- |
| FN4.5-CP-010 | FN4.5-PE-001, FN4.5-PE-002, FN4.5-PE-003, FN4.5-PE-004, FN4.5-TD-001 | Dos bebés; registra extracción en bebé A | El registro se asocia solo al bebé A, sin afectar al bebé B | f+ |

#### 4.2.16. Registrar Cambio de Pañal

| Campo | Valor |
|--------|--------|
| ID | CPF-016 |
| Funcionalidad | Registro de cambio de pañal |
| Descripción | Verifica que el usuario pueda registrar un cambio de pañal especificando la hora, el contenido (mojado, sucio o ambos), el color y una cantidad opcional, validando que al menos un tipo de contenido sea seleccionado y que el registro quede correctamente asociado al bebé seleccionado. |
| Requisito asociado | RF-004.6 |
| Precondiciones | El usuario debe estar autenticado, debe existir al menos un bebé registrado en el sistema y el usuario debe tener acceso al formulario de registro de cambio de pañal. |
| Datos de entrada | Hora del cambio, contenido (Wet, Solid o ambos), color (Black, Brown, Green, Yellow), cantidad (opcional). |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse.<br>3. Seleccionar un bebé.<br>4. Acceder al formulario de registro de cambio de pañal.<br>5. Ingresar hora del cambio.<br>6. Seleccionar contenido.<br>7. Seleccionar color si aplica.<br>8. Ingresar cantidad si aplica.<br>9. Guardar registro.<br>10. Verificar que el registro queda asociado al bebé seleccionado. |
| Técnicas de prueba | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión. |
| Prioridad | Alta |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.6-PE-001 | Hora del cambio | Fecha/hora válida no futura | Formato inválido o campo vacío |
| FN4.6-PE-002 | Contenido | Al menos uno de Wet o Solid seleccionado | Ninguno seleccionado |
| FN4.6-PE-003 | Color | Una opción seleccionada (Black, Brown, Green, Yellow) o ninguna | Valor fuera de las opciones definidas |
| FN4.6-PE-004 | Amount | Campo vacío o número cualquiera | Valor no numérico |
| FN4.6-PE-005 | Bebé seleccionado | Un bebé válido seleccionado | Sin bebé seleccionado |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.6-VL-001 | Hora mínima | 00:00 | Anterior a 00:00 | Válido desde medianoche |
| FN4.6-VL-002 | Hora máxima | Hora actual del sistema | Hora futura | El sistema no permite registrar cambios en el futuro |
| FN4.6-VL-003 | Amount mínimo | 0 o campo vacío | N/A | El sistema acepta vacío y valores negativos sin validación — ausencia de restricción de negocio |
| FN4.6-VL-004 | Combinación de contenido mínima | Un checkbox marcado (Wet o Solid) | Ningún checkbox marcado | Al menos uno debe estar activo |

**Tabla de Decisión**

| Cod. | Hora válida | Wet | Solid | Color seleccionado | Bebé seleccionado | Acción del sistema |
|-------|------------|-----|-------|-------------------|-------------------|-------------------|
| FN4.6-TD-001 | Sí | Sí | No | Opcional | Sí | Guarda registro con contenido Wet asociado al bebé |
| FN4.6-TD-002 | Sí | No | Sí | Opcional | Sí | Guarda registro con contenido Solid asociado al bebé |
| FN4.6-TD-003 | Sí | Sí | Sí | Opcional | Sí | Guarda registro con ambos contenidos asociado al bebé |
| FN4.6-TD-004 | Sí | No | No | Opcional | Sí | Sistema permite guardar sin contenido seleccionado — ausencia de validación de negocio |
| FN4.6-TD-005 | No | Sí | No | Opcional | Sí | Muestra error de formato en hora del cambio |
| FN4.6-TD-006 | Sí | Sí | No | Opcional | No | Muestra error "Debe seleccionar un bebé" |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.6-CP-001 | FN4.6-PE-001, FN4.6-PE-002, FN4.6-PE-005, FN4.6-TD-001 | Hora: 05:22, Wet: marcado, Solid: desmarcado, Bebé seleccionado | Se registra cambio con contenido Wet asociado al bebé | f+ |
| FN4.6-CP-002 | FN4.6-PE-001, FN4.6-PE-002, FN4.6-PE-005, FN4.6-TD-002 | Hora: 05:22, Wet: desmarcado, Solid: marcado, Bebé seleccionado | Se registra cambio con contenido Solid asociado al bebé | f+ |
| FN4.6-CP-003 | FN4.6-PE-001, FN4.6-PE-002, FN4.6-PE-005, FN4.6-TD-003 | Hora: 05:22, Wet: marcado, Solid: marcado, Bebé seleccionado | Se registra cambio con ambos contenidos asociado al bebé | f+ |
| FN4.6-CP-004 | FN4.6-PE-003, FN4.6-TD-001 | Hora: 05:22, Wet: marcado, Color: Yellow, Bebé seleccionado | Se registra cambio con color Yellow correctamente | f+ |
| FN4.6-CP-005 | FN4.6-PE-004, FN4.6-VL-003, FN4.6-TD-001 | Hora: 05:22, Wet: marcado, Amount: vacío, Bebé seleccionado | Se registra el cambio sin amount sin error | f+ |
| FN4.6-CP-006 | FN4.6-PE-004, FN4.6-VL-003, FN4.6-TD-001 | Hora: 05:22, Wet: marcado, Amount: -6, Bebé seleccionado | El sistema acepta el valor negativo sin error — comportamiento observado | f+ |
| FN4.6-CP-007 | FN4.6-PE-002, FN4.6-VL-004, FN4.6-TD-004 | Hora: 05:22, Wet: desmarcado, Solid: desmarcado, Bebé seleccionado | El sistema rechaza el registro sin contenido | f- |
| FN4.6-CP-008 | FN4.6-PE-001, FN4.6-TD-005 | Hora con formato inválido, Wet: marcado, Bebé seleccionado | Muestra error de formato en hora del cambio | f- |
| FN4.6-CP-009 | FN4.6-VL-002, FN4.6-TD-005 | Hora futura, Wet: marcado, Bebé seleccionado | Muestra error "La hora no puede ser futura" | f- |
| FN4.6-CP-010 | FN4.6-PE-005, FN4.6-TD-006 | Sin bebé seleccionado; intenta registrar cambio | Muestra error "Debe seleccionar un bebé" | f- |
| FN4.6-CP-011 | FN4.6-PE-001, FN4.6-PE-002, FN4.6-PE-005, FN4.6-TD-001 | Dos bebés; registra cambio en bebé A | El registro se asocia solo al bebé A, sin afectar al bebé B | f+ |

#### 4.2.17. Registrar Sesion de Tummy Time

| Campo | Valor |
|--------|--------|
| ID | CPF-017 |
| Funcionalidad | Registro de sesión de Tummy Time |
| Descripción | Verifica que el usuario pueda registrar manualmente una sesión de Tummy Time indicando hora de inicio y fin, validando que la hora de fin sea posterior a la de inicio, permitiendo agregar notas y asociando correctamente el registro al bebé seleccionado. Incluye también el inicio y detención mediante temporizador. |
| Requisito asociado | RF-004.7 (asociado a RF-004.11, RF-005.1) |
| Precondiciones | El usuario debe estar autenticado, debe existir un bebé seleccionado, y debe tener acceso al formulario de registro de Tummy Time. |
| Datos de entrada | Hora de inicio, hora de fin, notas opcionales. |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse.<br>3. Seleccionar un bebé.<br>4. Acceder al formulario de registro de Tummy Time.<br>5. Ingresar hora de inicio y fin.<br>6. Añadir notas si aplica.<br>7. Guardar registro.<br>8. Verificar que se asocia al bebé seleccionado. |
| Técnicas de prueba | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión. |
| Prioridad | Baja |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.7-PE-001 | Hora de inicio | Hora válida (00:00 – 23:59) | Hora fuera de rango o formato inválido |
| FN4.7-PE-002 | Hora de fin | Hora válida posterior a hora inicio | Hora anterior o igual a inicio, o fuera de rango |
| FN4.7-PE-003 | Notas | Campo vacío u opcional con texto (0–500 caracteres) | Más de 500 caracteres |
| FN4.7-PE-004 | Bebé seleccionado | Un bebé válido seleccionado | Sin bebé seleccionado |
| FN4.7-PE-005 | Modo de registro | Manual o mediante temporizador | Registro sin hora de inicio ni temporizador activo |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.7-VL-001 | Duración mínima | 1 minuto | 0 minutos | Debe haber al menos 1 minuto de diferencia |
| FN4.7-VL-002 | Duración máxima | 120 minutos (2 horas) | Mayor a 120 minutos | Tiempo clínicamente recomendado no supera 2 h diarias |
| FN4.7-VL-003 | Hora inicio mínima | 00:00 | Anterior a 00:00 | Válido desde medianoche |
| FN4.7-VL-004 | Hora fin máxima | 23:59 | Posterior a 23:59 | Válido hasta antes de medianoche |
| FN4.7-VL-005 | Longitud de notas | 0–500 caracteres | Más de 500 caracteres | Limitar para no afectar base de datos |

**Tabla de Decisión**

| Cod. | Hora inicio válida | Hora fin válida | Fin > Inicio | Bebé seleccionado | Acción del sistema |
|-------|-------------------|-----------------|--------------|-------------------|-------------------|
| FN4.7-TD-001 | Sí | Sí | Sí | Sí | Guarda registro de Tummy Time asociado al bebé |
| FN4.7-TD-002 | No | Sí | N/A | Sí | Muestra error "Hora de inicio inválida" |
| FN4.7-TD-003 | Sí | No | N/A | Sí | Muestra error "Hora de fin inválida" |
| FN4.7-TD-004 | Sí | Sí | No | Sí | Muestra error "Hora de fin debe ser posterior a inicio" |
| FN4.7-TD-005 | Sí | Sí | Sí | No | Muestra error "Debe seleccionar un bebé" |
| FN4.7-TD-006 | — | — | — | Sí | Temporizador iniciado; al detener se guarda registro con duración calculada |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.7-CP-001 | FN4.7-PE-001, FN4.7-PE-002, FN4.7-PE-004, FN4.7-VL-001, FN4.7-TD-001 | Inicio: 10:00, Fin: 10:20, Bebé seleccionado | Se registra sesión de 20 min asociada al bebé correctamente | f+ |
| FN4.7-CP-002 | FN4.7-PE-001, FN4.7-PE-002, FN4.7-PE-003, FN4.7-PE-004, FN4.7-TD-001 | Inicio: 09:30, Fin: 10:00, Notas: "Bebé activo", Bebé seleccionado | Se registra sesión con nota asociada al bebé | f+ |
| FN4.7-CP-003 | FN4.7-PE-003, FN4.7-VL-005, FN4.7-TD-001 | Inicio: 11:00, Fin: 11:15, Notas: texto de 500 caracteres, Bebé seleccionado | Se registra con nota completa dentro del límite | f+ |
| FN4.7-CP-004 | FN4.7-VL-001, FN4.7-PE-001, FN4.7-PE-002, FN4.7-TD-001 | Inicio: 15:00, Fin: 15:01 (duración 1 minuto) | Se registra duración mínima de 1 minuto correctamente | f+ |
| FN4.7-CP-005 | FN4.7-VL-002, FN4.7-PE-001, FN4.7-PE-002, FN4.7-TD-001 | Inicio: 08:00, Fin: 10:00 (duración 120 min) | Se registra duración máxima válida de 120 minutos | f+ |
| FN4.7-CP-006 | FN4.7-PE-001, FN4.7-PE-002, FN4.7-TD-004 | Inicio: 10:00, Fin: 09:00 | Muestra error "Hora de fin debe ser posterior a inicio" | f- |
| FN4.7-CP-007 | FN4.7-PE-001, FN4.7-TD-002 | Hora inicio: 25:00 (inválida) | Muestra error de formato de hora inválido | f- |
| FN4.7-CP-008 | FN4.7-PE-004, FN4.7-TD-005 | Sin bebé seleccionado; intenta registrar sesión | Muestra error "Debe seleccionar un bebé" | f- |
| FN4.7-CP-009 | FN4.7-VL-005, FN4.7-PE-003, FN4.7-TD-001 | Notas con más de 500 caracteres | Rechaza o trunca nota con mensaje de límite | f- |
| FN4.7-CP-010 | FN4.7-PE-005, FN4.7-TD-006 | Iniciar temporizador; esperar 5 min; detener | Se guarda registro con duración calculada por temporizador | f+ |
| FN4.7-CP-011 | FN4.7-PE-001, FN4.7-PE-002, FN4.7-PE-004, FN4.7-TD-001 | Dos bebés; registra sesión en bebé A | Registro se asocia solo al bebé A, no afecta bebé B | f+ |
| FN4.7-CP-012 | FN4.7-VL-002, FN4.7-PE-001, FN4.7-PE-002 | Inicio: 08:00, Fin: 10:01 (> 120 min) | Muestra advertencia o rechazo por duración excesiva | f- |

#### 4.2.18. Registrar Peso, Altura, Perímetro Cefálico e IMC

| Campo | Valor |
|--------|--------|
| ID | CPF-018 |
| Funcionalidad | Registro de medidas de salud y crecimiento del bebé |
| Descripción | Verifica que el usuario pueda registrar mediciones periódicas de peso, altura y perímetro cefálico del bebé, que el sistema calcule correctamente el IMC y los percentiles (peso y altura), que se validen los rangos fisiológicos de cada campo, que se permita registrar la fecha de medición y observaciones adicionales, y que el registro quede asociado al bebé seleccionado. |
| Requisito asociado | RF-004.8 (asociado a RF-003.1, RF-005.1) |
| Precondiciones | El usuario debe estar autenticado, debe existir un bebé seleccionado con fecha de nacimiento registrada, y debe tener acceso al formulario de medidas de salud. |
| Datos de entrada | Peso (kg), altura (cm), perímetro cefálico (cm), fecha de medición, observaciones opcionales. |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse.<br>3. Seleccionar un bebé.<br>4. Acceder al formulario de medidas de salud.<br>5. Ingresar peso, altura y perímetro cefálico.<br>6. Seleccionar fecha de medición.<br>7. Añadir observaciones si aplica.<br>8. Guardar registro.<br>9. Verificar cálculo de IMC y percentiles.<br>10. Verificar que el registro se asocia al bebé seleccionado. |
| Técnicas de prueba | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión, Prueba de Cálculo/Fórmula. |
| Prioridad | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.8-PE-001 | Peso | Rango válido: 0.5 – 30 kg (decimal con hasta 2 cifras) | Valor fuera de rango, negativo o formato no numérico |
| FN4.8-PE-002 | Altura | Rango válido: 30 – 130 cm (decimal con hasta 1 cifra) | Valor fuera de rango, negativo o formato no numérico |
| FN4.8-PE-003 | Perímetro cefálico | Rango válido: 25 – 55 cm (decimal con hasta 1 cifra) | Valor fuera de rango, negativo o formato no numérico |
| FN4.8-PE-004 | Fecha de medición | Fecha válida ≤ fecha actual | Fecha futura o formato inválido |
| FN4.8-PE-005 | Observaciones | Campo vacío u opcional con texto (0–500 caracteres) | Más de 500 caracteres |
| FN4.8-PE-006 | Bebé seleccionado | Un bebé válido con fecha de nacimiento registrada | Sin bebé seleccionado o bebé sin fecha de nacimiento |
| FN4.8-PE-007 | Campos de medición opcionales | Al menos peso O altura ingresados | Todos los campos de medición vacíos |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.8-VL-001 | Peso mínimo | 0.5 kg | 0.49 kg / 0 kg | Límite inferior fisiológico para recién nacido prematuro |
| FN4.8-VL-002 | Peso máximo | 30 kg | 30.01 kg | Límite superior orientativo para niños hasta ~10 años |
| FN4.8-VL-003 | Altura mínima | 30 cm | 29.9 cm | Límite inferior fisiológico orientativo |
| FN4.8-VL-004 | Altura máxima | 130 cm | 130.1 cm | Límite superior orientativo para niños hasta ~10 años |
| FN4.8-VL-005 | Perímetro cefálico mínimo | 25 cm | 24.9 cm | Límite inferior fisiológico |
| FN4.8-VL-006 | Perímetro cefálico máximo | 55 cm | 55.1 cm | Límite superior fisiológico |
| FN4.8-VL-007 | Fecha de medición | Fecha actual (hoy) | Fecha mañana o posterior | No se permiten mediciones futuras |
| FN4.8-VL-008 | Longitud observaciones | 0–500 caracteres | 501 caracteres | Limitar para no afectar base de datos |
| FN4.8-VL-009 | Precisión peso | 2 decimales (ej. 7.35 kg) | 3 o más decimales | Redondeo o rechazo esperado |

**Tabla de Decisión**

| Cod. | Peso válido | Altura válida | PC válido | Bebé sel. | Acción del sistema |
|-------|------------|---------------|------------|-----------|-------------------|
| FN4.8-TD-001 | Sí | Sí | Sí | Sí | Guarda registro; calcula IMC y percentiles; los muestra al usuario |
| FN4.8-TD-002 | Sí | Sí | No | Sí | Guarda registro sin perímetro cefálico; calcula IMC y percentiles |
| FN4.8-TD-003 | Sí | No | — | Sí | Guarda solo peso; no calcula IMC; muestra advertencia de campos incompletos |
| FN4.8-TD-004 | No | Sí | — | Sí | Guarda solo altura; no calcula IMC; muestra advertencia de campos incompletos |
| FN4.8-TD-005 | No | No | — | Sí | Muestra error "Debe ingresar al menos peso o altura" |
| FN4.8-TD-006 | — | — | — | No | Muestra error "Debe seleccionar un bebé" |
| FN4.8-TD-007 | Sí (fuera de rango) | — | — | Sí | Muestra error de validación "Peso fuera del rango válido" |
| FN4.8-TD-008 | — | Sí (fuera de rango) | — | Sí | Muestra error de validación "Altura fuera del rango válido" |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.8-CP-001 | FN4.8-PE-001, FN4.8-PE-002, FN4.8-PE-003, FN4.8-PE-004, FN4.8-PE-006, FN4.8-TD-001 | Peso: 7.5 kg, Altura: 68 cm, PC: 42 cm, Fecha: hoy, Bebé seleccionado | Registro guardado; IMC y percentiles calculados y mostrados correctamente | f+ |
| FN4.8-CP-002 | FN4.8-PE-001, FN4.8-PE-002, FN4.8-PE-006, FN4.8-TD-002 | Peso: 8.0 kg, Altura: 70 cm, sin PC, Bebé seleccionado | Registro guardado sin PC; IMC y percentiles calculados | f+ |
| FN4.8-CP-003 | FN4.8-PE-001, FN4.8-PE-006, FN4.8-TD-003 | Solo Peso: 6.5 kg, sin altura ni PC, Bebé seleccionado | Se guarda solo peso; sistema advierte que IMC no puede calcularse | f+ |
| FN4.8-CP-004 | FN4.8-PE-007, FN4.8-TD-005 | Todos los campos de medición vacíos, Bebé seleccionado | Muestra error "Debe ingresar al menos peso o altura" | f- |
| FN4.8-CP-005 | FN4.8-VL-001, FN4.8-TD-001 | Peso: 0.5 kg (mínimo), Altura: 35 cm, Bebé seleccionado | Registro guardado con peso mínimo válido; IMC calculado | f+ |
| FN4.8-CP-006 | FN4.8-VL-002, FN4.8-TD-001 | Peso: 30 kg (máximo), Altura: 120 cm, Bebé seleccionado | Registro guardado con peso máximo válido | f+ |
| FN4.8-CP-007 | FN4.8-VL-001, FN4.8-TD-007 | Peso: 0.4 kg (fuera de rango mínimo) | Muestra error "Peso fuera del rango válido (0.5 – 30 kg)" | f- |
| FN4.8-CP-008 | FN4.8-VL-002, FN4.8-TD-007 | Peso: 30.5 kg (fuera de rango máximo) | Muestra error "Peso fuera del rango válido (0.5 – 30 kg)" | f- |
| FN4.8-CP-009 | FN4.8-VL-004, FN4.8-TD-008 | Altura: 131 cm (fuera de rango) | Muestra error "Altura fuera del rango válido (30 – 130 cm)" | f- |
| FN4.8-CP-010 | FN4.8-VL-005, FN4.8-VL-006, FN4.8-TD-001 | PC: 25 cm (mínimo) y PC: 55 cm (máximo) en pruebas separadas | Ambos registros guardados correctamente dentro del límite | f+ |
| FN4.8-CP-011 | FN4.8-PE-004, FN4.8-VL-007 | Fecha de medición: mañana (fecha futura) | Muestra error "La fecha de medición no puede ser futura" | f- |
| FN4.8-CP-012 | FN4.8-PE-005, FN4.8-VL-008 | Observaciones: texto de 500 caracteres, resto válido | Registro guardado con observación completa dentro del límite | f+ |
| FN4.8-CP-013 | FN4.8-PE-005, FN4.8-VL-008 | Observaciones: texto de 501 caracteres | Rechaza o trunca nota con mensaje de límite | f- |
| FN4.8-CP-014 | FN4.8-PE-006, FN4.8-TD-006 | Sin bebé seleccionado; intenta guardar registro | Muestra error "Debe seleccionar un bebé" | f- |
| FN4.8-CP-015 | FN4.8-RC-001, FN4.8-PE-001, FN4.8-PE-002 | Peso: 7.5 kg, Altura: 68 cm → IMC esperado ≈ 16.21 | IMC calculado y mostrado con valor correcto (±0.01) | f+ |
| FN4.8-CP-016 | FN4.8-RC-002, FN4.8-RC-003 | Peso y altura válidos; bebé con fecha de nacimiento y sexo registrados | Percentiles de peso y altura calculados y mostrados correctamente | f+ |
| FN4.8-CP-017 | FN4.8-VL-009, FN4.8-PE-001 | Peso: 7.123 kg (3 decimales) | Sistema redondea a 2 decimales o muestra mensaje de precisión | f- |
| FN4.8-CP-018 | FN4.8-PE-001, FN4.8-PE-002, FN4.8-PE-004, FN4.8-TD-001 | Dos bebés; registra medidas en bebé A | Registro se asocia solo al bebé A, no afecta bebé B | f+ |

#### 4.2.19. Administración de medicamentos

| Campo | Valor |
|--------|--------|
| ID | CPF-019 |
| Funcionalidad | Administración de medicamentos |
| Descripción | Verifica que el sistema permita registrar correctamente la administración de medicamentos a un bebé, incluyendo nombre del medicamento, dosis administrada, fecha/hora de administración y configuración opcional de repetición. |
| Requisito asociado | RF-004.9 |
| Precondiciones | El usuario debe estar autenticado, debe existir un bebé seleccionado y el usuario debe encontrarse en la sección de registro de medicamentos. |
| Datos de entrada | Nombre del medicamento, dosis administrada, fecha/hora de administración y configuración de repetición (opcional). |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse con un usuario válido.<br>3. Seleccionar un bebé.<br>4. Acceder al módulo de medicamentos.<br>5. Registrar el nombre del medicamento.<br>6. Registrar la dosis.<br>7. Registrar la fecha y hora de administración.<br>8. Configurar la repetición si corresponde.<br>9. Guardar el registro. |
| Técnicas de prueba | Partición de Equivalencia, Análisis de Valores Límite y Tabla de Decisión. |
| Prioridad | Alta |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.9-PE-001 | Medicamento | Nombre de medicamento registrado y no vacío | Campo vacío |
| FN4.9-PE-002 | Dosis | Valor numérico mayor a 0 | Valor vacío, cero o negativo |
| FN4.9-PE-003 | Fecha/Hora | Fecha y hora válidas | Fecha u hora inexistente |
| FN4.9-PE-004 | Repetición | Frecuencia válida seleccionada | Frecuencia inválida |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.9-VL-001 | Nombre del medicamento | 1 carácter | 0 caracteres | El nombre no debe estar vacío |
| FN4.9-VL-002 | Dosis | 1 unidad | 0 unidades | La dosis debe ser mayor a cero |
| FN4.9-VL-003 | Fecha/Hora | Fecha actual válida | Fecha inexistente | Debe registrarse una fecha válida |
| FN4.9-VL-004 | Repetición | 1 intervalo válido | 0 intervalos válidos | La repetición es opcional, pero si existe debe ser válida |

**Tabla de Decisión**

| Cod. | Medicamento | Dosis | Fecha/Hora | Repetición | Acción del sistema |
|-------|------------|--------|------------|------------|-------------------|
| FN4.9-TD-001 | Válido | Válida | Válida | No configurada | Guarda correctamente el registro |
| FN4.9-TD-002 | Válido | Válida | Válida | Configurada | Guarda el registro y programa repetición |
| FN4.9-TD-003 | Vacío | Válida | Válida | No configurada | No guarda el registro |
| FN4.9-TD-004 | Válido | Inválida | Válida | No configurada | No guarda el registro |
| FN4.9-TD-005 | Válido | Válida | Inválida | No configurada | No guarda el registro |
| FN4.9-TD-006 | Vacío | Inválida | Inválida | Configurada | No guarda el registro |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.9-CP-001 | FN4.9-PE-001, FN4.9-PE-002, FN4.9-PE-003, FN4.9-TD-001, FN4.9-VL-001, FN4.9-VL-002 | Medicamento: "Paracetamol"; Dosis: "5 ml"; Fecha: válida; Sin repetición | El sistema registra correctamente el medicamento | f+ |
| FN4.9-CP-002 | FN4.9-PE-004, FN4.9-TD-002, FN4.9-VL-004 | Medicamento: "Amoxicilina"; Dosis: "10 ml"; Fecha válida; Repetición cada 8 horas | El sistema registra el medicamento y programa la repetición | f+ |
| FN4.9-CP-003 | FN4.9-TD-003, FN4.9-VL-001 | Medicamento vacío; Dosis válida; Fecha válida | El sistema no permite guardar el registro | f- |
| FN4.9-CP-004 | FN4.9-TD-004, FN4.9-VL-002 | Medicamento válido; Dosis: 0 ml; Fecha válida | El sistema no permite guardar el registro | f- |
| FN4.9-CP-005 | FN4.9-TD-005, FN4.9-VL-003 | Medicamento válido; Dosis válida; Fecha inválida | El sistema no permite guardar el registro | f- |
| FN4.9-CP-006 | FN4.9-TD-006 | Medicamento vacío; Dosis inválida; Fecha inválida; Repetición configurada | El sistema rechaza completamente el registro | f- |

#### 4.2.20. Registro de temperatura

| Campo | Valor |
|--------|--------|
| ID | CPF-020 |
| Funcionalidad | Registro de temperatura |
| Descripción | Verifica que el sistema permita registrar correctamente la temperatura corporal del bebé, incluyendo el valor de temperatura, fecha y hora del registro, así como observaciones opcionales. |
| Requisito asociado | RF-004.10 |
| Precondiciones | El usuario debe estar autenticado, debe existir un bebé seleccionado y el usuario debe encontrarse en la sección de registro de temperatura. |
| Datos de entrada | Valor de temperatura, fecha y hora del registro y observaciones (opcional). |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse con un usuario válido.<br>3. Seleccionar un bebé.<br>4. Acceder al módulo de temperatura.<br>5. Registrar el valor de temperatura.<br>6. Registrar la fecha y hora.<br>7. Ingresar observaciones si corresponde.<br>8. Guardar el registro. |
| Técnicas de prueba | Partición de Equivalencia y Análisis de Valores Límite. |
| Prioridad | Alta |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.10-PE-001 | Temperatura | Valor numérico válido de temperatura | Campo vacío o valor no numérico |
| FN4.10-PE-002 | Fecha/Hora | Fecha y hora válidas | Fecha u hora inexistente o vacía |
| FN4.10-PE-003 | Observaciones | Campo vacío o texto válido | Caracteres no admitidos por el sistema |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.10-VL-001 | Temperatura | 35.0 °C | 34.9 °C | Temperaturas inferiores al rango esperado deben validarse adecuadamente |
| FN4.10-VL-002 | Temperatura | 42.0 °C | 42.1 °C | Temperaturas superiores al rango esperado deben validarse adecuadamente |
| FN4.10-VL-003 | Observaciones | 1 carácter | 0 caracteres obligatorios | Las observaciones son opcionales y pueden quedar vacías |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.10-CP-001 | FN4.10-PE-001, FN4.10-PE-002, FN4.10-VL-001 | Temperatura: 36.5 °C; Fecha válida; Observación: "Sin novedades" | El sistema registra correctamente la temperatura | f+ |
| FN4.10-CP-002 | FN4.10-PE-001, FN4.10-PE-002, FN4.10-VL-002 | Temperatura: 38.2 °C; Fecha válida; Observación: "Fiebre moderada" | El sistema registra correctamente la temperatura | f+ |
| FN4.10-CP-003 | FN4.10-PE-001 | Temperatura vacía; Fecha válida | El sistema no permite guardar el registro | f- |
| FN4.10-CP-004 | FN4.10-PE-002 | Temperatura: 36.5 °C; Fecha vacía | El sistema no permite guardar el registro | f- |
| FN4.10-CP-005 | FN4.10-VL-001 | Temperatura: 35.0 °C; Fecha válida | El sistema registra correctamente el valor límite inferior | f+ |
| FN4.10-CP-006 | FN4.10-VL-002 | Temperatura: 42.0 °C; Fecha válida | El sistema registra correctamente el valor límite superior | f+ |

#### 4.2.21. Gestión de temporizadores en vivo

| Campo | Valor |
|--------|--------|
| ID | CPF-021 |
| Funcionalidad | Gestión de temporizadores en vivo |
| Descripción | Verifica que el sistema permita iniciar, pausar, reanudar y finalizar temporizadores asociados a actividades del bebé, así como convertir dichos temporizadores en registros de actividad. |
| Requisito asociado | RF-004.11 |
| Precondiciones | El usuario debe estar autenticado, debe existir un bebé seleccionado y el usuario debe encontrarse en la sección de temporizadores. |
| Datos de entrada | Temporizador a iniciar, bebé asociado, duración registrada y acciones de pausa, reanudación y finalización. |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse con un usuario válido.<br>3. Seleccionar un bebé.<br>4. Acceder al módulo de temporizadores.<br>5. Iniciar un temporizador.<br>6. Pausar o reanudar el temporizador según corresponda.<br>7. Finalizar el temporizador.<br>8. Guardar la actividad generada. |
| Técnicas de prueba | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión y Transición de Estados. |
| Prioridad | Alta |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.11-PE-001 | Temporizador | Temporizador iniciado correctamente | Temporizador no iniciado |
| FN4.11-PE-002 | Bebé asociado | Existe un bebé asociado al temporizador | No existe bebé asociado |
| FN4.11-PE-003 | Duración | Tiempo registrado mayor a 0 | Tiempo igual a 0 o negativo |
| FN4.11-PE-004 | Conversión a actividad | Temporizador finalizado y convertido correctamente | Conversión no realizada |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.11-VL-001 | Duración | 1 segundo | 0 segundos | Debe existir tiempo registrado |
| FN4.11-VL-002 | Temporizadores activos | 1 temporizador activo | 0 temporizadores activos después de iniciarlo | Debe existir al menos uno tras iniciar |
| FN4.11-VL-003 | Bebé asociado | 1 bebé asociado | 0 bebés asociados | Todo temporizador debe pertenecer a un bebé |

**Tabla de Decisión**

| Cod. | Temporizador iniciado | Bebé asociado | Temporizador finalizado | Acción del sistema |
|-------|----------------------|----------------|------------------------|-------------------|
| FN4.11-TD-001 | Sí | Sí | No | Mantiene temporizador activo |
| FN4.11-TD-002 | Sí | Sí | Sí | Convierte el temporizador en actividad |
| FN4.11-TD-003 | Sí | No | No | No permite continuar |
| FN4.11-TD-004 | No | Sí | No | No inicia temporizador |
| FN4.11-TD-005 | No | No | No | No ejecuta ninguna acción |

**Transición de Estados**

| Cod. | Estado inicial | Evento | Estado final | Resultado esperado |
|-------|----------------|---------|--------------|-------------------|
| FN4.11-TS-001 | Inactivo | Iniciar temporizador | Activo | El sistema inicia el conteo |
| FN4.11-TS-002 | Activo | Pausar temporizador | Pausado | El conteo se detiene temporalmente |
| FN4.11-TS-003 | Pausado | Reanudar temporizador | Activo | El conteo continúa |
| FN4.11-TS-004 | Activo | Finalizar temporizador | Finalizado | El sistema detiene el conteo |
| FN4.11-TS-005 | Finalizado | Guardar actividad | Actividad registrada | Se genera el registro correspondiente |

<img width="810" height="505" alt="image" src="https://github.com/user-attachments/assets/cbaf9063-6bde-48b9-96e1-ba4267b1893f" />

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.11-CP-001 | FN4.11-PE-001, FN4.11-PE-002, FN4.11-TD-001, FN4.11-TS-001 | Bebé seleccionado; iniciar temporizador | El temporizador inicia correctamente | f+ |
| FN4.11-CP-002 | FN4.11-TD-002, FN4.11-TS-004, FN4.11-TS-005 | Temporizador finalizado correctamente | El sistema genera la actividad asociada | f+ |
| FN4.11-CP-003 | FN4.11-PE-002, FN4.11-TD-003 | Iniciar temporizador sin bebé asociado | El sistema no permite continuar | f- |
| FN4.11-CP-004 | FN4.11-VL-001 | Temporizador de 1 segundo | El sistema registra correctamente el tiempo mínimo válido | f+ |
| FN4.11-CP-005 | FN4.11-VL-001 | Temporizador de 0 segundos | El sistema rechaza el registro | f- |
| FN4.11-CP-006 | FN4.11-TS-002 | Temporizador activo; pausar | El sistema cambia al estado pausado | f+ |
| FN4.11-CP-007 | FN4.11-TS-003 | Temporizador pausado; reanudar | El sistema continúa el conteo | f+ |

#### 4.2.22. Gestión de notas diarias

| Campo | Valor |
|--------|--------|
| ID | CPF-022 |
| Funcionalidad | Gestión de notas diarias |
| Descripción | Verifica que el sistema permita registrar notas diarias relacionadas con el bebé, incluyendo texto descriptivo, fotografías opcionales y fecha/hora del registro. |
| Requisito asociado | RF-004.12 |
| Precondiciones | El usuario debe estar autenticado, debe existir un bebé seleccionado y el usuario debe encontrarse en la sección de notas diarias. |
| Datos de entrada | Contenido de la nota, fotografía (opcional) y fecha/hora del registro. |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse con un usuario válido.<br>3. Seleccionar un bebé.<br>4. Acceder al módulo de notas diarias.<br>5. Ingresar el contenido de la nota.<br>6. Adjuntar una fotografía si corresponde.<br>7. Registrar fecha y hora.<br>8. Guardar la nota. |
| Técnicas de prueba | Partición de Equivalencia y Análisis de Valores Límite. |
| Prioridad | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.12-PE-001 | Nota | Texto ingresado correctamente | Campo vacío |
| FN4.12-PE-002 | Fotografía | Imagen válida adjuntada o campo vacío | Archivo no permitido |
| FN4.12-PE-003 | Fecha/Hora | Fecha y hora válidas | Fecha u hora inexistente |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.12-VL-001 | Nota | 1 carácter | 0 caracteres | La nota no debe estar vacía |
| FN4.12-VL-002 | Fotografía | 1 imagen válida | Archivo inválido | La fotografía es opcional |
| FN4.12-VL-003 | Fecha/Hora | Fecha actual válida | Fecha inexistente | Debe registrarse una fecha válida |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.12-CP-001 | FN4.12-PE-001, FN4.12-PE-003, FN4.12-VL-001 | Nota: "Durmió bien toda la noche"; Fecha válida | El sistema registra correctamente la nota | f+ |
| FN4.12-CP-002 | FN4.12-PE-001, FN4.12-PE-002 | Nota válida; Fotografía adjunta válida | El sistema registra la nota con la imagen asociada | f+ |
| FN4.12-CP-003 | FN4.12-PE-001 | Nota vacía; Fecha válida | El sistema no permite guardar la nota | f- |
| FN4.12-CP-004 | FN4.12-PE-002 | Nota válida; Archivo no permitido | El sistema rechaza el archivo adjunto | f- |
| FN4.12-CP-005 | FN4.12-PE-003 | Nota válida; Fecha inválida | El sistema no permite guardar la nota | f- |
| FN4.12-CP-006 | FN4.12-VL-001 | Nota de 1 carácter; Fecha válida | El sistema registra correctamente el valor mínimo permitido | f+ |

#### 4.2.23. Sistema de etiquetado (Tags)

| Campo | Valor |
|---------|---------|
| ID | CPF-023 |
| Funcionalidad | Sistema de etiquetado (Tags) |
| Descripción | Verifica que el sistema permita crear etiquetas personalizadas, asignarles un color y asociarlas correctamente a las actividades registradas del bebé. |
| Requisito asociado | RF-004.13 |
| Precondiciones | El usuario debe estar autenticado, debe existir un bebé seleccionado y el usuario debe encontrarse en la sección de etiquetas. |
| Datos de entrada | Nombre de la etiqueta, color de la etiqueta y actividad a asociar. |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse con un usuario válido.<br>3. Seleccionar un bebé.<br>4. Acceder al módulo de etiquetas.<br>5. Crear una nueva etiqueta.<br>6. Asignar un nombre.<br>7. Seleccionar un color.<br>8. Asociar la etiqueta a una actividad.<br>9. Guardar los cambios. |
| Técnicas de prueba | Partición de Equivalencia, Análisis de Valores Límite y Tabla de Decisión. |
| Prioridad | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|-------|--------|--------------|-----------------|
| FN4.13-PE-001 | Nombre de etiqueta | Nombre registrado y no vacío | Campo vacío |
| FN4.13-PE-002 | Color | Color válido seleccionado | Color no seleccionado |
| FN4.13-PE-003 | Actividad asociada | Actividad existente seleccionada | Actividad inexistente o no seleccionada |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|-------|--------|---------------|------------------|-------------|
| FN4.13-VL-001 | Nombre de etiqueta | 1 carácter | 0 caracteres | El nombre no debe estar vacío |
| FN4.13-VL-002 | Color | 1 color seleccionado | 0 colores seleccionados | Debe existir un color asignado |
| FN4.13-VL-003 | Actividad asociada | 1 actividad seleccionada | 0 actividades seleccionadas | La etiqueta debe asociarse a una actividad |

**Tabla de Decisión**

| Cod. | Nombre válido | Color seleccionado | Actividad asociada | Acción del sistema |
|-------|---------------|---------------------|-------------------|-------------------|
| FN4.13-TD-001 | Sí | Sí | Sí | Crea y asocia correctamente la etiqueta |
| FN4.13-TD-002 | No | Sí | Sí | No crea la etiqueta |
| FN4.13-TD-003 | Sí | No | Sí | No crea la etiqueta |
| FN4.13-TD-004 | Sí | Sí | No | No crea la etiqueta |
| FN4.13-TD-005 | No | No | No | No ejecuta ninguna acción |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN4.13-CP-001 | FN4.13-PE-001, FN4.13-PE-002, FN4.13-PE-003, FN4.13-TD-001 | Etiqueta: "Urgente"; Color: Rojo; Actividad: Alimentación | El sistema crea y asocia correctamente la etiqueta | f+ |
| FN4.13-CP-002 | FN4.13-VL-001, FN4.13-TD-001 | Etiqueta: "A"; Color: Azul; Actividad: Sueño | El sistema registra correctamente el nombre mínimo permitido | f+ |
| FN4.13-CP-003 | FN4.13-TD-002, FN4.13-VL-001 | Etiqueta vacía; Color: Verde; Actividad: Pañal | El sistema no permite crear la etiqueta | f- |
| FN4.13-CP-004 | FN4.13-TD-003, FN4.13-VL-002 | Etiqueta: "Control"; Sin color seleccionado; Actividad: Alimentación | El sistema no permite crear la etiqueta | f- |
| FN4.13-CP-005 | FN4.13-TD-004, FN4.13-VL-003 | Etiqueta: "Importante"; Color: Amarillo; Sin actividad asociada | El sistema no permite crear la etiqueta | f- |
| FN4.13-CP-006 | FN4.13-TD-005 | Etiqueta vacía; Sin color; Sin actividad asociada | El sistema rechaza completamente la operación | f- |

#### 4.2.24. Generar gráficas de actividades y salud

| Campo | Valor |
|---------|---------|
| ID | CPF-025 |
| Funcionalidad | Generar gráficas de actividades y salud del bebé |
| Descripción | Visualiza gráficas estadísticas interactivas sobre el comportamiento y crecimiento del bebé. |
| Requisito asociado | RF-004.1, RF-004.3, RF-004.5, RF-004.6, RF-004.8, RF-004.9 |
| Precondiciones | El usuario debe estar autenticado, debe existir la conexión a la base de datos y el sistema debe tener acceso a los registros de actividades. |
| Datos de entrada | Registros de sueño, alimentación, cambio de pañal con fechas y duraciones; mediciones de peso, altura, perímetro cefálico; edad y sexo del bebé. |
| Pasos de ejecución | 1. Ingresar al sistema.<br>2. Autenticarse con un usuario válido.<br>3. Seleccionar un bebé.<br>4. Acceder a la sección de reportes/gráficas.<br>5. Seleccionar tipo de gráfica (actividades o crecimiento).<br>6. Especificar rango de fechas.<br>7. Generar gráfica.<br>8. Verificar que la gráfica se renderiza correctamente y muestra tendencias. |
| Técnicas de prueba | Partición de Equivalencia, Análisis de Valores Límite, Tabla de Decisión y Transición de Estados. |
| Prioridad | Media |

**Partición de Equivalencia**

| Cod. | Campo | Clase válida | Clase no válida |
|------|--------|-------------|----------------|
| FN5.1-PE-001 | Tipo de gráfica | Actividades (sueño, alimentación, pañales) o Crecimiento (peso, altura, perímetro cefálico) | Tipo de gráfica no disponible o inválido |
| FN5.1-PE-002 | Disponibilidad de datos | Existen registros de la métrica seleccionada en el período | No existen registros o están vacíos |
| FN5.1-PE-003 | Rango de fechas | Rango dentro de registros disponibles del bebé | Rango sin registros o fuera del historial |
| FN5.1-PE-004 | Sexo del bebé | Masculino o Femenino definido | Sexo no definido o desconocido |
| FN5.1-PE-005 | Datos de pertenencia | Todos los registros pertenecen al bebé seleccionado | Registros de otros bebés u usuarios |

**Análisis de Valores Límite**

| Cod. | Campo | Límite válido | Límite no válido | Observación |
|------|--------|--------------|----------------|------------|
| FN5.1-VL-001 | Cantidad de registros mínima | 1 registro | 0 registros | Con 0 registros no hay suficiente para gráfica significativa |
| FN5.1-VL-002 | Cantidad de registros máxima | 500+ registros | N/A | El sistema debe procesar sin degradación notable |
| FN5.1-VL-003 | Período de análisis | 1 día a 12 meses | Período menor a 1 día o mayor a 12 meses | Rango configurable según necesidad |
| FN5.1-VL-004 | Duración de actividad | Mínimo 1 minuto, máximo 24 horas | Valores negativos o mayores a 24 horas | El sistema no debe mostrar valores inválidos |
| FN5.1-VL-005 | Percentil calculado | Entre 0.1 y 99.9 | Fuera de este rango | Representa posición en distribución normal |

**Tabla de Decisión**

| Cod. | Sueño | Alimentación | Pañal | Temporizador activo | Acción del sistema |
|------|--------|-------------|--------|-------------------|-------------------|
| FN5.1-TD-001 | Sí (≥3) | Sí | Actividades | Sí | Genera gráfica de actividades con tendencias e intervalos |
| FN5.1-TD-002 | Sí (≥3) | Sí | Crecimiento | Sí | Calcula percentiles y genera gráfica de crecimiento |
| FN5.1-TD-003 | No (<3) | Sí | Cualquiera | Sí | Muestra mensaje: "Datos insuficientes para generar gráfica" |
| FN5.1-TD-004 | Sí | No | Cualquiera | Sí | Muestra mensaje: "No hay registros en el rango seleccionado" |
| FN5.1-TD-005 | Sí (≥3) | Sí | Crecimiento | Sí, sin sexo | Muestra solicitud para definir el sexo del bebé |
| FN5.1-TD-006 | Sí (≥3) | Sí | Cualquiera | No | Muestra únicamente los datos del bebé seleccionado |

**Transición de Estados**

| Cod. | Estado inicial | Evento | Estado final | Resultado esperado |
|------|----------------|---------|-------------|-------------------|
| FN5.1-TS-001 | Sin gráficas | Se selecciona tipo de gráfica y período | Gráfica en carga | Se muestra indicador de procesamiento |
| FN5.1-TS-002 | Gráfica en carga | Se completa el procesamiento | Gráfica renderizada | Se muestra gráfica interactiva con datos |
| FN5.1-TS-003 | Gráfica renderizada | Se cambia rango de fechas | Gráfica actualizada | La gráfica se recalcula con nuevo rango |
| FN5.1-TS-004 | Gráfica de actividades | Se cambia a gráfica de crecimiento | Nueva gráfica generada | Se muestra gráfica con percentiles de crecimiento |
| FN5.1-TS-005 | Gráfica visible | Se añade nuevo registro | Gráfica actualizada | La gráfica incluye el nuevo dato |

**Catálogo de Pruebas**

| #CP | Códigos de regla | Datos de entrada | Resultado esperado | Obs. |
|------|------------------|------------------|-------------------|------|
| FN5.1-CP-001 | FN5.1-PE-001, FN5.1-PE-002, FN5.1-PE-005, FN5.1-VL-001, FN5.1-TD-001, FN5.1-TS-001 | 10 registros de sueño en 7 días; período de 1 semana | Se genera gráfica interactiva mostrando patrones de sueño del bebé seleccionado | f+ |
| FN5.1-CP-002 | FN5.1-PE-001, FN5.1-PE-002, FN5.1-PE-005, FN5.1-VL-001, FN5.1-TD-002, FN5.1-TS-002 | 5 mediciones de peso en 3 meses; bebé con sexo definido | Se calcula percentil y genera gráfica de crecimiento con tendencia | f+ |
| FN5.1-CP-003 | FN5.1-PE-002, FN5.1-VL-001, FN5.1-TD-003 | Solo 2 registros de alimentación | Se muestra mensaje "Datos insuficientes para generar gráfica" | f- |
| FN5.1-CP-004 | FN5.1-PE-003, FN5.1-VL-003, FN5.1-TD-004 | Rango de fechas futuras sin registros | Se muestra mensaje "No hay registros en el rango seleccionado" | f- |
| FN5.1-CP-005 | FN5.1-PE-001, FN5.1-PE-002, FN5.1-PE-004, FN5.1-TD-002 | Gráfica de crecimiento solicitada; bebé sin sexo definido | Se solicita definir sexo del bebé para calcular percentiles correctamente | f- |
| FN5.1-CP-006 | FN5.1-PE-001, FN5.1-PE-002, FN5.1-VL-002, FN5.1-TD-001 | 200+ registros de actividades en 6 meses | Sistema renderiza gráfica sin degradación notable de performance | f+ |
| FN5.1-CP-007 | FN5.1-PE-004, FN5.1-PE-005, FN5.1-VL-004, FN5.1-TD-002 | Registros de peso con valores extremos (límites válidos) | Gráfica renderiza correctamente sin errores, percentiles dentro de rango válido | f+ |
| FN5.1-CP-008 | FN5.1-PE-001, FN5.1-PE-002, FN5.1-PE-005, FN5.1-TS-003 | Gráfica visible; cambia rango de fechas | Gráfica se actualiza mostrando datos del nuevo período | f+ |
| FN5.1-CP-009 | FN5.1-PE-001, FN5.1-PE-002, FN5.1-PE-005, FN5.1-TS-005 | Gráfica de actividades visible; se registra nueva actividad | Gráfica se actualiza dinámicamente incluyendo el nuevo registro | f+ |
| FN5.1-CP-010 | FN5.1-PE-005, FN5.1-PE-001, FN5.1-PE-002, FN5.1-TD-001 | Dos bebés en el sistema; visualiza gráfica de cada uno | Cada gráfica muestra solo datos del bebé seleccionado correctamente | f+ |

## 5. Matriz de Trazabilidad
En esta sección se coloca una matriz donde se relaciona el requisito con el caso de prueba asociado:

| Requisito Funcional | Nombre | Casos de Prueba que lo verifican |
|---------------------|---------|----------------------------------|
| RF-001 | Dashboard | FN1.1-CP-001 a FN1.1-CP-006<br>FN1.2-CP-001 a FN1.2-CP-007 |
| RF-002 | Gestión de Cuentas | FN2.1-CP-001 a FN2.1-CP-017<br>FN2.2-CP-001 a FN2.2-CP-004<br>FN2.3-CP-001 a FN2.3-CP-005<br>FN2.4-CP-001 a FN2.4-CP-012 |
| RF-003 | Gestión de Bebés | FN3.1-CP-001 a FN3.1-CP-010<br>FN3.2-CP-002 a FN3.2-CP-010<br>FN3.3-CP-001 a FN3.3-CP-005 |
| RF-004 | Registros Core | FN4.1-CP-001 a FN4.1-CP-010<br>FN4.2-CP-001 a FN4.2-CP-010<br>FN4.3-CP-001 a FN4.3-CP-010<br>FN4.4-CP-001 a FN4.4-CP-010<br>FN4.5-CP-001 a FN4.5-CP-010<br>FN4.6-CP-001 a FN4.6-CP-011<br>FN4.7-CP-001 a FN4.7-CP-012<br>FN4.8-CP-001 a FN4.8-CP-018<br>FN4.9-CP-001 a FN4.9-CP-006<br>FN4.10-CP-001 a FN4.10-CP-006<br>FN4.11-CP-001 a FN4.11-CP-007<br>FN4.12-CP-001 a FN4.12-CP-006<br>FN4.13-CP-001 a FN4.13-CP-006 |
| RF-005 | Reportes | FN5.1-CP-001 a FN5.1-CP-010 |

## 6. Conclusiones

Las técnicas de caja negra y el enfoque por niveles de pruebas aplicados en Baby Buddy permiten estructurar un plan de validación óptimo y completo, enfocado en detectar fallos lógicos en el registro de actividades y defectos en la interfaz de usuario. Al integrar la partición de equivalencia, el análisis de valores límite y las tablas de decisión, se refina la selección de escenarios de prueba para abarcar múltiples variables de entrada sin duplicar esfuerzos de ejecución. Asimismo, las pruebas de transición de estados aportan una perspectiva clara del comportamiento dinámico de la aplicación ante escenarios cotidianos del cuidado infantil, mientras que las validaciones de datos, seguridad y usabilidad aseguran la estabilidad del sistema, la fidelidad de la información y una navegación fluida para los cuidadores.

La organización de la estrategia en pruebas unitarias proporciona un modelo de calidad robusto para el proyecto: cada funcionalidad se examina de manera independiente, se verifican rigurosamente las interacciones entre módulos y se audita el sistema integral bajo condiciones de producción simuladas, considerando la estabilidad de la plataforma bajo concurrencia. En definitiva, la metodología empleada logra un balance óptimo entre cobertura, eficiencia y costos operativos, cumpliendo con los estándares de confiabilidad y escalabilidad exigidos por Baby Buddy.



