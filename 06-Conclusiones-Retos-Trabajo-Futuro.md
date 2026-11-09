# Conclusiones, Retos y Trabajo Futuro

> Sección 6 de la documentación. Ver también: [Resultados y Análisis](04-Resultados-y-Analisis), [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas).

---

## 1. Conclusiones

Cada conclusión indica las pruebas del [protocolo](05-Autoevaluacion-Protocolo-de-Pruebas) que la respaldan.

1. **Mantener la decisión de alertar en el ESP32 hace que la alarma no dependa de la red.** El Challenge 3 agrega gateway, nube e IA, pero ninguno de ellos interviene en la decisión de alertar: la fusión y la actuación se ejecutan en el nodo antes de enviar cualquier dato. Si se caen la WLAN, el gateway o internet, la comunidad sigue recibiendo la alerta en el sitio. *Pruebas: R-01, IA-03.*

2. **La fusión de señales evita las falsas alarmas más comunes.** Con pesos de 0.5 para el nivel, 0.3 para la tasa de descenso y 0.2 para la evaporación, el clima por sí solo no puede superar un riesgo de 0.50, así que un día caluroso con el tanque lleno no genera alarma. La persistencia de tres muestras y la histéresis de 0.05 evitan que una lectura aislada del ultrasónico prenda o apague la alarma. Las 25 pruebas unitarias del Challenge 2 confirman los cálculos. *Pruebas con el prototipo: C-03a a C-03e, C-05.*

3. **Separar la medición, la fusión, el servidor web y la publicación MQTT en tareas distintas protege el periodo de muestreo.** La ISR del timer solo notifica; la tarea de medición tiene la prioridad más alta, y `TareaMQTT`, la más baja. Así, un broker lento o caído no retrasa las mediciones ni la alarma. *Pruebas: C-01, C-02.*

4. **Guardar primero en SQLite y después enviar a la nube evita perder datos.** El gateway escribe cada lectura antes de reenviarla, y si no hay internet la deja en cola y la envía después con su hora original. Esto también resuelve una limitación del Challenge 2: el histórico del ESP32 duraba 30 minutos y se perdía al reiniciar. *Pruebas: M-02, M-04.*

5. **Procesar en el gateway antes de enviar reduce el tráfico sin retrasar las alertas.** Promediar por minuto disminuye unas 12 veces el número de datos enviados a Ubidots, mientras que los cambios de estado de la alarma se envían de inmediato. *Pruebas: M-03, N-02.*

6. **Elegir el QoS según la importancia del mensaje equilibra confiabilidad y tráfico.** Las lecturas, frecuentes y reemplazables, van con QoS 0; las órdenes de silenciar, con QoS 1. Las alertas se publican con QoS 0 porque la librería del ESP32 no publica con QoS 1, así que se protegen de otra forma: esperan en una cola hasta que el broker responde y quedan retenidas. Como silenciar una alarma que ya está silenciada no tiene efecto, un mensaje duplicado no causa problemas. *Pruebas: M-01, N-04.*

7. **El acceso restringido debe protegerse en cada punto de entrada, no solo en el tablero.** El sistema tiene cuatro puntos de acceso: tablero local, broker, enlace a la nube y tablero global. Cada uno tiene su propia protección. La principal limitación es que el tráfico dentro de la WLAN (HTTP y MQTT local) no va cifrado; el que sale a internet sí. *Pruebas: S-01 a S-06, M-05, N-05.*

8. **La IA es útil como apoyo a la decisión, no como mecanismo de control.** El pronóstico de horas hasta el nivel crítico se calcula con datos medidos, y Gemini lo convierte en una recomendación que la autoridad puede leer sin interpretar gráficas. Que la IA no controle la alarma y que su falla no afecte al resto del sistema reduce el riesgo de que una respuesta equivocada o una API caída pongan en peligro a la comunidad. *Pruebas: IA-01 a IA-03.*

9. **El índice de evaporación es útil como indicador relativo, no como medida absoluta.** Resume la influencia de temperatura, humedad y radiación, pero no está en mm/día y el LDR solo da una radiación relativa. Para usarlo en campo hay que calibrarlo contra una estación de referencia. Esa calibración también mejoraría el pronóstico de la IA, que depende de la tasa de descenso.

---

## 2. Retos presentados durante el desarrollo

### 2.1 Challenge 3

| Reto | Qué pasó | Cómo se resolvió |
|---|---|---|
| Cambio de restricciones entre challenges | El Challenge 2 prohibía Raspberry Pi, MQTT y nube; el Challenge 3 los exige | Se conservó el nodo del Challenge 2 y se agregaron el gateway, la nube y la IA como capas que reciben el estado, sin cambiar la decisión de alertar |
| Transmisión en un hilo independiente | El enunciado pide que también la transmisión se ejecute en una ISR o un hilo | Publicación MQTT en `TareaMQTT`, una tarea FreeRTOS con prioridad menor que la medición |
| Silenciar desde la nube | La orden debe llegar desde Ubidots hasta el buzzer, pasando por dos brokers | Interruptor de Ubidots → gateway → tema `cmd/alarma` con QoS 1; el gateway registra el origen de cada orden |
| Volumen de datos hacia la nube | Una lectura cada 5 s por variable supera lo razonable para el plan de la plataforma | El gateway promedia por minuto y solo envía de inmediato los cambios de estado |
| Pertinencia de la IA | El enunciado exige justificar la IA; un modelo generativo puede equivocarse o no responder | La IA se limita a pronosticar y recomendar con datos medidos; no controla la alarma y tiene un comportamiento definido si la API falla |
| Seguridad con más puntos de acceso | Pasar de un tablero local a broker, nube y tablero global multiplica los puntos de entrada | Una protección por punto de acceso ([02e, sección 9](02e-Tablero-Web-y-Seguridad#9-seguridad)) y credenciales fuera del repositorio |
| Observaciones del Challenge 2 | Faltaban el esquemático, las actas y la tabla de roles; quedaron etiquetas pendientes; en la sustentación faltó dominio técnico | Se planearon como tareas en el [Acta 01](08c-Actas-de-Reunion#acta-01--inicio-del-challenge-3); se reforzaron las explicaciones de FreeRTOS, mDNS, la presión y las buenas prácticas en la wiki |
| Tiempo y tamaño del equipo | Seis días entre el enunciado y la entrega, con un equipo de dos personas | División clara de responsabilidades (gateway y wiki) y reuso de todo lo que ya funcionaba del Challenge 2 |

### 2.2 Retos heredados del Challenge 2 que siguen vigentes

| Reto | Qué pasó | Cómo se resolvió |
|---|---|---|
| Medir desde una ISR | El DHT22 y el bus I²C no se pueden usar dentro de una interrupción | La ISR solo notifica a una tarea FreeRTOS, que hace la lectura |
| Bus I²C compartido entre núcleos | El BMP280 se lee en el núcleo 0 y el LCD se escribe en el núcleo 1 | Mutex `mtxI2C` alrededor de cada acceso al bus |
| Wi-Fi activo y ADC | El ADC2 del ESP32 no funciona con Wi-Fi encendido | El LDR se mantuvo en el GPIO 34 (ADC1) |
| Energía | El servidor web y el cliente MQTT necesitan el Wi-Fi siempre encendido, así que no se puede usar deep-sleep | Alimentación de 5 V en el prototipo; energía solar como trabajo futuro |

### 2.3 Riesgos de diseño: ¿se materializaron?

| Riesgo identificado en el diseño | Cómo se comprueba |
|---|---|
| Lecturas erráticas del HC-SR04 por olas o condensación | P-01 y C-05 |
| LDR poco representativo de la radiación real, o divisor invertido | P-04 |
| Líneas I²C a 5 V por las pull-ups del módulo del LCD | Medición de SDA/SCL con multímetro (checklist de [02d](02d-Esquematico-ESP32)) |
| Fuga detectada tarde (la alerta llega solo con nivel < 38 %) | Ya se observó en los cálculos: la prueba unitaria de C-03d (nivel 60 %, descenso máximo) da riesgo 0.54, PRECAUCION y no ALERTA. Falta verlo con el prototipo |
| Ruido del ultrasónico que haga variar mucho el pronóstico de la IA | IA-01 |
| Respuesta lenta o caída de la API de IA | IA-03 |
| Pérdida de datos durante una caída de internet | M-04 |

---

## 3. Trabajo futuro

| Mejora | Motivo |
|---|---|
| Publicar las alertas del ESP32 con QoS 1, cambiando PubSubClient por una librería que lo soporte (por ejemplo espMqttClient) | PubSubClient solo publica con QoS 0; hoy las alertas se protegen con una cola y mensaje retenido, pero un mensaje se puede perder si la conexión se cae justo al enviarlo |
| Cifrado dentro de la WLAN (HTTPS en el tablero local y MQTT sobre TLS entre nodo y gateway) | Hoy solo va cifrado el enlace que sale a internet. HTTPS permitiría además notificaciones del sistema operativo en el tablero local |
| Pronóstico entrenado con datos de una temporada seca completa | Hoy el pronóstico extrapola la tendencia reciente; con meses de datos en SQLite se podría modelar el consumo por hora y día de la semana |
| Validar las recomendaciones de la IA con operadores y funcionarios | Comprobar que las recomendaciones son útiles y comprensibles para quien decide los racionamientos |
| Ajuste de los pesos con datos reales | Detectar fugas antes (hoy la alerta llega con nivel < 38 %) |
| Sensor de radiación calibrado y calibración del índice de evaporación con una estación del IDEAM o la CAR | Pasar de un índice relativo a una estimación en mm/día y mejorar el pronóstico |
| Medición de caudal (YF-S201) | El enunciado admite nivel y/o caudal; el caudal ayudaría a confirmar fugas |
| Varios nodos funcionando a la vez con un solo gateway | El diseño ya separa los nodos por identificador en los temas MQTT, pero el prototipo se probó con uno solo |
| Alimentación solar con batería para el nodo y respaldo de energía para el gateway | Autonomía en veredas sin red eléctrica confiable; exige replantear el Wi-Fi siempre encendido |
| Carcasa IP67 y protección del ultrasónico contra la condensación | Instalación en campo |
| Varios usuarios con roles (consulta / operador) en ambos tableros | Trazabilidad de quién silencia la alarma y control de quién puede hacerlo |
| Notificaciones por SMS | Llegar a operadores sin smartphone o sin datos móviles |

---

## Navegación

- ⬅️ [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)
- ➡️ [Referencias](07-Referencias)
- 🏠 [Home](Home)
