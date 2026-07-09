# BABYBUDDY - INFORME DE CASOS DE PRUEBAS DE INTEGRACION V2.0

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Manuel M. Champi Sanchez | Documentación de informe de pruebas de integración | 02/07/2026 |
| 2.0 | Manuel M. Champi Sanchez <br> Luis A. Chahua Charca <br> Anthony R. Cahui Benegas | Documentación completa de informe de pruebas de integración | 06/07/2026 |


## 1. Introducción
### 1.1. Propósito

El presente informe tiene como objetivo documentar la ejecución de pruebas de integración sobre la API REST del sistema Baby Buddy, un sistema de código abierto para el seguimiento de actividades de bebés (alimentación, sueño, pañales, medidas de crecimiento, medicación, entre otros). Las pruebas buscan verificar que los endpoints correspondientes a los módulos asignados respondan correctamente a las operaciones GET, POST, PATCH y DELETE, validando códigos de estado HTTP, estructura de datos devuelta, y el comportamiento esperado ante la creación, consulta, actualización y eliminación de registros, en el marco del curso de Pruebas de Software. 

### 1.2. Alcance

Las pruebas ejecutadas cubren la totalidad de los módulos de la API de Baby Buddy relevantes para el sistema totalizando 16 módulos y 61 casos de prueba ( por módulo: GET, POST, PATCH y DELETE), documentados bajo el formato de la norma ISO/IEC/IEEE 29119-3:2013.
Módulos cubiertos incluyen BMI, Child, Pumping, DiaperChange, Feeding, HeadCircumference, Height,  Medication, Note, Sleep, Tags, Temperature, Timer, TummyTime, Weight y Profile 


### 1.3. Referencias
* ISO/IEC/IEEE 29119
* Documentación oficial BabyBuddy
* Repositorio oficial de BabyBuddy
* Catalogo de Requisitos Funcionales
* Plan de pruebas de integración

## 2. Entorno de Pruebas
Para asegurar la correcta ejecución de las pruebas de integración, se utilizó una instancia de Baby Buddy desplegada en la nube mediante el servicio Render (https://ps-pruebas.onrender.com), en lugar de una instalación local. Este enfoque permitió simular condiciones más cercanas a un entorno real de despliegue, validar el comportamiento del sistema bajo la configuración de producción del propio proveedor de hosting, y facilitar el trabajo colaborativo y remoto entre los integrantes del equipo, quienes pudieron ejecutar sus pruebas contra la misma instancia sin necesidad de replicar el entorno localmente.

### 2.1. Configuración
* **Configuracion del Entorno:** En lugar de utilizar Postman como en auditorías previas del equipo, las pruebas de integración de este informe fueron diseñadas y ejecutadas utilizando Playwright (framework de automatización basado en Node.js), interactuando directamente con los endpoints REST expuestos por Baby Buddy bajo la ruta /api/. Se configuró un proyecto Playwright independiente (baby-buddy-qa), separado del código fuente de la aplicación, utilizando el módulo request de Playwright para pruebas de API pura (sin renderizado de navegador). La autenticación se realizó mediante Token Authentication de Django REST Framework, enviando el header Authorization: Token <API_KEY> en cada solicitud, con el token gestionado mediante variables de entorno (.env) para evitar exponerlo en el código fuente.
Se diseñaron suites de prueba (.spec.ts) por cada módulo asignado, cubriendo el ciclo completo de creación, consulta, actualización y eliminación (CRUD) de registros, con lógica de limpieza automática (teardown) para no dejar datos de prueba residuales en el sistema.

* **Navegadores Utilizados:** Dado que las pruebas se ejecutaron contra la API REST mediante peticiones HTTP directas (sin interacción con la interfaz gráfica), el motor de navegador no incide en el resultado de las peticiones. Sin perjuicio de ello, se verificó la consistencia de ejecución en los tres motores soportados por Playwright:
  - Chromium
  - Firefox
  - WebKit

* **Sistemas Operativos Utilizados:** Windows 11, entorno de desarrollo y ejecución utilizado para la instalación de Node.js, Playwright, y la ejecución de las suites de prueba 

* **Herramientas de registro de pruebas automatizadas:**
  - Playwright: herramienta principal para la ejecución de pruebas de integración sobre los endpoints de la API REST, mediante el módulo request (APIRequestContext). Se configuraron pruebas automatizadas por módulo, validando códigos de estado HTTP, cuerpos de respuesta en formato JSON, y persistencia de los cambios mediante verificaciones adicionales (GET posterior a cada operación).
  - dotenv: gestión de variables de entorno (token de autenticación, URL base de la API) fuera del código fuente.
  - Reporte HTML nativo de Playwright (npx playwright show-report): utilizado como fuente de evidencia visual de cada caso de prueba ejecutado. Para replicar el entorno de pruebas se siguieron los siguientes pasos:

### Instalación 
  - Instalación de Node.js (versión LTS).
  - Creación del proyecto de pruebas mediante “npm init playwright@latest”, en una carpeta independiente del código fuente de Baby Buddy, Para lo cual seleccionamos Typescript<br>
<img width="353" height="131" alt="image" src="https://github.com/user-attachments/assets/5d0654f3-6e0a-46e1-99f4-5050c810e32a" /><br>
  - Instalación de la dependencia dotenv (npm install dotenv) para la gestión de variables de entorno.
  - Configuración del archivo .env en la carpeta dedicada dentro del proyecto, con las variables API_TOKEN (token de autenticación del usuario de prueba) y API_BASE (URL base de la API, https://ps-pruebas.onrender.com/api/).<br>
<img width="326" height="452" alt="image" src="https://github.com/user-attachments/assets/fdbb6d47-b3e9-4f87-9276-bd0d82176aa7" /><br>
  - Obtención del token de autenticación desde la sección /user/settings/ de la aplicación, tras iniciar sesión con las credenciales de prueba.
<img width="532" height="251" alt="image" src="https://github.com/user-attachments/assets/e4e12dd4-a9fc-4bc3-a04a-6c3b977ab63a" /><br>
  - Configuración de playwright.config.ts para apuntar a la URL base del sistema desplegado en Render.
  - Para la ejecución de las pruebas de cada módulo, se ejecuta “npx playwright test tests/bmi.spec.ts --project=chromium --workers=1 --reporter=list” donde el bmi en rojo se puede intercambiar para apuntar al nombre de archivo de los otros módulos.<br>
<img width="545" height="205" alt="image" src="https://github.com/user-attachments/assets/e668ee04-de74-4642-a29d-ba6cf439511d" /><br>
  - y para visualizar los reportes se ejecuta “npx playwright show-report” <br>
<img width="546" height="216" alt="image" src="https://github.com/user-attachments/assets/d8e887df-2625-4b89-8292-4386efc85b79" /><br>

## 3. Resultados de ejecución

https://docs.google.com/document/d/1D5ewlDtF-PVY-l8C633hxf1j80Qb1BefhhfvNSJ2x-k/edit?usp=sharing

## 4. Resumen de Resultados

### 4.1. Total de casos ejecutados
Se diseñaron y ejecutaron un total de 61 casos de prueba sobre 16 submódulos de la API REST de Baby Buddy, distribuidos para ser ejecutados y probados por las herramientas anteriormente establecidas. Del total de casos (100%) finalizaron en estado "Pass", cubriendo las operaciones de los metodos GET, POST, PATCH y DELETE sobre los siguientes submódulos: BMI, Child, Pumping, DiaperChange, Feeding, HeadCircumference, Height, Medication, Note, Sleep, Tags, Temperature, Timer, TummyTime, Weight y Profile.

| Submódulo | Casos ejecutados | Casos exitosos | Casos fallidos | Porcentaje de éxito |
|------------|-----------------:|---------------:|----------------:|--------------------:|
| Medication | 4 | 4 | 0 | 100% |
| Note | 4 | 4 | 0 | 100% |
| Profile | 1 | 1 | 0 | 100% |
| Sleep | 3 | 3 | 0 | 100% |
| Tags | 5 | 5 | 0 | 100% |
| Temperature | 4 | 4 | 0 | 100% |
| Timer | 5 | 5 | 0 | 100% |
| TummyTime | 3 | 3 | 0 | 100% |
| Weight | 4 | 4 | 0 | 100% |
| BMI | 4 | 4 | 0 | 100% |
| Child | 4 | 4 | 0 | 100% |
| Pumping | 4 | 4 | 0 | 100% |
| DiaperChange | 4 | 4 | 0 | 100% |
| Feeding | 4 | 4 | 0 | 100% |
| HeadCircumference | 4 | 4 | 0 | 100% |
| Height | 4 | 4 | 0 | 100% |
| **Total** | **61** | **61** | **0** | **100%** |

### 4.2. Casos exitosos
Los 61 casos de prueba de integración automatizados finalizaron con estado pass. Esto indica que los módulos y submodulos evaluados cargaron correctamente, respondieron sin errores del servidor y mostraron el contenido esperado según las validaciones definidas en Playwright.

### 4.3. Casos fallidos
No se registraron casos fallidos en la ejecución final.

### 4.4. Porcentaje de éxito
El porcentaje de éxito obtenido fue de 100%, calculado sobre 61 casos aprobados de un total de 26 casos ejecutados.

## 5. Conclusiones
La ejecución de las 26 pruebas de integración permite concluir que la arquitectura REST de Baby Buddy es funcionalmente estable y consistente en el manejo de operaciones CRUD, con una tasa de éxito del 100% en los casos diseñados. La adopción de Playwright como herramienta de automatización, en reemplazo de la ejecución manual con Postman utilizada en auditorías previas del equipo, permitió estructurar las pruebas como repetibles y versionables, facilitando la trazabilidad de resultados y agilizando la generación de evidencia a través del reporte HTML nativo de Playwright.



