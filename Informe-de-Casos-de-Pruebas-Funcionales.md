# BABYBUDDY - INFORME DE CASOS DE PRUEBAS FUNCIONALES V1.0

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Manuel M. Champi Sanchez<br>Anthony L. Chaisa Fernandez | Versión inicial del documento | 04/06/2026 |


## 1. Introducción
### 1.1. Propósito

El presente informe tiene como objetivo documentar la ejecución de pruebas funcionales realizadas sobre el sistema Baby Buddy. A través de este informe se deja constancia de los resultados obtenidos, los defectos identificados y el grado de cumplimiento de los requisitos evaluados, con el fin de proporcionar información útil para la validación de la calidad del producto.

### 1.2. Alcance

Este proceso abarca todas las áreas del sistema Baby Buddy, tanto en su interfaz de usuario (frontend en plantillas de Django) como en su lógica de negocio (backend en Python). Las pruebas incluyen desde acciones básicas como iniciar sesión o registrar actividades básicas, hasta flujos más complejos como administrar perfiles de bebés, gestionar temporizadores en tiempo real o analizar gráficos de crecimiento y reportes históricos. También se consideran pruebas automatizadas que se ejecutan automáticamente cada vez que alguien sube un cambio al código, y pruebas manuales que se realizan para validar casos específicos o cuando se sospecha de errores.

### 1.3. Referencias
* ISO/IEC/IEEE 29119
* Documentación oficial BabyBuddy
* Repositorio oficial de BabyBuddy
* Catalogo de Requisitos Funcionales

## 2. Entorno de Pruebas
Para esta primera parte con enfoque en las pruebas unitarias y de modo que los miembros del equipo se sumerjan mas en el comportamiento de BABYBUDDY a nivel técnico. Se estableció que el entorno de pruebas será de manera local e individual para cada integrante. De esta forma se puede realizar pruebas sin interferir en las pruebas de los demás usuarios.

### 2.1. Configuración
* Configuración del Entorno:
El proyecto fue clonado en cada computador personal por integrante, gracias a la documentación de Babybuddy es posible en pocos pasos. La idea es interactuar con el sistema tal cual lo haria un usuario final pero con el beneficio de controlar la base de datos, condiciones de prueba.
* Navegadores Utilizados:
  * Microsoft Edge
  * Brave
  * Google Chrome
* Sistemas Operativos Utilizados:
  * Windows 11
  * Debian 13
* Herramientas de registro de pruebas manuales:
  * Hojas de calculo de Google
  * Documentos de Google
  * Sistema BABYBUDDY
### 2.2. Limitaciones'
* Estas pruebas tratan de enfocarse en funcionalidades unitarias en la medida de lo posible, es probable que algunas pruebas tiendan a parecer o sean de integración.
* Corregir el código fuente original no es parte del alcance de este informe, debido a que el enfoque es ENCONTRAR ERRORES.
### 2.3. Estrategia de Métodos de Prueba Aplicados
Durante la ejecución de pruebas se aplicaron distintos métodos de validación para asegurar que el sistema se comporte correctamente bajo diferentes condiciones. 
* Partición de Equivalencia : Para dividir los posibles datos de entrada en grupo validos e inválidos.
* Análisis de Valores Límite : Para probar los valores cercanos en los extremos permitidos.


## 3. Resultados de ejecución
### 3.1. Detalles de ejecución
https://docs.google.com/document/d/1IA5GDMjwqwquqqSzQfM3nD_y3jSXtp4Vv-gdlIXs9Uc/edit?usp=sharing


## 4. Cobertura

## Métricas de Ejecución de Pruebas

| Métrica | Valor |
|----------|----------:|
| Número de casos de prueba ejecutados | 171 |
| Número de casos de prueba por requisito | 209 |
| Número de casos de prueba resueltos | 151 |

### Tasa de Éxito de Pruebas

La tasa de éxito de pruebas se calcula mediante la siguiente fórmula:

\[
\text{Tasa de Éxito} = \left( \frac{\text{Casos de prueba exitosos}}{\text{Total de casos de prueba ejecutados}} \right) \times 100
\]

\[
\text{Tasa de Éxito} = \left( \frac{151}{171} \right) \times 100 \approx 88.30\%
\]

### Cobertura de Requisitos

La cobertura de requisitos se calcula mediante la siguiente fórmula:

\[
\text{Cobertura} = \frac{\text{Cantidad de requisitos probados}}{\text{Requisitos totales}}
\]

\[
\text{Cobertura} = \frac{197}{209} \approx 0.943
\]

\[
\text{Cobertura} \approx 94.3\%
\]

## 5. Conclusiones
Durante la ejecución de las pruebas, que están basadas en el catalogo de pruebas previamente desarrollado en base al diseño de pruebas funcional, todos estas prueban salen de nuestro mapa el cual es el catalogo de requisitos no funcionales,  se evaluaron funcionalidades importantes del sistema BabyBuddy.
Nos enfocamos en pruebas de UNITARIAS en la medida de lo posible, aunque no negamos que adicionalmente aplicamos alguna que otra prueba de integración que nos parecieron inevitables de no probar, estas serán trasladadas para el HITO 3.

Los resultados de las pruebas confirman en un 90% de resultados exitosos, aunque por un mejor lado existen pruebas que no pasaron, por lo que demuestra que el sistema Babybuddy tiene defectos los cuales pueden ser arreglados por el equipo de desarrollo con este informe para lograr un sistema mas robusto.

En general la experiencia es nueva, es un camino diferente al cual el equipo estaba acostumbrado, pero que esperamos mejorar, tanto en comunicación, entendimiento y habilidad.


