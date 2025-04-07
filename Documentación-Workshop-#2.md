# Introducción al Sistema de Automatización para Monitoreo de Niveles en Tanques de Líquidos

## Visión General del Proyecto

Esta documentación detalla una solución de automatización industrial desarrollada para monitorear los niveles de líquidos químicos en tanques, con el objetivo principal de reducir el consumo de energía y el desperdicio de líquidos.  
El sistema deberá controladores lógicos programables (PLCs) programados con lógica de escalera (LD) para crear un sistema eficiente de monitoreo y control.

## Planteamiento del Problema

El monitoreo manual de tanques de líquidos químicos presenta los siguientes problemas:

- Mayor riesgo de desbordamiento y desperdicio  
- Uso ineficiente de energía debido a la operación no optimizada de bombas  
- Potenciales riesgos de seguridad por gestión incorrecta de niveles de líquido  
- Error humano en la lectura y respuesta a los niveles del tanque  

## Objetivos del Proyecto

- Diseñar e implementar un sistema automatizado de monitoreo para tanques de líquidos químicos  
- Desarrollar una interfaz(HMI) intuitiva utilizando **CODESYS**  
- Reducir el consumo de energía mediante algoritmos de control optimizados  
- Minimizar el desperdicio de líquidos a través de una detección y gestión precisa de niveles  
- Validar la solución utilizando **OPENPLC** y equipos de hardware real  

## Metodología

El proyecto siguió un enfoque sistemático:

1. Análisis de los requisitos de monitoreo de nivel en tanques  
2. Diseño de esquemas de control de lógica de escalera basados en entrada de múltiples sensores  
3. Implementación del sistema de control en el entorno **CODESYS**  
4. Desarrollo de una HMI intuitiva para la interacción del operador  
5. Pruebas de validación utilizando **OPENPLC** y configuración de hardware físico  
6. Documentación de resultados y métricas de rendimiento  

## Arquitectura del Sistema

El sistema de monitoreo utiliza tres sensores estratégicamente ubicados (**B1, B2, B3**) para detectar diferentes niveles de líquido:

- **B3**: Detección de desbordamiento (nivel más alto)  
- **B2**: Detección de nivel mínimo de llenado (nivel óptimo de operación)  
- **B1**: Detección de tanque vacío (nivel más bajo)  

El sistema interpreta estas lecturas de sensores para determinar cinco estados distintos:

- **Nivel de llenado correcto** (operación óptima)  
- **Nivel de llenado demasiado alto** (riesgo de desbordamiento)  
- **Nivel de llenado demasiado bajo** (por debajo de la operación óptima)  
- **Tanque vacío** (requiere recarga inmediata)  
- **Estado de error** (detección de mal funcionamiento del sensor)  

# Diseño e Implementación

## Descripción General del Sistema

El sistema de monitoreo de niveles de líquido químico se ha implementado utilizando **CODESYS** con programación en lógica de escalera (LD). La solución se basa en tres sensores de nivel estratégicamente ubicados (**B1, B2, B3**) que permiten determinar el estado actual del tanque y activar las alertas visuales correspondientes en una interfaz (HMI).

---

## Variables Globales del Sistema

Se definieron las siguientes variables globales para el manejo de entradas y salidas en CODESYS:

```pascal
VAR_GLOBAL
    B1: BOOL;    // Sensor de nivel inferior (tanque vacío)
    B2: BOOL;    // Sensor de nivel medio (nivel mínimo)
    B3: BOOL;    // Sensor de nivel superior (desbordamiento)
    
    H1: BOOL;    // Indicador de nivel correcto
    H2: BOOL;    // Indicador de nivel demasiado bajo
    H3: BOOL;    // Indicador de nivel demasiado alto
    H4: BOOL;    // Indicador de tanque vacío
    H5: BOOL;    // Indicador de error
    
    F1: BOOL;    // Salida auxiliar 1
    F2: BOOL;    // Salida auxiliar 2
    F3: BOOL;    // Salida auxiliar 3
    F4: BOOL;    // Salida auxiliar 4
    F5: BOOL;    // Salida auxiliar 5
END_VAR
```

# Implementación de la Lógica de Control

## Lógica de Control en CODESYS

## Análisis del Circuito de Escalera

![image](https://github.com/user-attachments/assets/dc210105-450b-430d-86a9-67a4f02d1e1e)

- **Línea 1:** Condición para la salida **H4** (Tanque vacío) basada en el estado de los sensores **B1**, **B2** y **B3**.
- **Línea 2:** Condición para la salida **H2** (Nivel demasiado bajo) utilizando los estados de **B1** y **B2**.
- **Línea 3:** Control de la salida **H1** (Nivel correcto) dependiendo de los estados de los sensores.
- **Línea 4:** Activación de la salida **H3** (Nivel demasiado alto) cuando se detecta un posible desbordamiento.
- **Línea 5:** Circuito para la detección de errores (**H5**) que incluye una lógica más compleja con ramas paralelas para validar inconsistencias entre los sensores.
- **Líneas 7-9:** Circuitos para las salidas auxiliares **F1**, **F2** y **F3** que responden directamente a los estados de los sensores **B1**, **B2** y **B3** respectivamente.

---

## Funcionamiento Lógico del Sistema

El sistema opera según las siguientes reglas lógicas:

- El tanque se considera **vacío** cuando el sensor **B1** no detecta líquido.
- El nivel se considera **demasiado bajo** cuando **B1** detecta líquido pero **B2** no.
- El **nivel correcto** se logra cuando **B1** y **B2** detectan líquido, pero **B3** no.
- El nivel es **demasiado alto** (peligro de desbordamiento) cuando los tres sensores **B1**, **B2** y **B3** detectan líquido.
- Se detecta una **condición de error** cuando las lecturas de los sensores no siguen una secuencia lógica (por ejemplo, si **B3** detecta líquido pero **B1** o **B2** no).

---

## Desarrollo de la Interfaz HMI

![image](https://github.com/user-attachments/assets/991f0f38-922c-44d4-8b47-4e3d6089dc54)

### Elementos Visuales

La interfaz de usuario diseñada en CODESYS incluye:

- **Representación Gráfica del Tanque:** Un tanque industrial de color verde que proporciona una referencia visual clara para el operador.
- **Indicadores de Estado:**
  - Luces indicadoras en el lateral del tanque que representan los sensores.
  - Panel de estado con indicadores codificados por colores:
    - 🔴 **Rojo:** Error, Tanque Vacio.
    - 🟤 **Marrón:** Nivel Demasiado Bajo, Nivel Demasiado Alto
    - 🟢 **Verde:** Nivel Correcto

- **Controles Interactivos:** Botones simulados para la interacción del operador con el sistema.

---

### Funcionalidad de la HMI

La HMI permite al operador:

- Monitorear en tiempo real el estado del tanque.
- Recibir alertas visuales inmediatas sobre condiciones anómalas.
- Visualizar claramente cuál es la condición de error específica.


---

# Implementación de la Lógica en OpenPLC

El programa en **OpenPLC** mantiene la misma estructura de lógica de escalera que la versión original en CODESYS:

- **Detección de Tanque Vacío (H4):** Activación cuando no hay señal en B1, B2 ni B3.
- **Nivel Demasiado Bajo (H2):** Activación cuando hay señal en B1 pero no en B2.
- **Nivel Correcto (H1):** Activación cuando hay señal en B1 y B2, pero no en B3.
- **Nivel Demasiado Alto (H3):** Activación cuando hay señal en B1, B2 y B3.
- **Detección de Error (H5):** Activación cuando se detecta una combinación ilógica de señales (por ejemplo, B3 activo sin que B1 y B2 lo estén).

---

## Migración del Código a OpenPLC

El programa desarrollado originalmente en **CODESYS** fue trasladado a **OpenPLC** siguiendo estos pasos:

1. La lógica de escalera fue recreada en el **OpenPLC Editor**, manteniendo la misma estructura lógica.
2. Se adaptaron los nombres de variables para mantener la consistencia con el programa original.
3. Se verificó que las condiciones lógicas para cada estado del tanque se mantuvieran iguales.

---

## Mapeo de Variables en OpenPLC

Se configuró el mapeo de variables en OpenPLC de la siguiente manera:

| # | Nombre | Clase | Tipo  | Ubicación |
|---|--------|-------|-------|-----------|
| 1 | B1     | Local | BOOL  | %IX0.0    |
| 2 | B2     | Local | BOOL  | %IX0.1    |
| 3 | B3     | Local | BOOL  | %IX0.2    |
| 4 | H1     | Local | BOOL  | %QX0.3    |
| 5 | H2     | Local | BOOL  | %QX0.2    |
| 6 | H3     | Local | BOOL  | %QX0.4    |
| 7 | H4     | Local | BOOL  | %QX0.1    |
| 8 | H5     | Local | BOOL  | %QX0.0    |


## Validación con OpenPLC

### Configuración del Hardware

Para la implementación física del sistema de monitoreo de niveles de tanque, se utilizó la siguiente configuración específica de hardware:

- **Controlador:** Arduino UNO como plataforma de hardware compatible con OpenPLC.
- **Entradas:** 3 pulsadores conectados a pines digitales que simulan los sensores de nivel **B1**, **B2** y **B3**.
- **Salidas:** 5 LEDs conectados a pines digitales que representan los indicadores de estado:
  - LED Verde: Nivel correcto (**H1**)
  - LED Amarillo: Nivel demasiado bajo (**H2**)
  - LED Rojo 1: Nivel demasiado alto (**H3**)
  - LED Rojo 2: Tanque vacío (**H4**)
  - LED Rojo 3: Error (**H5**)

---

## Conexiones del Circuito

### Sensores (Entradas):

- **B1:** Conectado al pin digital mediante pulsador (izquierda)
- **B2:** Conectado al pin digital mediante pulsador (centro)
- **B3:** Conectado al pin digital mediante pulsador (derecha)

### Indicadores (Salidas):

- **H1 (Nivel correcto):** LED Verde conectado al pin digital
- **H2 (Nivel bajo):** LED Amarillo conectado al pin digital
- **H3 (Nivel alto):** LED Rojo conectado al pin digital
- **H4 (Tanque vacío):** LED Rojo conectado al pin digital
- **H5 (Error):** LED Rojo conectado al pin digital

---

## Configuración en OpenPLC

El programa desarrollado en OpenPLC se configuró para que las entradas y salidas mapeadas correspondieran con las conexiones físicas del Arduino:

| # | Nombre | Ubicación | Conexión Física |
|---|--------|-----------|-----------------|
| 1 | B1     | `%IX0.0`  | Pin Digital - Pulsador Izquierdo |
| 2 | B2     | `%IX0.1`  | Pin Digital - Pulsador Central   |
| 3 | B3     | `%IX0.2`  | Pin Digital - Pulsador Derecho   |
| 4 | H1     | `%QX0.3`  | Pin Digital - LED Verde          |
| 5 | H2     | `%QX0.2`  | Pin Digital - LED Amarillo       |
| 6 | H3     | `%QX0.4`  | Pin Digital - LED Rojo (Nivel Alto) |
| 7 | H4     | `%QX0.1`  | Pin Digital - LED Rojo (Tanque Vacío) |
| 8 | H5     | `%QX0.0`  | Pin Digital - LED Rojo (Error)   |

---

## Proceso de Implementación

Procedimiento del Arduino con OpenPLC:

1. Realización de cableado en TinkerCAD

![image](https://github.com/user-attachments/assets/2fd84877-62c8-47d9-a21c-02de1b2df4d5)

2. Montaje del circuito en **protoboard** según el diagrama de conexiones.
3. Carga del programa desarrollado desde **OpenPLC Editor** al Runtime.
4. Validación de la correcta asignación de entradas/salidas.


---

## Validación del Sistema

Para validar el funcionamiento completo del sistema, se realizaron pruebas sistemáticas presionando diferentes combinaciones de los pulsadores para simular los distintos estados del tanque:

### Prueba de Tanque Vacío
- **Acción:** No presionar ningún pulsador (`B1=0, B2=0, B3=0`)
- **Resultado observado:** Se encendió el LED correspondiente a **H4** (Tanque Vacío)

### Prueba de Nivel Bajo
- **Acción:** Presionar solo el pulsador **B1** (`B1=1, B2=0, B3=0`)
- **Resultado observado:** Se encendió el LED correspondiente a **H2** (Nivel Bajo)

### Prueba de Nivel Correcto
- **Acción:** Presionar los pulsadores **B1** y **B2** (`B1=1, B2=1, B3=0`)
- **Resultado observado:** Se encendió el LED verde correspondiente a **H1** (Nivel Correcto)

### Prueba de Nivel Alto
- **Acción:** Presionar los tres pulsadores (`B1=1, B2=1, B3=1`)
- **Resultado observado:** Se encendió el LED correspondiente a **H3** (Nivel Alto)

### Prueba de Condición de Error
- **Acción:** Presionar combinaciones ilógicas (como **B2** sin **B1**, o **B3** sin **B1** y **B2**)
- **Resultado observado:** Se encendió el LED correspondiente a **H5** (Error)

![image](https://github.com/user-attachments/assets/34ffc15e-29e5-443d-a3d7-189875872b48)

---

# Actas de Reunión – Proyecto de Automatización de Niveles de Tanque Químico

---

## Acta de Reunión 1

**Fecha:** 24 de marzo de 2025  
**Hora:** 10:00 a.m. – 11:30 a.m.  
**Objetivo:** Planificar el desarrollo del sistema de monitoreo de tanque químico y asignar roles iniciales.  

### Asistentes:
- Felipe Mendoza  
- Diego Ávila  

### Actividades realizadas:
- Revisión del enunciado del proyecto.
- Investigación sobre interfaces HMI en CODESYS.
- Asignación de roles:
  - Felipe Mendoza: Diseño de la HMI y prototipado en CODESYS.  
  - Diego Ávila: Documentación técnica y edición de los videos de demostración.
- Establecimiento del modelo de sensores:  
  - B1 (Tanque vacío), B2 (Nivel mínimo), B3 (Desbordamiento).

### Resultados:
- Distribución de tareas definida.
- Acordado avanzar de forma individual para revisión conjunta en la siguiente reunión.

---

## Acta de Reunión 2

**Fecha:** 31 de marzo de 2025  
**Hora:** 3:00 p.m. – 4:30 p.m.  
**Objetivo:** Revisar el avance de la HMI y validar la simulación de niveles.  

### Asistentes:
- Felipe Mendoza  
- Diego Ávila  

### Actividades realizadas:
- Presentación del diseño de la HMI con lógica combinacional (sensores B1, B2, B3).
- Validación del comportamiento de los indicadores:
  - H5 (Error)
  - H4 (Tanque vacío)
  - H3 (Nivel demasiado alto)
  - H2 (Nivel bajo)
  - H1 (Nivel correcto)
- Diego comenzó la documentación técnica con capturas y descripciones.

### Resultados:
- HMI funcional y validada en simulación.
- Primer borrador del informe técnico creado.
- Preparación para pruebas con hardware real usando OPENPLC.

---

## Acta de Reunión 3

**Fecha:** 7 de abril de 2025  
**Hora:** 2:00 p.m. – 3:30 p.m.  
**Objetivo:** Validación final con hardware real y generación de entregables.

### Asistentes:
- Felipe Mendoza  
- Diego Ávila  

### Actividades realizadas:
- Conexión y validación de la simulación CODESYS con OPENPLC.
- Ejecución de pruebas con sensores físicos y validación de estados del sistema.
- Finalización de:
  - Informe técnico en formato Wiki.
  - Video de demostración (10 minutos).

### Resultados:
- Sistema completamente validado con hardware real.
- Entregables finalizados y entregados vía GitHub Wiki y Teams.

---




