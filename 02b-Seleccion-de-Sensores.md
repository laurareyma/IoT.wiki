# Selección de Sensores

> Página 2b de la sección **Solución Propuesta**. Ver también: [Problema y Restricciones](02a-Problema-y-Restricciones), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Esquemático ESP32](02d-Esquematico-ESP32).

---

## 1. Criterios de selección

| # | Criterio | Por qué |
|---|---|---|
| 1 | Cada sensor alimenta una variable de la lógica de fusión o un requisito mínimo del enunciado | Evita componentes sin función en la alerta |
| 2 | Interfaz compatible con el ESP32 a 3.3 V (I²C, digital o ADC) | Reduce componentes de adaptación |
| 3 | Bajo costo y disponible en tiendas locales | Restricción económica y temporal |
| 4 | Precisión suficiente para distinguir un descenso normal de uno peligroso | Un error de nivel mayor que la tasa de descenso esperada haría inútil la alerta |
| 5 | Librería Arduino mantenida | Reduce el tiempo de desarrollo |

---

## 2. Sensores seleccionados

| Variable | Sensor | Interfaz | Rango y precisión (hoja de datos) | Uso en el sistema |
|---|---|---|---|---|
| Nivel de agua | HC-SR04 (ultrasónico) [9] | Digital (TRIG/ECHO) | 2–400 cm, resolución 3 mm | Nivel normalizado y tasa de descenso |
| Temperatura y humedad relativa | DHT22 / AM2302 [7] | Digital, bus de un hilo propietario | −40 a 80 °C (±0.5 °C); 0–100 %HR (±2 %HR, máx. ±5 %HR) | Índice de evaporación potencial |
| Presión atmosférica | BMP280 [8] | I²C (0x76) | 300–1100 hPa (±1 hPa absoluta) | Monitoreo y tablero (ver [por qué no entra en la fusión](02c-Arquitectura-y-Logica-de-Fusion#34-por-qué-la-presión-no-entra-en-la-fórmula)) |
| Radiación solar (proxy) | LDR + resistencia en divisor | ADC1 (GPIO 34) | 0–4095 cuentas, valor relativo | Índice de evaporación potencial |

El HC-SR04 mide la distancia desde la tapa hasta la superficie del agua sin tocarla. El nivel se calcula como `altura del tanque − distancia medida`.

---

## 3. Limitación conocida del LDR

El LDR **no mide radiación solar en W/m²** como un piranómetro: solo responde a la intensidad de luz relativa, y su curva depende de la resistencia del divisor y de la temperatura. Por eso:

- Se usa como **proxy relativo** normalizado entre 0 y 1 (`lecturaLDR / 4095`), no como valor absoluto.
- Tiene el peso más bajo dentro del índice de evaporación y ese índice tiene el peso más bajo del riesgo (ver [Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion#3-lógica-de-fusión)).
- Para una versión de campo se propone un piranómetro o un sensor de irradiancia calibrado (trabajo futuro).

---

## 4. Alternativas descartadas

| Alternativa descartada | Elegida | Razón |
|---|---|---|
| Piranómetro | LDR | Un piranómetro cuesta mucho más que el resto del nodo; para el prototipo basta una medida relativa |
| BME280 (presión + humedad + temperatura) | BMP280 (presión + temperatura) | La humedad ya la mide el DHT22; el BMP280 es más barato y más fácil de conseguir |
| Sensor de nivel sumergible (presión hidrostática) | HC-SR04 | No toca el agua (no se ensucia ni se corroe) y cuesta menos; a cambio es sensible a la condensación (ver riesgos en [02c](02c-Arquitectura-y-Logica-de-Fusion#7-riesgos-y-trade-offs)) |
| Caudalímetro YF-S201 | Solo nivel | El enunciado pide nivel **y/o** caudal; el nivel responde directamente a "cuánta agua queda" en un tanque o reservorio |

---

## 5. Lista de materiales y costos

Precios de referencia en pesos colombianos (COP), septiembre de 2026.

| Componente | Cantidad | Costo unitario (COP) | Costo total (COP) |
|---|---|---|---|
| ESP32 DevKit | 1 | 32.000 | 32.000 |
| HC-SR04 | 1 | 10.000 | 10.000 |
| DHT22 | 1 | 15.000 | 15.000 |
| BMP280 | 1 | 14.000 | 14.000 |
| LDR + resistencia del divisor | 1 | 12.000 | 12.000 |
| LCD 16×2 con módulo I²C | 1 | 16.000 | 16.000 |
| LEDs (verde, ámbar, rojo) | 3 | 200 | 600 |
| Buzzer | 1 | 1.500 | 1.500 |
| **Total sensores y actuadores** | | | **101.100** |

**No incluido en el total:** resistencias (220 Ω, 1 kΩ, 2 kΩ, 10 kΩ), transistor 2N2222A, protoboard, cables, fuente de 5 V y carcasa. No se cotizaron en esta entrega; su costo se trata en el [modelo de negocio](02h-Modelo-de-Negocio#31-costo-de-un-nodo).

---

## Navegación

- ⬅️ [Problema y Restricciones](02a-Problema-y-Restricciones)
- ➡️ [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion)
- 🏠 [Home](Home)
