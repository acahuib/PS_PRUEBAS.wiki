# BABYBUDDY - PLAN DE PRUEBAS V1.5

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Anthony L. Chaisa Fernandez | Versión inicial del documento | 27/05/2026 |
| 1.5 | Anthony L. Chaisa Fernandez | Versión mejorada del documento, aplicando ISO/IEC/IЕЕЕ 29119 | 02/06/2026 |

## 1. Introducción

### 1.1. Alcance
El propósito de este documento es proporcionar la información y el marco requerido para planificar y desarrollar las actividades del proceso de pruebas unitarias del sistema "BabyBuddy".

### 1.2. Referencias
* ISO/IEC/IEEE 29119
* Documentación oficial de BABYBUDDY
* Repositorio de BABYBUDDY

### 1.3. Glosario
En este documento se utilizan los siguientes términos abreviados:
* **UT**: Unit Testing (Pruebas Unitarias)
* **API**: Application Programming Interface (Interfaz de Programación de Aplicaciones).
* **TDD**: Test-Driven Development, donde las pruebas se escriben antes del código.

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
El Sistema BabyBuddy consta de los siguientes módulos:
* API
* Babybuddy
* Core
* Dashboard
* Reportes

A continuación se muestran como estos módulos interactúan.

### 2.2. Elementos de Prueba
Se realizarán pruebas unitarias a los siguientes módulos:
* API
* BabyBuddy
* Core
* Dashboard
* Reportes

### 2.3. Alcance de la Prueba
El sistema compuesto por los módulos mencionados en el acápite 2.2.
Las pruebas se limitan exclusivamente a la lógica de backend donde se encuentran los archivos en python. Los factores de la calidad no funcionales como el rendimiento, la seguridad informática y la usabilidad no se probarán para este proyecto.

### 2.4. Suposiciones y Restricciones

#### 2.4.1. Suposiciones
El ambiente de pruebas es un clon del repositorio original de forma que al probar, crear y/o refactorizar las pruebas unitarias este no afecte al proyecto original.

#### 2.4.2. Restricciones
Las reuniones que requieran la participación completa del equipo se realizarán de forma presencial los días jueves de 12:20-12:40 pm.

### 2.5. Partes Interesadas

| Rol | Responsabilidades |
|---|---|
| Docente | Revisión del Plan de Pruebas Unitarias<br>Aprobación del Plan de Pruebas Unitarias<br>Revision del Cronograma<br>Aprobación de Cronograma |

## 3. Comunicación de las Pruebas

| Punto de Comunicación | Proposito | Frecuencia | Medios | Responsable | Audiencia |
|---|---|---|---|---|---|
| Reunion de Inicio | Iniciar el proyecto | Una vez | Reunion | Test Lead | Equipo |
| Reuniones Internas | Estado del proyecto | Semanal | Reunion | Test Lead | Equipo |
| Reporte de Estado | Estado | 2 a 3 veces por Semana | GitHub Projects | Test Lead | Equipo |
| Reporte de Hitos | Alcance | Como sea apropiado | GitHub Projects | Test Lead | Equipo |

## 4. Registro de Riesgos
En la siguiente tabla se identifican los riesgos del proyecto, así como se determina la severidad de cada uno de los riesgos.
El impacto y la probabilidad se determinan entre 1 y 5, donde 1 es el más bajo y 5 el más alto, donde:

| Símbolo | Significado | Rango |
|:---:|---|:---:|
| **P** | Probabilidad | 1-5 |
| **I** | Impacto | 1-5 |
| **S** | Severidad | 1-25 |

### 4.1. Matriz de Riesgos
**Fórmula de la Severidad:** P x I = S

| N° | Riesgos | P | I | S | Plan de Mitigacion |
|:---:|---|:---:|:---:|:---:|---|
| 1 | Retrasos en la implementación de nuevas pruebas unitarias. | 2 | 5 | 10 | Evaluar el avance del desarrollo de las pruebas y re-planificar acorde al avance de ser necesario. |
| 2 | Retrasos en la elaboración del informe de pruebas unitarias. | 3 | 5 | 15 | Evaluar el progreso del informe, re-planificar acorde al avance. |
| 3 | Retraso en la elaboración del registro de las pruebas unitarias actuales. | 2 | 4 | 8 | Evaluar el avance del registro, asignar más personal o agregar más tiempo de ser necesario. |

## 5. Estrategia de Prueba

### 5.1. Subproceso de Prueba
Las pruebas para el Sistema "BabyBuddy" incluyen los siguientes subprocesos de prueba:
* Pruebas Unitarias

### 5.2. Entregables de Prueba
Para cada subproceso de prueba se debe entregar la siguiente información/documentación:
* Progreso en GitHub Actions
* Informe/Reporte de Pruebas Unitarias

### 5.3. Técnicas de diseños de Pruebas
Se estima el uso de

### 5.4. Criterio de Finalización de Prueba

### 5.5. Metricas

### 5.6. Requisitos del entorno de Prueba
#### 5.6.1. Ambiente de pruebas
#### 5.6.2. Herramientas de pruebas

### 5.7. Re-testing y regresión de las Pruebas

### 5.8. Criterios de Suspensión y Reanudación
#### 5.8.1. Criterios de suspensión
#### 5.8.2. Criterio de reanudación

### 5.9. Desviaciones de la Estrategia de Prueba Organizacional

## 6. Actividades y Estimados de Prueba

## 7. Personal

### 7.1. Roles, Actividades y Responsabilidades

### 7.2. Necesidades de Contratación

### 7.3. Necesidades de Entrenamiento

## 8. Cronograma
El cronograma de actividades está ubicado dentro de la herramienta "GitHub Projects" del proyecto.