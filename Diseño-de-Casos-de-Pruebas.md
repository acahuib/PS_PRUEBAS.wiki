# BABYBUDDY - DISEÑO CASOS DE PRUEBAS V1.5

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Manuel M. Champi Sanchez | Versión inicial del documento | 04/06/2026 |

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
| FN1.1-CP-001 | FN1-PE-001, FN1-PE-002, FN1-PE-003, FN1-TD-001, FN1-VL-002 | Sueño: 08:00-09:00; Alimentación: 10:00; Panal: 11:00; Temporizador: inactivo | El dashboard muestra las últimas actividades y el tiempo transcurrido. | f+ |
| FN1.1-CP-002 | FN1-PE-004, FN1-TD-002, FN1-TS-002 | Actividades registradas y temporizador de sueño activo | El dashboard muestra resumen e indica actividad en curso. | f+ |
| FN1.1-CP-003 | FN1-TD-004, FN1-VL-002 | Sin registros de sueño, alimentación ni panal | El dashboard muestra estado vacío o mensaje de sin registros. | f- |
| FN1.1-CP-004 | FN1-TD-003 | Sueño y panal registrados; alimentación sin registro | El dashboard muestra sueño y panal, y alimentación como no registrada. | f+ |
| FN1.1-CP-005 | FN1-VL-001 | Última actividad con hora igual a la actual | El dashboard muestra 0 minutos o recién registrado, nunca tiempo negativo. | f+ |
| FN1.1-CP-006 | FN1-TS-004, FN1-VL-003 | Resumen visible; luego recargar página | El dashboard mantiene la información actualizada después de recargar. | f+ |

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
| FN1.2-CP-001 | FN2-PE-001, FN2-TD-001, FN2-VL-001, FN2-TS-001 | Bebe seleccionado; clic en acceso rápido de sueño | Se abre el formulario para registrar sueño. | f+ |
| FN1.2-CP-002 | FN2-PE-002, FN2-TD-001, FN2-VL-001 | Bebe seleccionado; clic en acceso rápido de alimentación | Se abre el formulario para registrar alimentación. | f+ |
| FN1.2-CP-003 | FN2-PE-003, FN2-TD-001, FN2-VL-001 | Bebe seleccionado; clic en acceso rápido de panal | Se abre el formulario para registrar cambio de pañal. | f+ |
| FN1.2-CP-004 | FN2-PE-004, FN2-TD-002, FN2-VL-003, FN2-TS-002 | Bebe seleccionado; clic en iniciar temporizador de sueño | El temporizador inicia y muestra conteo en vivo. | f+ |
| FN1.2-CP-005 | FN2-TD-003, FN2-VL-002 | Sin bebe seleccionado; clic en registrar alimentación | No se crea registro y se solicita seleccionar un bebe. | f- |
| FN1.2-CP-006 | FN2-TD-004 | Bebe seleccionado; botón deshabilitado | No se ejecuta acción hasta que el botón esté habilitado. | f- |
| FN1.2-CP-007 | FN2-TS-003 | Temporizador activo; detener y guardar | Se genera el registro asociado al bebe seleccionado. | f+ |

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

#### 4.2.4. Creación y autenticación de usuarios

| Campo | Valor |
|---------|---------|
| **ID** | CPF-0004 |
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
| **ID** | CPF-0005 |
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


## 5. Matriz de Trazabilidad
## 6. Conclusiones


