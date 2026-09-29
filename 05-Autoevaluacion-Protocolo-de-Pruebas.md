# Autoevaluación del Protocolo de Pruebas

> Sección 5 de la documentación. Ver también: [Configuración Experimental](03-Configuracion-Experimental), [Resultados y Análisis](04-Resultados-y-Analisis), [Diagramas UML](02f-Diagramas-UML).

---

## 1. Objetivo y método

El protocolo verifica que el prototipo cumple **cada requisito mínimo del enunciado** y **cada restricción de diseño**. Cada prueba tiene un identificador, un procedimiento repetible y un criterio de aceptación medible definido **antes** de ejecutarla.

- **Condiciones generales:** montaje descrito en [Configuración Experimental](03-Configuracion-Experimental); periodo de medición de 5 s; WLAN simulada con [PENDIENTE: router/hotspot]; clientes: [PENDIENTE: modelo de PC y celular].
- **Registro:** cada prueba se ejecuta al menos 3 veces. Se anotan fecha, quién la ejecutó y la evidencia (foto, captura, video con minuto exacto o archivo de datos en [Anexos](08a-Anexos)).
- **Datos:** el firmware imprime por el Monitor Serie una línea CSV por medición (`t_ms,nivel_cm,temp_c,hum_pct,presion_hpa,ldr,evaporacion,tasa_cm,riesgo,estado,causa`). `/api/diag` entrega el periodo real de medición, la memoria libre y la señal Wi-Fi.
- **Pruebas previas de la lógica:** los escenarios C-03a a C-03e, el ejemplo de evaporación de la página 02c y todas las transiciones de la máquina de alarma se verificaron con 26 pruebas unitarias ejecutadas en computador sobre `fusion.cpp`, antes de cargar el firmware. Todas pasaron. Esto valida los cálculos, **no** reemplaza las pruebas con el prototipo.
- **Estado:** ✅ pasa · ⚠️ pasa con observaciones · ❌ falla · ⏳ pendiente.

| Grupo | Prefijo | Requisito que cubre |
|---|---|---|
| Percepción | P | Nivel de agua, evaporación potencial, variables meteorológicas |
| Computación | C | Medición en ISR/hilo, lógica de fusión, umbrales |
| Actuación local | A | Alarma física y visualización en tiempo real in situ |
| Tablero | T | Tablero web embebido: valor actual, histórico, notificaciones, desactivar alarma |
| Seguridad | S | Acceso restringido a dispositivos autorizados de la WLAN |
| Robustez | R | Funcionamiento ante fallas de red, energía y sensores |
| Restricciones | X | ESP32 (no Raspberry Pi), no MQTT |

---

## 2. Pruebas de percepción

| ID | Prueba | Procedimiento | Criterio de aceptación | Resultado | Estado |
|---|---|---|---|---|---|
| P-01 | Exactitud del nivel (HC-SR04) | Fijar el agua en 5 niveles conocidos (medidos con regla). Tomar 30 lecturas por nivel | Error medio ≤ 1 cm y σ ≤ 0.5 cm en cada nivel | | ⏳ |
| P-02 | Temperatura y humedad (DHT22) | Comparar 30 lecturas contra un termohigrómetro de referencia [PENDIENTE: cuál] | Diferencia ≤ 1 °C y ≤ 5 %HR | | ⏳ |
| P-03 | Presión (BMP280) | Comparar contra la estación IDEAM más cercana o una app de referencia, ajustando por altitud | Diferencia ≤ 2 hPa | | ⏳ |
| P-04 | Respuesta del LDR | Leer en oscuridad, luz interior y luz de lámpara o sol directo | Lectura monótona: oscuridad < interior < lámpara/sol | | ⏳ |
| P-05 | Índice de evaporación | Con T, HR y LDR conocidos, calcular a mano `e = (fT + fH + fR)/3` y comparar con el valor del LCD y del tablero | Diferencia ≤ 0.01; el valor **aparece en el LCD y en el tablero** | | ⏳ |

> P-05 responde a la observación de la primera entrega: "No se muestra explícitamente la evaporación potencial en el LCD".

---

## 3. Pruebas de computación

### 3.1 Medición concurrente (restricción 1)

| ID | Prueba | Procedimiento | Criterio de aceptación | Resultado | Estado |
|---|---|---|---|---|---|
| C-01 | Periodo de la ISR | Reiniciar el ESP32, esperar 10 min y consultar `/api/diag` (`periodo_min_us`, `periodo_max_us`) | Periodo entre 4 950 000 y 5 050 000 µs (*jitter* ≤ 50 ms) | | ⏳ |
| C-02 | Medición bajo carga web | Repetir C-01 con 3 navegadores con el tablero abierto, recargándolo varias veces | Mismo criterio de C-01; `perdidas = 0` en `/api/diag` | | ⏳ |

### 3.2 Lógica de fusión

Con los pesos actuales (`W1 = 0.5`, `W2 = 0.3`, `W3 = 0.2`) y la fórmula `riesgo = 0.5·(1 − n) + 0.3·t + 0.2·e`, los valores esperados de cada escenario se calculan antes de la prueba:

| ID | Escenario | n (nivel) | t (tasa norm.) | e (evap.) | Riesgo esperado | Estado esperado | Riesgo medido | Estado |
|---|---|---|---|---|---|---|---|---|
| C-03a | Condición normal | 0.80 | 0.00 | 0.30 | 0.16 | NORMAL | | ⏳ |
| C-03b | Nivel bajo, clima frío y húmedo | 0.20 | 0.00 | 0.20 | 0.44 | PRECAUCION | | ⏳ |
| C-03c | Sequía: nivel bajo + calor seco + descenso | 0.15 | 0.30 | 0.80 | 0.68 | ALERTA | | ⏳ |
| C-03d | Fuga: descenso rápido, nivel medio, clima normal | 0.60 | 1.00 | 0.20 | 0.54 | PRECAUCION | | ⏳ |
| C-03e | Calor extremo con tanque lleno | 0.95 | 0.00 | 1.00 | 0.23 | NORMAL | | ⏳ |

| ID | Prueba | Procedimiento | Criterio de aceptación | Resultado | Estado |
|---|---|---|---|---|---|
| C-04 | Umbrales | Llevar el riesgo lentamente de 0.3 a 0.7 | Cambio a PRECAUCION apenas el riesgo pasa de 0.40, y a ALERTA después de 3 muestras seguidas por encima de 0.65 con la ventana llena | | ⏳ |
| C-05 | Persistencia e histéresis | Provocar una sola muestra > 0.65 (ola en el agua); luego mantener el riesgo oscilando entre 0.62 y 0.67 | Una muestra aislada no dispara la alerta; el buzzer no se prende y apaga en cada oscilación | | ⏳ |

**Análisis previo a la prueba (para discutir en Resultados):**

- Sin el término de nivel, el riesgo máximo posible es 0.3 + 0.2 = **0.50**, menor que el umbral. Es decir, **el clima por sí solo nunca dispara la alerta** (C-03e). Esto es intencional: un día caluroso con el tanque lleno no es una emergencia.
- Una fuga rápida (t = 1.0) con clima normal (e = 0.2) solo llega a ALERTA cuando el nivel baja de **38 %** (C-03d). Hay que decidir si eso es aceptable o si conviene subir `W2` para detectar fugas antes. Esta decisión debe quedar justificada en [Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion).

---

## 4. Pruebas de actuación local

| ID | Prueba | Procedimiento | Criterio de aceptación | Resultado | Estado |
|---|---|---|---|---|---|
| A-01 | Semáforo | Llevar el sistema por los escenarios C-03a, C-03b y C-03c | Verde, ámbar y rojo respectivamente | | ⏳ |
| A-02 | Alarma sonora | Escenario C-03c | Buzzer encendido mientras el estado sea ALERTA | | ⏳ |
| A-03 | Visualización en LCD | Observar el LCD durante 2 min | Muestra nivel, temperatura, humedad, presión, evaporación y riesgo; se actualiza en cada muestra | | ⏳ |

---

## 5. Pruebas del tablero web

| ID | Prueba | Procedimiento | Criterio de aceptación | Resultado | Estado |
|---|---|---|---|---|---|
| T-01 | Acceso desde PC y celular | Abrir el tablero desde ambos dispositivos conectados a la WLAN | Carga completa en ≤ 3 s en ambos; se ve bien en pantalla de celular | | ⏳ |
| T-02 | Valor actual | Comparar lo que muestra el tablero con el LCD en la misma muestra | Valores idénticos | | ⏳ |
| T-03 | Latencia de actualización | Medir el tiempo entre la medición (marca `t`) y la llegada del evento SSE (consola del navegador) en 30 muestras | Latencia media ≤ 1 s | | ⏳ |
| T-04 | Histórico | Dejar el sistema 30 min y abrir el tablero desde un dispositivo nuevo | La gráfica muestra los 30 min anteriores sin huecos | | ⏳ |
| T-05 | Notificación | Provocar ALERTA con el tablero abierto | Banner rojo y sonido en ≤ 2 s | | ⏳ |
| T-06 | Silenciar alarma física | Clic en *Silenciar* durante una ALERTA | Buzzer apagado en ≤ 1 s; LED sigue en rojo; LCD muestra "ALERTA SILENC."; queda en el registro de eventos | | ⏳ |
| T-07 | Rearme automático | Después de T-06, bajar el riesgo a < 0.60 y volver a subirlo a > 0.65 | El buzzer vuelve a sonar en la nueva alerta | | ⏳ |
| T-08 | Clientes simultáneos | 3 dispositivos con el tablero abierto durante 10 min | Los 3 reciben todas las actualizaciones; el ESP32 no se reinicia | | ⏳ |

---

## 6. Pruebas de seguridad de acceso

| ID | Prueba | Procedimiento | Criterio de aceptación | Resultado | Estado |
|---|---|---|---|---|---|
| S-01 | Sin credenciales | Abrir `/` y `/api/estado` cancelando el diálogo de login | HTTP 401; no se muestra ningún dato | | ⏳ |
| S-02 | Credenciales incorrectas | Intentar con usuario o contraseña errados | HTTP 401 | | ⏳ |
| S-03 | Orden sin autorización | `curl -X POST http://<ip>/api/alarma/silenciar` sin credenciales durante una ALERTA | HTTP 401; el buzzer sigue sonando | | ⏳ |
| S-04 | IP fuera de la lista permitida | Configurar la lista para excluir la IP del celular y abrir el tablero desde él | HTTP 403 | | ⏳ |
| S-05 | Dispositivo fuera de la WLAN | Intentar abrir la IP del ESP32 desde un celular con datos móviles | No hay conexión | | ⏳ |
| S-06 | SSE protegido | Abrir `/events` sin credenciales | HTTP 401; no se reciben eventos | | ⏳ |

---

## 7. Pruebas de robustez

| ID | Prueba | Procedimiento | Criterio de aceptación | Resultado | Estado |
|---|---|---|---|---|---|
| R-01 | Caída del Wi-Fi | Apagar el router durante una ALERTA | Alarma física, LEDs y LCD siguen funcionando | | ⏳ |
| R-02 | Reconexión | Encender de nuevo el router | El ESP32 se reconecta solo en ≤ 30 s y el tablero vuelve a recibir datos | | ⏳ |
| R-03 | Falla de sensor | Desconectar el DHT22 | El sistema no se bloquea; usa el último valor válido y el tablero avisa que el sensor falló | | ⏳ |
| R-04 | Reinicio por energía | Desconectar y reconectar la alimentación | El sistema arranca y mide en ≤ 15 s | | ⏳ |
| R-05 | Operación continua | Dejar el sistema encendido 2 h con el tablero abierto | Sin reinicios (`uptime_ms` creciente); `heap_libre` de `/api/diag` estable | | ⏳ |

---

## 8. Verificación de restricciones

| ID | Restricción | Evidencia | Estado |
|---|---|---|---|
| X-01 | Microcontrolador ESP32, no Raspberry Pi | Foto del montaje y lista de materiales | ⏳ |
| X-02 | Medición en ISR o hilo distinto al principal | Fragmento de código de `onTimerMedicion()` y `TareaMedicion`; resultado de C-01 | ⏳ |
| X-03 | Tablero alojado en el ESP32 | T-01 con el ESP32 como único servidor en la red | ⏳ |
| X-04 | No se usa MQTT | Búsqueda de `mqtt`/`PubSubClient` en el código: sin coincidencias | ⏳ |

---

## 9. Plantilla de estadísticas por sensor

Para la página de [Resultados y Análisis](04-Resultados-y-Analisis), con el sistema en reposo durante 5 min (60 muestras):

| Variable | Media | Máximo | Mínimo | σ | Referencia | Error |
|---|---|---|---|---|---|---|
| Nivel (cm) | | | | | | |
| Temperatura (°C) | | | | | | |
| Humedad (%HR) | | | | | | |
| Presión (hPa) | | | | | | |
| LDR (cuentas) | | | | | — | — |

---

## 10. Autoevaluación frente a los requisitos mínimos

Se completa después de ejecutar todas las pruebas.

| Requisito mínimo | Pruebas | Cumple | Observaciones |
|---|---|---|---|
| Nivel y/o caudal del agua | P-01 | ⏳ | |
| Evaporación potencial | P-05 | ⏳ | |
| Radiación, temperatura, humedad, presión | P-02, P-03, P-04 | ⏳ | |
| Medición en ISR/hilo | C-01, C-02 | ⏳ | |
| Umbrales definidos para todas las variables | C-04 | ⏳ | |
| Fusión de múltiples señales | C-03a–e, C-05 | ⏳ | |
| Alarma física in situ | A-01, A-02 | ⏳ | |
| Visualización en tiempo real in situ | A-03 | ⏳ | |
| Tablero: valor actual e histórico | T-01 a T-04 | ⏳ | |
| Tablero: notificaciones | T-05 | ⏳ | |
| Tablero: desactivar alarma física | T-06, T-07 | ⏳ | |
| Acceso restringido a dispositivos autorizados | S-01 a S-06 | ⏳ | |

**Resumen:** [PENDIENTE: X de Y pruebas pasaron. Para cada prueba ❌ o ⚠️: causa identificada, qué se intentó y qué queda como trabajo futuro en [Conclusiones](06-Conclusiones-Retos-Trabajo-Futuro).]

---

## Navegación

- ⬅️ [Resultados y Análisis](04-Resultados-y-Analisis)
- ➡️ [Conclusiones, Retos y Trabajo Futuro](06-Conclusiones-Retos-Trabajo-Futuro)
- 🏠 [Home](Home)
