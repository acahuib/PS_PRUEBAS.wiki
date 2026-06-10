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

### Tabla X. Partición de Equivalencia para la Visualización del Estado Actual del Bebé en el Dashboard

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN1-PE-001 | Registro de sueño | El bebé seleccionado posee uno o más registros de sueño asociados. | El bebé seleccionado no posee registros de sueño o los registros pertenecen a otro bebé. |
| FN1-PE-002 | Registro de alimentación | El bebé seleccionado posee uno o más registros de alimentación asociados. | El bebé seleccionado no posee registros de alimentación o los registros pertenecen a otro bebé. |
| FN1-PE-003 | Registro de pañal | El bebé seleccionado posee uno o más registros de cambio de pañal asociados. | El bebé seleccionado no posee registros de cambio de pañal o los registros pertenecen a otro bebé. |
| FN1-PE-004 | Temporizador | Existe una actividad en ejecución con temporizador activo para el bebé seleccionado. | No existe ninguna actividad en ejecución con temporizador activo para el bebé seleccionado. |


## 5. Matriz de Trazabilidad
## 6. Conclusiones


