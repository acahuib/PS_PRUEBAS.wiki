# BABYBUDDY — PLAN DE PRUEBAS DE INTEGRACIÓN

---

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Manuel M. Champi Sanchez | Versión inicial del documento | 03/05/2026 |
| 1.5 | Manuel M. Champi Sanchez | Versión mejorada del documento, aplicando ISO/IEC/IEEE 29119 | 10/06/2026 |
| 2.0 | Manuel M. Champi Sanchez | Versión revisada con lenguaje claro y ejemplos concretos | 20/06/2026 |

---

## Índice

1. [Introducción](#1-introducción)
2. [¿Qué vamos a probar?](#2-qué-vamos-a-probar)
3. [Cómo nos comunicamos](#3-cómo-nos-comunicamos)
4. [¿Qué puede salir mal?](#4-qué-puede-salir-mal)
5. [Cómo vamos a probar](#5-cómo-vamos-a-probar)
6. [Paso a paso del trabajo](#6-paso-a-paso-del-trabajo)
7. [Equipo y responsabilidades](#7-equipo-y-responsabilidades)
8. [Cronograma](#8-cronograma)

---

## 1. Introducción

### 1.1. ¿De qué trata este documento?

En el HITO anterior probamos cada pieza del sistema por separado, como si revisáramos las ruedas, el motor y el volante de un carro por separado. Ahora, en este HITO, vamos a ver si todas esas piezas **funcionan bien juntas** cuando las conectamos.

A eso se le llama **Pruebas de Integración**: verificar que los módulos de Baby Buddy se pasen información correctamente entre ellos, sin que se pierda nada, se duplique o se corrompa en el camino.

> **Ejemplo sencillo:** Cuando una mamá registra una siesta de su bebé en el formulario web, ¿ese dato llega bien a la base de datos? ¿El dashboard lo muestra correctamente después? ¿Si consulta por la API desde su celular, obtiene la misma información? Eso es lo que vamos a verificar.

### 1.2. Referencias utilizadas

* **ISO/IEC/IEEE 29119** — Estándar internacional de pruebas de software que nos guía en la estructura de este plan.
* Documentación oficial de BabyBuddy
* Repositorio del proyecto en GitHub

### 1.3. Glosario — "¿Qué significa eso?"

> Esta sección es para que nadie se quede con dudas al leer el documento.

| Término | En palabras simples |
| :--- | :--- |
| **Prueba de Integración** | Verificar que dos o más partes del sistema funcionen bien juntas, no de forma aislada. |
| **Módulo** | Un bloque o sección del sistema que hace una tarea específica (ej: el módulo API solo se encarga de recibir/enviar datos externos). |
| **API** | La "ventanilla de atención" del sistema para aplicaciones externas (celulares, relojes inteligentes). Envían una petición y reciben una respuesta. |
| **CRUD** | Las 4 operaciones básicas que hace cualquier sistema: **C**rear, **R**ead (leer), **U**pdate (actualizar), **D**elete (borrar). |
| **REST / JSON** | La forma estándar en que los sistemas se comunican por internet. JSON es el "idioma" común: un formato de texto que entienden todos los dispositivos. |
| **ORM** | El "traductor" entre Python y la base de datos. En vez de escribir SQL a mano, usamos código Python y el ORM lo convierte automáticamente. |
| **Middleware** | Un "guardia de seguridad" invisible que intercepta cada petición antes de que llegue al sistema. Puede revisar, modificar o rechazar la información. |
| **Serializer** | El "empaquetador": convierte los objetos Python de la base de datos a formato JSON para enviarlos al exterior, y viceversa. |
| **Happy Path** | El escenario ideal donde todo sale bien. Ejemplo: el usuario ingresa datos correctos y el sistema los guarda sin errores. |
| **Cobertura** | El porcentaje del sistema que sí fue probado. Si tenemos 10 funciones y probamos 9, la cobertura es 90%. |

---

## 2. ¿Qué vamos a probar?

### 2.1. Los 5 módulos de Baby Buddy

Imagina que Baby Buddy es como un hospital pequeño. Cada módulo es un área del hospital:

| Módulo | Analogía | Qué hace realmente |
| :--- | :--- | :--- |
| **CORE** 🏥 | La sala de registros | Guarda todos los datos: sueños, comidas, pañales, medicamentos, peso del bebé. Es el corazón del sistema. |
| **API** 🚪 | La ventanilla de urgencias | Permite que apps externas (un celular, un reloj, Home Assistant) manden o pidan información sin abrir el navegador. |
| **BABYBUDDY** 🎛️ | La administración del hospital | Controla la configuración general: idiomas, zonas horarias, usuarios, permisos. Sus reglas aplican a todo lo demás. |
| **DASHBOARD** 📋 | El tablero de enfermería | La pantalla principal que ves al entrar. Muestra en tiempo real lo que pasó con el bebé: "Última siesta: hace 2 horas". |
| **REPORTS** 📊 | El consultorio del médico | Toma el historial de semanas o meses y genera gráficas para que el pediatra pueda analizar el crecimiento y patrones. |

### 2.2. Las 6 conexiones que vamos a probar

Aquí está el corazón de este plan. No probamos los módulos solos, probamos **los cables que los conectan**:

---

#### 🔌 Conexión 1 — Formulario → Base de datos (Core-Forms-Views)

**¿Qué estamos probando?**
El camino que recorre un dato desde que el usuario lo escribe hasta que se guarda en la base de datos.

**Ejemplo del mundo real:**
Una mamá anota en el formulario que su bebé comió 120 ml de leche a las 3:00 PM. Verificamos que:
1. El sistema detecte si el valor es inválido (ej: -5 ml o "ciento veinte")
2. Si es válido, lo guarde correctamente en la base de datos
3. Que no se pierda ni se distorsione ningún dato en el camino

**¿Por qué importa?** Porque si aquí hay un error, todos los reportes y el dashboard mostrarán datos incorrectos.

---

#### 🔌 Conexión 2 — Registros en orden cronológico (Core-Timeline)

**¿Qué estamos probando?**
Que el sistema ordene automáticamente los eventos por hora, no por el orden en que fueron ingresados.

**Ejemplo del mundo real:**
Un papá ingresa 3 eventos en este orden al sistema:
- Siesta registrada a las 2:00 PM
- Comida registrada a las 4:00 PM
- Pañal registrado a las 3:00 PM

La línea de tiempo debe mostrarlos así: **2:00 PM → 3:00 PM → 4:00 PM**. Si los muestra en el orden en que se ingresaron, hay un bug.

---

#### 🔌 Conexión 3 — API con el traductor de datos (Core-API-Serializers)

**¿Qué estamos probando?**
Que cuando una app externa pide información, el sistema la "traduzca" correctamente al formato JSON y la entregue completa y sin errores.

**Ejemplo del mundo real:**
Una app de celular pide: "Dame los registros de sueño de hoy". El sistema debe:
1. Buscar esos registros en la base de datos
2. Convertirlos a JSON (el idioma universal)
3. Enviárselos a la app correctamente

Es como un intérprete que habla dos idiomas: Python (interno) y JSON (externo). Probamos que no cometa errores de traducción.

---

#### 🔌 Conexión 4 — Control automático de zona horaria (Babybuddy-Middleware-Core)

**¿Qué estamos probando?**
Que el sistema siempre use la hora local del usuario, no la hora del servidor.

**Ejemplo del mundo real:**
El servidor de Baby Buddy puede estar en EE.UU. (UTC-5). El usuario está en Perú (UTC-5, pero en horario de verano puede variar). Si la mamá registra una siesta "ahora", el sistema debe guardarla con la **hora de Perú**, no con la del servidor. El middleware es el guardián que intercepta cada registro y corrige la hora antes de guardarlo.

**¿Por qué importa?** Porque si esto falla, los reportes mostrarán horarios incorrectos y el médico no podrá confiar en los datos.

---

#### 🔌 Conexión 5 — Dashboard en tiempo real (Dashboard-Core-Templates)

**¿Qué estamos probando?**
Que el dashboard calcule correctamente el tiempo transcurrido y muestre la información actualizada.

**Ejemplo del mundo real:**
El bebé tuvo su último pañal a las 4:00 PM. Son las 6:15 PM. El dashboard debe mostrar: **"Último pañal: hace 2 horas y 15 minutos"**.

Verificamos que:
- El cálculo matemático sea correcto
- Si no hay registros, muestre "Sin registros" (no un error o número negativo)
- Al recargar la página, el tiempo se actualice

---

#### 🔌 Conexión 6 — Reportes con gráficas (Reports-Core-Graphs)

**¿Qué estamos probando?**
Que el sistema pueda tomar semanas de datos y convertirlos en una gráfica correcta y sin errores visuales.

**Ejemplo del mundo real:**
El pediatra quiere ver el patrón de sueño de mayo. El sistema debe:
1. Ir a la base de datos y recoger todos los registros de sueño de mayo
2. Agruparlos (ej: total de horas por día)
3. Pasarlos correctamente al motor de gráficas
4. Generar una gráfica visual que refleje exactamente los datos reales

Si hay un error en el paso 3, la gráfica puede mostrar valores incorrectos aunque los datos estén bien guardados.

---

### 2.3. ¿Qué NO vamos a probar aquí?

Para ser claros y no perdernos:

- ❌ No probamos el funcionamiento interno de cada módulo por separado (eso ya fue el HITO 1)
- ❌ No probamos la experiencia completa del usuario de principio a fin (eso será el HITO 3 — Pruebas de Sistema)
- ❌ No probamos rendimiento ni seguridad en este HITO

### 2.4. Supuestos y restricciones

**Lo que asumimos que es verdad antes de empezar:**
- Cada miembro del equipo tiene el proyecto corriendo de forma local en su computadora
- Las pruebas se hacen en una copia del proyecto, no en el original (así si algo se rompe, no afecta al repositorio real)

**Limitaciones que tenemos:**
- Las reuniones presenciales del equipo completo solo son los **jueves de 12:20 a 12:40 PM**

### 2.5. ¿Quién está involucrado?

| Persona | ¿Qué hace en relación a este plan? |
| :--- | :--- |
| **Docente — Dr. Robert Edison Arisaca Mamani** | Revisa y aprueba el plan. Revisa el cronograma. |
| **Equipo ESCARABAJO** | Diseña, ejecuta y documenta las pruebas. |

---

## 3. Cómo nos comunicamos

> La comunicación es clave. Aquí definimos cuándo y cómo nos avisamos las cosas.

| ¿Cuándo? | ¿Para qué? | ¿Cada cuánto? | ¿Cómo? | ¿Quién lo organiza? |
| :--- | :--- | :--- | :--- | :--- |
| **Reunión de inicio** | Explicar qué va a probar cada uno y cómo se conectan los módulos | Una sola vez | Reunión presencial | Test Lead |
| **Reuniones internas** | Revisar si las conexiones están funcionando bien o si hay problemas | Cada semana | Reunión | Test Lead |
| **Reporte de estado** | Informar qué pruebas se ejecutaron, cuáles pasaron y cuáles fallaron | 2 o 3 veces por semana | GitHub Projects | Test Lead |
| **Reporte de hitos** | Confirmar si se alcanzó el objetivo del HITO | En la fecha del hito | GitHub Projects | Test Lead |
| **Consultas rápidas** | Resolver dudas del día a día | Cuando sea necesario | WhatsApp | Todo el equipo |

---

## 4. ¿Qué puede salir mal?

> Identificar los riesgos antes de que ocurran nos permite reaccionar rápido si algo falla.

**Cómo leemos la tabla:** `P` = Probabilidad de que ocurra (1=casi nunca, 5=casi seguro). `I` = Impacto si ocurre (1=mínimo, 5=crítico). `S` = Severidad = P × I (mientras más alto, más urgente manejarlo).

| N° | ¿Qué podría fallar? | P | I | S | ¿Qué hacemos si pasa? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Nos atrasamos en implementar las pruebas | 2 | 5 | 10 | Revisamos el avance y replanificamos las tareas |
| 2 | Nos atrasamos en escribir el informe final | 3 | 5 | 15 | Revisamos el progreso del informe y ajustamos las fechas |
| 3 | Alguien del equipo no puede hacer funcionar el proyecto en su computadora | 2 | 4 | 8 | Le damos soporte personal. Si varios tienen el mismo problema, hacemos una reunión grupal |
| 4 | Las herramientas de prueba (Django Test, Coverage) no funcionan correctamente | 3 | 4 | 12 | Buscamos la documentación oficial y aprendemos a configurarlas bien |
| 5 | Un error tarda mucho en corregirse porque el equipo no tiene tiempo | 4 | 4 | 16 | Reservamos tiempo específico solo para corregir errores, sin otras tareas encima |
| 6 | Un integrante se atrasa en sus responsabilidades | 4 | 5 | 20 | Revisamos el avance cada dos días. Le ofrecemos apoyo. Si la situación lo permite y no afecta al HITO, se puede ajustar su fecha de entrega. El integrante debe explicar al Test Lead qué pasó. |

---

## 5. Cómo vamos a probar

### 5.1. Tipo de prueba de este HITO

En este HITO solo hacemos **Pruebas de Integración**: verificar que los módulos se hablen bien entre sí.

### 5.2. ¿Qué vamos a entregar al final?

Al terminar este HITO, el equipo entrega:

1. **El código de pruebas actualizado** — visible en GitHub Actions (se ejecuta automáticamente con cada cambio de código)
2. **El Informe de Pruebas de Integración** — un documento que responde: ¿qué conexiones probamos?, ¿cuáles funcionaron?, ¿cuáles fallaron?, ¿cuántos errores encontramos?

### 5.3. Técnicas que usamos para diseñar los casos

> Estas técnicas nos ayudan a pensar en qué casos probar sin perdernos ni repetir trabajo.

| Técnica | ¿Qué es en palabras simples? | Ejemplo en BabyBuddy |
| :--- | :--- | :--- |
| **Partición de Equivalencia** | Agrupamos los datos en: "datos válidos" y "datos inválidos". Si un caso válido funciona, asumimos que todos los válidos funcionan igual. | Para el campo "cantidad de leche": válido = 120 ml, inválido = -5 ml o "ciento veinte" |
| **Análisis de Valores Límite** | Probamos justo en los bordes del límite permitido, porque ahí es donde suelen ocurrir los errores. | Si el máximo es 150 caracteres para un nombre: probamos con 149, 150 y 151 caracteres |
| **Tabla de Decisión** | Cuando hay varias condiciones que pueden combinarse, las listamos todas en una tabla para no olvidar ninguna combinación. | Pañal: ¿húmedo? ¿sólido? ¿ambos? Cada combinación tiene un resultado diferente |
| **Transición de Estados** | Cuando algo puede tener varios estados (ej: temporizador activo/pausado/detenido), probamos que el cambio entre estados funcione bien. | Temporizador activo → pausar → debe conservar el tiempo acumulado → reanudar → continúa desde donde estaba |

### 5.4. ¿Cuándo damos por terminadas las pruebas?

Las pruebas de integración se consideran completas cuando:

- ✅ Se alcanza una **cobertura de requisitos del 85% o más** (ej: si hay 20 conexiones a probar, al menos 17 deben estar probadas)
- ✅ No existen **errores bloqueantes** sin resolver (un error bloqueante es uno que impide que otras pruebas puedan ejecutarse)

### 5.5. ¿Qué números vamos a medir?

> Estas métricas son nuestra "boleta de calificaciones" como equipo QA.

| Métrica | ¿Qué mide? | Cómo se calcula |
| :--- | :--- | :--- |
| Casos ejecutados | Cuántas pruebas corrimos en total | Conteo directo |
| Casos exitosos | Cuántas pruebas pasaron | Conteo directo |
| Casos fallidos | Cuántas pruebas encontraron un error | Conteo directo |
| **Tasa de éxito** | Qué porcentaje de las pruebas pasó | (Exitosos ÷ Ejecutados) × 100 |
| **Cobertura de requisitos** | Qué porcentaje de los requisitos fue probado | (Requisitos probados ÷ Total de requisitos) × 100 |
| Defectos detectados | Cuántos errores nuevos encontramos | Conteo directo |
| Defectos resueltos | Cuántos errores ya fueron corregidos | Conteo directo |
| Tiempo promedio de resolución | Cuánto tarda el equipo en corregir un error | Suma de días de resolución ÷ Total de defectos |

> **Referencia del HITO 1 (Pruebas Funcionales):** Se ejecutaron 171 casos, con una tasa de éxito del **88.30%** y cobertura de requisitos del **94.3%**. Ese es nuestro punto de partida para comparar.

### 5.6. ¿Con qué herramientas trabajamos?

**Computadoras y sistemas operativos del equipo:**

| Componente | Detalle |
| :--- | :--- |
| Navegadores | Microsoft Edge, Brave |
| Sistemas Operativos | Windows 11 Pro, Windows 11 Home, Debian 13.5 Trixie |

**Herramientas de prueba:**

| Herramienta | ¿Para qué sirve? | ¿Cómo la usamos? |
| :--- | :--- | :--- |
| **Django Test** | Ejecuta automáticamente todos los archivos de prueba del proyecto | `python manage.py test` |
| **Coverage** | Nos dice qué porcentaje del código fue "tocado" durante las pruebas | `coverage run manage.py test` + `coverage report` |
| **Docker Compose** | Levanta todo el sistema en cualquier computadora del equipo con un solo comando, sin instalaciones manuales | `docker compose up` |
| **Gulp** | Prepara los archivos del frontend (CSS, JS) antes de que podamos usar la app | Se ejecuta automáticamente |

### 5.7. ¿Qué hacemos si un error se corrige?

Cuando alguien corrige un error que habíamos encontrado:

1. **Re-testing:** Volvemos a ejecutar exactamente el mismo caso de prueba que falló, con los mismos datos, para confirmar que ahora sí funciona.
2. **Prueba de regresión:** Ejecutamos las demás pruebas para asegurarnos de que la corrección no haya roto algo que antes funcionaba bien.

> **Analogía:** Es como cuando arreglan una fuga de agua en casa. Primero abren la llave del lugar donde estaba la fuga (re-testing) y luego revisan todas las otras llaves de la casa (regresión) para asegurarse de que la reparación no afectó las cañerías de otros cuartos.

### 5.8. ¿Cuándo paramos y cuándo seguimos?

**Paramos las pruebas si:**
- Hay un error tan grave que impide ejecutar otras pruebas (error bloqueante)
- Los módulos principales del sistema no se conectan entre sí
- El entorno de pruebas está inestable y los resultados no son confiables
- No tenemos datos de prueba para continuar

> Si paramos, el equipo documenta la situación en WhatsApp y avisa al Test Lead para coordinar con quien pueda resolverlo.

**Reanudamos cuando:**
- Los errores críticos fueron corregidos y verificados con re-testing
- Tenemos datos de prueba válidos disponibles
- El Test Lead y el Docente aprueban que podemos continuar

---

## 6. Paso a paso del trabajo

> Esta es la hoja de ruta del HITO. Cada actividad depende de la anterior.

### Actividad 1 — Mapear las conexiones
Listar todos los puntos donde los módulos se tocan (ej: dónde se conecta la API con el Core, dónde el Dashboard lee del Core). Esto nos da el mapa de lo que vamos a probar.

**Resultado esperado:** Una lista clara de las 6 conexiones a probar (ya definidas en la sección 2.2).

### Actividad 2 — Diseñar los casos de prueba
Con el mapa de conexiones, diseñar los escenarios específicos que vamos a ejecutar. Usar las técnicas de la sección 5.3 para no dejar huecos.

**Resultado esperado:** Un catálogo de casos de prueba de integración con datos de entrada y resultados esperados.

### Actividad 3 — Preparar el entorno
- Levantar Docker en cada computadora del equipo
- Cargar los datos de prueba iniciales (`python manage.py fake`)
- Verificar que el proyecto corre correctamente antes de empezar

**Resultado esperado:** Cada miembro del equipo con el sistema corriendo y listo para probar.

### Actividad 4 — Primer ciclo de ejecución
Ejecutar todos los casos de prueba diseñados. Cuando se encuentre un error, documentarlo inmediatamente con:
- ¿Qué se hizo?
- ¿Qué resultado se obtuvo?
- ¿Qué resultado se esperaba?

**Comando clave:**
```bash
coverage run --source='.' manage.py test api core babybuddy dashboard reports
coverage report -m
```

**Resultado esperado:** Lista de pruebas pasadas y fallidas, con defectos documentados.

### Actividad 5 — Segundo ciclo (corrección y regresión)
- Corregir los errores encontrados en el primer ciclo
- Ejecutar nuevamente las pruebas fallidas (re-testing)
- Ejecutar todas las demás pruebas para verificar que nada se rompió (regresión)
- Agregar casos de prueba para escenarios que no estaban cubiertos (fuera del happy path)

**Resultado esperado:** Reducción del número de defectos activos.

### Actividad 6 — Tercer ciclo (verificación final)
Ejecutar la suite completa de pruebas por última vez para confirmar:
- Que los errores corregidos siguen funcionando
- Que ninguna corrección rompió algo nuevo
- Que la cobertura alcanzó el 85% o más

**Resultado esperado:** Suite de pruebas estable y cobertura ≥ 85%.

### Actividad 7 — Informe final
Documentar todo lo que pasó durante este HITO:
- ¿Cuántas pruebas ejecutamos?
- ¿Cuántas pasaron / fallaron?
- ¿Qué errores encontramos? ¿Cuáles quedaron sin resolver?
- ¿Qué aprendimos?
- Presentarlo al docente

**Resultado esperado:** Informe de Pruebas de Integración completo, siguiendo la misma estructura del Informe del HITO 1.

---

## 7. Equipo y responsabilidades

### 7.1. Matriz RACI — ¿Quién hace qué?

> La matriz RACI nos evita la confusión de "yo pensé que tú lo hacías". Cada actividad tiene UN solo responsable final (A).

**Significado de las letras:**
- **R = Responsable** → La persona que ejecuta la tarea (la hace)
- **A = Accountable** → La persona que responde si la tarea no se hace (el Test Lead siempre)
- **C = Consultado** → Alguien a quien le preguntamos antes o durante la tarea
- **I = Informado** → Alguien que necesita saber el resultado, pero no participa directamente

| Actividad | Instructor | Test Lead | Test Analyst | Test Design | Test Architect |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1. Mapear conexiones | I | A | C | R | C |
| 2. Diseñar casos de prueba | I | A | R | C | I |
| 3. Preparar el entorno | I | I | C | C | R |
| 4. Primer ciclo de ejecución | I | A | R | C | I |
| 5. Segundo ciclo (corrección) | I | A | R | C | I |
| 6. Tercer ciclo (verificación) | I | A | R | C | I |
| 7. Informe final | I | A | C | C | C |

### 7.2. Equipo del proyecto

| Integrante | Rol |
| :--- | :--- |
| Anthony Leonel Chaisa Fernandez | Test Lead |
| Champi Sanchez Manuel Mario | Test Analyst |
| Huarca Pallani Jael Emerson | Test Analyst |
| Chambi Orosco Luis Fernando | Test Architect |
| Chahua Charca Luis Ayben | Test Design |
| Cahui Benegas Anthony Ronaldo | Test Design |

El equipo cuenta con todos los integrantes necesarios para ejecutar las pruebas de integración. No se requiere incorporar personas adicionales.

### 7.3. ¿Qué necesita saber cada integrante antes de empezar?

**Obligatorio para todos, sin excepción:**
Antes de ejecutar cualquier prueba, cada integrante debe:
1. Tener el proyecto corriendo de forma local en su computadora
2. Haber explorado el sistema como usuario normal (registrar un bebé, una siesta, ver el dashboard)
3. Haber leído la sección 2.2 de este documento para entender qué conexiones estamos probando

> Quien no entiende el sistema que está probando, no puede reconocer cuando algo está fallando.

---

## 8. Cronograma

El cronograma detallado de actividades, con fechas específicas y asignación por integrante, se gestiona en la herramienta **GitHub Projects** del equipo.

🔗 **Enlace:** https://github.com/users/acahuib/projects/3

---

*Documento elaborado bajo el estándar ISO/IEC/IEEE 29119 — Equipo ESCARABAJO — Arequipa, Perú — 2026*
