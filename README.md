# Simulador de Balance Hídrico de un Cultivo – Grupo 7

Proyecto final para la asignatura **Programación de Computadores (2026-II)**, Universidad Nacional de Colombia.

## Integrantes
* Samuel Esteban Moreno Laverde – Ingeniería Mecánica
* Juan Pablo López Garzón – Ingeniería Civil
* Juan David Andrade González – Ingeniería Agrícola

## Qué modela el programa
Este programa simula día a día la humedad del suelo en un cultivo agrícola, teniendo en cuenta la lluvia, el riego, la evapotranspiración y el drenaje. El simulador decide automáticamente cuándo activar el riego, controla el volumen disponible en el tanque de almacenamiento, genera alertas según el estado del cultivo y calcula el consumo total de agua en litros, la potencia hidráulica de la bomba y el tiempo total de bombeo. Además, permite comparar dos escenarios diferentes (por ejemplo, época seca vs. época lluviosa).

Aportes por carrera:
* **Ingeniería Agrícola:** cálculo de la evapotranspiración del cultivo ($ET_c$) con el coeficiente $K_c$ y definición del punto de marchitez permanente ($PMP$) para decidir cuándo regar.
* **Ingeniería Civil:** capacidad de campo ($CC$) del suelo, cálculo del drenaje/escorrentía, balance de humedad y control del volumen del tanque de almacenamiento.
* **Ingeniería Mecánica:** caudal de la bomba de riego, potencia hidráulica requerida y tiempo de bombeo.

## Ecuaciones del modelo
* **Balance hídrico diario:**
  $$H_{t+1} = H_t + \text{lluvia} + \text{riego} - ET_c - \text{drenaje}$$
* **Evapotranspiración del cultivo:**
  $$ET_c = ET_0 \cdot K_c$$
* **Actualización del volumen del tanque:**
  $$V_{t+1} = V_t - (\text{riego (mm)} \cdot \text{Área (m}^2\text{)})$$
* **Potencia de la bomba:**
  $$P = \frac{\rho \cdot g \cdot Q \cdot H_b}{\eta}$$
* **Tiempo de bombeo:**
  $$t_{\text{bombeo}} = \frac{\text{riego (mm)} \cdot \text{Área (m}^2\text{)}}{Q_{\text{L/min}}}$$

**Justificación de ajustes al modelo base:**
* Se trabaja la humedad del suelo en milímetros ($\text{mm}$), ya que $1\text{ mm}$ de agua sobre $1\text{ m}^2$ equivale a $1\text{ litro}$, lo que conecta directamente el balance del suelo con el volumen del tanque y el caudal de la bomba.
* Si la humedad supera la capacidad de campo ($CC$), el excedente se descuenta como drenaje y la humedad queda limitada a $CC$. Si baja al punto de marchitez ($PMP$) o menos, se activa el riego hasta recuperar $CC$ (limitado al agua disponible en el tanque).

## Cómo ejecutar el programa
1. Abrir el archivo `.ipynb` de este repositorio en Google Colab (o descargarlo y abrirlo en Jupyter Notebook / JupyterLab).
2. Ejecutar todas las celdas en orden desde la primera hasta la última (`Entorno de ejecución > Ejecutar todas`).
3. Usar el menú interactivo en la consola para correr las pruebas unitarias (`1`), simular los Escenarios A y B (`2` y `3`), compararlos (`4`) o salir (`5`).

## Ejemplo de salida
```text
Caso 1 (Evapotranspiracion): OK
Caso 2 (Riego necesario): OK
Caso 3 (Drenaje): OK
Caso 4 (Humedad siguiente): OK
Caso 5 (Tanque): OK
Caso 6 (Potencia bomba): OK
Caso 7 (Tiempo bombeo): OK


=== TABLA DE SIMULACION: Escenario A ===
Dia | Humedad (mm) | Riego (mm) | Drenaje (mm) | Tanque (L)
------------------------------------------------------------
  1 |        38.60 |       0.00 |         0.00 |    12000.0
 11 |        53.60 |      38.40 |         0.00 |     4100.0
 21 |        28.00 |       0.00 |         0.00 |      260.0

--- RESUMEN: Escenario A ---
Dia de parada: 23 ( Tanque de agua agotado )
Humedad maxima: 53.6 mm | Humedad minima: 17.8 mm
Cantidad de riegos: 4
Consumo total de agua: 12000.0 litros
Tiempo total de bombeo: 240.0 minutos
Potencia de la bomba: 102.19 W
Estado final: CRITICO: suelo seco o tanque sin agua | Tanque bajo


## Uso de herramientas de IA
Se utilizaron herramientas de inteligencia artificial como apoyo para organizar la estructura del proyecto según la guía del curso, redactar la documentación del README y revisar errores de sintaxis en el código. Todos los integrantes comprenden el funcionamiento del modelo y pueden explicar cada función entregada.
