# Selección de Sensores

> Página 2b de la sección **Solución Propuesta**. Ver también: [Problema y Restricciones](02a-Problema-y-Restricciones), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Esquemático ESP32](02d-Esquematico-ESP32).

---

## 1. Criterio de selección

Cada sensor fue elegido para alimentar directamente una de las variables que entran en el **score de riesgo ponderado** (ver [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion)): nivel de agua, tasa de descenso, e índice de evaporación potencial (temperatura + humedad + radiación).

---

## 2. Tabla de sensores seleccionados

| Variable | Sensor | Justificación |
|---|---|---|
| **Nivel de agua (primario)** | HC-SR04 (ultrasónico) | No invasivo, mide distancia a la superficie desde la boca del tanque. Económico, estándar en prototipado. |
| **Temperatura y humedad** | DHT22 (o SHT31) | Insumo directo para el cálculo de evaporación potencial. |
| **Presión atmosférica** | BME280 (preferido sobre BMP280) | Añade humedad → redundancia/verificación cruzada contra el DHT22. |
| **Radiación solar (proxy)** | LDR + RTC | Alternativa de bajo costo a un piranómetro; se documenta como aproximación relativa, no medición absoluta en W/m². |


---

## 3. Nota de rigor — limitación conocida del LDR

El LDR es el punto más discutible del diseño y **debe presentarse ante el jurado como limitación conocida y compensada**, no como medición exacta:

- Un LDR no mide radiación solar en W/m² como lo haría un piranómetro real — solo responde a intensidad lumínica relativa.
- **Compensación de diseño:** se combina la lectura del LDR con la hora del día (vía RTC), de forma que el sistema puede contextualizar la lectura relativa dentro del ciclo solar esperado, en lugar de tratarla como un valor absoluto aislado.

> Este es exactamente el tipo de trade-off que la rúbrica de "diseño de ingeniería" premia cuando se reconoce y justifica explícitamente, en vez de presentarse sin comentario como si fuera una medición precisa.

---

## 4. Trade-off costo vs. precisión (síntesis)

| Alternativa descartada | Alternativa elegida | Razón |
|---|---|---|
| Piranómetro real | LDR + RTC | Costo — un piranómetro es significativamente más caro y no se justifica para un prototipo de bajo costo replicable |
| BMP280 | BME280 | El BME280 añade sensor de humedad, permitiendo verificación cruzada contra el DHT22 (redundancia de una variable crítica para el índice de evaporación) |

---

## 5. Lista de materiales y costos

| Componente | Cantidad | Costo unitario estimado | Costo total estimado |
|---|---|---|---|
| ESP32 (dev board) | 1 | [PENDIENTE] | [PENDIENTE] |
| HC-SR04 | 1 | [PENDIENTE] | [PENDIENTE] |
| DHT22 | 1 | [PENDIENTE] | [PENDIENTE] |
| BME280 | 1 | [PENDIENTE] | [PENDIENTE] |
| LDR + resistencia divisora | 1 | [PENDIENTE] | [PENDIENTE] |
| YF-S201 (si aplica) | 1 | [PENDIENTE] | [PENDIENTE] |
| OLED SSD1306 | 1 | [PENDIENTE] | [PENDIENTE] |
| LED RGB | 1 | [PENDIENTE] | [PENDIENTE] |
| Relé + buzzer | 1 | [PENDIENTE] | [PENDIENTE] |
| Panel solar + LiPo + TP4056 + step-up | 1 set | [PENDIENTE] | [PENDIENTE] |
| **Total** | | | **[PENDIENTE]** |

---

## Navegación

- ⬅️ [Problema y Restricciones](02a-Problema-y-Restricciones)
- ➡️ [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion)
- 🏠 [Home](Home)
