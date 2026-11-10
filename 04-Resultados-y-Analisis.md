# Resultados y Análisis

> Sección 4 de la documentación. Ver también: [Configuración Experimental](03-Configuracion-Experimental), [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas).

> **Estado de la validación (28/09/2026).** El prototipo está armado y funcionando, pero el protocolo de pruebas con el hardware ([página 05](05-Autoevaluacion-Protocolo-de-Pruebas)) **no se ejecutó formalmente** antes de la entrega por falta de tiempo. Esta página reporta solo lo que sí se verificó: la lógica de fusión y la máquina de alarma, con pruebas unitarias en el computador. No se presentan mediciones del prototipo porque no se registraron.
>
> **Challenge 3 (09/11/2026).** Tampoco hay resultados medidos del gateway, la nube ni el módulo de IA. En la reunión de verificación del 09/11 ([Acta 03](08c-Actas-de-Reunion#acta-03--verificación-final-antes-de-la-entrega)) el gateway funcionó en la Raspberry Pi con el prototipo, pero las pruebas M, N e IA del [protocolo](05-Autoevaluacion-Protocolo-de-Pruebas#8-pruebas-de-mqtt-y-del-gateway) no se registraron con mediciones antes de la entrega. Lo que sí se reporta es la lógica del gateway probada en el computador (sección 1.2). Las 25 pruebas unitarias de esta página siguen siendo válidas, porque la lógica de fusión del ESP32 no cambió en el Challenge 3.

---

## 1. Resultados disponibles

### 1.1 Pruebas unitarias de la lógica: 25 de 25

`firmware/pruebas/test_fusion.cpp` compila `fusion.cpp`, el mismo archivo que corre en el ESP32, y lo prueba en el computador con valores conocidos:

```
c++ -std=c++17 -I stub -I ../monitor_hidrico test_fusion.cpp ../monitor_hidrico/fusion.cpp -o test_fusion && ./test_fusion
```

| Grupo | Qué se verifica | Pruebas | Resultado |
|---|---|---|---|
| Escenarios de riesgo C-03a a C-03e | El riesgo calculado coincide con el esperado del protocolo (0.16, 0.44, 0.675, 0.54 y 0.225), con tolerancia de ±0.006 | 5 | ✅ 5 de 5 |
| Índice de evaporación | Ejemplo de la página 02c (T = 30 °C, HR = 30 %, LDR = 3500 → 0.785) y caso sin dato del DHT22 | 2 | ✅ 2 de 2 |
| Causa probable | Casos de fuga, evaporación y ninguna | 3 | ✅ 3 de 3 |
| Ventana móvil | Se llena con 6 muestras; un descenso de 2 cm por muestra da una tasa de 2.0 cm/muestra | 2 | ✅ 2 de 2 |
| Máquina de alarma | No alerta sin la ventana llena; una muestra alta solo da PRECAUCION; hacen falta 3 muestras seguidas para ALERTA; histéresis (0.62 sigue en ALERTA); silenciar, rearmar y rearme automático; silenciar fuera de ALERTA se rechaza; ALERTA → NORMAL directo | 13 | ✅ 13 de 13 |
| **Total** | | **25** | **✅ 25 de 25** |

### 1.2 Pruebas de la lógica del gateway: 24 de 24

`gateway/test_gateway.py` importa `gateway.py`, el mismo programa que corre en la Raspberry Pi, y prueba en el computador la lógica que no necesita red ni hardware. No reemplaza las pruebas M, N e IA con el prototipo (sección 3).

```
cd gateway && python3 test_gateway.py
```

| Grupo | Qué se verifica | Pruebas | Resultado |
|---|---|---|---|
| Pronóstico (parte de IA-01) | Los 5 casos de [02c, sección 4.2](02c-Arquitectura-y-Logica-de-Fusion#42-pronóstico-de-horas-hasta-el-nivel-crítico) en orden: nivel crítico → 0 h; menos de 5 datos; nivel quieto con ruido de ±0.3 % → "Nivel estable"; datos dispersos (R² bajo); descenso de 2 %/min desde 60 % → 0.1 h, igual al cálculo manual; regresión con una recta conocida | 6 | ✅ 6 de 6 |
| Recomendación (parte de IA-02 e IA-03) | Rangos de la plantilla (−1 → baja; 0 a 6 h → alta; 6 a 24 h → media); texto de fuga; validación de la respuesta de Gemini (JSON, prioridad válida, texto no vacío); si Gemini no responde o responde mal, se usa la plantilla; el mensaje para Gemini no inventa datos que faltan | 6 | ✅ 6 de 6 |
| SQLite (parte de M-02 y M-03) | Promedio por minuto; las lecturas sin eco del ultrasónico no entran al pronóstico; cola `pendientes` en orden; eventos y predicciones | 4 | ✅ 4 de 4 |
| Mensajes para Ubidots | Valor de `estado_alarma`; promedios con la marca de tiempo original; recomendación en el contexto de `horas_restantes` | 3 | ✅ 3 de 3 |
| Avisos de Telegram (parte de N-03) | Texto de cada estado; envío correcto; errores 401 y sin red; sin configurar no envía; los avisos salen en orden | 5 | ✅ 5 de 5 |
| **Total** | | **24** | **✅ 24 de 24** |

Ejecutadas el 10/11/2026 con Python 3 en el computador del equipo. Además, una simulación del programa completo con un broker MQTT de prueba verificó el recorrido: lectura → SQLite; alerta → Ubidots de inmediato y aviso de Telegram; orden de silenciar desde Ubidots → `sabana/tanque01/cmd/alarma`; sin conexión → `pendientes` y reenvío al volver.

### 1.3 Firmware en el prototipo

El firmware compila con el core esp32 3.x y está cargado en el ESP32 del prototipo, que funciona. No se registraron mediciones de ese funcionamiento (periodo real, lecturas, tiempos de respuesta), así que no se reportan aquí.

---

## 2. Qué muestran las pruebas unitarias

- **La fórmula y los umbrales están implementados como se diseñaron.** Los cinco escenarios de la página 05 dan el riesgo calculado a mano.
- **El clima por sí solo no dispara la alerta.** Con el tanque casi lleno y evaporación máxima (C-03e) el riesgo es 0.225, lejos del umbral de 0.65.
- **Una fuga con el tanque sobre el 38 % solo llega a PRECAUCION.** C-03d (nivel 60 %, descenso máximo, clima normal) da 0.54. Esto confirma, en los cálculos, la limitación señalada en la [página 02c](02c-Arquitectura-y-Logica-de-Fusion#35-justificación-de-los-pesos): con los pesos actuales una fuga se detecta tarde.
- **Una muestra aislada no dispara la alarma, y la alarma no se prende y apaga cerca del umbral.** Lo confirman las pruebas de persistencia e histéresis.

**Límite de estas pruebas:** verifican los cálculos con valores dados. No dicen nada sobre la exactitud de los sensores, el periodo real de medición, la latencia del tablero, la seguridad en una red real ni el comportamiento con agua real.

---

## 3. Pruebas con el prototipo: no ejecutadas

El procedimiento y el criterio de aceptación de cada prueba están en la [página 05](05-Autoevaluacion-Protocolo-de-Pruebas).

| Grupo | Pruebas | Qué queda por saber |
|---|---|---|
| Percepción | P-01 a P-05 | Error real del nivel frente a una regla; exactitud de temperatura, humedad y presión; si el LDR responde en el sentido que espera el firmware (P-04) |
| Computación | C-01 a C-05 | Si el periodo de 5 s se mantiene con el tablero en uso; si la fusión se comporta igual con agua y sensores reales |
| Actuación | A-01 a A-03 | Registro formal del semáforo, el buzzer y el LCD en cada estado |
| Tablero | T-01 a T-08 | Tiempo de carga, latencia, histórico sin huecos, notificación, silenciar y varios clientes |
| Seguridad | S-01 a S-06 | Respuestas 401 y 403 en la red real |
| Robustez | R-01 a R-05 | Funcionamiento sin Wi-Fi, reconexión, falla de sensor, reinicio y operación continua |

Cuando se ejecuten, el firmware ya imprime una línea CSV por medición, y `firmware/pruebas/analizar_csv.py` genera las tablas y gráficas para esta página:

```
python3 analizar_csv.py P-01_nivel20.csv --ref-nivel 20
```

---

## 4. Discusión

Lo que se puede afirmar hoy es que la lógica de decisión hace lo que se diseñó: combina nivel, tasa de descenso y evaporación, no alerta por el clima solo, exige persistencia y aplica histéresis. Como `fusion.cpp` no accede al hardware, lo que se probó en el computador es el mismo código que corre en el ESP32.

Lo que no se puede afirmar todavía es que el sistema completo cumpla los criterios de la página 05. Las mayores incertidumbres son la exactitud del HC-SR04 con olas o condensación, la orientación del divisor del LDR (si con más luz la lectura baja, el índice de evaporación sale invertido; lo revela la prueba P-04), si la separación de la medición en su propia tarea mantiene el periodo con el tablero en uso (C-01 y C-02) y el comportamiento de la seguridad en la red real.

Terán et al. [5] validan su sistema IoT con mediciones experimentales sobre el prototipo. Este proyecto tiene la misma arquitectura modular y un protocolo con criterios de aceptación definidos de antemano, pero hasta ahora su validación cubre solo la lógica. Ejecutar el protocolo es el primer paso del [trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro#3-trabajo-futuro).

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Configuración Experimental](03-Configuracion-Experimental)
- ➡️ [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)
- 🏠 [Home](Home)
