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

## 3\. Estrategia de Pruebas

### 3.1 Enfoque de Diseño de Casos

Las pruebas se diseñarán aplicando metodologías de _Caja Blanca_ (analizando la estructura) y _Caja Negra_ (analizando el contrato de la función):

*   __Análisis de Valores Límite:__ Aplicado intensamente a `validate_duration()`. Se crearán tests enviando variables de duración con: 0 segundos, 23 horas y 59 minutos (límite inferior válido), exactamente 24 horas (límite máximo permitido), y 24 horas más un milisegundo (límite exterior inválido que debe invocar la excepción `max_duration`).
*   __Particiones de Equivalencia:__ Para funciones como `validate_time()` (fechas válidas en el pasado vs. fechas no válidas en el futuro inmediato).
*   __Tablas de Decisión:__ Utilizadas sobre el cálculo `complementary_color()` de la clase `Tag`, verificando la toma de decisiones basada en los bits RGB (calculando la frontera YIQ en `128`).
*   __Pruebas de Transición de Estado:__ Para los modelos de temporización como `Timer` (Start -> Active -> Restart -> Stop).

### 3.2 Aislamiento de Dependencias (Mocking Strategy)

Las dependencias que acoplan la lógica del dominio serán sustituidas:

*   __Congelación del Tiempo:__ La dependencia de `django.utils.timezone.now` será falseada mediante stubs usando _freezegun_, simulando que cada prueba ocurre en el instante exacto deseado. Si no congelamos el tiempo, los tests de `validate_date` que usan fechas del mañana empezarían a fallar intermitentemente conforme pase el tiempo biológico.
*   __Spying de la Caché:__ Al probar `Child.save()`, nos interesa confirmar el disparo de la invalidación. El módulo `django.core.cache` será interceptado usando un _Spy_ de Mockito o Pytest-Mock. El test pasará si `cache.set()` fue invocado al menos una vez con la llave `"core.child.count"`, sin depender del motor Memcached/Redis real.
*   __Base de Datos y Querysets:__ Para probar `validate_unique_period` (que ejecuta sentencias como `queryset.filter(start__lt=model.end)`), implementaremos _Mock Querysets_ o delegaremos la simulación usando _FactoryBoy_ para crear objetos temporalmente sin recurrir al engine real de PostgreSQL.

### 3.3 Herramientas y Frameworks

Teniendo en cuenta el entorno de Python 3 y Django actual de BabyBuddy (visible en `Pipfile` y `requirements.txt`), la arquitectura del framework de test será la siguiente:

| Herramienta Principal | Función y Justificación Específica para BabyBuddy |
| --- | --- |
| pytest | Framework orquestador base. Provee aserciones nativas limpias (assert var == True), recolección de pruebas optimizada, reportes detallados de stacktraces y ejecución paralela vía `xdist`. |
| pytest-django | Conector que integra fixtures para aislar transacciones de base de datos de Django (@pytest.mark.django_db), facilita el acceso a Client() para las views de la API y controla los settings. |
| pytest-mock | Wrapper robusto sobre unittest.mock. Permite inyectar Spies y Mocks directamente mediante el fixture mocker.patch(...), evitando bloques excesivos de context managers o decoradores difíciles de leer. |
| factory_boy | Sustituye la dependencia a "fixtures" JSON/YAML frágiles. factory_boy permite crear instancias efímeras en memoria o la BD de pruebas de objetos como Child, Sleep, o Feeding con datos seudo-aleatorios. |
| freezegun | Herramienta indispensable que reemplaza el reloj interno del sistema operativo. Facilita las pruebas de core.models.validate_time() y Timer.duration() garantizando que los milisegundos no arruinen los assert de igualdad. |
| pytest-cov (Coverage.py) | Agente de instrumentación de métricas. Cuantifica exactamente cuántas ramas (branch coverage) e iteraciones lógicas hemos cubierto, generando reportes matemáticos confiables de deuda técnica. |

## 4\. Criterios de Aceptación y Métricas

### 4.1 Criterios de Éxito

Todo el código futuro y los Pull Requests deberán obedecer de forma imperativa los siguientes Quality Gates antes de considerarse "Done" (terminados):

*   El 100% de la suite de pruebas unitarias debe ejecutarse exitosamente, con cero fallos y cero errores de runtime.
*   Cero tests "Flaky" tolerados. Una prueba no puede fallar una vez y pasar la segunda. Si esto ocurre, se clasifica inmediatamente como Defecto Crítico de Arquitectura.

### 4.2 Métricas de Cobertura de Código

Utilizando `pytest-cov`, evaluaremos matemáticamente el grado de adopción mediante la fórmula:

`% Cobertura de Sentencias = (Σ Líneas de código ejecutadas por las pruebas / Σ Total de líneas en la base de código) * 100`

Se ha fijado el umbral condicional (Threshold):

*   __Mínimo Global del Proyecto: 85%__. Se considera aceptable.
*   __Mínimo de Core de Negocio (`core/models.py` y `core/timeline.py`): 95%__. Obligatorio. En estos archivos habitan algoritmos biológicos y validaciones temporales críticos de BabyBuddy.

### 4.3 Flujo de Gestión de Defectos

Cuando un desarrollador empuje código y la CI registre una falla en pruebas unitarias:

*   El Pipeline cambiará su estado a _Red Build / Failed Status_.
*   El desarrollador autor del PR asume la responsabilidad inmediata de aislar el defecto
*   Debe corregir el código o actualizar el caso de prueba en un nuevo commit (_Fix commit_).

## 5\. Registro de Riesgos Técnicos

Basándonos en la arquitectura Django empleada en el proyecto BABYBUDDY, desplegar una variedad de pruebas unitarias sobre un proyecto de tipo greenfield/legacy  presenta diferentes riesgos tecnicos.
El impacto y la probabilidad se determinan entre 1 y 5, donde 1 es el más bajo y 5 el más alto, donde:
* P = Probabilidad 1 - 5
* I = Impacto 1 - 5
* S = Severidad 1 - 25
* Fórmula de la Severidad : P × I = S

### 5.1 Matriz de Riesgo

| Riesgo | P | I | S | Plan de Mitigación |
| --- | --- | --- | --- | --- |
| Flakiness por Manejo de Zonas Horarias (Timezones)Múltiples validaciones como validate_time usan timezone.localtime() que muta de forma caótica según el entorno local del desarrollador versus el servidor CI/CD. | 5 | 4 | 20 | Aplicar estandarización férrea. Integrar el fixture global de freezegun en conftest.py. Fijar invariablemente la variable de entorno TIME_ZONE='UTC' en la suite específica de pytest. |
| Acoplamiento y Fat ModelsEl archivo core/models.py (casi 900 líneas) incluye lógica pesada, hooks clean() personalizados, properties de negocio, validaciones externas y limpieza de caché nativo, violando principios SRP. | 4 | 4 | 16 | Segmentar las pruebas de Modelos. A medio plazo, utilizar las pruebas unitarias generadas como red de seguridad para extraer iterativamente la lógica pesada hacia un patrón services/. |
| Fuga de Estado Compartido (Cache Leakage)Métodos core como Child.save() invocan silenciosamente a la instancia Singleton de cache.set(). Si una prueba no limpia la caché en el teardown, puede afectar aserciones asíncronas de otros tests. | 3 | 5 | 15 | A nivel de variables de entorno de tests, sobrescribir CACHES para que utilice el django.core.cache.backends.dummy.DummyCache nativo, deshabilitando la persistencia temporal en memoria. |
| Rotura Silenciosa por Mocks de ORM ComplexosSi un desarrollador abusa de unittest.mock en querysets (ej. mockear la respuesta de .filter(start__lt=...).exclude()), si la DB real cambia o el query cambia, el test seguirá pasando en verde (falso positivo mortal). | 3 | 4 | 12 | Prohibido realizar "mocks profundos" de querysets encadenados. Utilizar siempre el marcador @pytest.mark.django_db junto con una base local Sqlite en memoria a través de fábricas de FactoryBoy. |
| Degradación de Tiempo de Respuesta TDD (Lentitud DB)El engine por defecto recrea la DB y corre migraciones completas al iniciar pytest, añadiendo segundos que destruyen la filosofía de retroalimentación inmediata. | 4 | 3 | 12 | Configurar los flags --reuse-db y --nomigrations en pytest.ini para acelerar el inicio en entornos locales. |
| Dificultad probando Unique ConstraintsEl constraint UniqueConstraint(fields=["age_in_days", "sex"]... a nivel base de datos en HeightPercentile no puede probarse sin la validación del DB driver real. | 2 | 4 | 8 | Testear mediante pruebas de flujo de excepción. Insertar dos registros idénticos envueltos obligatoriamente en transaction.atomic() y hacer assert que el sistema lance un IntegrityError. |
| Acoplamiento "Invisible" de TaggableManagerModelos core (Sleep, Pumping, Note) usan Taggit por debajo. Múltiples pruebas podrían fallar silenciosamente por la necesidad de invocar persistencia cruzada. | 2 | 3 | 6 | Configurar FactoryBoy para ignorar o crear tags básicos y aislados en las pruebas que solo evalúen entidades, sin sobreprobar Taggit. |
| Fragilidad de Expresiones Regulares (Regex)Si el Regex validador en Tag.color (^#[0-9a-fA-F]{6}$) es modificado o admite rgba en el futuro, los tests de form romperán en cascada. | 1 | 2 | 2 | Diseñar las aserciones sobre Tag.color en un módulo de test aislado y proveer cadenas paramétricas límite usando @pytest.mark.parametrize. |

## 6\. Entregables Esperados

Para la ejecución exitosa de este plan, el equipo de control de calidad proveerá los siguientes artefactos al finalizar el sprint de pruebas:

*   __Reestructuración de Directorios de Tests:__ Cada app fundamental (`core/`, `api/`, `dashboard/`) tendrá su propio sub-paquete `tests/` (con su respectivo `__init__.py`) erradicando la práctica de un solo archivo gigante `tests.py`.
*   __Convención y Nomenclatura del Código de Prueba:__
    *   __Archivos:__ Seguirán el formato de auto-discovery de Pytest: `test_*.py` (ej. `test_models_core.py`, `test_validators.py`, `test_serializers_api.py`).
    *   __Organización Funcional:__ Las clases llevarán el prefijo `Test*` y agruparán el contexto, mientras que los métodos usarán el prefijo `test_*` (ej. `class TestChildModel: def test_birth_datetime_with_timezone(self):`).
*   __Reporte de Cobertura Interactivo (HTML):__ Un artefacto generado por el comando `pytest --cov-report html`. Esto crea un portal estático `htmlcov/index.html` (ignorado en `.gitignore`) navegable línea por línea para que el equipo investigue de un vistazo qué ramas condicionales de su código fuente en `core/models.py` no se han probado.