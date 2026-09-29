# Sistema IoT de Monitoreo Hídrico — Sabana Centro

Ante la crisis hídrica agravada por el Fenómeno de El Niño 2026 en Sabana Centro (Cundinamarca), este proyecto propone un nodo IoT basado en ESP32 que mide en tiempo real el nivel de agua y las variables meteorológicas asociadas a la evaporación potencial. Una lógica de fusión combina nivel, velocidad de descenso y evaporación para distinguir un descenso normal de uno peligroso. Ante riesgo de desabastecimiento, el nodo activa una alarma física en el sitio (LCD, semáforo y buzzer) que funciona aunque no haya red, y publica los datos en un tablero web alojado en el propio ESP32. Las autoridades locales consultan ese tablero desde la WLAN de la alcaldía para ver el estado actual y el histórico, recibir notificaciones y silenciar la alarma.

## 🎥 Videos

- **Challenge 2 — validación del prototipo:** [Video de validación — Corte 2](https://youtu.be/eUURwKq-KeM)
- Challenge 1: [Video del proyecto — Corte 1](https://youtu.be/0chmTnOnVls)

## 🎯 Acceso rápido

- ¿Qué restricciones tiene y cómo se cumplen? → [Problema y Restricciones](02a-Problema-y-Restricciones)
- ¿Cómo decide cuándo alertar? → [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion)
- ¿Cómo funciona el tablero y quién puede entrar? → [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad)
- ¿Funcionó en las pruebas? → [Resultados y Análisis](04-Resultados-y-Analisis) · [Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)
- ¿Qué se usó de IA y cómo se validó? → [Declaración de Uso de IA](10-Declaracion-Uso-de-IA)

## 📂 Índice

1. [Resumen general](01-Resumen-General): motivación, justificación y estructura de la documentación
2. **Solución propuesta**
   - 2a. [Problema y restricciones](02a-Problema-y-Restricciones)
   - 2b. [Selección de sensores y lista de materiales](02b-Seleccion-de-Sensores)
   - 2c. [Arquitectura y lógica de fusión](02c-Arquitectura-y-Logica-de-Fusion)
   - 2d. [Esquemático ESP32](02d-Esquematico-ESP32)
   - 2e. [Tablero web y seguridad](02e-Tablero-Web-y-Seguridad)
   - 2f. [Diagramas UML](02f-Diagramas-UML)
   - 2g. [Estándares de ingeniería y criterios de diseño](02g-Estandares-y-Criterios-de-Diseno)
   - 2h. [Modelo de negocio](02h-Modelo-de-Negocio)
3. [Configuración experimental](03-Configuracion-Experimental)
4. [Resultados y análisis](04-Resultados-y-Analisis)
5. [Autoevaluación del protocolo de pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)
6. [Conclusiones, retos y trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro)
7. [Referencias](07-Referencias)
8. [Anexos](08a-Anexos): código fuente documentado, actas de reunión · [Esquemáticos completos](08b-Esquematicos-Completos)
9. [Equipo: roles y contribuciones](09-Equipo-Roles-y-Contribuciones)
10. [Declaración de uso de IA](10-Declaracion-Uso-de-IA)

## 👥 Equipo

| Integrante | Rol |
|---|---|
| Laura Vanesa Reyes Martínez | Diseño y documentación |
| Ana María Cordero Escobar | Implementación y pruebas |

Actividades y contribuciones detalladas en [Equipo: roles y contribuciones](09-Equipo-Roles-y-Contribuciones).

*Internet de las Cosas · Facultad de Ingeniería · Universidad de La Sabana · 2026-2*
