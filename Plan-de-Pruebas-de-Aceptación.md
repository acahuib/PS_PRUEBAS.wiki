**BABYBUDDY - PLAN DE PRUEBAS DE ACEPTACIÓN**
---

## Índice
1. [Introducción](#1-introducción)
   - 1.1. [Alcance](#11-alcance)
   - 1.2. [Referencias](#12-referencias)
   - 1.3. [Glosario](#13-glosario)
2. [Contexto de las Pruebas](#2-contexto-de-las-pruebas)
   - 2.1. [Proyecto / Subprocesos de Prueba](#21-proyecto--subprocesos-de-prueba)
   - 2.2. [Elementos de Prueba](#22-elementos-de-prueba)
   - 2.3. [Alcance de la Prueba](#23-alcance-de-la-prueba)
   - 2.4. [Suposiciones y Restricciones](#24-suposiciones-y-restricciones)
   - 2.5. [Partes Interesadas](#25-partes-interesadas)
3. [Comunicación de las Pruebas](#3-comunicación-de-las-pruebas)
4. [Registro de Riesgos](#4-registro-de-riesgos)
   - 4.1. [Matriz de Riesgos](#41-matriz-de-riesgos)
5. [Estrategia de Prueba](#5-estrategia-de-prueba)
   - 5.1. [Subproceso de Prueba](#51-subproceso-de-prueba)
   - 5.2. [Entregables de Prueba](#52-entregables-de-prueba)
   - 5.3. [Técnicas de diseños de Pruebas](#53-técnicas-de-diseños-de-pruebas)
   - 5.4. [Criterio de Finalización de Prueba](#54-criterio-de-finalización-de-prueba)
   - 5.5. [Metricas](#55-metricas)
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
| 1.0 | Manuel M. Champi Sanchez | Versión inicial del documento para Pruebas de Aceptación | 21/06/2026 |
| 2.0 | Anthony L. Chaisa Fernandez | Version Corregida | 01/07/2026 |

---

## 1. Introducción

### 1.1. Alcance
El propósito de este documento es proporcionar la información y el marco requerido para planificar y desarrollar las actividades del proceso de pruebas de aceptación (End-to-End) del sistema “BabyBuddy”.

### 1.2. Referencias
* ISO/IEC/IEEE 29119
* Documentación oficial de BABYBUDDY
* Requisitos Funcionales del Sistema (Catálogo RF version 1.1)

### 1.3. Glosario
En este documento se utilizan los siguientes términos abreviados:
* **E2E:** End-to-End (Pruebas de extremo a extremo que simulan el comportamiento real del usuario desde el navegador).
* **Playwright:** Framework de automatización para pruebas web.
* **Codegen:** Herramienta de Playwright para grabar interacciones del usuario en el navegador en tiempo real.
* **CPA:** Caso de Prueba de Aceptación.
* **BDD:** Behavior-Driven Development (Desarrollo guiado por comportamiento).
* **Gherkin:** Lenguaje estructurado (Dado, Cuando, Entonces) usado para describir escenarios de prueba desde la perspectiva del usuario.

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
El Sistema BabyBuddy consta de los siguientes módulos evaluados desde la perspectiva del usuario final:
* Autenticación
* Gestión de Perfiles de Bebés
* Registro de Actividades 
* Configuración y Preferencias del Usuario
* Visualización de Reportes y Dashboard

A continuación se asume que estos módulos interactúan a través de la interfaz web desplegada.

### 2.2. Elementos de Prueba
Se realizarán pruebas de aceptación a la Interfaz Gráfica de Usuario (Frontend) conectada directamente al Backend y Base de Datos del entorno desplegado.

### 2.3. Alcance de la Prueba
El sistema está compuesto por los módulos mencionados en el acápite 2.1. Las pruebas se limitan exclusivamente a los flujos funcionales del sistema simulando a un usuario real interactuando con el navegador web. Los factores de la calidad no funcionales como el rendimiento, la seguridad informática y la usabilidad no se probarán para este plan.

### 2.4. Suposiciones y Restricciones

**2.4.1. Suposiciones**
El ambiente de pruebas es un clon del repositorio original desplegado en la plataforma Render:
https://ps-pruebas.onrender.com/ 
Se asume que el sistema cuenta con una base de datos estable y un usuario de prueba configurado previo a la ejecución.

**2.4.2. Restricciones**
El equipo de pruebas consta de un único integrante (El Autor), por lo que todo el diseño, ejecución, automatización y documentación recae bajo la responsabilidad de una sola persona, limitando la capacidad de ejecución paralela manual.

### 2.5. Partes Interesadas

| Parte Interesada | Responsabilidad |
| :--- | :--- |
| Docente | - Revisión del Plan de Pruebas de Aceptación<br>- Aprobación del Plan de Pruebas de Aceptación<br>- Revision del Cronograma<br>- Aprobación de Cronograma |

---

## 3. Comunicación de las Pruebas

| Punto de Comunicación | Proposito | Frecuencia | Medios | Responsable | Audiencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reporte de Avance | Estado de la automatización E2E | Cada 3 dias | Reunion | Test Lead | Equipo |
| Reporte de Hitos | Alcance logrado | En la fecha indicada | GitHub | Test Lead | Equipo |

---

## 4. Registro de Riesgos

En la siguiente tabla se identifican los riesgos del proyecto, así como se determina la severidad de cada uno de los riesgos.
El impacto y la probabilidad se determinan entre 1 y 5, donde 1 es el más bajo y 5 el más alto, donde:

| Parámetro | Significado | Rango / Escala |
| :--- | :--- | :--- |
| **P** | Probabilidad | 1 - 5 |
| **I** | Impacto | 1 - 5 |
| **S** | Severidad | 1 - 25 |

Fórmula de la Severidad
$P \times I = S$

### 4.1. Matriz de Riesgos

| N° | Riesgos | P | I | S | Plan de Mitigacion |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Caída o borrado de datos en el servidor de la nube (Render) | 4 | 5 | 20 | Configurar el sistema para usar una base de datos persistente o contar con un entorno local de respaldo. |
| 2 | Retrasos en la ejecución por contar con un solo integrante | 2 | 4 | 8 | Priorizar y documentar los casos de prueba más críticos primero, avanzando de manera modular. |

---

## 5. Estrategia de Prueba

### 5.1. Subproceso de Prueba
Las pruebas para el Sistema “BabyBuddy” incluyen los siguientes subprocesos de prueba:
* Pruebas de Aceptación (Automatizadas E2E)

### 5.2. Entregables de Prueba
Para cada subproceso de prueba se debe entregar la siguiente información/documentación:
* Matriz de Diseño de Pruebas de Aceptación.
* Scripts automatizados en Python.
* Progreso en integración continua o terminal de Gulp.

### 5.3. Técnicas de diseños de Pruebas
Se aplicará el enfoque BDD (Behavior-Driven Development). Cada escenario estará fundamentado en:
* Historia de Usuario
* Gherkin (Dado, Cuando, Entonces).
* Pruebas de caja negra (Visual/DOM)

### 5.4. Criterio de Finalización de Prueba
Las pruebas deben alcanzar una cobertura total de los 20 escenarios definidos (100% de la planificación) y todos los procedimientos automatizados deben ejecutarse exitosamente en el flujo esperado sin fallas.

### 5.5. Metricas
Las siguientes métricas se recogen durante el transcurso de la ejecución de las pruebas:
* Número de casos de prueba ejecutados.
* Número de incidentes o defectos detectados en la interfaz.
* Tasa de éxito de pruebas (Casos de prueba exitosos / Total de casos ejecutados * 100%)

### 5.6. Requisitos del entorno de Prueba

**5.6.1. Ambiente de pruebas**

| Requisito | Descripción |
| :--- | :--- |
| **Navegadores** | Chromium |
| **Sistemas Operativos** | Debian 13 Trixie |

**5.6.2. Herramientas de pruebas**

| Herramienta | Funcion |
| :--- | :--- |
| Pytest | Motor que ejecuta la suite de aserciones. |
| Gulp | Automatizador de tareas, prepara el entorno. |
| Playwright | Framework que interactúa con el navegador simulando clics y escritura. |

### 5.7. Re-Testing y regresión de las Pruebas
Se ejecutarán las pruebas de confirmación automatizadas necesarias para asegurar que las incidencias reportadas como los fallos de selectores o las caídas del servidor fueron resueltas. El proceso se centrará en correr la suite completa mediante Gulp de forma desatendida.

### 5.8. Criterios de Suspensión y Reanudación

**5.8.1. Criterios de suspensión**
* Caída total del servidor en la nube u obtención constante de errores.
* Cambios drásticos en el código fuente.

Durante la suspensión, el equipo documentará la situación por Whatsapp y notificará al Test Lead para la coordinación con el equipo de desarrollo.

**5.8.2. Criterio de reanudación**
* El servidor remoto esté funcional y respondiendo correctamente.
* El Test Lead adapte los scripts de prueba a la nueva interfaz gráfica.

---

## 6. Actividades y Estimados de Prueba

### 6.1. Definición de la Estructura General de Pruebas
Definir qué flujos de la aplicación se van a probar priorizando las rutas críticas.

### 6.2. Diseño de los casos de prueba
Crear en base al catálogo de requisitos funcionales una matriz detallada con los 20 escenarios que se van a probar.

### 6.3. Preparación del entorno
Instalar y configurar de forma local las herramientas necesarias Playwright, Pytest y configurar la tarea correspondiente en el archivo gulpfile.js.

### 6.4. Primer ciclo de ejecución de pruebas
Ejecutar el proceso de grabación manual de flujos utilizando la herramienta playwright codegen simulando el uso humano.

### 6.5. Segundo ciclo de ejecución de pruebas
Limpiar, refactorizar y agrupar el código crudo generado por Codegen hacia módulos de prueba formales (Pytest), asegurando el uso correcto de aserciones.

### 6.6. Tercer ciclo de ejecución de pruebas
Ejecutar la suite completa de automatización para asegurar que los scripts funcionan consistentemente y sin falsos positivos.

### 6.7. Informe de Reporte de Estados y Finalización
Generar reportes de resultados, documentando el alcance exitoso de las pruebas de aceptación y presentarlo al docente.

---

## 7. Personal

### 7.1. Roles, Actividades y Responsabilidades
Se utiliza la matriz RACI (Responsable, Apoyo, Consultado e Informado) donde:
* **R – Responsable:** Las personas que ejecutan la tarea o actividad, es decir, son quienes hacen el trabajo.
* **A – Aprobador / Responsable final (Accountable):** La persona que tiene la autoridad final sobre la actividad y se asegura de que se complete correctamente. Solo puede haber un “A” por actividad el cual es el TEST LEAD.
* **C – Consultado:** Personas que deben ser consultadas antes o durante la ejecución de la actividad. Son expertos o partes clave que brindan asesoría o información.
* **I – Informado:** Personas que deben ser notificadas del avance o resultados de la actividad. No participan directamente, pero necesitan estar al tanto.

Debido a la conformación de un equipo de 1 sola persona, el estudiante (El Autor) asume el liderazgo y la responsabilidad total técnica de los roles de Test Lead, Analyst, Design y Architect.

| Rol/Actividad | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Instructor | I | I | I | I | I | I | I |
| Test Lead | A | A | A | A | A | A | A |
| Test Analyst | R | R | R | R | R | R | R |
| Test Design | R | R | R | R | R | R | R |
| Test Architect | R | R | R | R | R | R | R |

### 7.2. Necesidades de Contratación
Para este proyecto y en base a la situación del equipo, se ha llegado a la conclusión de que un (1) solo miembro asume de forma integral la ejecución técnica de las pruebas de aceptación.

### 7.3. Necesidades de Entrenamiento
Para garantizar una ejecución de pruebas adecuada, el único responsable OBLIGATORIAMENTE debe dominar y entender la herramienta playwright y su integración local, así como la correcta estructura de aserciones en el ecosistema Pytest.

---

## 8. Cronograma
El cronograma de actividades está ubicado dentro de la herramienta “GitHub Projects” del proyecto.
* **Enlace:** https://github.com/users/acahuib/projects/3

