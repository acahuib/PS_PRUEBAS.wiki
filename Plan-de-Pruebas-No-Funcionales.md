***BABYBUDDY - PLAN DE PRUEBAS NO FUNCIONALES**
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
   - 6.4. [Ciclo de ejecución local](#64-ciclo-de-ejecución-local)
   - 6.5. [Ciclo de ejecución en la nube](#65-ciclo-de-ejecución-en-la-nube)
   - 6.6. [Informe de Reporte de Estados y Finalización](#66-informe-de-reporte-de-estados-y-finalización)
7. [Personal](#7-personal)
   - 7.1. [Roles, Actividades y Responsabilidades](#71-roles-actividades-y-responsabilidades)
   - 7.2. [Necesidades de Contratación](#72-necesidades-de-contratación)
   - 7.3. [Necesidades de Entrenamiento](#73-necesidades-de-entrenamiento)
8. [Cronograma](#8-cronograma)

---

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Anthony L. Chaisa Fernandez | Versión inicial del documento para Pruebas No Funcionales | 04/07/2026 |

---

## 1. Introducción

### 1.1. Alcance
El propósito de este documento es proporcionar la información y el marco requerido para planificar y desarrollar las actividades del proceso de pruebas no funcionales del sistema “BabyBuddy”.

### 1.2. Referencias
* ISO/IEC/IEEE 29119-3
* Documento de Requisitos (Catálogo RNF v1.0)
* Repositorio oficial de BABYBUDDY

### 1.3. Glosario
En este documento se utilizan los siguientes términos abreviados:
* **PNF:** Pruebas No Funcionales.
* **VU:** Virtual User (Usuario Virtual simulado en JMeter).
* **ZAP:** Zed Attack Proxy (Herramienta para pruebas de seguridad).

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
El Sistema BabyBuddy consta de módulos interactivos que se someterán a las siguientes categorías de pruebas no funcionales:
* Carga
* Rendimiento
* Seguridad
* Recuperación
* Usabilidad
* Compatibilidad
* Mantenibilidad

### 2.2. Elementos de Prueba
* Frontend 
* Backend
* Base de Datos
* Cookies de sesión

### 2.3. Alcance de la Prueba
Las pruebas se limitan exclusivamente a los factores de calidad no funcionales: Rendimiento, Seguridad, Usabilidad, Compatibilidad y Mantenibilidad. Las pruebas unitarias o de lógica funcional no forman parte de este plan.

### 2.4. Suposiciones y Restricciones

**2.4.1. Suposiciones**
Las pruebas ligeras se ejecutarán en el entorno desplegado en la nube (Render). Sin embargo, las pruebas masivas de estrés, volumen y recuperación se ejecutarán en un entorno local. Esto para evitar que el proveedor de la nube bloquee nuestra cuenta por sospecha de ataques (DDoS) o para evitar el colapso del servidor gratuito.

**2.4.2. Restricciones**
El equipo de pruebas consta de un único integrante (El Autor), por lo que las actividades de ejecución y automatización se realizarán de manera secuencial y no en paralelo.

### 2.5. Partes Interesadas

| Parte Interesada | Responsabilidad |
| :--- | :--- |
| Docente | - Revisión del Plan de Pruebas No Funcionales<br>- Aprobación del Plan de Pruebas<br>- Revisión de los resultados finales |

---

## 3. Comunicación de las Pruebas

| Punto de Comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reporte de Ejecución | Estado de avance de los scripts | Al finalizar cada grupo de pruebas | GitHub | Test Lead | Docente |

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

| N° | Riesgos | P | I | S | Plan de Mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Bloqueo por la Nube durante las pruebas de Estrés | 4 | 5 | 20 | Ejecutar las pruebas masivas de estrés y volumen únicamente de manera local. |
| 2 | Bloqueo de cuentas en pruebas repetitivas de rendimiento. | 5 | 4 | 20 | Si hay bloqueo, limpiar los registros de forma local mediante reinicio. |
| 3 | Corrupción de Base de Datos por inyección masiva de registros. | 3 | 4 | 12 | Realizar las pruebas de forma local |

---

## 5. Estrategia de Prueba

### 5.1. Subproceso de Prueba
Las pruebas para el Sistema “BabyBuddy” incluyen los siguientes subprocesos de prueba:
* Pruebas No Funcionales

### 5.2. Entregables de Prueba
Para cada subproceso de prueba se debe entregar la siguiente información/documentación:
* Directorio con los scripts.
* Reportes generados.
* Catálogo de resultados de las Pruebas No Funcionales.

### 5.3. Técnicas de diseño de Pruebas
Se aplicarán los siguientes enfoques de pruebas:
* Pruebas de Caja Negra 
* Pruebas de Caja Blanca

### 5.4. Criterio de Finalización de Prueba
Las pruebas deben alcanzar la ejecución de al menos el 85% de los casos detallados en el catálogo y todos los reportes correspondientes deben generarse de manera exitosa.

### 5.5. Métricas
Las siguientes métricas se recogen durante el transcurso de la ejecución de las pruebas:
* Tiempo de respuesta promedio en milisegundos (Esperado: menor a 2000ms).
* Tasa de éxito de las peticiones bajo estrés.
* Puntuación de Accesibilidad y Usabilidad (Del 0 al 100).
* Cantidad de infracciones o malas prácticas de código reportadas.

### 5.6. Requisitos del entorno de Prueba

**5.6.1. Ambiente de pruebas**

| Entorno | Pruebas | Justificación |
| :--- | :--- | :--- |
| **Cloud (Render)** | PNF-001, PNF-004, PNF-006, PNF-007 | Permite evaluar la infraestructura real, el tiempo de latencia de la red y la seguridad con carga baja a moderada. |
| **Local** | PNF-002, PNF-003, PNF-005, PNF-008 | Evita los límites gratuitos de la nube, previene baneos y facilita la recuperación de los datos al usar nuestro propio equipo. |

**5.6.2. Herramientas de pruebas**

| Herramienta | Función |
| :--- | :--- |
| Apache JMeter | Generación de usuarios concurrentes para medir rendimiento y estrés. |
| OWASP ZAP | Escáner automatizado para buscar vulnerabilidades en seguridad. |
| Google Lighthouse | Analizador para medir la usabilidad y accesibilidad web. |
| Playwright | Simulación de la aplicación en formato móvil y responsivo. |
| Flake8 | Herramienta para revisar y validar las buenas prácticas en el código. |

### 5.7. Re-Testing y regresión de las Pruebas
Los problemas identificados como tiempos de carga demasiado largos, deberán optimizarse en el código fuente. Una vez hecho esto, se tendrán que volver a correr los scripts de pruebas automatizadas para asegurar que el problema se solucionó.

### 5.8. Criterios de Suspensión y Reanudación

**5.8.1. Criterios de suspensión**
* Caída total del servidor en la nube durante un tiempo prolongado o bloqueo definitivo de la dirección IP.

**5.8.2. Criterio de reanudación**
* Restablecimiento del servidor en la nube y confirmación de que nuestra cuenta o IP ya no está bloqueada.

---

## 6. Actividades y Estimados de Prueba

### 6.1. Definición de la Estructura General de Pruebas
Definir los escenarios y creación del catálogo de Pruebas No Funcionales.

### 6.2. Diseño de los casos de prueba
Documentación detallada de los pasos a seguir para las métricas de rendimiento, seguridad y usabilidad.

### 6.3. Preparación del entorno
Generación y configuración de todos los scripts automatizados que se usarán para las pruebas.

### 6.4. Ciclo de ejecución local
Ejecutar en nuestra propia computadora las pruebas pesadas, incluyendo las de estrés, volumen y recuperación.

### 6.5. Ciclo de ejecución en la nube
Ejecutar en la plataforma Render las pruebas más ligeras de usabilidad, seguridad y tiempos de respuesta normales.

### 6.6. Informe de Reporte de Estados y Finalización
Actualizar los resultados en el catálogo y presentar los reportes finales generados por las herramientas.

---

## 7. Personal

### 7.1. Roles, Actividades y Responsabilidades
Se utiliza la matriz RACI (Responsable, Apoyo, Consultado e Informado) donde:
* **R – Responsable:** Quien ejecuta la tarea.
* **A – Aprobador:** Quien tiene la autoridad final sobre la actividad.
* **C – Consultado:** Quien brinda asesoría.
* **I – Informado:** Quien necesita estar al tanto del avance.

Debido a que el equipo consta de 1 sola persona, el estudiante (El Autor) asume el liderazgo y la responsabilidad total técnica.

| Rol/Actividad | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Instructor | I | I | I | I | I | I |
| Test Lead / Analyst | R, A | R, A | R, A | R, A | R, A | R, A |

### 7.2. Necesidades de Contratación
Debido a la conformación de este proyecto académico, un (1) solo miembro asume de forma integral la ejecución técnica de estas pruebas, por lo que no se requiere contrataciones.

### 7.3. Necesidades de Entrenamiento
El único integrante debe comprender y autogestionar el aprendizaje técnico de las herramientas involucradas (Playwright, JMeter, Flake8).

---

## 8. Cronograma
El cronograma de actividades de las pruebas no funcionales se rige de manera asíncrona, planificando la entrega de los resultados en la fecha de revisión acordada con el docente.
