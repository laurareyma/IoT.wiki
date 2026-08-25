# Esquemático de Conexión ESP32

> Página 2d de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Anexos: Esquemáticos Completos](08b-Esquematicos-Completos).

---

## 1. Diagrama visual

📎 Esquemático completo (artifact SVG + tabla de pines): `esquematico_esp32.html` — ver [Anexos: Esquemáticos Completos](08b-Esquematicos-Completos)
---

## 2. Tabla completa de pines

| Módulo | Pin módulo | Pin ESP32 | Tipo de señal | Nota |
|---|---|---|---|---|
| HC-SR04 | TRIG | GPIO 5 | Digital OUT | Pulso de disparo 10µs |
| HC-SR04 | ECHO | GPIO 18 | Digital IN | **Requiere divisor resistivo** (echo es 5V) |
| DHT22 | DATA | GPIO 4 | Digital 1-Wire | Pull-up 10kΩ a 3.3V |
| BME280 | SDA/SCL | GPIO 21/22 | I2C | Dirección típica 0x76 |
| LDR | Divisor | GPIO 34 (ADC) | Analógica | Pin ADC1, no interfiere con WiFi apagado |
| YF-S201 (opc.) | Señal | GPIO 27 | Digital (interrupción) | ~450 pulsos/L |
| OLED SSD1306 | SDA/SCL | GPIO 21/22 | I2C | Bus compartido con BME280 |
| LED RGB | R/G/B | GPIO 25/26/33 | Digital OUT | Resistencias 220Ω por canal |
| Relé + Buzzer | IN | GPIO 32 | Digital OUT | Relé optoacoplado, aísla 12V |
| Panel solar + LiPo | VOUT | VIN / 5V | Alimentación | TP4056 + step-up a 5V |

⚠️ **Nota sobre YF-S201:** este módulo depende de la decisión pendiente en [Selección de Sensores](02b-Seleccion-de-Sensores) sobre si el prototipo final incluye medición de caudal. Si se descarta, el GPIO 27 queda libre y esta fila puede eliminarse de la tabla final.

---

## 3. Notas críticas de diseño

Estas son las decisiones de ingeniería no obvias detrás de la tabla de pines — es lo que el jurado suele preguntar cuando ve un esquemático ("¿por qué ese pin y no otro?"):

### 3.1 Protección del ECHO en HC-SR04

El pin ECHO del HC-SR04 trabaja a 5V, pero las entradas GPIO del ESP32 son de 3.3V. Se requiere un **divisor resistivo (1kΩ/2kΩ)** entre ECHO y el GPIO 18 para evitar dañar el microcontrolador.

> Sin este divisor, el pin de entrada del ESP32 quedaría expuesto a un voltaje fuera de su rango tolerado — este es un punto de falla físico real, no solo teórico, si se arma el circuito sin la protección.

### 3.2 Elección de pines ADC1 (32–39)

El LDR está conectado a GPIO 34, dentro del rango **ADC1 (pines 32–39)**. Esto se eligió específicamente porque los pines ADC1 siguen funcionando aunque WiFi/BLE estén activos — a diferencia de los pines ADC2, que el ESP32 comparte internamente con el radio WiFi y dejan de ser confiables cuando este está encendido.

> **Nota de coherencia con la restricción del reto:** en este diseño, WiFi/BLE permanecen apagados de todas formas (por la restricción de "sin redes de comunicación"), así que esta elección de pines no es estrictamente necesaria para el funcionamiento actual — pero es una decisión de diseño robusta de cara a futuro, en caso de que el proyecto evolucione hacia una versión con conectividad opcional para telemetría remota (fuera del alcance de este Challenge).

### 3.3 Aislamiento eléctrico del relé

El relé (que activa el buzzer) es **optoacoplado**, lo que aísla eléctricamente la etapa de alta corriente/12V del lado de lógica del ESP32 (3.3V/5V).

> Esto protege al microcontrolador de picos de corriente o ruido eléctrico generados por la conmutación del buzzer/sirena — especialmente relevante en instalación de campo con condiciones eléctricas menos controladas que un laboratorio.

### 3.4 Bus I2C compartido (BME280 + OLED)

Ambos módulos comparten el mismo bus I2C (GPIO 21/22). Esto es válido siempre que tengan **direcciones I2C distintas** — el caso por defecto en ambos módulos, así que no se requiere configuración adicional en la mayoría de los casos.

---

## 4. Checklist de armado físico (previo a pruebas)

Lista de verificación antes de energizar el circuito por primera vez:

- [ ] Divisor resistivo instalado correctamente en ECHO del HC-SR04
- [ ] Pull-up de 10kΩ instalado en DATA del DHT22
- [ ] Direcciones I2C de BME280 y OLED confirmadas como distintas
- [ ] Resistencias de 220Ω instaladas en cada canal del LED RGB
- [ ] Relé optoacoplado correctamente orientado (polaridad de control)
- [ ] TP4056 y step-up probados de forma aislada antes de conectar al ESP32
- [ ] Protección física adicional para el HC-SR04 instalada (ver riesgo de intemperie en [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion))

---

## Navegación

- ⬅️ [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion)
- ➡️ [Diagramas UML](02e-Diagramas-UML)
- 🏠 [Home](Home)
