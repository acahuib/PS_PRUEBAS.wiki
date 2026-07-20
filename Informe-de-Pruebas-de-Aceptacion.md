# Informe de Ejecución de Pruebas de Aceptación

| Versión | Autor(es) | Descripción | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Anthony L. Chaisa Fernandez | Versión inicial del documento de Pruebas de Aceptacion | 08/07/2026 |

---

## 1. Introducción

### 1.1. Propósito
El propósito de este informe es mostrar de manera clara los resultados obtenidos al ejecutar las pruebas de aceptación sobre el sistema BabyBuddy. Con estas pruebas comprobamos que las funcionalidades principales (como iniciar sesión, registrar niños, anotar eventos de salud, etc.) funcionan exactamente como un padre o madre esperaría al usar la aplicación en su día a día.

### 1.2. Alcance
Se automatizaron y ejecutaron 21 escenarios de prueba que simulan el comportamiento real de un usuario en un navegador web. Se verificó que el sistema responda correctamente y guarde la información de manera adecuada en la base de datos de la nube.

---

## 2. Entorno y Herramientas Utilizadas

Para automatizar estas pruebas y no tener que hacer clics manuales, configuramos un entorno de pruebas robusto pero fácil de manejar.

**Herramientas clave:**
* **Playwright (Python):** Es el robot que abre el navegador por nosotros, escribe en los cuadros de texto y hace clic en los botones a la velocidad de la luz.
* **Pytest:** Es el organizador que se encarga de correr las 21 pruebas una por una y decirnos cuáles pasaron y cuáles fallaron.
* **Gulp:** Es un automatizador de tareas. Nos permite ejecutar todas las pruebas escribiendo un solo comando corto en la terminal en lugar de recordar comandos largos.

**¿Cómo se instaló?**
1. Usamos pipenv para instalar las librerías de Python en un entorno virtual aislado:

   pipenv install pytest-playwright

2. Descargamos los navegadores invisibles que usa Playwright:

   pipenv run playwright install chromium


---

## 3. Matriz de Resultados

A continuación, la matriz completa de trazabilidad que cruza los requerimientos con los 21 Casos de Prueba de Aceptación (CPA).

| ID CPA | Título del Caso | Módulo | Requisito / H.U. | Prioridad | Estado |
|---|---|---|---|---|---|
| **CPA-001** | Inicio de sesión exitoso | Autenticación | RF-01 / HU-01 | Alta | PASS |
| **CPA-002** | Registro de nuevo niño | Niños | RF-02 / HU-02 | Alta | PASS |
| **CPA-003** | Registro de cambio de pañal | Eventos diarios | RF-03 / HU-03 | Media | PASS |
| **CPA-004** | Registro de alimentación | Eventos diarios | RF-04 / HU-04 | Media | PASS |
| **CPA-005** | Registro de sueño | Eventos diarios | RF-05 / HU-05 | Media | PASS |
| **CPA-006** | Registro de Tummy Time | Eventos diarios | RF-06 / HU-06 | Media | PASS |
| **CPA-007** | Registro de baño (Bath) | Eventos diarios | RF-07 / HU-07 | Baja | PASS |
| **CPA-008** | Creación de nota | Notas | RF-08 / HU-08 | Baja | PASS |
| **CPA-009** | Uso de temporizador | Temporizadores | RF-09 / HU-09 | Media | PASS |
| **CPA-010** | Registro de Medicación | Salud | RF-10 / HU-10 | Alta | PASS |
| **CPA-011** | Gráfico de Peso | Reportes | RF-11 / HU-11 | Media | PASS |
| **CPA-012** | Edición de configuraciones | Configuración | RF-12 / HU-12 | Baja | PASS |
| **CPA-013** | Inicio de sesión fallido | Autenticación | RF-01 / HU-01 | Alta | PASS |
| **CPA-014** | Cierre de sesión (Logout) | Autenticación | RF-01 / HU-13 | Alta | PASS |
| **CPA-015** | Edición de Niño | Niños | RF-02 / HU-14 | Media | PASS |
| **CPA-016** | Registro de Extracción manual | Eventos diarios | RF-15 / HU-15 | Media | PASS |
| **CPA-017** | Edición de Nota | Notas | RF-08 / HU-16 | Baja | PASS |
| **CPA-018** | Registro de Perímetro Craneal | Mediciones | RF-17 / HU-17 | Alta | PASS |
| **CPA-019** | Registro de IMC | Mediciones | RF-18 / HU-18 | Media | PASS |
| **CPA-020** | Registro de Altura | Mediciones | RF-19 / HU-19 | Alta | PASS |
| **CPA-021** | Registro de Temperatura | Mediciones | RF-20 / HU-20 | Alta | PASS |

---
![CPA-000](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/pruebas_acpt.png)

## 4. Resultados de Ejecución

### 4.1. Inicio de sesión exitoso

**CPA-001**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero iniciar sesión en el sistema.<br>**Dado** que el usuario está en la página de inicio de sesión<br>**Cuando** ingresa sus credenciales correctas<br>**Entonces** el sistema lo redirige al Dashboard principal. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El sistema valida las credenciales y autoriza el ingreso mostrando el mensaje de bienvenida. | El script de Playwright validó las credenciales y confirmó la visibilidad de la alerta de bienvenida. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-001](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/01.png)<br><br>La prueba confirma que la autenticación está activa y funcionando correctamente para usuarios registrados. | 1. Navegar a `/login/`.<br>  2. Rellenar el campo "Username" con `user`.<br>  3. Rellenar el campo "Password" con `passuser1`.<br>  4. Clic en el botón "Login".<br>  5. Verificar que el texto "Welcome to Baby Buddy" es visible. |

### 4.2. Registro de nuevo niño

**CPA-002**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero registrar a un nuevo bebé.<br>**Dado** que el usuario está en el sistema<br>**Cuando** agrega un niño llenando el formulario<br>**Entonces** el bebé aparece en la lista de niños exitosamente. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El sistema procesa el formulario y añade al nuevo niño a la base de datos mostrándolo en la interfaz. | Se creó el perfil del niño exitosamente y Playwright validó que el nombre apareció como un enlace activo. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-002](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/02.png)<br><br>El alta de nuevos perfiles de bebés en el sistema es completamente funcional. | 1. Navegar al home `/`.<br>  2. Clic en el enlace "Add a Child".<br>  3. Rellenar "First name" con `Juan`.<br>  4. Rellenar "Last name" con `Perez`.<br>  5. Rellenar "Birth date" con `2026-03-10`.<br>  6. Rellenar "Birth time" con `19:42`.<br>  7. Clic en "Submit".<br>  8. Verificar que el enlace con el nombre "Juan" es visible. |

### 4.3. Registro de cambio de pañal

**CPA-003**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero registrar los cambios de pañal.<br>**Dado** que el usuario seleccionó a su bebé<br>**Cuando** registra un pañal indicando el tipo y color<br>**Entonces** el registro se guarda en la cronología. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El sistema inserta el evento en la línea de tiempo diaria del bebé. | El sistema guardó el cambio de pañal y Playwright verificó el mensaje de éxito en pantalla. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-003](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/03.png)<br><br>El módulo de pañales opera sin errores de validación de datos. | 1. Clic en "Diaper Changes" en el menú.<br>  2. Clic en "Añadir cambio de pañal".<br>  3. Seleccionar tipo "Wet".<br>  4. Rellenar hora "Time" con `21:30`.<br>  5. Seleccionar color "Yellow".<br>  6. Clic en "Submit".<br>  7. Verificar que el mensaje "Diaper change entry for Juan" es visible. |

### 4.4. Registro de alimentación

**CPA-004**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero registrar biberones para vigilar su nutrición.<br>**Dado** que el usuario seleccionó a su bebé<br>**Cuando** registra la cantidad de alimento<br>**Entonces** la entrada de alimentación se confirma. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El sistema procesa la cantidad de onzas y la guarda en el historial. | Se envió la cantidad de fórmula y la interfaz respondió con un cartel verde de éxito verificado por el bot. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-004](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/04.png)<br><br>El registro nutricional básico es confiable. | 1. Clic en "Feedings".<br>  2. Seleccionar método "Formula".<br>  3. Rellenar "Amount" con `4`.<br>  4. Clic en "Submit".<br>  5. Verificar mensaje "Feeding entry for Juan". |

### 4.5. Registro de sueño

**CPA-005**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero registrar horas de sueño.<br>**Dado** que el usuario está en el menú de sueño<br>**Cuando** registra la hora de inicio y fin de una siesta<br>**Entonces** el sistema guarda el ciclo de sueño. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El sistema calcula la duración de la siesta basándose en la fecha de inicio y fin y la almacena. | El script llenó ambas fechas y validó que la entrada de sueño se creó sin errores temporales. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-005](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/05.png)<br><br>La validación de fechas de inicio y fin para el sueño opera de forma esperada. | 1. Clic en "Sleep".<br>  2. Rellenar "Start time" con `2026-06-30T22:42`.<br>  3. Rellenar "End time" con `2026-07-01T06:42`.<br>  4. Clic en "Submit".<br>  5. Verificar el mensaje "Sleep entry for Juan". |

### 4.6. Registro de Tummy Time

**CPA-006**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero registrar tiempo boca abajo.<br>**Dado** que el usuario está en el menú de Tummy Time<br>**Cuando** registra un bloque de tiempo y un hito<br>**Entonces** el hito se registra correctamente. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| Se guarda el hito del desarrollo motriz en la base de datos asociado al bebé. | El formulario procesó el hito de control de cabeza exitosamente, validado en pantalla. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-006](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/06.png)<br><br>La categorización de hitos de desarrollo infantil funciona bien. | 1. Clic en "Tummy Time".<br>  2. Rellenar "Start time" con `2026-07-01T10:00`.<br>  3. Rellenar "End time" con `2026-07-01T10:15`.<br>  4. Rellenar hito "Milestone" con `Head control`.<br>  5. Clic en "Submit".<br>  6. Verificar que el texto "Tummy time entry for Juan" sea visible. |

### 4.7. Registro de Baño (Bath)

**CPA-007**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero registrar el baño de mi bebé.<br>**Dado** que el usuario está en la vista de baños<br>**Cuando** añade un registro marcando la hora<br>**Entonces** el sistema guarda la entrada. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El evento de baño se inserta en el historial de higiene del día. | Playwright hizo el flujo de añadir baño y validó la alerta de confirmación sin retrasos. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-007](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/07.png)<br><br>La carga rápida de eventos recurrentes como el baño es efectiva. | 1. Clic en "Bath".<br>  2. Clic en "Add a Bath".<br>  3. Rellenar "Time" con `19:45`.<br>  4. Clic en "Submit".<br>  5. Verificar que aparece "Bath entry for Juan". |

### 4.8. Creación de nota

**CPA-008**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero guardar notas sobre eventos importantes.<br>**Dado** que el usuario necesita hacer una anotación<br>**Cuando** escribe un texto en el formulario<br>**Entonces** la nota se guarda en el perfil del bebé. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El sistema almacena el bloque de texto plano ingresado por el padre. | El bot digitó la nota completa y el servidor respondió con confirmación de guardado. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-008](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/08.png)<br><br>Las funciones de diario y notas libres están operativas. | 1. Clic en "Notes".<br>  2. Escribir en "Note" el texto: `Mi bebe aprendio a gatear`.<br>  3. Clic en "Submit".<br>  4. Verificar "Note entry for Juan" en pantalla. |

### 4.9. Uso de temporizador

**CPA-009**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero usar un cronómetro en vivo.<br>**Dado** que el usuario está en el Dashboard<br>**Cuando** inicia un timer y luego lo detiene<br>**Entonces** el temporizador se procesa como actividad. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El timer debe contar en segundo plano, detenerse a solicitud, y limpiar la lista de timers activos. | Playwright inició el timer, lo procesó en una extracción, y validó que el dashboard regresó a 0 timers activos. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-009](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/09.png)<br><br>El módulo de timers en vivo demostró integración fluida con la creación de eventos. | 1. Clic en "Start Timer".<br>  2. Rellenar "Name" con `PruebaTimer`.<br>  3. Clic en "Submit".<br>  4. Clic en el botón de detener/procesar para "Pumping".<br>  5. Rellenar "Amount" con `2`.<br>  6. Clic en "Submit".<br>  7. Verificar que el Dashboard vuelve a decir "0 timers". |

### 4.10. Registro de Medicación

**CPA-010**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero registrar medicamentos suministrados.<br>**Dado** que el bebé necesita medicinas<br>**Cuando** se registra el nombre de la pastilla y dosis<br>**Entonces** se añade al historial médico. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El sistema lleva el conteo de la dosis y el tipo de medicamento asignado al niño. | Se insertó "Ibuprofeno" exitosamente; el script validó la tarjeta médica resultante en la interfaz. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-010](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/10.png)<br><br>El módulo crítico de salud y recordatorios de dosis opera bajo los parámetros requeridos. | 1. Clic en "Activities" y luego en "Medication".<br>  2. Rellenar "Time Until Next Dosage" con `12`.<br>  3. Rellenar "Medication Name" con `Ibuprofeno`.<br>  4. Rellenar "Dosage" con `1`.<br>  5. Seleccionar la unidad "Tablets".<br>  6. Clic en "Submit".<br>  7. Verificar el mensaje "Medication entry for Juan". |

### 4.11. Gráfico de Peso

**CPA-011**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero ver gráficos del peso de mi bebé.<br>**Dado** que el usuario ingresó un nuevo registro de peso<br>**Cuando** visita la sección de reportes<br>**Entonces** el gráfico se dibuja mostrando el avance. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El reporte dibuja un elemento SVG con los datos históricos de peso. | Se guardó el peso y Playwright inspeccionó el DOM confirmando la visibilidad de los vectores SVG del gráfico. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-011](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/11.png)<br><br>El motor de gráficos y estadísticas está procesando y renderizando correctamente los datos. | 1. Navegar a registrar peso.<br>  2. Rellenar "Date" con `2026-07-01`.<br>  3. Rellenar "Weight" con `4`.<br>  4. Clic en "Submit".<br>  5. Navegar a "Reports" > "Weight".<br>  6. Verificar que el elemento SVG del gráfico es visible. |

### 4.12. Edición de configuraciones

**CPA-012**

| Escenario | Estado |
|---|---|
| **HU:** Como usuario, quiero actualizar mis preferencias.<br>**Dado** que el usuario está en sus Ajustes (Settings)<br>**Cuando** presiona el botón para guardar cambios<br>**Entonces** el sistema indica que se guardó todo. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| Las configuraciones del perfil de usuario se actualizan en la base de datos. | Se envió el formulario de settings y la interfaz respondió con la bandera verde de configuraciones guardadas. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-012](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/12.png)<br><br>El perfil de usuario responde correctamente a modificaciones. | 1. Clic en el nombre de perfil "anthony leonel".<br>  2. Clic en "Settings".<br>  3. Clic en "Submit".<br>  4. Verificar "¡Configuraciones guardadas!". |

### 4.13. Inicio de sesión fallido

**CPA-013**

| Escenario | Estado |
|---|---|
| **HU:** Como sistema, quiero evitar ingresos no autorizados.<br>**Dado** que alguien intenta ingresar al sistema<br>**Cuando** usa una contraseña incorrecta<br>**Entonces** el sistema le niega el paso con un error. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El sistema rechaza el intento y muestra un texto de advertencia de credenciales inválidas. | Se usó una clave errónea y Playwright aseguró que el cartel rojo de error apareció, bloqueando el acceso. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-013](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/13.png)<br><br>Las barreras de seguridad y validación de usuarios están cumpliendo su objetivo. | 1. *(Inicia sin sesión por configuración).* Navegar a `/login/`.<br>  2. Rellenar "Username" con `user`.<br>  3. Rellenar "Password" con `FALSA`.<br>  4. Clic en "Login".<br>  5. Verificar que el texto de error "Please enter a correct username and password" sea visible. |

### 4.14. Cierre de sesión (Logout)

**CPA-014**

| Escenario | Estado |
|---|---|
| **HU:** Como usuario, quiero cerrar mi sesión por privacidad.<br>**Dado** que el usuario terminó de usar la app<br>**Cuando** presiona "Cerrar sesión" en su menú<br>**Entonces** el sistema lo manda de vuelta al Login. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| Las cookies de sesión se destruyen y el usuario pierde el acceso a páginas privadas. | Se ejecutó el logout; Playwright verificó que el formulario público de Login volvió a ser la única vista disponible. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-014](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/14.png)<br><br>El manejo de destrucción de sesiones es seguro. | 1. Clic en el perfil superior derecho "anthony leonel".<br>  2. Seleccionar "Cerrar sesión".<br>  3. Verificar que el botón "Login" de la página pública vuelva a estar visible. |

### 4.15. Edición de Niño

**CPA-015**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero modificar el nombre de mi bebé.<br>**Dado** que el usuario ingresó al panel de niños<br>**Cuando** edita el nombre y guarda<br>**Entonces** los datos se actualizan inmediatamente. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| La base de datos hace un UPDATE del nombre y lo refleja en todas partes de la app. | El script renombró al bebé a "Juan Editado" y el sistema confirmó la actualización de los registros. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-015](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/15.png)<br><br>La edición de datos primarios no rompe el modelo de datos relacional. | 1. Clic en "Niños" desde el menú lateral.<br>  2. Seleccionar el botón de editar (lápiz).<br>  3. Rellenar "Nombre" reemplazando con `Juan Editado`.<br>  4. Clic en "Enviar".<br>  5. Verificar mensaje "Niño entrada actualizada". |

### 4.16. Registro de Extracción manual

**CPA-016**

| Escenario | Estado |
|---|---|
| **HU:** Como madre, quiero anotar mis extracciones de leche.<br>**Dado** que el usuario está en el menú de Pumping<br>**Cuando** añade una cantidad de leche extraída sin forzar hora<br>**Entonces** el sistema lo registra usando la hora actual. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El volumen de leche extraída se guarda automáticamente con el timestamp por defecto del servidor. | Se omitió la hora manual para evitar choques temporales; el servidor la guardó con éxito en el primer intento. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-016](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/16.png)<br><br>El sistema maneja de forma óptima las auto-asignaciones de fechas (NOW) evitando conflictos. | 1. Clic en "Recent Pumpings".<br>  2. Clic en "Añadir extracción".<br>  3. Rellenar "Cantidad" con `5`.<br>  4. *(Dejar la hora en blanco para evitar choques).*<br>  5. Clic en "Enviar".<br>  6. Verificar el mensaje de éxito de entrada de extracciones. |

### 4.17. Edición de Nota

**CPA-017**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero modificar una nota existente.<br>**Dado** que el usuario ve una nota guardada<br>**Cuando** entra a editarla y cambia el texto<br>**Entonces** la nueva versión reemplaza a la antigua. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| Se sobrescribe el contenido de texto plano original por el nuevo provisto por el usuario. | El texto fue reemplazado exitosamente y la alerta visual confirmó el guardado del nuevo contenido. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-017](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/17.png)<br><br>El módulo de edición (CRUD) en notas funciona sin latencia. | 1. Clic en el menú "Notas".<br>  2. Clic en editar nota existente.<br>  3. Rellenar "Nota" reemplazando con `Se intento parar`.<br>  4. Clic en "Enviar".<br>  5. Verificar confirmación de éxito. |

### 4.18. Registro de Perímetro Craneal

**CPA-018**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero llevar métricas del perímetro de la cabeza.<br>**Dado** que el usuario está en Mediciones<br>**Cuando** ingresa el tamaño del perímetro<br>**Entonces** el sistema lo guarda. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| El número flotante (decimal) se almacena en el módulo de salud del menor. | Se inyectó el valor numérico 38.2; el servidor lo procesó y Playwright confirmó su registro. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-018](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/18.png)<br><br>El sistema acepta correctamente entradas decimales para mediciones de precisión. | 1. Clic en "Mediciones" > "Perímetro craneal".<br>  2. Rellenar "Perímetro craneal" con `38.2`.<br>  3. Clic en "Enviar".<br>  4. Verificar "Entrada de Perímetro Craneal". |

### 4.19. Registro de IMC

**CPA-019**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero llevar métricas de su Índice de Masa Corporal.<br>**Dado** que el usuario está en Mediciones<br>**Cuando** registra el número del IMC<br>**Entonces** la métrica se guarda exitosamente. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| Se almacena la estadística del IMC junto a su respectiva fecha. | Se envió el valor 15.2 y el servidor respondió con un mensaje de validación de éxito. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-019](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/19.png)<br><br>Las métricas especializadas (IMC) tienen validaciones de formulario funcionales. | 1. Clic en "Mediciones" > "IMC".<br>  2. Rellenar "IMC" con `15.2`.<br>  3. Clic en "Enviar".<br>  4. Verificar "Entrada de IMC". |

### 4.20. Registro de Altura

**CPA-020**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero registrar cuánto ha crecido.<br>**Dado** que el usuario está en Mediciones<br>**Cuando** ingresa la medida de altura<br>**Entonces** el sistema actualiza su registro de longitud. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| Se inserta la medida de longitud (altura) en el historial de crecimiento. | El bot ingresó la longitud de 57; el sistema guardó el avance sin inconvenientes. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-020](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/20.png)<br><br>El seguimiento del crecimiento vertical del infante opera con normalidad. | 1. Clic en "Mediciones" > "Altura".<br>  2. Rellenar "Altura" con `57`.<br>  3. Clic en "Enviar".<br>  4. Verificar "Entrada de Altura". |

### 4.21. Registro de Temperatura

**CPA-021**

| Escenario | Estado |
|---|---|
| **HU:** Como padre, quiero vigilar la fiebre de mi bebé.<br>**Dado** que el usuario está en Mediciones<br>**Cuando** registra la temperatura actual<br>**Entonces** el historial de temperatura se graba. | PASS |
| **Resultado esperado** | **Resultado obtenido** |
| Se anota la temperatura para fines preventivos de salud y fiebres. | Se registró un valor de 36.5 grados, validando exitosamente la alerta visual en la parte superior. |
| **Evidencia e interpretación** | **Pasos de Ejecución** |
| ![CPA-021](https://raw.githubusercontent.com/ianthony4/Proyecto/main/acptimgs/21.png)<br><br>El componente de monitoreo térmico demostró ser robusto frente a registros rápidos. | 1. Clic en "Mediciones" > "Temperatura".<br>  2. Rellenar "Temperatura" con `36.5`.<br>  3. Clic en "Enviar".<br>  4. Verificar "Entrada de Temperatura". |

