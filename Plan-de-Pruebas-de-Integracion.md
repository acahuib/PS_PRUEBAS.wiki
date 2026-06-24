**BABYBUDDY - PLAN DE PRUEBAS DE INTEGRACIÓN**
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
| 1.0 | Manuel M. Champi Sanchez | Versión inicial del documento | 03/05/2026 |
| 1.5 | Manuel M. Champi Sanchez | Se agregaron puntos mas especificos| 10/06/2026 |
| 2.0 | Manuel M. Champi Sanchez | Versión final del plan de pruebas de integracion con todo e items. | 23/06/2026 |

---

## 1. Introducción

### 1.1. Alcance
El propósito de este plan es organizar y definir cómo vamos a revisar que las distintas partes de BabyBuddy se comuniquen bien entre sí. En las **Pruebas de Integración**, nos centramos en los "cables lógicos" que conectan las pantallas, los formularios, la base de datos y la API, asegurando que la información viaje de forma rápida, correcta y sin perder ningún dato en el camino.

### 1.2. Referencias
* ISO/IEC/IEEE 29119
* Documentación oficial de BABYBUDDY
* [Plan-de-Pruebas-Unitarias.md](file:///C:/Users/sailax/Documents/PS-Proyecto/PS_PRUEBAS.wiki/Plan-de-Pruebas-Unitarias.md)
* Catalogo de Requisitos Funcionales y No funcionales de BABYBUDDY

### 1.3. Glosario
* **Integration Testing (Pruebas de Integración):** Tipo de prueba enfocado en verificar el correcto ensamblaje y la comunicación entre múltiples componentes o módulos de software.
* **API:** Interfaz de Programación de Aplicaciones (Application Programming Interface).
* **CRUD:** Crear, Leer, Actualizar, Eliminar (Create, Read, Update, Delete).
* **ORM:** Mapeo Objeto-Relacional (Object-Relational Mapping), que traduce los datos de la base de datos a objetos de código de Django.
* **JSON:** Formato ligero de intercambio de datos en formato de texto.
* **Coverage:** Porcentaje de líneas de código que son ejecutadas y probadas por nuestra suite de tests.

---

## 2. Contexto de las Pruebas

### 2.1. Proyecto / Subprocesos de Prueba
El Sistema BabyBuddy consta de los siguientes módulos lógicos:
* **Módulo CORE (El motor del sistema):** Es el corazón de la aplicación. Guarda los datos clave como las comidas, siestas y pañales del bebé. Verificamos cómo se conecta con los formularios que llena el usuario.
* **Módulo API (El puente externo):** Es la puerta trasera que permite que un reloj inteligente o una aplicación de celular mande o reciba datos de BabyBuddy sin abrir la página web. Probamos cómo traduce la información para el motor central.
* **Módulo BABYBUDDY (El director de orquesta):** Controla las configuraciones generales del sistema (como los idiomas y la hora). Probamos que aplique estas reglas a todos los demás módulos de forma transparente.
* **Módulo DASHBOARD (El panel de inicio):** La pantalla principal que ve el usuario apenas entra. Revisa en tiempo real los datos del motor central para hacer cálculos al instante.
* **Módulo REPORTS (Los reportes y gráficos):** Agarra el historial de varias semanas del motor central y lo convierte en gráficos organizados para el médico.

### 2.2. Elementos de Prueba (Conexión de Módulos)
En esta fase probamos las conexiones lógicas entre las piezas clave de la aplicación:

* **Integración del formulario con la pantalla y la base de datos (Core-Forms-Views):** Probamos el camino completo que hacen los datos de la interfaz al backend. Nos aseguramos de que cuando un usuario escribe en la pantalla cuánta leche tomó el bebé, el sistema valide errores (como no permitir valores negativos), pase la información correctamente mediante las vistas y la guarde en la base de datos a través del ORM.
* **Integración de los registros con la Línea de Tiempo (Core-Timeline):** Probamos el ordenamiento cronológico. Si un papá registra una siesta a las 2:00 PM y luego un cambio de pañal a las 3:00 PM, el sistema debe ordenar de forma automática y cronológica los eventos en la línea de tiempo principal.
* **Integración de la API y el "Traductor" de datos (Core-API-Serializers):** Probamos el flujo de datos externo. Nos aseguramos de que cuando un dispositivo inteligente (smartwatch) envíe información, el serializador (el traductor de la API) sea capaz de validar el formato JSON y guardarlo de forma correcta en los modelos del Core.
* **Integración del control de hora automática (Babybuddy-Middleware-Core):** Probamos el guardián de zonas horarias. Cuando el usuario registra un evento, el middleware de BabyBuddy debe interceptar la solicitud y aplicar la zona horaria del usuario (ejemplo: Perú), impidiendo que se guarde con la hora por defecto del servidor internacional en UTC.
* **Integración del Panel de Inicio en tiempo real (Dashboard-Core-Templates):** Probamos los cálculos en pantalla. Validamos que la plantilla del Dashboard consulte al Core el último registro de pañal, realice el cálculo temporal correspondiente y dibuje dinámicamente mensajes como *"Hace 2 horas cambiaste el último pañal"*.
* **Integración de los Reportes con los Gráficos visuales (Reports-Core-Graphs):** Probamos la generación de estadísticas. Nos aseguramos de que el módulo de reportes pueda agrupar el historial mensual del Core (ej. horas de sueño acumuladas) y pasárselos como un arreglo estructurado al plugin visual para renderizar gráficos sin errores de cálculo.

### 2.3. Alcance de la Prueba
* **Incluido:** La interacción y el intercambio de datos entre los 5 módulos descritos en el acápite 2.2.
* **Excluido:** Pruebas unitarias de funciones aisladas y pruebas de usabilidad del diseño visual de la interfaz.

### 2.4. Suposiciones y Restricciones

**2.4.1. Suposiciones**
* El ambiente de pruebas es un clon del repositorio original, de forma que al probar este no afecte al proyecto original en producción.

**2.4.2. Restricciones**
* Las reuniones semanales presenciales del equipo se realizarán los días jueves de 12:20 a 12:40 pm.

### 2.5. Partes Interesadas

| Rol | Responsabilidades en Pruebas de Integración |
| :--- | :--- |
| Docente | Revisión del Plan de Pruebas de Integración.<br>Aprobación del plan y del cronograma de ejecución del equipo. |

---

## 3. Comunicación de las Pruebas

| Punto de Comunicación | Propósito | Frecuencia | Medios | Responsable | Audiencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reunión de Inicio | Explicar cómo se conectan los módulos y qué va a probar cada uno. | Una vez | Reunión | Test Lead | Equipo |
| Reuniones Internas | Ver si las pantallas y la base de datos se están conectando bien. | Semanal | Reunión | Test Lead | Equipo |
| Reporte de Estado | Reportar qué flujos de integración ya se probaron y cuáles fallaron. | 2 a 3 veces por Semana | GitHub Projects | Test Lead | Equipo |
| Reporte de Hitos | Validar el alcance en fechas clave. | En la fecha indicada | GitHub Projects | Test Lead | Equipo |
| Preguntas Rápidas | Resolver dudas técnicas puntuales durante el desarrollo. | Constante | WhatsApp | Equipo | Equipo |

---

## 4. Registro de Riesgos

El impacto (I) y la probabilidad (P) se determinan entre 1 y 5, donde la severidad es $P \times I = S$ (escala de 1 a 25).

### 4.1. Matriz de Riesgos

| N° | Riesgo Detectado | P | I | S | Plan de Mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Retrasos en la implementación de pruebas integrales. | 2 | 5 | 10 | Evaluar el avance del desarrollo de las pruebas y re-planificar acorde al avance de ser necesario. |
| 2 | Retrasos en la elaboración del informe de pruebas integrales. | 3 | 5 | 15 | Evaluar el progreso del informe y re-planificar acorde al avance de las ejecuciones. |
| 3 | Problemas con el despliegue local de cada miembro del equipo. | 2 | 4 | 8 | Brindar asesoría personal a cada miembro del equipo y estandarizar el archivo docker-compose. |
| 4 | Errores en la configuración de las herramientas de automatización de pruebas. | 3 | 4 | 12 | Dedicar tiempo de entrenamiento individual y grupal en el uso del framework Django Test. |
| 5 | Retrasos en la corrección de defectos debido a la disponibilidad del equipo. | 4 | 4 | 16 | Asignar tiempo específico y diario de los desarrolladores para resolver bloqueos de integración. |
| 6 | Retraso de algún integrante en sus responsabilidades o tareas. | 4 | 5 | 20 | Realizar revisiones interdiarias. Ofrecer apoyo técnico grupal. De ser necesario y justificado al Test Lead, extender la entrega sin afectar el HITO 2. |

---

## 5. Estrategia de Prueba

### 5.1. Subproceso de Prueba
* **Pruebas de Integración (Integration Testing):** Enfoque incremental Bottom-Up (probando primero las capas inferiores de base de datos y serializadores, ascendiendo luego a vistas y templates de usuario).

### 5.2. Entregables de Prueba
* Informe / Reporte de Pruebas de Integración con el listado de conexiones validadas y defectos.

### 5.3. Técnicas de diseño de Pruebas
Se estima el uso de pruebas de caja negra aplicadas de manera práctica:
* Partición de Equivalencia (PE)
* Análisis de Valores Límite (AVL)
* Tabla de Decisión
* Transición de Estados:*
### 5.4. Criterio de Finalización de Prueba
Las pruebas de integración deben alcanzar una cobertura mínima de requisitos del 85% y todos los escenarios principales deben correr sin defectos críticos o bloqueantes.

### 5.5. Métricas
* **Tasa de éxito de integración:** (Casos de prueba exitosos / Total de casos ejecutados) * 100%.
* **Porcentaje de cobertura de interfaces:** (Interfaces probadas / Total de interfaces del sistema) * 100%.
* **Tasa de detección de defectos:** Defectos detectados / Total de casos de integración ejecutados.
* **Tiempo promedio de resolución de defectos de interfaz:** Tiempo desde la detección del bug hasta su resolución final.

### 5.6. Requisitos del entorno de Prueba

**5.6.1. Ambiente de pruebas**
* **Navegadores:** Google Chrome y Brave.
* **Sistemas Operativos:** Windows 11 Pro/Home y Debian GNU/Linux 13.5.

**5.6.2. Herramientas de pruebas**
* **Django Test:** Framework nativo en Python para ejecutar la suite de integración.
* **Coverage.py:** Herramienta que mide el porcentaje exacto de código integrado cubierto.
* **Docker Compose:** Para empaquetar de forma exacta el entorno local de los testers.

---

## 6. Actividades y Estimados de Prueba

### 6.1. Definición de la Estructura General de Pruebas
Identificar y listar detalladamente todos los puntos de contacto e interfaces lógicas entre los módulos de BabyBuddy.

### 6.2. Diseño de los casos de prueba
Redactar la lista de escenarios de prueba usando límites lógicos y aplicados a las conexiones descritas en la sección 2.2.. Tambien auditar y documentar las pruebas ya existentes que trae el proeycto en si.

### 6.3. Preparación del entorno
Desplegar Docker localmente, inicializar datos de prueba falsos y comprobar que las interfaces de la API y vistas locales estén listas para recibir peticiones.

### 6.4. Ciclo de ejecución de pruebas
Correr los scripts e inspecciones funcionales con el fin de descubrir fallos en la interacción de datos, registrando los defectos encontrados.

---

## 7. Personal

### 7.1. Roles, Actividades y Responsabilidades
Matriz RACI asociada a las 7 actividades detalladas en la Sección 6:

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

### 7.2. Necesidades de Contratación
El equipo asignado cuenta con los roles correspondientes y el compromiso académico idóneo para culminar con éxito esta fase de Pruebas de Integración. No se requiere contratar ni sumar miembros adicionales.

### 7.3. Necesidades de Entrenamiento
Para garantizar un trabajo eficiente, se ha pautado entrenamiento práctico obligatorio para todo el equipo en:
* Uso de Docker Compose para levantar y refrescar el entorno local (`docker-compose down -v` para limpiar la base de datos).
* Estructura de pruebas de integración en Django usando `APITestCase` para simular peticiones externas a la API.
* Lectura e interpretación del reporte generado por la herramienta `Coverage` para identificar qué caminos de las vistas no han sido cubiertos por las pruebas.

---

## 8. Cronograma
Las tareas y hitos de integración están asignados y se actualizan en el panel de proyectos de GitHub.
* **Enlace:** https://github.com/users/acahuib/projects/3



