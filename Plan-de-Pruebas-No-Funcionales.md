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
| 2.0 | Anthony L. Chaisa Fernandez | Version Corregida | 20/07/2026 |
---

## 1. Introducción

### 1.1. Alcance
El propósito de este documento es proporcionar el marco normativo y operativo requerido para planificar y ejecutar las **Pruebas No Funcionales** del sistema "BabyBuddy", enfocándose estrictamente en dos atributos críticos de calidad: **Rendimiento** y **Seguridad**

### 1.2. Referencias
* ISO/IEC/IEEE 29119-3
* Documento de Requisitos (Catálogo RNF v1.0)
* Repositorio oficial de BABYBUDDY

### 1.3. Glosario
En este documento se utilizan los siguientes términos abreviados:
- **PNF:** Pruebas No Funcionales.
- **k6:** Herramienta moderna de código abierto para pruebas de carga escrita en Go y JavaScript.
- **Spike Testing:** Prueba de estrés extremo y repentino (Pico) para evaluar la resiliencia del sistema.
- **Load Testing:** Prueba de carga constante para evaluar latencia y Throughput.
- **Fuzzing:** Técnica de pruebas de software que implica inyectar datos inválidos o maliciosos para encontrar fallos.
- **Rate Limiting:** Estrategia de red para limitar la cantidad de peticiones que un usuario puede hacer en un tiempo determinado.
- **CSRF:** Falsificación de petición en sitios cruzados.

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
El Sistema BabyBuddy consta de módulos interactivos que se someterán a las siguientes categorías de pruebas no funcionales:
* Rendimiento
* Seguridad

### 2.2. Elementos de Prueba
Se probarán los siguientes puntos de la arquitectura:
- Mecanismos de Autenticación (`/login/`).
- Enrutamiento general y páginas de error.
- Tolerancia a carga del servidor WSGI de Django.

### 2.3. Alcance de la Prueba
Las pruebas se limitan exclusivamente a los factores de calidad no funcionales: Rendimiento y Seguridad. Las pruebas unitarias o de lógica funcional no forman parte de este plan.

### 2.4. Suposiciones y Restricciones

**2.4.1. Suposiciones**
- El entorno de pruebas para Rendimiento es un entorno accesible públicamente que imita al de producción.
- Las herramientas automatizadas (k6 y Python) están debidamente instaladas en las máquinas de los analistas

**2.4.2. Restricciones**
- No se realizarán pruebas de Inyección SQL/XSS profundas ni destructivas que borren la base de datos de producción, solo validaciones de neutralización de payloads en la capa del ORM.
- El servidor gratuito (Render) limitará naturalmente el rendimiento máximo absoluto.

### 2.5. Partes Interesadas

| Parte Interesada | Responsabilidad |
| :--- | :--- |
| Docente | - Revisión del Plan de Pruebas No Funcionales<br>- Aprobación del Plan de Pruebas<br>- Revisión de los resultados finales |
| Equipo QA | Ejecutar, analizar y reportar los hallazgos de seguridad y rendimiento. |
---

## 3. Comunicación de las Pruebas

| Punto de Comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reuniones Internas | Estado del proyecto de PNF | Semanal | Reunión | Test Lead | Equipo |
| Presentación Final | Demostración de vulnerabilidades y resiliencia | Una vez | Presencial | Equipo | Docente |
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
| 1 | Bloqueo persistente de IP durante Fuzzing. | 3 | 4 | 12 | Implementar pausas entre peticiones en Python para evitar bloqueos del proveedor de nube. |
| 2 | Caída total del servidor por k6. | 2 | 5 | 10 | Definir un límite máximo seguro (100 VUs) y vigilar los logs de render durante la prueba. |
| 3 | Incompatibilidad del script k6 en el entorno local. | 2 | 3 | 6 | Documentar y proporcionar los comandos exactos de instalación de GPG y repositorios. |


---

## 5. Estrategia de Prueba

### 5.1. Subproceso de Prueba
Las pruebas para el Sistema “BabyBuddy” incluyen los siguientes subprocesos de prueba:
* Pruebas No Funcionales

### 5.2. Entregables de Prueba
Para cada subproceso de prueba se debe entregar la siguiente información/documentación:
- Plan de Pruebas No Funcionales.
- Informe de Pruebas No funcionales.
- Scripts.

### 5.3. Técnicas de diseño de Pruebas
- **Fuzzing de API:** Inyección de datos maliciosos (SQLi, XSS) mediante peticiones POST.
- **Ramp-Up / Ramp-Down:** Escalado progresivo de usuarios virtuales en k6 para modelado matemático de tráfico real.
- **Fuerza Bruta Dirigida:** Simulador de ataque de diccionario con evasión básica de CSRF.

### 5.4. Criterio de Finalización de Prueba
- Se habrán ejecutado los 5 escenarios sin fallos fatales de infraestructura de pruebas.
- En rendimiento, se haya medido con éxito el percentil 95 (p95) de latencia bajo cargas de 100 y 200 usuarios.

### 5.5. Métricas
- **Seguridad:** Tasa de neutralización de inyecciones (Target = 100%).
- **Rendimiento:** Throughput (Req/s), Tasa de Fallos (Target < 5%), y P95 Latency.

### 5.6. Requisitos del entorno de Prueba

**5.6.1. Ambiente de pruebas**
El ambiente es el despliegue realizado en:
https://ps-pruebas.onrender.com/

**5.6.2. Herramientas de pruebas**

| Herramienta | Función |
| :--- | :--- |
| **Python 3 (`requests`)** | Simulación de atacantes HTTP de bajo nivel para seguridad. |
| **k6** | Motor escrito en Go para inyectar miles de peticiones de carga web en paralelo. |
| **Gulp** | Orquestador de la suite de pruebas automatizadas. |

### 5.7. Re-Testing y regresión de las Pruebas
Los problemas identificados como tiempos de carga demasiado largos, deberán reportarse en el informe de pruebas no funcionales.

### 5.8. Criterios de Suspensión y Reanudación

**5.8.1. Criterios de suspensión**
* Caída total del servidor en la nube durante un tiempo prolongado o bloqueo definitivo de la dirección IP.

**5.8.2. Criterio de reanudación**
* Restablecimiento del servidor en la nube y confirmación de que nuestra cuenta o IP ya no está bloqueada.

---

## 6. Actividades y Estimados de Prueba

1. Definición de umbrales y métricas objetivo para Seguridad y Rendimiento.
2. Construcción de scripts de Python (Fuzzing, Fuerza Bruta, Enrutamiento).
3. Configuración de perfiles de estrés en k6 (Load y Spike).
4. Ejecución encadenada en Gulp.
5. Análisis estadístico de los resultados de latencia y elaboración de conclusiones del proyecto.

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
El único integrante debe comprender y autogestionar el aprendizaje técnico de las herramientas involucradas.

---

## 8. Cronograma
El cronograma de actividades de las pruebas no funcionales se rige de manera asíncrona, planificando la entrega de los resultados en la fecha de revisión acordada con el docente.
