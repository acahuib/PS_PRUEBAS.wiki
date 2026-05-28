# Plan de Pruebas Unitarias

Proyecto BabyBuddy

## Tabla de Control de Versiones

| Versión | Autor | Descripción de los Cambios | Fecha |
| --- | --- | --- | --- |
| 1.0 | Anthony L. Chaisa Fernandez | Creación inicial del Plan de Pruebas Unitarias para BabyBuddy | 27 Mayo 2026 |

### Índice del Documento

*   [1\. Introducción](#intro)
*   [2\. Contexto y Alcance](#contexto)
*   [3\. Estrategia de Pruebas](#estrategia)
*   [4\. Criterios de Aceptación y Métricas](#criterios)
*   [5\. Registro de Riesgos Técnicos](#riesgos)
*   [6\. Entregables](#entregables)

## 1\. Introducción

### 1.1 Alcance

El propósito de este documento es definir una estrategia estandarizada, robusta y escalable para validar el comportamiento de los componentes individuales del proyecto BABYBUDDY. El objetivo es garantizar que cada módulo lógico opere exactamente según lo esperado bajo diversas condiciones.

### 1.2 Referencias

*   Documentación oficial de BABYBUDDY
*   Repositorio de BABYBUDDY
    * Arquitectura Base
    * Lenguaje y Framework
    * Dependencias
    * Frontend
    * Backend

### 1.3 Glosario

*   __Unit Testing (Pruebas Unitarias):__ Nivel de prueba de software donde componentes individuales son probados aisladamente del resto del sistema.
*   __TDD (Test-Driven Development):__ Práctica de ingeniería donde las pruebas se escriben antes del código de implementación, guiándose del diseño.
*   __API:__ Application Programming Interface (Interfaz de Programación de Aplicaciones).
*   __Mocks:__ Objetos simulados pre-programados con expectativas de las llamadas que se espera recibir. Cruciales para evitar que las pruebas de modelos interactúen con la base de datos real.
*   __Stubs:__ Objetos simulados que proveen respuestas predefinidas a las llamadas durante la prueba.
*   __Spies (Espías):__ Mocks parciales que envuelven funciones reales para registrar cómo fueron llamadas.
*   __Fixtures:__ El estado inicial conocido del entorno antes de ejecutar una prueba.
*   __CI/CD (Integración Continua / Despliegue Continuo):__ Práctica de automatización para asegurar que cada commit que altere la API o la lógica de negocio se valide automáticamente con nuestra suite.
*   __E2E__ (End to End):  Pruebas que verifican flujos completos de la aplicación desde la perspectiva del usuario, validando que frontend, backend, bases de datos y servicios externos.

## 2\. Contexto de las Pruebas

En BabyBuddy la lógica de negocio está fuertemente arraigada en los modelos de Django y en funciones de validación puras de `core/models.py`. Este alcance se centrará en aislar la lógica compleja de persistencia y UI.

### 2.1 Elementos de Prueba

A Través de una revisión del código se  han identificado los siguientes componentes críticos y módulos como alcance central para estas pruebas unitarias. 	

*   __Modelos, _Properties_ y Validadores (`core/models.py`):__
    *   __Entidad `Child`:__ Probar la lógica de generación automática del `slug`, el método `birth_datetime()` (que combina `birth_date` y `birth_time` de manera _timezone-aware_) y la invalidación de caché (`cache.set(self.cache_key_count...)`) en los overrides de los métodos `save()` y `delete()`.
    *   __Entidades de Eventos Biológicos/Rastreo (`Sleep`, `Feeding`, `TummyTime`, `Pumping`):__ Probar la lógica de cálculo automático del campo `duration` (vía `timezone_aware_duration`) desencadenada al ejecutar `save()`, sin requerir persistencia en base de datos (validando el objeto en memoria).
    *   __Funciones de Validación Globales (Validators):__
        *   `validate_date()` y `validate_time()`: Probar que rechacen estricta y correctamente fechas u horas que proyecten un momento en el futuro.
        *   `validate_duration()`: Asegurar que levante una `ValidationError` explícita con códigos `"end_before_start"` o `"max_duration"` si la duración excede el límite predeterminado (24 horas).
        *   `validate_unique_period()`: Algoritmo crítico de cruce temporal y prevención de superposiciones. Se debe probar que el queryset simulado evalúe y rechace la inserción de periodos concurrentes de actividades (por ejemplo, evitar insertar un registro de `Sleep` para un `Child` que colisione de 10:00 a 11:00 con un evento ya planificado de 10:30 a 11:30).
    *   __Entidad `Timer`:__ Probar métodos transaccionales en memoria como `duration()`, `restart()`, `stop()` y el property dinámico complejo `title_with_child()`.
    *   __Entidad `Tag`:__ Someter a pruebas rigurosas el regex validador del campo `color` y el cálculo matemático de luminosidad YIQ que reside en el property `complementary_color()`.
*   __Controladores de API REST (`api/views.py` & `api/serializers.py`):__
    *   Aislar los ModelViewSets de `api/views.py` y probar los Serializers para garantizar validación correcta de esquemas JSON entrantes y que los ViewSets apliquen los filtros preconfigurados por `django-filters` a los mock querysets, retornando códigos HTTP 201 y 400.
*   __Formularios y Vistas Clásicas (`core/forms.py` & `core/views.py`):__
    *   Probar la función `clean()` de los formularios para validar transformaciones front-to-back independientes del modelo, y falsear el contexto retornado por `get_context_data()` en las vistas basadas en clases (CBVs) de Dashboard y Core.
*   __Funciones Utilitarias (`core/utils.py` & `core/timeline.py`):__
    *   Ejecución masiva sobre funciones deterministas como `random_color()` y validación de las lógicas complejas de agrupamiento cronológico expuestas por `timeline.py`.

### 2.2 Exclusiones del Alcance

Para asegurar que nos mantenemos en las __Pruebas Unitarias_ quedan explícitamente excluidos:

*   __Interfaz de Usuario (UI) y Generación de Frontend:__ No se ejecutarán scripts de `gulpfile.js`, ni se validará el renderizado de los templates HTML en los navegadores, ni la lógica de JavaScript estática (ubicada en `static/`). Debido a que esta capa corresponderá a pruebas E2E.
*   __Integridad de Base de Datos Real:__ Las pruebas unitarias JAMÁS interactuarán con PostgreSQL u otra DB en vivo. El ORM de Django será rigurosamente mockeado, o en su defecto de extrema necesidad (por las constraints únicas de Django), se operará con una base de datos `sqlite3` puramente en memoria configurada exclusivamente para transacciones desechables.
*   __Comunicaciones Externas o Red:__ Servicios de terceros, descarga de librerías, correos, o APIs externas.

### 2.3 Suposiciones y Restricciones

*   __Independencia Absoluta:__ Ninguna prueba dependerá del resultado, caché o persistencia de otra prueba. El entorno debe sufrir un 'teardown' automático reseteando el estado global.
*   __Timezones Estrictos y Fijos:__ Por la naturaleza internacional de la app, el entorno de pruebas deberá forzar la ejecución localizando fechas y horas (`TIME_ZONE='UTC'`) para garantizar determinismo y evitar el infame "funciona en mi máquina local pero falla en GitHub Actions".

