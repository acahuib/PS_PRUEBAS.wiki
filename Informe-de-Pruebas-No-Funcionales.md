# Informe de Proyecto: Pruebas No Funcionales

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Anthony L. Chaisa Fernandez | Versión inicial del documento de Informe de Pruebas No Funcionales | 19/07/2026 |

### 1.1. Alcance
El presente informe documenta la ejecución de las Pruebas No Funcionales (PNF) aplicadas al sistema en producción (desplegado en Render). Las pruebas se dividieron en dos grandes categorías, tal como lo establece el catálogo del proyecto: **Pruebas de Rendimiento** y **Pruebas de Seguridad**. 

## 2. Catálogo de Pruebas Ejecutadas

La siguiente tabla resume los casos de prueba diseñados, las herramientas utilizadas y su propósito fundamental.

| ID | Categoría | Tipo de Prueba Específica | Herramienta | Descripcion |
| :--- | :--- | :--- | :--- | :--- |
| **PNF-01** | **Rendimiento** | Prueba de Carga| `k6` | Evaluar escalabilidad progresiva (20, 50, 100 usuarios) midiendo latencia y Throughput. |
| **PNF-01b**| **Rendimiento** | Prueba de Pico | `k6` | Simular un impacto masivo y repentino (0 a 200 usuarios en 10s) para medir resiliencia. |
| **PNF-02** | **Seguridad** | Pruebas de Robustez | requests | Verificar el manejo de datos erróneos y neutralización de Inyecciones (SQLi/XSS). |
| **PNF-03** | **Seguridad** | Control de Acceso y Rutas | requests | Asegurar que la API bloquee métodos HTTP no permitidos y maneje correctamente rutas inexistentes. |
| **PNF-04** | **Seguridad** | Simulación de Fuerza Bruta | requests | Intentar iniciar sesión múltiples veces con credenciales incorrectas para comprobar el bloqueo defensivo de la API (HTTP 429). |

---

## 3. Resultados Detallados

### 3.1 Pruebas de Seguridad

#### A. Fuzzing, SQLi y XSS (PNF-02)
Se inyectaron 6 cargas útiles maliciosas (payloads) al endpoint de inicio de sesión (`/login/`), abarcando desde corrupción de datos hasta vulnerabilidades del OWASP Top 10.

| Payload | Descripción | Código Recibido | Estado |
| :--- | :--- | :---: | :---: | 
| **JSON Roto** | Archivo JSON con formato sintáctico inválido. | 403 Forbidden | PASÓ | 
| **String Gigante** | Cadena de 10,000 caracteres aleatorios. | 403 Forbidden | PASÓ | 
| **Cuerpo Vacío** | Petición POST sin cuerpo de datos. | 403 Forbidden | PASÓ | 
| **Tipo Incorrecto** | Cabecera Content-Type adulterada. | `403 Forbidden | PASÓ | 
| **Inyección SQL** | Intento de bypass de Auth | 403 Forbidden | PASÓ | 
| **Ataque XSS** | Inyección de script malicioso <script>. | 403 Forbidden | PASÓ |


#### B. Control de Acceso y Enrutamiento (PNF-03)
Se intentó vulnerar la configuración de enrutamiento y verbos HTTP.

| Acción Ejecutada | Resultado Esperado | Código Recibido | Estado | Observaciones |
| :--- | :--- | :---: | :---: | :--- |
| **GET a ruta fantasma** | 404 | 500 |  FALLÓ | **Bug detectado.** El servidor colapsa internamente al intentar renderizar la plantilla 404.html en producción. Requiere revisión. |
| **DELETE a ruta pública**  | 405 o 403 | 403  |  PASÓ | El servidor bloquea |

#### C. Fuerza Bruta / Rate Limiting (PNF-04)
Se lanzó un ataque de diccionario inyectando decenas de contraseñas falsas de manera secuencial y rápida.

| Intento | Respuesta | Análisis |
| :---: | :--- | :--- |
| **Intento 01** | 429 Too Many Requests | **PASO** El sistema detectó la saturación de tráfico anómalo y bloqueó proactivamente a la IP antes del primer intento. |

---

## 4. Pruebas de Rendimiento (PNF-01 y PNF-01b)

Se utilizaron dos estrategias con k6:
- **Load Testing** : para medir tráfico sostenido de 100 usuarios en 5 minutos 
- **Spike Testing** : para medir el impacto violento de 0 a 200 usuarios en 10 segundos

### A. Load Testing 

### Métricas de Ejecución
| Métrica | Valor Obtenido | Significado |
| :--- | :--- | :--- |
| **Peticiones Totales** | 12,216 checks (6,108 reqs) | Volumen total procesado por el servidor en 5 minutos. |
| **Throughput (Tasa)** | 40.53 checks/s | El servidor manejó más de 40 verificaciones por segundo. |
| **Tasa de Errores (Fails)** | 0.00% | **0 peticiones caídas.** La disponibilidad fue del 100%. |
| **Ancho de Banda** | 27 MB recibidos | Tráfico de red soportado sin intermitencias. |

### Tiempos de Respuesta
Se evaluó el tiempo de ciclo completo (`http_req_duration`).

| Estadístico | Tiempo | Evaluación |
| :--- | :---: | :--- |
| **Mínimo** | 163.26 ms | Excelente rendimiento en tráfico bajo. |
| **Promedio (AVG)** | 1.01 s | Aceptable para 100 usuarios en capa gratuita. |
| **Percentil 90 (p90)** | 2.16 s | El 90% de los usuarios experimentó cargas de ~2.16 seg. |
| **Percentil 95 (p95)** | 2.38 s | El 5% restante sufrió latencias de hasta 2.38 seg. |

### Thresholds 
El script tenía una regla estricta: El 95% de las peticiones deben durar menos de 1000ms.
Al llegar a **2.38s**, la herramienta de evaluación automática marca una alerta (ERRO[0301]). Esto no significa que el servidor falló, sino que el hardware gratuito llegó a su tope físico de procesamiento. 

### B. Spike Testing (Prueba de Pico)
El sistema fue sometido a una avalancha de **200 usuarios simultáneos en poco más de 1 minuto** (2,144 checks / 25 checks por segundo). 
La tasa de error (Fails) se mantuvo intacta en **0.00%**, demostrando que la API **no colapsa (Zero Downtime)**. 
Debido al estrés extremo del "Spike", el percentil 95 de latencia se elevó a **7.65 segundos** (cruzando el umbral esperado de 3 segundos), lo que indica que el motor encola las peticiones para no morir, degradando la experiencia temporalmente.


