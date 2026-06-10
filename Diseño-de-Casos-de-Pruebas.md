# BABYBUDDY - DISEÑO CASOS DE PRUEBAS V1.5

## Control de Versiones

| Versión | Autor(es) | Descripción | Fecha |
|---|---|---|---|
| 1.0 | Manuel M. Champi Sanchez | Versión inicial del documento | 04/06/2026 |

## 1. Introducción
### 1.1 Proposito
El propósito de este documento es definir y estructurar el diseño de casos de prueba para la plataforma Baby Buddy, con el fin de asegurar la calidad funcional del sistema mediante la aplicación de técnicas de prueba de caja negra. Se busca validar que las funcionalidades críticas operen conforme a los requerimientos establecidos desde la perspectiva del usuario final.

Entre los objetivos específicos se incluyen: establecer casos de prueba basados en los requisitos funcionales, aplicar técnicas como partición de equivalencia, análisis de valores límite, tablas de decisión y transición de estados, desarrollar una matriz de trazabilidad entre requisitos y pruebas, proporcionar una guía de referencia para la ejecución, seguimiento y mejora continua del proceso de pruebas.

### 1.2 Alcance
El alcance de este documento se limita al diseño de casos de prueba utilizando exclusivamente técnicas de caja negra aplicadas a los requerimientos funcionales identificados , son mostrados mas adelante. Se consideran únicamente cuatro tipos de pruebas: Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados. No se incluyen pruebas de caja blanca, pruebas de rendimiento ni validaciones internas del código.

### 1.3 Referencias
- Documento de Requisitos de Software (v1.0)
- Documento de Plan de Pruebas (v1.0)
- Baby Buddy Documentación Oficial
- Repositorio GitHub de Baby Buddy

## 2. Requisitos funcionales a cubrir
A continuación, se detallan los requisitos funcionales cubiertos por el conjunto de pruebas elaborado:

| Cód. | Nombre | Descripción resumida | Caso de uso asociado | Prioridad | Criterios de aceptación | Requisito(s) asociado(s) |
|-------|---------|----------------------|----------------------|-----------|-------------------------|--------------------------|
| RF001 | Dashboard | Ver resumen y accesos directos. | Consultar estado actual | Alta | Actualización en tiempo real, mostrar última actividad. | RF-004.1, RF-004.2, RF-004.3, RF-004.4, RF-004.6, RF-004.9, RF-004.10, RF-004.11 |
| RF002 | Gestión de Cuentas | Registro, login, preferencias y API Keys. | Administrar perfil de usuario | Alta | Validación de credenciales, configuración de dashboard y zona horaria. | RF-001.1, RF-004.1 |
| RF003 | Gestión de Bebés | Crear y modificar perfiles de bebés. | Administrar bebés | Alta | Validación de nombre y fecha de nacimiento. | RF-003.1, RF-003.2 |
| RF004 | Registros Core | Registrar sueño, comida, pañales y salud. | Registrar actividad diaria | Alta, Media, Baja | Validación de fechas/horas, manejo dinámico según tipo de registro. | RF-001.1, RF-005.1 |
| RF005 | Reportes | Visualizar gráficas de tendencias y patrones. | Visualizar estadísticas | Media | Gráficas y cálculo de percentiles (OMS). | RF-004.1, RF-004.3, RF-004.5, RF-004.6, RF-004.7, RF-004.8, RF-004.9, RF-004.10 |
| RF006 | Config. Sistema | Configuración global de cálculos. | Administrar sistema | Media | Reglas para comidas y siestas. | RF-004.1, RF-004.3 |

## 3. Metodologia de diseño
### 3.1 Tecnicas de Caja negra utlizadas
Para garantizar una cobertura eficaz de las funcionalidades críticas de Beaby Buddy, se emplean las siguientes técnicas:

#### 3.1.1 Particion de Equivalencia
#### 3.1.2 Análisis de Valores Límite
#### 3.1.3 Tabla de Decisión
#### 3.1.4 Transición de Estados

## 4. Casos de Prueba
### 4.1 Estructura de Casos de Prueba
### 4.2 Desarrollo de los Casos de Prueba
#### 4.2.1. ...



## 5. Matriz de Trazabilidad
## 6. Conclusiones


