# Esquemático de Conexión ESP32

> Página 2d de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Anexos: Esquemáticos Completos](08b-Esquematicos-Completos), [Diagramas UML: despliegue](02f-Diagramas-UML#1-diagrama-de-despliegue).

---

## 1. Esquemático

![Esquemático de interconexión del nodo ESP32](images/esquematico_nodo.svg)

*Figura 1. Esquemático de interconexión del nodo. Pines según `config.h` del firmware. Archivo fuente: [`images/esquematico_nodo.svg`](images/esquematico_nodo.svg).*

| Referencia | Componente | Función |
|---|---|---|
| R1, R2 | 1 kΩ y 2 kΩ | Divisor que baja el ECHO del HC-SR04 de 5 V a 3.3 V (sección 3.1) |
| R3 | 10 kΩ | Pull-up de la línea DATA del DHT22 |
| R4 | 10 kΩ | Resistencia fija del divisor del LDR (sección 3.2) |
| 3 × 220 Ω | Resistencias en serie de los LEDs | Limitan la corriente de cada LED a unos 6 mA |
| R5 | 1 kΩ | Resistencia de base del transistor (sección 3.4) |
| Q1 | 2N2222A | Conmuta el buzzer a 5 V |

El nodo no tiene cables hacia el gateway: el ESP32 y la Raspberry Pi solo comparten la WLAN (sección 4).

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
| LDR | Nodo del divisor | GPIO 34 | Analógica (ADC1) | LDR entre 3.3 V y el GPIO 34; resistencia fija de 10 kΩ del GPIO 34 a GND. Así, a más luz, mayor lectura, como espera el firmware |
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

El ESP32 tiene dos convertidores. El **ADC2 no se puede usar mientras el Wi-Fi está activo**, porque el controlador de radio lo ocupa [14]. Como el nodo mantiene el Wi-Fi encendido para el tablero local y para MQTT, el LDR **debe** ir en un pin del ADC1 (GPIO 32–39). Se usa el GPIO 34, que además es solo de entrada y no tiene otra función en el diseño.

**Orientación del divisor:** el LDR va del lado de 3.3 V y la resistencia fija del lado de GND. Con más luz, la resistencia del LDR baja, el voltaje en el GPIO 34 sube y la lectura del ADC aumenta. El índice de evaporación usa `fR = LDR / 4095`, así que espera exactamente ese sentido. Si el divisor se arma al revés, el sistema interpreta la oscuridad como mucha radiación; la prueba P-04 lo detecta.

### 3.3 Bus I²C compartido (BMP280 + LCD)

Ambos módulos comparten GPIO 21 (SDA) y 22 (SCL), lo cual es válido porque tienen direcciones distintas (0x76 y 0x27) [13]. El bus trabaja en modo estándar (100 kHz).

> **Atención:** los módulos PCF8574 del LCD suelen traer resistencias pull-up a su propio VCC. Si el LCD se alimenta a 5 V, las líneas SDA/SCL quedan a 5 V y entran así al ESP32. Hay tres soluciones: quitar esas pull-ups y dejar solo las de 3.3 V, usar un conversor de nivel, o alimentar el módulo a 3.3 V si el contraste del LCD lo permite. Cuál de las tres se aplicó en el prototipo no se registró en esta entrega; el [checklist de armado](#5-checklist-de-armado-antes-de-energizar) exige verificarlo antes de energizar.

### 3.4 Buzzer con transistor

Un GPIO del ESP32 entrega como máximo unos 40 mA a 3.3 V [6]. El 2N2222A permite alimentar el buzzer desde 5 V sin cargar el pin. La resistencia de 1 kΩ limita la corriente de base a unos 2.6 mA, suficiente para saturar el transistor con la corriente del buzzer.

> En el firmware del Challenge 1 (`reto1.ino`) el pin se llamaba `PIN_RELAY_BUZZ`, pero el circuito usa un transistor y no un relé. En el firmware actual se llama `PIN_BUZZER`. El firmware asume un **buzzer activo** (suena con nivel alto); si fuera pasivo habría que generar el tono con `tone()`.

---

## 4. Interconexión con el gateway

| Enlace | Medio | Detalle |
|---|---|---|
| ESP32 → router de la alcaldía | Wi-Fi 2.4 GHz, WPA2 | El ESP32 no admite redes de 5 GHz |
| Router → Raspberry Pi | Ethernet o Wi-Fi | El ESP32 debe conocer la IP de la Pi (reserva DHCP en el router) |
| ESP32 → Mosquitto | MQTT, puerto 1883 | Temas y QoS en [02e, sección 4](02e-Tablero-Web-y-Seguridad#4-comunicación-mqtt-nodo--gateway) |
| Alimentación de la Raspberry Pi | Fuente propia de 5 V | Independiente de la del nodo; el nodo sigue alertando si la Pi se apaga |

El diagrama de despliegue completo, con Ubidots y Gemini, está en [Diagramas UML](02f-Diagramas-UML#1-diagrama-de-despliegue).

---

## 5. Checklist de armado (antes de energizar)

- [ ] Divisor 1 kΩ / 2 kΩ instalado en el ECHO del HC-SR04
- [ ] Pull-up de 10 kΩ en el DATA del DHT22
- [ ] Escaneo I²C: aparecen 0x27 (LCD) y 0x76 (BMP280). Si las direcciones son otras, cambiar `LCD_ADDR` y `BMP280_ADDR` en `config.h`
- [ ] SDA/SCL no superan 3.3 V con el LCD conectado (medir con multímetro)
- [ ] Resistencia de 220 Ω en serie con cada LED
- [ ] Resistencia de 1 kΩ en la base del 2N2222A; buzzer entre 5 V y el colector
- [ ] LDR conectado al GPIO 34 (ADC1), no a un pin del ADC2, con el LDR del lado de 3.3 V y los 10 kΩ del lado de GND
- [ ] GND común entre todos los módulos
- [ ] El ESP32 y la Raspberry Pi están en la misma red de 2.4 GHz y el ESP32 tiene configurada la IP de la Pi

---

## Navegación

- ⬅️ [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion)
- ➡️ [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad)
- 🏠 [Home](Home)
