# Arquitectura y Lógica de Fusión

> Página 2c de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Esquemático ESP32](02d-Esquematico-ESP32), [Diagramas UML](02e-Diagramas-UML).
>
> ⭐ Esta es la página con mayor peso relativo dentro del criterio de **diseño de ingeniería (60%)** — aquí se concentra la mayor parte de la diferenciación "aceptable vs. experto" del proyecto completo.

---

## 1. Microcontrolador

**ESP32** — elegido por:
- ADC multicanal (suficiente para LDR + expansión futura de sensores analógicos)
- GPIO/interrupciones suficientes para todos los módulos (ver [Esquemático ESP32](02d-Esquematico-ESP32))
- Deep-sleep nativo, clave para la autonomía energética del nodo
- Ecosistema maduro de librerías para todos los sensores seleccionados

**Cumplimiento de la restricción "sin redes de comunicación":** WiFi/BLE están presentes físicamente en el chip ESP32, pero **no se usan** para la función de alerta — toda la decisión y ejecución de la alerta ocurre localmente en el microcontrolador.

[PENDIENTE: una vez exista firmware, referenciar aquí la línea de código o configuración que confirma que WiFi/BLE quedan desactivados — ver nota relacionada en [Problema y Restricciones](02a-Problema-y-Restricciones)]

---

## 2. Lógica de fusión — score de riesgo ponderado

En vez de un umbral fijo simple (ej. "nivel < X → alerta"), el sistema calcula un **score de riesgo ponderado** que combina múltiples señales:

```
riesgo = w1·(1 − nivel_normalizado) + w2·tasa_descenso_nivel + w3·índice_evaporación_potencial
```

### Componentes de la fórmula

| Término | Qué representa |
|---|---|
| `nivel_normalizado` | Nivel de agua actual, normalizado (probablemente 0–1) respecto a la capacidad del reservorio/tanque |
| `tasa_descenso_nivel` | Velocidad de caída del nivel en una ventana de tiempo — es lo que permite distinguir descenso normal de descenso anómalo |
| `índice_evaporación_potencial` | Forma simplificada de Penman o proxy Hargreaves, calculada a partir de temperatura + humedad + radiación estimada (LDR + RTC) |
| `w1, w2, w3` | Pesos de ponderación de cada componente |

⚠️ **[PENDIENTE: valores numéricos de w1, w2, w3]** — no están definidos en el planteamiento actual. Esto normalmente se calibra empíricamente durante las pruebas (ver [Configuración Experimental](03-Configuracion-Experimental)), no se define a priori. **No inventar estos valores antes de tener datos de calibración reales.**

### Condición de disparo de alerta

> La alerta se dispara si `riesgo > umbral` **sostenido** en una ventana de tiempo — no por un pico instantáneo.

Esto es clave: protege contra falsos positivos causados por ruido de sensor (ej. una lectura ultrasónica errática por una onda en la superficie del agua).

---

## 3. Notificación in situ (sin redes)

Toda la decisión y ejecución de la alerta ocurre **localmente en el ESP32**, sin depender de ninguna red de comunicación:

| Canal | Componente | Función |
|---|---|---|
| Visual (datos) | OLED/LCD I2C | Muestra nivel, temperatura, humedad, y estado (verde/amarillo/rojo) |
| Visual (estado) | LED RGB | Semáforo de estado — codificación rápida visible a distancia |
| Sonora/física | Buzzer o sirena vía relé | Alerta audible cuando el riesgo sostenido supera el umbral |

Ver tabla completa de pines y notas de aislamiento eléctrico en [Esquemático ESP32](02d-Esquematico-ESP32).

---

## 4. Elementos de creatividad y diferenciación

Estos son los dos elementos que van **más allá del mínimo del enunciado** — es donde la rúbrica premia creatividad dentro del 60% de diseño de ingeniería:

### 4.1 Detección de tasa anómala de descenso

Distingue dos causas de escasez que un sistema más simple confundiría:

- **Escasez por clima** (evaporación): descenso de nivel consistente con las condiciones meteorológicas medidas (alta temperatura, baja humedad, alta radiación).
- **Escasez por fuga o mal uso**: descenso rápido del nivel **sin** que las condiciones climáticas lo justifiquen.

> Esta distinción es posible precisamente porque la lógica de fusión combina `tasa_descenso_nivel` con `índice_evaporación_potencial` en la misma fórmula, en vez de evaluarlos por separado.

### 4.2 Autonomía energética mixta

- **Panel solar + LiPo** como fuente de energía — relevante para puntos rurales sin electricidad confiable, coherente con el contexto de Sabana Centro.
- **Deep-sleep entre mediciones** (ciclo ~10–15 min) — el ESP32 no mide ni transmite continuamente, sino que despierta periódicamente, mide, calcula, decide, y vuelve a dormir.

> Ver ciclo de estados completo (`dormir → medir → calcular_riesgo → decidir_alerta → notificar → dormir`) en [Diagramas UML](02e-Diagramas-UML).

---

## 5. Riesgos y trade-offs de diseño identificados

| Riesgo / trade-off | Descripción |
|---|---|
| Precisión (LDR) vs. costo (piranómetro real) | Ver detalle completo en [Selección de Sensores](02b-Seleccion-de-Sensores) |
| Ventana de tiempo de la alerta | Muy larga → detección tardía de fugas; muy corta → falsos positivos por ruido |
| Autonomía energética vs. frecuencia de muestreo | Medir con más frecuencia mejora la detección de tasa de descenso, pero consume más batería |
| HC-SR04 sensible a humedad/suciedad en intemperie | Requiere protección física adicional — ver notas de instalación en [Esquemático ESP32](02d-Esquematico-ESP32) |

> Estos riesgos ya identificados son el punto de partida directo para la sección de [Conclusiones, Retos y Trabajo Futuro](06-Conclusiones-Retos-Trabajo-Futuro) — conviene, una vez corridas las pruebas, volver aquí y anotar cuáles de estos riesgos se materializaron realmente y cuáles no.

---

## 6. Diagrama de bloques

Flujo completo del sistema:

**Sensado** (HC-SR04, DHT22, BME280, LDR, YF-S201 opcional) → **Adquisición/ADC** (lectura periódica + buffer circular de ventana móvil) → **Lógica de fusión** (cálculo de nivel normalizado, tasa de descenso, índice de evaporación → score de riesgo ponderado) → **Decisión de alerta** (¿riesgo > umbral sostenido?) → **Actuación in situ** (OLED + LED semáforo + buzzer/relé)

Bloque transversal de **gestión de energía** (panel solar + LiPo + deep-sleep) controla el ciclo de todo el sistema.

📎 Diagrama visual completo: `diagrama_bloques.html` — ver [Anexos: Esquemáticos Completos](08b-Esquematicos-Completos)

---

## Navegación

- ⬅️ [Selección de Sensores](02b-Seleccion-de-Sensores)
- ➡️ [Esquemático ESP32](02d-Esquematico-ESP32)
- 🏠 [Home](Home)