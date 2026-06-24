**BABYBUDDY - PLAN DE PRUEBAS DE ACEPTACIÓN**
---

## Índice
1. [Introducción](#1-introducción)
   - 1.1. [Alcance](#11-alcance)
   - 1.2. [Referencias](#12-referencias)
   - 1.3. [Glosario](#13-glosario)
2. [Contexto de las Pruebas](#2-contexto-de-las-pruebas)
   - 2.1. [Proyecto / Subprocesos de Prueba](#21-proyecto--subprocesos-de-prueba)
   - 2.2. [Elementos de Prueba (Escenarios de Aceptación)](#22-elementos-de-prueba-escenarios-de-aceptación)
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
   - 5.7. [Re-Testing y regresión de las Pruebas](#57-re-testing-y-regresión-de-las-pruebas)
   - 5.8. [Criterios de Suspensión y Reanudación](#58-criterios-de-suspensión-y-reanudación)
6. [Actividades y Estimados de Prueba](#6-actividades-y-estimados-de-prueba)
   - 6.1. [Definición de la Estructura General de Pruebas](#61-definición-de-la-estructura-general-de-pruebas)
   - 6.2. [Diseño de los casos de prueba](#62-diseño-de-los-casos-de-prueba)
   - 6.3. [Preparación del entorno](#63-preparación-del-entorno)
   - 6.4. [Primer ciclo de ejecución de pruebas](#64-primer-ciclo-de-ejecución-de-pruebas)
   - 6.5. [Segundo ciclo de ejecución de pruebas](#65-segundo-ciclo-de-ejecución-de-pruebas)
   - 6.6. [Tercer ciclo de ejecución de pruebas](#66-tercer-ciclo-de-ejecución-de-pruebas)
   - 6.7. [Informe de Reporte de Estados y Finalización](#67-informe-de-reporte-de-estados-y-finalización)
7. [Personal](#7-personal)
   - 7.1. [Roles, Actividades y Responsabilidades](#71-roles-actividades-y-responsabilidades)
   - 7.2. [Necesidades de Contratación](#72-necesidades-de-contratación)
   - 7.3. [Necesidades de Entrenamiento](#73-necesidades-de-entrenamiento)
8. [Cronograma](#8-cronograma)

---

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Manuel M. Champi Sanchez | Versión inicial del documento para Pruebas de Aceptación | 23/06/2026 |


---

## 1. Introducción

### 1.1. Alcance
El propósito de este plan es detallar la estrategia y los procedimientos para realizar las Pruebas de Aceptación (UAT - User Acceptance Testing) de BabyBuddy. El objetivo primordial no es buscar fallos en el código, sino validar desde la perspectiva del usuario final (los padres de familia y los pediatras) y del cliente académico (el Docente) si el sistema es intuitivo, resuelve los problemas de la rutina del bebé en el día a día y cumple con todos los criterios de aceptación del negocio para ser considerado "apto para producción".

### 1.2. Referencias
* ISO/IEC/IEEE 29119
* Documentación oficial de BABYBUDDY
* Plan de pruebas unitarios
* Plan de pruebas integrales
* Plan de pruebas de sistema
* Informe de pruebas de aceptacion

### 1.3. Glosario
* **User Acceptance Testing (UAT):** Pruebas de aceptación del usuario. Validación que determina si el producto es satisfactorio para quienes lo usarán habitualmente.
* **Usabilidad:** Medida de la facilidad con la que un usuario puede utilizar la interfaz web para lograr sus objetivos sin cometer errores o frustrarse.
* **UAT:** Descripciones cortas y simples de una funcionalidad de software contadas desde la perspectiva de la persona que la requiere.

---

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
El sistema BabyBuddy está diseñado para simplificar la vida de padres y cuidadores en un entorno que a menudo es estresante o cansado. En las pruebas de aceptación, nos aseguraremos de que las tareas habituales de BabyBuddy se puedan completar rápidamente, sin fricción ni confusión, simulando escenarios reales que viviría una familia.

### 2.2. Elementos de Prueba (Escenarios de Aceptación)
Evaluaremos la aplicación bajo 3 grandes escenarios de la vida cotidiana:

* Escenarios basados en historias de usuario

### 2.3. Alcance de la Prueba
* **Incluido:** Pruebas de usabilidad general, pruebas de flujos de negocios (Happy Path), verificación del cumplimiento de los criterios de aceptación de las historias de usuario y evaluación de la legibilidad de la información.
* **Excluido:** Pruebas técnicas a nivel de bases de datos, APIs o archivos de código fuente (ya validados en las etapas previas de testing).

### 2.4. Suposiciones y Restricciones

**2.4.1. Suposiciones**
* El sistema ya ha superado con éxito las pruebas de sistema y no posee errores críticos ni pantallas rotas.
* Los testers y usuarios simulados tienen conocimientos básicos sobre navegación web de nivel usuario común.

**2.4.2. Restricciones**
* Las entregas de retroalimentación de aceptación se estructurarán y evaluarán antes del término del Hito final, con reuniones de alineación los jueves de 12:20 a 12:40 pm.

### 2.5. Partes Interesadas

| Rol | Responsabilidades en Pruebas de Aceptación |
| :--- | :--- |
| Docente / Cliente | Aprobación definitiva del sistema. Firma de conformidad que valida que la aplicación cumple con las expectativas y los objetivos del proyecto académico. |
| Usuarios Finales (Simulados) | Ejecutar los escenarios cotidianos y proporcionar feedback sincero sobre la facilidad de uso. |

---

## 3. Communication of the Tests

| Punto de Comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reunión de Preparación UAT | Explicar a los testers los escenarios cotidianos y cómo registrar la retroalimentación de usabilidad. | Una vez | Reunión | Test Lead | Testers / Usuarios |
| Sesión de Feedback | Consolidar los comentarios de usabilidad e identificar áreas confusas de la interfaz. | Al finalizar cada ciclo | Reunión | Test Analyst | Equipo |
| Firma de Aceptación | Presentar los resultados de satisfacción al docente para su revisión y visto bueno de entrega. | Al final de la etapa | GitHub / Reunión | Test Lead | Docente |
| Chat de Coordinación | Preguntas rápidas de navegación o dudas funcionales. | Constante | WhatsApp | Todo el equipo | Todo el equipo |

---

## 4. Registro de Riesgos

Definimos la severidad con la fórmula: $P \times I = S$ (Probabilidad $\times$ Impacto = Severidad), en una escala del 1 al 5 para probabilidad e impacto.

### 4.1. Matriz de Riesgos

| N° | Riesgo Detectado | P | I | S | Plan de Mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Subjetividad excesiva en los comentarios de usabilidad (diferentes opiniones sobre colores o botones). | 4 | 2 | 8 | Establecer listas de verificación claras basadas únicamente en si el usuario puede o no completar la tarea en menos de 3 pasos. |
| 2 | El usuario de prueba no comprende los términos del negocio de BabyBuddy (ej. "tummy time"). | 3 | 3 | 9 | Traducir previamente la interfaz y proveer una pequeña ayuda visual explicativa dentro de la aplicación. |
| 3 | El docente (cliente principal) no aprueba el diseño visual actual, solicitando cambios de último minuto. | 2 | 5 | 10 | Realizar demostraciones cortas de avance visual periódicas en las reuniones de los jueves para validar el diseño a tiempo. |
| 4 | Ausencia de datos históricos suficientes para convencer al pediatra en la simulación del escenario 2. | 3 | 4 | 12 | Poblar previamente la base de datos con un historial de al menos 15 días consecutivos usando generadores de datos ficticios. |
| 5 | Desinterés o poco tiempo disponible de los usuarios de prueba para completar los escenarios E2E cotidianos. | 3 | 4 | 12 | Diseñar escenarios de prueba extremadamente cortos y ágiles que no tomen más de 10 minutos en completarse por persona. |

---

## 5. Estrategia de Prueba

### 5.1. Subproceso de Prueba
* **User Acceptance Testing (UAT):** Pruebas de aceptación enfocadas en escenarios reales, experiencia del usuario y conformidad del cliente.

### 5.2. Entregables de Prueba
* Guía de escenarios UAT y retroalimentación recolectada de los usuarios.
* Lista de verificación de criterios de aceptación de historias de usuario completados.
* Documento de firma de conformidad de aceptación de entrega.

### 5.3. Técnicas de diseño de Pruebas
* Casos de Uso o Historias de Usuario: (HU)
* Partición de Equivalencia (PE)
* Análisis de Valores Límite (AVL)
* Tablas de Decisión (TD)
* Transición de Estados (TE)


### 5.4. Criterio de Finalización de Prueba
La fase de aceptación se considerará exitosa si el **100% de los escenarios de aceptación clave** se completan con éxito y el cliente (representado por el Docente) da su visto bueno a las demostraciones funcionales.

### 5.5. Métricas
* **Tasa de Éxito de Tareas (Task Success Rate):** (Tareas completadas correctamente sin ayuda / Total de tareas del escenario) * 100%.
* **Índice de Satisfacción del Usuario (CSAT simplificado):** Escala de valoración del 1 al 5 ("¿Qué tan fácil te resultó usar BabyBuddy hoy?").
* **Porcentaje de Historias de Usuario Aceptadas:** (Historias validadas con éxito / Total de historias del proyecto) * 100%.
* **Tasa de Errores por Tarea:** Cantidad de clics erróneos o confusiones que comete el usuario promedio antes de encontrar el botón correcto.

### 5.6. Requisitos del entorno de Prueba

**5.6.1. Ambiente de pruebas**
* **Navegadores:** Google Chrome y Brave.
* **Entorno de Despliegue:** Clon en la nube o local estable levantado con Docker Compose, listo y configurado con datos iniciales del bebé.

**5.6.2. Herramientas de pruebas**
* **Cuestionario Google Forms o similar:** Para recolectar las respuestas y opiniones de usabilidad de los testers al finalizar las pruebas de los escenarios.

---

## 6. Actividades y Estimados de Prueba

### 6.1. Definición de la Estructura General de Pruebas
Identificar a los usuarios y estructurar las historias de usuario.

### 6.2. Diseño de los casos de prueba
Crear las hojas de ruta y listas de verificación sencillas de usabilidad para los testers y usuarios.

### 6.3. Preparación del entorno
Levantar Docker Compose con la versión final del sistema, precargar datos de simulación realistas del bebé para los gráficos.

### 6.4. Ciclo de ejecución de pruebas
Invitar a los miembros del equipo y usuarios simulados a correr los escenarios cotidianos y documentar su feedback y nivel de satisfacción.

---

## 7. Personal

### 7.1. Roles, Actividades y Responsabilidades
Utilizamos la matriz RACI (Responsable, Apoyo, Consultado, Informado) mapeada a las actividades de aceptación de la Sección 6:

* **Actividad 1:** Definición de la Estructura General de Aceptación
* **Actividad 2:** Diseño de los escenarios UAT
* **Actividad 3:** Preparación del entorno con datos reales
* **Actividad 4:** Ciclo de ejecución 

| Rol/Actividad | Act. 1 | Act. 2 | Act. 3 | Act. 4 |
| :--- | :--- | :--- | :--- | :--- |
| Instructor | I | I | I | I |
| Test Lead | A | A | I | A |
| Test Analyst | C | R | C | R |
| Test Design | R | C | C | C |
| Test Architect | C | I | R | I |

### 7.2. Necesidades de Contratación
El equipo de control de calidad asignado cuenta con la disponibilidad técnica y el compromiso académico para ejecutar esta etapa de Pruebas de Aceptación. No se requiere la adición de personal externo al grupo de proyecto.

### 7.3. Necesidades de Entrenamiento
Para garantizar un excelente resultado en esta etapa, los testers se entrenarán brevemente en:
* Clasificación de feedback de usuarios (separar lo que es un bug real de usabilidad de lo que es un gusto estético personal).
* Cómo guiar a un usuario final para que realice pruebas de manera independiente sin interferir en sus decisiones (observar dónde se confunde el usuario de forma natural).
* Evaluación rápida de los criterios de aceptación en base a la documentación original de requisitos.

---

## 8. Cronograma
El cronograma de actividades de aceptación se gestiona mediante la herramienta "GitHub Projects".
* **Enlace:** https://github.com/users/acahuib/projects/3