**BABYBUDDY - PLAN DE PRUEBAS DE SISTEMA**
---

## Índice
1. [Introducción](#1-introducción)
   - 1.1. [Alcance](#11-alcance)
   - 1.2. [Referencias](#12-referencias)
   - 1.3. [Glosario](#13-glosario)
2. [Contexto de las Pruebas](#2-contexto-de-las-pruebas)
   - 2.1. [Proyecto / Subprocesos de Prueba](#21-proyecto--subprocesos-de-prueba)
   - 2.2. [Elementos de Prueba (Conexión de Módulos)](#22-elementos-de-prueba-conexión-de-módulos)
   - 2.3. [Alcance de la Prueba](#23-alcance-de-la-prueba)
   - 2.4. [Suposiciones y Restricciones](#24-suposiciones-y-restricciones)
   - 2.5. [Partes Interesadas](#25-partes-interesadas)
3. [Comunicación de las Pruebas](#3-comunicación-de-las-pruebas)
4. [Registro de Riesgos](#4-registro-de-riesgos)
   - 4.1. [Matriz de Riesgos](#41-matriz-de-riesgos)
5. [Estrategia de Prueba](#5-estrategia-de-prueba)
   - 5.1. [Subproceso de Prueba](#51-subproceso-de-prueba)
   - 5.2. [Entregables de Prueba](#52-entregables-de-prueba)
   - 5.3. [Técnicas de diseño de Pruebas](#53-técnicas-de-diseño-de-pruebas)
   - 5.4. [Criterio de Finalización de Prueba](#54-criterio-de-finalización-de-prueba)
   - 5.5. [Métricas](#55-métricas)
   - 5.6. [Requisitos del entorno de Prueba](#56-requisitos-del-entorno-de-prueba)
6. [Actividades y Estimados de Prueba](#6-actividades-y-estimados-de-prueba)
   - 6.1. [Definición de la Estructura General de Pruebas](#61-definición-de-la-estructura-general-de-pruebas)
   - 6.2. [Diseño de los casos de prueba](#62-diseño-de-los-casos-de-prueba)
   - 6.3. [Preparación del entorno](#63-preparación-del-entorno)
   - 6.4. [Ciclo de ejecución de pruebas](#64-primer-ciclo-de-ejecución-de-pruebas)

7. [Personal](#7-personal)
   - 7.1. [Roles, Actividades y Responsabilidades](#71-roles-actividades-y-responsabilidades)
   - 7.2. [Necesidades de Contratación](#72-necesidades-de-contratación)
   - 7.3. [Necesidades de Entrenamiento](#73-necesidades-de-entrenamiento)
8. [Cronograma](#8-cronograma)

---

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Manuel M. Champi Sanchez | Versión inicial del documento para Pruebas de Sistema | 20/06/2026 |
| 2.0 | Manuel M. Champi Sanchez | Version final del plan de pruebas del sistema | 02/07/2026 |


---

## 1. Introducción

### 1.1. Alcance
El propósito de este plan es definir la estrategia y el flujo de actividades para realizar las Pruebas de Sistema de BabyBuddy. A diferencia de las pruebas anteriores (donde revisamos código por separado), aquí probamos el sistema completo funcionando como un "todo". Nos aseguramos de que el flujo sea funcional(las pantallas, los botones, la seguridad al iniciar sesión, y la carga correcta de datos) funcione perfectamente bajo condiciones reales de uso.

### 1.2. Referencias
* ISO/IEC/IEEE 29119
* Documentación oficial de BABYBUDDY
* [Plan-de-Pruebas-Unitarias.md](file:///C:/Users/sailax/Documents/PS-Proyecto/PS_PRUEBAS.wiki/Plan-de-Pruebas-Unitarias.md)
* Catalogo de Requisitos Funcionales y No funcionales de BABYBUDDY
* Informe de pruebas de integración
* Informe de pruebas de sistemas

### 1.3. Glosario
* **System Testing (Pruebas de Sistema):** Fase de pruebas donde se evalúa el comportamiento del software completo e integrado para verificar que cumple con los requisitos definidos.
* **Responsive Design:** Diseño responsivo o adaptable que permite que la web se vea y use bien tanto en computadoras de escritorio como en teléfonos móviles.
* **CSRF:**  Cross-Site Request Forgery (Falsificación de solicitudes entre Sitios).
* **API:** Application Programming Interface (Interfaz de Programación de Aplicaciones).

---

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
El sistema BabyBuddy integrado requiere que todos sus módulos principales (Core, API, Babybuddy, Dashboard y Reportes) colaboren en tiempo real. En las pruebas de sistema, verificaremos cómo interactúan todas estas piezas bajo flujos de usuario completos. Por ejemplo, probaremos si al llenar un formulario, los datos viajan por el Core, se procesan con la zona horaria correcta, recalculan los widgets del Dashboard y aparecen al instante en los gráficos de reportes históricos.

### 2.2. Elementos de Prueba (Conexión de Módulos)
Probaremos los siguientes flujos de negocio completos a nivel de sistema:

* **Flujo de Registro de Eventos Diarios (Core-UI-Database):** Simulación completa de un día de uso. Registrar una siesta, cambiar un pañal y agregar una mamadera. Validar que la información se guarde en la base de datos y se actualice en la línea de tiempo y en los letreros dinámicos (como *"Hace 10 minutos agregaste una comida"*).
* **Control de Seguridad y Acceso (Autenticación y Permisos):** Verificar que un usuario registrado solo pueda ver y modificar la información de los bebés a los que tiene acceso permitido. Ningún usuario externo debe ser capaz de leer o alterar datos ajenos mediante manipulación de URLs o llamadas directas.
* **Adaptabilidad Móvil y Compatibilidad de Navegadores (Brave y Edge):** Probar que todos los botones, formularios y tablas se ajusten estéticamente en dispositivos de distintas pantallas, garantizando que un padre pueda usarlo cómodamente desde su celular.
* **Generación Completa de Reportes de Salud:** Probar que la aplicación pueda consultar, procesar y dibujar un historial largo de más de 30 días de registros, presentándolos en gráficos interactivos sin deformaciones ni caídas de rendimiento.

### 2.3. Alcance de la Prueba
* **Incluido:** 
  - Pruebas de sistemas entre componentes: Se realizaron utilizando Playwright para verificar el correcto funcionamiento de los distintos endpoints de la API del sistema y la comunicación entre módulos, incluyendo la validación de roles de usuario y autorización.
  - Pruebas de API : Cubiertas extensivamente bajo las pruebas de integración y de sistemas utilizando Playwright, evaluando métodos HTTP, códigos de estado, contenido de respuesta y validaciones.

* **Excluido:** 
  - Pruebas unitarias de funciones.
  - Pruebas de aceptación.
  - Pruebas de rendimiento.

### 2.4. Suposiciones y Restricciones

**2.4.1. Suposiciones**
  - El ambiente de pruebas es un clon del repositorio original, de forma que al probar este no afecte al proyecto original en producción.
  - Los datos de prueba será generados y gestionados por el equipo de pruebas y representarán escenarios reales del proyecto.

**2.4.2. Restricciones**
  - La corrección de defectos dependerá de la disponibilidad del equipo de desarrollo, lo que puede retrasar los plazos de futuros Sprints.
  - Las pruebas de integración con servicios externos se limitarán al entorno de desarrollo.

### 2.5. Partes Interesadas

| Rol | Responsabilidades en Pruebas de Sistemas|
| :--- | :--- |
| Docente | Revisión del Plan de Pruebas de Integración.<br>Aprobación del plan y del cronograma de ejecución del equipo. |
| Test Lead | Liderazgo y coordinación del equipo de pruebas, planificación y supervisión de actividades de testing, comunicación con stakeholders y aprobación de entregables de prueba. |
| Test Analyst | Análisis de requisitos para pruebas, diseño y ejecución de casos de prueba, reporte y seguimiento de defectos, pruebas manuales y exploratorias, validación de criterios de aceptación. |
| Test Desing | Diseño detallado de casos de prueba, creación de datos de prueba, desarrollo de scripts de automatización, diseño de ambientes de testing, documentación técnica de pruebas. |
| Test Architect | Definición de la arquitectura de pruebas, diseño de estrategias de testing, selección de herramientas y frameworks, establecimiento de estándares y mejores prácticas, supervisión técnica del proceso. |

---

## 3. Comunicación de las Pruebas

| Punto de Comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reunión de Inicio | Explicar cómo se conectan los módulos y qué va a probar cada uno. | Una vez | Reunión | Test Lead | Equipo |
| Reuniones Internas | Ver si las pantallas y la base de datos se están conectando bien. | Semanal | Reunión | Test Lead | Equipo |
| Reporte de Estado | Reportar qué flujos de integración ya se probaron y cuáles fallaron. | 2 a 3 veces por Semana | GitHub Projects | Equipo | Test Lead |
| Reporte de Hitos | Validar el alcance en fechas clave. | En la fecha indicada | GitHub Projects | Test Lead | Equipo |
| Preguntas Rápidas | Resolver dudas técnicas puntuales durante el desarrollo. | Constante | WhatsApp | Equipo | Equipo |

---

## 4. Registro de Riesgos

El impacto (I) y la probabilidad (P) se determinan entre 1 y 5, donde la severidad es $P \times I = S$ (escala de 1 a 25).

### 4.1. Matriz de Riesgos

| N° | Riesgo Detectado | P | I | S | Plan de Mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Retrasos en la implementación de pruebas de sistemas. | 2 | 5 | 10 | Evaluar el avance del desarrollo de las pruebas y re-planificar acorde al avance de ser necesario. |
| 2 | Retrasos en la elaboración del informe de pruebas de sistemas. | 3 | 5 | 15 | Evaluar el progreso del informe y re-planificar acorde al avance de las ejecuciones. |
| 3 | Errores en la configuración de las herramientas de automatización de pruebas. | 3 | 4 | 12 | Dedicar tiempo de entrenamiento individual y grupal en el uso del framework Django Test. |
| 4 | Retrasos en la corrección de defectos debido a la disponibilidad del equipo. | 4 | 4 | 16 | Asignar tiempo específico y diario de los desarrolladores para resolver bloqueos de sistemas. |
| 5 | Retraso de algún integrante en sus responsabilidades o tareas. | 4 | 5 | 20 | Realizar revisiones interdiarias. Ofrecer apoyo técnico grupal. De ser necesario y justificado al Test Lead, extender la entrega sin afectar el HITO 2. |

---

## 5. Estrategia de Prueba
La estrategia de prueba del sistema Babybuddy se estructura considerando distintos niveles y tipos de pruebas, con el objetivo de validar tanto la calidad funcional como la integridad técnica del sistema. Se aplicaron nuevas pruebas específicas de sistemas enfocados la los requisitos especificados  apoyándonos en la herramienta de Playwright.

### 5.1. Subproceso de Prueba
* **Pruebas de Sistemas con Playwright (System Testing):** Se realizarán pruebas de sistemas para verificar la correcta interacción entre los distintos microservicios del sistema. Para ello, se utilizarán colecciones en Playwright que simulen flujos de usuario que involucren múltiples servicios. Estas pruebas permitirán validar la consistencia de los datos intercambiados, el cumplimiento de los contratos de API y el manejo de errores, así como evaluaran el sistema del software integrado de acuerdo a los requisitos especificados.

### 5.2. Entregables de Prueba
Los entregables del proceso de pruebas para el sistema Babybuddy son documentos clave que garantizan la trazabilidad, calidad y cumplimiento de los objetivos establecidos en el plan de pruebas. A continuación, se detallan los entregables generados.

  - Plan de Pruebas de sistemas: Documento que establece el enfoque, objetivos, alcance, estrategia y criterios de validación para el proceso de pruebas del sistema Babybuddy. El cual incluye la planificación de pruebas de sistemas, así como los roles, responsabilidades y cronograma.
  - Propósito del Plan de Pruebas: Proporcionar una guía sistemática para la ejecución de pruebas, asegurando la alineación con los requisitos del proyecto sin realizar modificaciones al código ni corrección de defectos.

  - Informe de Pruebas de sistemas: Documento que registra los resultados de las pruebas de sistemas, verificando la correcta interacción entre los módulos del sistema Babybuddy. Incluye detalles sobre los escenarios probados y los resultados obtenidos.
  - Propósito del informe de Pruebas de sistemas: Verificar el correcto funcionamiento de los módulos probados, así como el correcto funcionamiento del sistema en base a los requerimientos establecidos.

### 5.3. Técnicas de diseño de Pruebas
Se estima el uso de pruebas aplicadas de manera práctica:
  - Casos de uso: Se construyen escenarios completos de interacción del usuario, validando el comportamiento del sistema.
  - Validación de entradas: Comprueba que los formularios y campos acepten únicamente datos válidos y que se gestionen correctamente los errores de formato o datos obligatorios.

### 5.4. Criterio de Finalización de Prueba
La finalización de las pruebas de sistemas de Babybuddy se determinará cuando se cumplan los siguientes criterios, alineados con los objetivos de calidad establecidos y los documentos generados durante el proceso de pruebas:

* Ejecución completa de casos de prueba.

   - Todas las pruebas de integración hayan sido ejecutadas exitosamente, verificando la correcta interacción entre los componentes del sistema.

### 5.5. Métricas
* Durante el proceso de pruebas se recopilarán métricas clave que permitirán evaluar el avance, la calidad del sistema y la efectividad del proceso de validación. Estas métricas también servirán de base para el informe final y para tomar decisiones sobre la liberación del sistema. Las métricas a considerar son:
  - Número total de casos de prueba definidos: 26
  - Casos de prueba ejecutados vs. no ejecutados
  - Porcentaje de ejecución de pruebas:
(Casos ejecutados / Total de casos definidos) × 100
  - Porcentaje de casos exitosos:
(Casos exitosos / Casos ejecutados) × 100
  - Número total de defectos encontrados, clasificados por Severidad (alta, media, baja)



### 5.6. Requisitos del entorno de Prueba

**5.6.2. Sistema bajo prueba**
* **Tipo de despliegue:** web services
* **URL del sistema::** https://ps-pruebas.onrender.com/login/?next=/
* **Plataforma:** Render
* **Base de datos:** SQlite local
* **Almacenamiento:** Se utiliza root y un sistema de almacenamiento local
* **Autenticación:** para Djagno se usa cookie mas csrf

**5.6.2. Ambiente de pruebas**
* **Navegadores:** Google Chrome o Brave.
* **Sistemas Operativos:** Windows 11 Home o Windows 10 Pro.

**5.6.3. Herramientas de pruebas**
* **Playwright:** Permite probar, desarrollar, documentar y automatizar solicitudes a APIs.
* **Chromium:** Navegador utilizado para la ejecución de los casos de prueba automatizados mediante Playwright.
* **Node.js y npm:** Utilizados como entorno de ejecución y para la gestión de las dependencias necesarias para el funcionamiento de Playwright.
* **Visual Studio Code:** Utilizado para la edición, desarrollo y organización del código correspondiente a las pruebas automatizadas.

### 5.7. Re-testing y regresión de pruebas
Dado que no se contemplan modificaciones ni ajustes en el sistema durante el presente ciclo de pruebas, no se realizarán actividades de re-testing ni pruebas de regresión. Las pruebas se centrarán exclusivamente en la validación funcional del sistema en su estado actual, utilizando los casos de prueba previamente definidos.

### 5.8. Criterios de Suspensión y Reanudación
#### 5.8.1. Criterios de suspensión
La ejecución de las pruebas será suspendida temporalmente si ocurre alguna de las siguientes situaciones:
  - Cuando alguna funcionalidad clave, definida en los requisitos del sistema Babybuddy, no pueda ser verificada debido a defectos que impidan su ejecución o validación.
  - Si existen problemas persistentes en la comunicación entre los módulos principales, que impidan la continuidad de las pruebas de sistmeas.
  - Cuando el entorno de pruebas muestre comportamientos erráticos, caídas recurrentes o errores que imposibiliten la obtención de resultados fiables y reproducibles.
  - Si no se dispone de datos de prueba adecuados o estos presentan inconsistencias que afecten la ejecución de los casos definidos.
  - Cuando miembros esenciales del equipo de pruebas (Test Lead) no estén disponibles y su ausencia comprometa la continuidad y supervisión adecuada del proceso.

Durante la suspensión, el equipo documentará la situación en GIthub Projects y notificará al Test Lead para la coordinación con el equipo de desarrollo.

#### 5.8.2. Criterios de reanudación
Las pruebas podrán reanudarse únicamente si se cumplen todas las siguientes condiciones:
  - El entorno ha sido estabilizado y validado por el Test Architect, asegurando que es apto para continuar las pruebas
  - Se disponga de datos de prueba válidos que permitan la continuidad del proceso.
  - El equipo de pruebas y los responsables asignados están disponibles para retomar las actividades.
La reanudación será planificada para minimizar el impacto en el cronograma del Sprint.
---

#### 5.8.3. Desviaciones de la Estrategia de Prueba
Cualquier desviación respecto a la estrategia de prueba (como el uso de herramientas distintas, alteración en la secuencia de ejecución, omisión justificada de pruebas por restricciones técnicas, etc.) deberá ser:
  - Debidamente documentada en el documento respectivo al tipo de prueba avanzado.
  - Evaluado y aprobado por el Test Lead antes de su implementación. 
  - Analizada para considerar lecciones aprendidas y evitar recurrencia en futuros ciclos de validación.

## 6. Actividades y Estimados de Prueba

### 6.1. Definición de la Estructura General de Pruebas
La estructura de pruebas para el sistema Babybuddy se basa en tres ciclos de validación:
  - Ciclo 1: Sprint 1: Etapa de preparación y planificación del proceso de pruebas, establecimiento de fundamentos metodológicos.
  - Ciclo 2: Sprint 3 y 4: Planificación de pruebas sistemas y ejecución de pruebas de sistemas cierre del proceso y entrega final.
Las actividades están alineadas con la estrategia definida y buscan validar tanto la funcionalidad como la estabilidad del sistema, siguiendo principios de mejora continua y trazabilidad completa.

### 6.2. Especificación Detallada de Casos de Prueba
Se elaboró  pruebas de sistemas, diseñados a partir del análisis de los requisitos funcionales del sistema Babybuddy y los pruebas de ssitemas. Estos casos se desarrollaron considerando escenarios reales del entorno natal, patrones de uso típicos de padres, madres y niñeras, asegurando su relevancia práctica y alineación con las funcionalidades del sistema.

### 6.3. Preparación del entorno
Desplegar Docker localmente, inicializar datos de prueba falsos y comprobar que las interfaces de la API y vistas locales estén listas para recibir peticiones.

### 6.4. Ciclo de ejecución de pruebas
** Duración **: Del 11 de junio al 1 de julio de 2026
** Objetivo **: Ejecutar pruebas de sistemas con CI/CD automatizados y documentar resultados finales.
** Actividades Realizadas ** 
  - Pruebas de sistemas sobre API REST (Playwright).
  - Elaboración de informe de pruebas de sistemas.
** Resultado **: Evaluación del sistema incluyendo métricas, defectos críticos y calidad global del producto.

---

## 7. Personal

### 7.1. Roles, Actividades y Responsabilidades
Para asegurar un proceso de pruebas bien organizado, se definen claramente los roles y responsabilidades del personal involucrado. Se utiliza una matriz RACI para indicar quién es Responsable (R), Aprobador/Responsable final (A), Consultado (C) e Informado (I) en cada actividad clave del proceso de pruebas donde:

* **Actividad 1:** Definición de la Estructura General
* **Actividad 2:** Diseño de los casos de prueba
* **Actividad 3:** Preparación del entorno
* **Actividad 4:** Ciclo de ejecución

| Rol/Actividad | Act. 1 | Act. 2 | Act. 3 | Act. 4 |
| :--- | :--- | :--- | :--- | :--- |
| Instructor | I | I | I | I |
| Test Lead | A | A | I | A | 
| Test Analyst | C | R | C | R | 
| Test Design | R | C | C | C |
| Test Architect | C | I | R | I |
| QA Engineer | I | I | I | R |

### 7.2. Necesidades de Contratación
Tras el análisis de la carga de trabajo estimada, la complejidad de los módulos bajo prueba y el cronograma establecido, se concluye que el equipo de pruebas cuenta con los perfiles necesarios para llevar a cabo las actividades de validación planificadas en el sistema Babybuddy.
Los roles actualmente asignados (Test Lead, Test Analyst, Test Design y QA Engineer) cubren de manera adecuada tanto las tareas funcionales como las pruebas no funcionales previstas en el alcance del proyecto.
Por tanto, no se identifican necesidades de contratación adicionales en esta etapa, dado que el dimensionamiento del equipo es proporcional a los escenarios de prueba definidos y a la duración de los Sprints establecidos en el cronograma.

### 7.3. Necesidades de Entrenamiento
Con el fin de garantizar una ejecución adecuada de las actividades de prueba, se requiere brindar una sesión de inducción técnica al sistema Babybuddy a los miembros del equipo encargados de realizar las pruebas. Esta capacitación inicial tiene como finalidad proporcionar un entendimiento general del sistema, sus funcionalidades clave, flujos operativos y criterios de aceptación.
La capacitación será de carácter obligatorio para los integrantes que participen directamente en la ejecución de pruebas 

---

## 8. Cronograma
Las tareas y hitos de integración están asignados y se actualizan en el panel de proyectos de GitHub.
* **Enlace:** https://github.com/users/acahuib/projects/3
