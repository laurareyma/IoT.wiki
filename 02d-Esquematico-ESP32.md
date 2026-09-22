# Esquemático de Conexión ESP32

> Página 2d de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Anexos: Esquemáticos Completos](08b-Esquematicos-Completos).

---

## 1. Esquemático

[PENDIENTE: insertar aquí el esquemático de circuito (KiCad, Fritzing o Wokwi) con componentes, resistencias y pines, que coincida con la tabla de la sección 2. La imagen `esquematico_esp32.png` del Challenge 1 no sirve: es un diagrama de bloques y muestra OLED, BME280, LED RGB, relé de 12 V, panel solar y YF-S201, que ya no forman parte del diseño]

---

## 2. Tabla de conexiones

| Módulo | Pin del módulo | Pin ESP32 | Tipo de señal | Componentes y notas |
|---|---|---|---|---|
| HC-SR04 | VCC / GND | 5 V (VIN) / GND | Alimentación | Funciona a 5 V |
| HC-SR04 | TRIG | GPIO 5 | Digital OUT | Pulso de disparo de 10 µs |
| HC-SR04 | ECHO | GPIO 18 | Digital IN | **Divisor 1 kΩ / 2 kΩ** (5 V → 3.3 V) |
| DHT22 | DATA | GPIO 4 | Digital, un hilo | Pull-up de 10 kΩ a 3.3 V |
| BMP280 | SDA / SCL | GPIO 21 / 22 | I²C | Dirección 0x76; alimentado a 3.3 V |
| LCD 16×2 (módulo PCF8574) | SDA / SCL | GPIO 21 / 22 | I²C | Dirección 0x27; comparte bus con el BMP280 |
| LDR | Nodo del divisor | GPIO 34 | Analógica (ADC1) | Divisor con resistencia fija de 10 kΩ a 3.3 V |
| LED verde | Ánodo | GPIO 26 | Digital OUT | 220 Ω en serie |
| LED ámbar | Ánodo | GPIO 33 | Digital OUT | 220 Ω en serie |
| LED rojo | Ánodo | GPIO 25 | Digital OUT | 220 Ω en serie |
| Buzzer | Base del 2N2222A | GPIO 32 | Digital OUT | 1 kΩ a la base; el transistor conmuta el buzzer a 5 V |
| ESP32 | USB | — | Alimentación | 5 V desde fuente o computador |

---

## 3. Decisiones de diseño

### 3.1 Protección del ECHO del HC-SR04

El pin ECHO entrega 5 V y las entradas del ESP32 trabajan a 3.3 V, sin tolerancia oficial a 5 V [6]. El divisor de 1 kΩ y 2 kΩ baja la señal a:

```
V = 5 V · 2 kΩ / (1 kΩ + 2 kΩ) = 3.33 V
```

Sin el divisor, la entrada del ESP32 quedaría expuesta a un voltaje fuera de su rango y podría dañarse.

### 3.2 LDR en un pin del ADC1

El ESP32 tiene dos convertidores. El **ADC2 no se puede usar mientras el Wi-Fi está activo**, porque el controlador de radio lo ocupa [14]. Como el nodo ahora mantiene el Wi-Fi encendido para el tablero, el LDR **debe** ir en un pin del ADC1 (GPIO 32–39). Se usa el GPIO 34, que además es solo de entrada y no tiene otra función en el diseño.

### 3.3 Bus I²C compartido (BMP280 + LCD)

Ambos módulos comparten GPIO 21 (SDA) y 22 (SCL), lo cual es válido porque tienen direcciones distintas (0x76 y 0x27) [13]. El bus trabaja en modo estándar (100 kHz).

> **Atención:** los módulos PCF8574 del LCD suelen traer resistencias pull-up a su propio VCC. Si el LCD se alimenta a 5 V, las líneas SDA/SCL quedan a 5 V y entran así al ESP32. Hay tres soluciones: quitar esas pull-ups y dejar solo las de 3.3 V, usar un conversor de nivel, o alimentar el módulo a 3.3 V si el contraste del LCD lo permite. [PENDIENTE: indicar cuál se usó en el prototipo]

### 3.4 Buzzer con transistor

Un GPIO del ESP32 entrega como máximo unos 40 mA a 3.3 V [6]. El 2N2222A permite alimentar el buzzer desde 5 V sin cargar el pin. La resistencia de 1 kΩ limita la corriente de base a unos 2.6 mA, suficiente para saturar el transistor con la corriente del buzzer.

> En el firmware del Challenge 1 (`reto1.ino`) el pin se llamaba `PIN_RELAY_BUZZ`, pero el circuito usa un transistor y no un relé. En el firmware actual se llama `PIN_BUZZER`. El firmware asume un **buzzer activo** (suena con nivel alto); si fuera pasivo habría que generar el tono con `tone()`.

---

## 4. Checklist de armado (antes de energizar)

- [ ] Divisor 1 kΩ / 2 kΩ instalado en el ECHO del HC-SR04
- [ ] Pull-up de 10 kΩ en el DATA del DHT22
- [ ] Escaneo I²C: aparecen 0x27 (LCD) y 0x76 (BMP280). Si las direcciones son otras, cambiar `LCD_ADDR` y `BMP280_ADDR` en `config.h`
- [ ] SDA/SCL no superan 3.3 V con el LCD conectado (medir con multímetro)
- [ ] Resistencia de 220 Ω en serie con cada LED
- [ ] Resistencia de 1 kΩ en la base del 2N2222A; buzzer entre 5 V y el colector
- [ ] LDR conectado al GPIO 34 (ADC1), no a un pin del ADC2
- [ ] GND común entre todos los módulos

---

## Navegación

- ⬅️ [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion)
- ➡️ [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad)
- 🏠 [Home](Home)
