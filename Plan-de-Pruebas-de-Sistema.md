**BABYBUDDY - PLAN DE PRUEBAS DE SISTEMA**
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
| 1.0 | Manuel M. Champi Sanchez| Versión inicial del documento para Pruebas de Sistema | 23/06/2026 |


---

## 1. Introducción

### 1.1. Alcance
El propósito de este plan es definir la estrategia y el flujo de actividades para realizar las Pruebas de Sistema de BabyBuddy. A diferencia de las pruebas anteriores (donde revisamos código por separado), aquí probamos el sistema completo funcionando como un "todo". Nos aseguramos de que el flujo sea funcional(las pantallas, los botones, la seguridad al iniciar sesión, y la carga correcta de datos) funcione perfectamente de extremo a extremo (E2E) bajo condiciones reales de uso.

### 1.2. Referencias
* ISO/IEC/IEEE 29119
* Documentación oficial de BABYBUDDY
* Plan de Pruebas Unitarias
* Diseño de Casos de Prueba
* Plan de Pruebas Integrales

### 1.3. Glosario
* **System Testing (Pruebas de Sistema):** Fase de pruebas donde se evalúa el comportamiento del software completo e integrado para verificar que cumple con los requisitos definidos.
* **End-to-End (E2E):** Pruebas de extremo a extremo que simulan el recorrido completo de un usuario real dentro de la aplicación.
* **Responsive Design:** Diseño responsivo o adaptable que permite que la web se vea y use bien tanto en computadoras de escritorio como en teléfonos móviles.
* **Docker Compose:** Herramienta utilizada para levantar todos los servicios de la aplicación (web, base de datos) en contenedores idénticos.

---

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
El sistema BabyBuddy integrado requiere que todos sus módulos principales (Core, API, Babybuddy, Dashboard y Reportes) colaboren en tiempo real. En las pruebas de sistema, verificaremos cómo interactúan todas estas piezas bajo flujos de usuario completos. Por ejemplo, probaremos si al llenar un formulario, los datos viajan por el Core, se procesan con la zona horaria correcta, recalculan los widgets del Dashboard y aparecen al instante en los gráficos de reportes históricos.

### 2.2. Elementos de Prueba
Probaremos los siguientes flujos de negocio completos a nivel de sistema:

* **Flujo E2E de Registro de Eventos Diarios (Core-UI-Database):** Simulación completa de un día de uso. Registrar una siesta, cambiar un pañal y agregar una mamadera. Validar que la información se guarde en la base de datos y se actualice en la línea de tiempo y en los letreros dinámicos (como *"Hace 10 minutos agregaste una comida"*).
* **Control de Seguridad y Acceso (Autenticación y Permisos):** Verificar que un usuario registrado solo pueda ver y modificar la información de los bebés a los que tiene acceso permitido. Ningún usuario externo debe ser capaz de leer o alterar datos ajenos mediante manipulación de URLs o llamadas directas.
* **Adaptabilidad Móvil y Compatibilidad de Navegadores (Brave y Edge):** Probar que todos los botones, formularios y tablas se ajusten estéticamente en dispositivos de distintas pantallas, garantizando que un padre pueda usarlo cómodamente desde su celular.
* **Generación Completa de Reportes de Salud:** Probar que la aplicación pueda consultar, procesar y dibujar un historial largo de más de 30 días de registros, presentándolos en gráficos interactivos sin deformaciones ni caídas de rendimiento.

### 2.3. Alcance de la Prueba
* **Incluido:** Pruebas funcionales de extremo a extremo mediante interfaz gráfica (UI), pruebas de diseño adaptable en resoluciones móviles, seguridad de inicio de sesión/permisos de bebés, y rendimiento básico del sistema con múltiples datos de prueba.
* **Excluido:** Pruebas de carga masiva extrema (stress testing de miles de usuarios simultáneos) y auditorías de seguridad avanzadas a nivel de infraestructura del servidor de hosting final.

### 2.4. Suposiciones y Restricciones

**2.4.1. Suposiciones**
* Contamos con una base de datos local poblada con datos simulados suficientes para generar reportes mensuales completos.
* El entorno levantado en Docker local simula de forma exacta el comportamiento del sistema final.

**2.4.2. Restricciones**
* Las reuniones presenciales de alineación y reportes de bloqueos se mantienen los jueves de 12:20 a 12:40 pm.

### 2.5. Partes Interesadas

| Rol | Responsabilidades en Pruebas de Sistema |
| :--- | :--- |
| Docente | Revisión del Plan de Pruebas de Sistema.<br>Validación de la cobertura global del catálogo de requisitos funcionales y no funcionales. |

---

## 3. Comunicación de las Pruebas

| Punto de Comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reunión de Inicio | Explicar el alcance del flujo E2E y distribuir los flujos de usuario a probar. | Una vez | Reunión | Test Lead | Equipo |
| Sincronización Interna | Revisar si hay bloqueos visuales o fallas graves del sistema completo. | Semanal | Reunión | Test Lead | Equipo |
| Reporte de Bugs | Registrar errores de usabilidad, diseño responsivo o seguridad. | Constante | GitHub Issues / Projects | Test Analysts | Equipo / Devs |
| Dudas y Consultas | Aclarar comportamientos esperados de los flujos de usuario. | Constante | WhatsApp | Todo el equipo | Todo el equipo |

---

## 4. Registro de Riesgos

Definimos la severidad con la fórmula: $P \times I = S$ (Probabilidad $\times$ Impacto = Severidad), en una escala del 1 al 5 para probabilidad e impacto.

### 4.1. Matriz de Riesgos

| N° | Riesgo Detectado | P | I | S | Plan de Mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Inestabilidad del entorno local de Docker al simular flujos E2E de larga duración. | 2 | 4 | 8 | Realizar limpiezas periódicas de volumenes en Docker y reiniciar contenedores antes de iniciar ciclos largos de pruebas. |
| 2 | La base de datos local de prueba se corrompe al hacer pruebas repetitivas de escritura y borrado. | 3 | 4 | 12 | Contar con un script SQL o dump limpio para restaurar los datos de simulación en pocos segundos. |
| 3 | Inconsistencias en el diseño adaptable de la UI que impidan presionar botones clave en pantallas móviles. | 4 | 3 | 12 | Utilizar las herramientas de desarrollo de Brave y Edge para simular resoluciones móviles desde el día uno de diseño de casos. |
| 4 | Errores en la configuración de zonas horarias en las computadoras de los testers que alteren los resultados esperados. | 3 | 4 | 12 | Estandarizar la hora del sistema en UTC y validar siempre bajo el middleware de zona horaria de Perú configurado por defecto. |
| 5 | Retrasos en la entrega de correcciones por parte del equipo de desarrollo, deteniendo el re-testing. | 3 | 5 | 15 | Priorizar los flujos críticos de negocio (Happy Path) y ejecutar pruebas exploratorias en módulos secundarios mientras se espera la corrección. |

---

## 5. Estrategia de Prueba

### 5.1. Subproceso de Prueba
* **Pruebas de Sistema (System Testing):** Enfocadas en el flujo completo del usuario  (usabilidad y seguridad).

### 5.2. Entregables de Prueba

* Informe de casos de prueba de sistemas
* Catalogo de pruebas

### 5.3. Técnicas de diseño de Pruebas
Aplicaremos técnicas de caja negra pensadas de manera humana y práctica:
* Partición de Equivalencia (PE)
* Análisis de Valores Límite (AVL)
* Pruebas de Transición de Estados
* Pruebas de Toma de Desición

### 5.4. Criterio de Finalización de Prueba
Se considerarán finalizadas las pruebas cuando el 100% de los flujos de negocio críticos (como registrar actividades y ver el dashboard actualizado) funcionen correctamente

### 5.5. Métricas
* **Tasa de Éxito de Flujos de Negocio:** (Flujos de usuario exitosos / Total de flujos de usuario probados) * 100%.
* **Densidad de Defectos en UI:** Total de fallas estéticas o de alineación encontradas por página.
* **Tiempo Promedio de Carga del Dashboard:** Medido visualmente con herramientas del desarrollador (Brave/Edge) tras registrar datos masivos.
* **Cobertura de Requisitos del Sistema:** (Requisitos del sistema probados / Requisitos totales catalogados) * 100%.

### 5.6. Requisitos del entorno de Prueba

**5.6.1. Ambiente de pruebas**
* **Navegadores:** Google Chrome y Brave.
* **Sistemas Operativos:** Windows 11 Home/Pro y Debian GNU/Linux 13.5.

**5.6.2. Herramientas de pruebas**
* **Docker Compose:** Para empaquetar y levantar la versión estable de BabyBuddy.
* **Herramientas de Desarrollador de Navegadores:** Para inspección de consola de errores, estilos CSS dinámicos y simulación de redes lentas (para ver cómo responde la interfaz gráfica ante demoras).

---

## 6. Actividades y Estimados de Prueba

### 6.1. Definición de la Estructura General de Pruebas
Mapear los flujos principales de BabyBuddy que involucran a todo el sistema 

### 6.2. Diseño de los casos de prueba
Redactar los pasos detallados de cada prueba de sistema usando un formato sencillo e intuitivo de entender para cualquier tester del equipo.

### 6.3. Preparación del entorno
Levantar los contenedores de Docker, verificar acceso local a través de `localhost:8000`, poblar datos simulados iniciales y configurar la visualización en los navegadores establecidos.

### 6.4. Ciclo de ejecución de pruebas
Ejecutar todos los flujos de extremo a extremo propuestos. Documentar cualquier problema de diseño adaptable, de sincronización de datos o bloqueos lógicos.

---

## 7. Personal

### 7.1. Roles, Actividades y Responsabilidades
Utilizamos la matriz RACI (Responsable, Apoyo, Consultado, Informado) mapeada directamente a las actividades de la Sección 6:

* **Actividad 1:** Definición de la Estructura General
* **Actividad 2:** Diseño de los casos de prueba
* **Actividad 3:** Preparación del entorno
* **Actividad 4:** Ciclo de ejecución

| Rol/Actividad | Act. 1 | Act. 2 | Act. 3 | Act. 4 | Act. 5 | Act. 6 | Act. 7 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Instructor | I | I | I | I | I | I | I |
| Test Lead | A | A | I | A | A | A | A |
| Test Analyst | C | R | C | R | R | R | C |
| Test Design | R | C | C | C | C | C | C |
| Test Architect | C | I | R | I | I | I | I |

### 7.2. Necesidades de Contratación
El equipo de control de calidad asignado cuenta con la disponibilidad técnica y el compromiso académico para ejecutar esta etapa de Pruebas de Sistema. No se requiere la adición de personal externo al grupo de proyecto.

### 7.3. Necesidades de Entrenamiento
Para asegurar el éxito de la fase de pruebas de sistema, el equipo se capacitará de manera práctica en:
* Uso de las herramientas de desarrollo en Brave y Microsoft Edge (inspección de consola, adaptabilidad responsive y depuración de red).
* Manejo de contenedores con comandos básicos de Docker (`docker-compose down -v` y `docker-compose up`) para asegurar una base de datos limpia.
* Estructuración correcta de reportes en GitHub usando plantillas que incluyan pasos para reproducir y capturas de pantalla.

---

## 8. Cronograma
El cronograma de actividades de sistema se coordina a través de la pestaña de proyectos del repositorio.
* **Enlace:** https://github.com/users/acahuib/projects/3