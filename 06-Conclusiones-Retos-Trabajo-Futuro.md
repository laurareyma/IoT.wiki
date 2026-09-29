# Conclusiones, Retos y Trabajo Futuro

> Sección 6 de la documentación. Ver también: [Resultados y Análisis](04-Resultados-y-Analisis), [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas).

---

## 1. Conclusiones

1. **La fusión de señales evita las falsas alarmas más comunes.** Con pesos de 0.5 para el nivel, 0.3 para la tasa de descenso y 0.2 para la evaporación, el clima por sí solo no puede superar un riesgo de 0.50. Un día caluroso con el tanque lleno no genera alarma, mientras que un nivel bajo acompañado de descenso o de alta evaporación sí la genera. La persistencia de tres muestras y la histéresis de 0.05 evitan que una lectura aislada del ultrasónico prenda o apague la alarma. Las pruebas unitarias lo confirman para los cálculos (escenarios C-03a a C-03e, persistencia e histéresis); falta confirmarlo con el prototipo (C-03 y C-05), porque el protocolo no se ejecutó.

2. **Separar la medición del servidor web en tareas y núcleos distintos protege el periodo de muestreo.** La ISR del timer solo notifica y la tarea de medición en el núcleo 0 hace la lectura lenta, así que atender el tablero, que corre en su propia tarea, no debería retrasar las mediciones. No se midió: queda por confirmar con C-01 y C-02.

3. **La alerta local sigue siendo el canal principal y el tablero es un complemento.** Como la decisión y la actuación se ejecutan en el ESP32, una caída del Wi-Fi no deja a la comunidad sin aviso. Es una consecuencia del diseño; falta confirmarla con R-01 y R-02.

4. **Se puede cumplir el acceso restringido sin infraestructura adicional.** El filtro de subred y la autenticación Digest corren en el mismo ESP32. La limitación principal es la falta de cifrado (HTTPS). Falta confirmarlo en la red real con S-01 a S-06.

5. **El índice de evaporación es útil como indicador relativo, no como medida absoluta.** Resume la influencia de temperatura, humedad y radiación, pero no está en mm/día y el LDR solo da una radiación relativa. Para usarlo en campo hay que calibrarlo contra una estación de referencia.

6. **La causa probable del descenso se calcula como se diseñó.** Las pruebas unitarias distinguen fuga, evaporación y ningún caso; falta comprobar con el prototipo (C-03c y C-03d) que el ruido del ultrasónico no la haga cambiar de una muestra a otra.

7. **La validación con el hardware quedó incompleta.** El prototipo está armado y funcionando, pero no se ejecutó el protocolo de pruebas, así que las conclusiones 2, 3 y 4 son resultados esperados del diseño, no resultados medidos. El protocolo quedó listo, con criterios de aceptación definidos de antemano, para ejecutarlo.

---

## 2. Retos presentados durante el desarrollo

| Reto | Qué pasó | Cómo se resolvió |
|---|---|---|
| Cambio de restricciones entre challenges | El Challenge 1 prohibía cualquier red; el Challenge 2 exige un tablero web en la WLAN | La alerta local se mantuvo autónoma y el servidor web se agregó como una capa que solo lee el estado |
| Observaciones de la primera entrega | Faltaban umbrales, pesos, justificación de la evaporación, diagrama de bloques, UML y esquemático | Se definieron y justificaron todos los parámetros ([02c](02c-Arquitectura-y-Logica-de-Fusion)), se agregaron diagramas ([02f](02f-Diagramas-UML)) y un protocolo de pruebas ([05](05-Autoevaluacion-Protocolo-de-Pruebas)) |
| Medir desde una ISR | El DHT22 y el bus I²C no se pueden usar dentro de una interrupción | La ISR solo notifica a una tarea FreeRTOS, que hace la lectura |
| Bus I²C compartido entre núcleos | El BMP280 se lee en el núcleo 0 y el LCD se escribe en el núcleo 1 | Mutex `mtxI2C` alrededor de cada acceso al bus |
| Wi-Fi activo y ADC | El ADC2 del ESP32 no funciona con Wi-Fi encendido | El LDR se mantuvo en el GPIO 34 (ADC1) |
| Energía | El deep-sleep propuesto en el Challenge 1 es incompatible con un servidor siempre disponible, y el panel solar no se alcanzó a implementar | Alimentación de 5 V en el prototipo; energía solar como trabajo futuro |
| Tablero sin internet | La WLAN de la alcaldía puede no tener salida a internet para cargar librerías de un CDN | Página y gráfica SVG guardadas en la flash del ESP32; hora calculada en el navegador |
| Tiempo para validar | No hubo tiempo de ejecutar el protocolo de pruebas con el prototipo antes de la entrega | Se validó la lógica con pruebas unitarias y se dejó el protocolo completo, con procedimiento y criterio por prueba, como primer paso del trabajo futuro |

### Riesgos de diseño: ¿se materializaron?

| Riesgo identificado en el diseño | ¿Ocurrió en las pruebas? | Observación |
|---|---|---|
| Lecturas erráticas del HC-SR04 por olas o condensación | No se evaluó | Se comprueba con P-01 y C-05 |
| LDR poco representativo de la radiación real | No se evaluó | Se comprueba con P-04, que también revela si el divisor está invertido |
| Líneas I²C a 5 V por las pull-ups del módulo del LCD | No se evaluó | Se comprueba midiendo SDA/SCL con multímetro (checklist de 02d) |
| Fuga detectada tarde (la alerta llega solo con nivel < 38 %) | Sí, en los cálculos | La prueba unitaria de C-03d (nivel 60 %, descenso máximo) da riesgo 0.54: PRECAUCION, no ALERTA. Falta verlo con el prototipo |

---

## 3. Trabajo futuro

| Mejora | Motivo |
|---|---|
| **Ejecutar el protocolo de pruebas completo** ([página 05](05-Autoevaluacion-Protocolo-de-Pruebas)) | Validar con mediciones lo que hoy solo está verificado en la lógica; empezar por las pruebas prioritarias del resumen de la página 05 |
| Alimentación solar con batería LiPo y bajo consumo | Autonomía en veredas sin red eléctrica confiable; exige replantear el servidor siempre encendido (por ejemplo, Wi-Fi solo en horarios o bajo demanda) |
| HTTPS en el servidor embebido | Cifrar datos y credenciales dentro de la WLAN; permitiría notificaciones del sistema operativo en el navegador |
| Sensor de radiación calibrado y calibración del índice de evaporación con una estación del IDEAM o la CAR | Pasar de un índice relativo a una estimación en mm/día |
| Ajuste de los pesos con datos reales | Detectar fugas antes (hoy la alerta llega con nivel < 38 %) |
| Medición de caudal (YF-S201) | El enunciado admite nivel y/o caudal; el caudal ayudaría a confirmar fugas |
| Histórico persistente en flash y hora real por NTP o RTC | Hoy el histórico se pierde al reiniciar y cubre 30 min en el prototipo |
| Varios nodos y un tablero consolidado en la red local | Vigilar varios tanques de un mismo municipio |
| Carcasa IP54 y protección del ultrasónico | Instalación en campo |
| Varios usuarios con roles (consulta / operador) | Trazabilidad de quién silencia la alarma |

---

## Navegación

- ⬅️ [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)
- ➡️ [Referencias](07-Referencias)
- 🏠 [Home](Home)
