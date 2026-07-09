# BABYBUDDY - INFORME DE PRUEBAS DE SISTEMAS V1.0

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Manuel M. Champi Sanchez | Documento de inicial pruebas de sistemas | 15/06/2026 |
| 1.0 | Manuel M. Champi Sanchez <br> Luis F. Chambi Orosco <br> Jael E. Huarca Pallani | Documento completo de pruebas de sistemas | 05/07/2026 |


## 1. Introducción
### 1.1. Propósito

El presente informe tiene como propósito documentar la ejecución de las pruebas de sistema automatizadas realizadas sobre el sistema web Baby Buddy, utilizando la herramienta Playwright.
Las pruebas fueron desarrolladas a partir de los casos de prueba de sistema previamente definidos, automatizando los diferentes escenarios para verificar el funcionamiento de las funcionalidades evaluadas.
Asimismo, el informe presenta los resultados obtenidos durante la ejecución de cada caso de prueba, incluyendo el resultado esperado, resultado obtenido, estado de ejecución, observaciones y las evidencias correspondientes.


### 1.2. Alcance

Las pruebas de sistema realizadas comprenden la validación automatizada de las principales funcionalidades del sistema web Baby Buddy.
Las pruebas abarcan diferentes flujos funcionales, incluyendo el inicio de sesión, navegación entre módulos, acceso al dashboard, consulta de configuraciones, visualización de registros de alimentación, sueño, cambios de pañal, extracción de leche y tiempo boca abajo, así como el acceso a temporizadores y reportes del sistema.
La automatización se realizó utilizando Playwright con Chromium, ejecutando los escenarios definidos en los casos de prueba y verificando que las funcionalidades evaluadas presenten los resultados esperados. Estas funcionalidades y módulos corresponden a los casos documentados en el informe de pruebas.


### 1.3. Referencias
* Documentación oficial BabyBuddy
* Repositorio oficial de BabyBuddy
* Catalogo de Requisitos Funcionales
* Plan de pruebas de sistemas
* Plan de pruebas de integración
* Reporte HTML de Playwrith

## 2. Entorno de Pruebas
Para la ejecución de las pruebas de sistema automatizadas se utilizó un entorno preparado para la ejecución de los diferentes casos definidos para el sistema web Baby Buddy.
Las pruebas fueron automatizadas utilizando Playwright y ejecutadas mediante Chromium. Durante la ejecución se evaluaron diferentes funcionalidades del sistema mediante los escenarios establecidos en los casos de prueba, verificando los resultados obtenidos y registrando las evidencias correspondientes.

### 2.1. Configuración del entorno
El entorno de pruebas fue preparado para permitir la ejecución de los casos automatizados sobre el sistema Baby Buddy. Para acceder a las funcionalidades evaluadas se utilizó un usuario administrador de prueba y datos previamente registrados en el sistema.
El entorno utilizado estuvo compuesto por el sistema web Baby Buddy, Playwright como herramienta de automatización y Chromium como navegador utilizado para la ejecución de los casos de prueba.
Los casos automatizados siguieron el flujo establecido en cada escenario de prueba, realizando las acciones necesarias para acceder a la funcionalidad correspondiente y verificar el cumplimiento del resultado esperado.

### 2.2. Herramientas utilizadas
Para la automatización y ejecución de las pruebas de sistema se utilizaron las siguientes herramientas:
  - Playwright: herramienta utilizada para automatizar y ejecutar los casos de prueba de sistema. Permitió ejecutar los escenarios definidos y verificar el comportamiento esperado de las funcionalidades evaluadas en el sistema Baby Buddy.
  - Chromium: navegador utilizado para la ejecución de los casos de prueba automatizados mediante Playwright.
  - Node.js y npm: utilizados como entorno de ejecución y para la gestión de las dependencias necesarias para el funcionamiento de Playwright.
  - Visual Studio Code: utilizado para la edición, desarrollo y organización del código correspondiente a las pruebas automatizadas.

### 2.3. Instalación y configuración de Playwright
Para la automatización de las pruebas de sistema fue necesario preparar y configurar las herramientas necesarias para la ejecución de Playwright. Este proceso se realizó mediante la terminal integrada de Visual Studio Code.

#### 2.3.1. Verificación de Node.js y npm
Como primer paso, se verificó que Node.js y npm estuvieran disponibles en el equipo, debido a que son necesarios para la instalación y gestión de las dependencias utilizadas por Playwright.
Para realizar la verificación se ejecutaron los siguientes comandos:

node --version
npm.cmd --version

Como resultado, se confirmó la disponibilidad de Node.js v24.16.0 y npm 11.13.0, permitiendo continuar con la preparación del entorno de pruebas.<br>
<img width="537" height="93" alt="image" src="https://github.com/user-attachments/assets/6fc7309a-9501-4f8a-bfee-4bda4d335e8b" /><br>

#### 2.3.2. Verificación de Playwright en el proyecto
Después de verificar que Node.js y npm se encontraban disponibles, se procedió con la instalación de Playwright dentro del proyecto.
**Instalación de Playwright**
Desde la terminal ubicada en la carpeta del proyecto, se instaló la dependencia necesaria para desarrollar y ejecutar las pruebas automatizadas mediante el siguiente comando:

npm install @playwright/test

Posteriormente, se realizó la instalación del navegador Chromium utilizado para la ejecución de las pruebas:

npx playwright install chromium

**Verificación de la instalación**

Después de completar la instalación, se verificó que Playwright estuviera registrado correctamente como dependencia del proyecto mediante el siguiente comando:

npm list @playwright/test

Luego, se consultó la versión disponible de Playwright mediante:

npx playwright --version

La ejecución de estos comandos permitió comprobar que Playwright se encontraba disponible para la ejecución de las pruebas automatizadas.<br>
<img width="632" height="182" alt="image" src="https://github.com/user-attachments/assets/0be4bd9b-e1fb-4edf-bfd1-b4271d99cd70" /><br>
Una vez instalado Playwright, se procedió con la instalación de Chromium, navegador utilizado para la ejecución de las pruebas automatizadas.
Para realizar la instalación se ejecutó el siguiente comando:

npx playwright install chromium

Este comando permitió instalar la versión de Chromium requerida por Playwright para ejecutar los casos de prueba.
Para comprobar la disponibilidad del navegador Chromium instalado para Playwright, se utilizó:

npx playwright install --dry-run chromium

Estos comandos permitieron verificar la disponibilidad de Playwright y revisar la configuración del navegador utilizado para la ejecución de las pruebas.<br>
<img width="582" height="337" alt="image" src="https://github.com/user-attachments/assets/f4809925-9e1f-4cf1-b61a-53e6b56d1cd2" /><br>
<img width="522" height="456" alt="image" src="https://github.com/user-attachments/assets/48af8911-4e08-4b66-bd46-fbebfd5964dd" /><br>

### 2.4. Proceso de ejecución de las pruebas automatizadas
Las pruebas de sistema fueron ejecutadas de forma automatizada utilizando Playwright sobre el navegador Chromium. Cada prueba representa un escenario definido previamente para evaluar una funcionalidad determinada del sistema.
Durante la ejecución, Playwright realizó las acciones establecidas en cada caso de prueba y verificó los resultados obtenidos mediante las validaciones correspondientes.
Los resultados de cada caso fueron documentados considerando su estado de ejecución, resultado esperado, resultado obtenido, observaciones, pasos de ejecución y evidencia. Esta estructura corresponde a la utilizada en los casos de prueba del documento.

## 3. Ejecución de pruebas

https://docs.google.com/document/d/1QdE9IZ0V_28lUjMdetf9Q8LxQy6izB9H/edit?usp=sharing&ouid=105715549763699443361&rtpof=true&sd=true

## 4. Resumen de resultados
### 4.1. Total de casos ejecutados
| Módulo | Casos ejecutados | Casos exitosos | Casos fallidos | Porcentaje de éxito |
|---------|-----------------:|---------------:|---------------:|--------------------:|
| Dashboard | 10 | 10 | 0 | 100% |
| Reports | 8 | 8 | 0 | 100% |
| BabyBuddy | 8 | 8 | 0 | 100% |
| **Total** | **26** | **26** | **0** | **100%** |

### 4.2. Casos exitosos
Los 26 casos de prueba de sistema automatizados finalizaron con estado pass. Esto indica que los módulos evaluados cargaron correctamente, respondieron sin errores del servidor y mostraron el contenido esperado según las validaciones definidas en Playwright.

### 4.3. Casos fallidos
No se registraron casos fallidos en la ejecución final.

### 4.4. Porcentaje de éxito
El porcentaje de éxito obtenido fue de 100%, calculado sobre 26 casos aprobados de un total de 26 casos ejecutados.

## 5. Errores o Bugs Reportados
Durante la ejecución final de las pruebas automatizadas no se identificaron defectos funcionales bloqueantes ni errores del servidor en los casos evaluados.
Como observación técnica, algunos reportes pueden mostrar mensajes controlados de datos insuficientes cuando no existe información suficiente para generar determinados gráficos. Este comportamiento no fue considerado bug, ya que el sistema respondió de forma controlada y sin error 500.

| Tipo | Cantidad | Detalle |
|------|---------:|---------|
| Errores críticos | 0 | No se registraron errores críticos. |
| Errores funcionales | 0 | No se registraron fallos funcionales en la ejecución final. |
| Observaciones | 1 | Algunos reportes dependen de la cantidad de datos registrados para mostrar gráficos completos. |


## Conclusiones

  - Se automatizaron y ejecutaron 26 casos de prueba de sistema sobre BabyBuddy utilizando Playwright y Chromium.
  - La ejecución final obtuvo 26 casos exitosos y 0 casos fallidos, alcanzando un porcentaje de éxito del 100%.
  - Las pruebas permitieron validar el acceso y carga de los módulos Dashboard, Reports y BabyBuddy desde la interfaz web.
  - El reporte HTML de Playwright permitió documentar la ejecución técnica de cada caso, incluyendo pasos, tiempos, capturas, trazas y estado final.
  - El entorno local permitió mantener datos de prueba estables para la ejecución de los escenarios automatizados.
  - Las evidencias generadas respaldan que los módulos evaluados responden correctamente sin errores del servidor durante la ejecución final.






