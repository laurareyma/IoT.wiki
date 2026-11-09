# Anexo: Esquemáticos Completos

> Anexo de la sección [Esquemático ESP32](02d-Esquematico-ESP32). Ver también: [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion#diagrama-de-bloques-hardware-y-software).

---

## 1. Esquemático de interconexión del nodo

[![Esquemático de interconexión del nodo ESP32](images/esquematico_nodo.svg)](images/esquematico_nodo.svg)

*Clic en la imagen para verla en tamaño completo.* La tabla de conexiones, las referencias de los componentes y las decisiones de diseño están en [Esquemático ESP32](02d-Esquematico-ESP32#2-tabla-de-conexiones). La interconexión con el gateway, la nube y la IA está en el [diagrama de despliegue](02f-Diagramas-UML#1-diagrama-de-despliegue) y en el [diagrama de bloques](02c-Arquitectura-y-Logica-de-Fusion#diagrama-de-bloques-hardware-y-software).

## 2. Archivos fuente

| Archivo | Contenido |
|---|---|
| [`images/esquematico_nodo.svg`](images/esquematico_nodo.svg) | Esquemático en formato vectorial (SVG): se amplía sin perder resolución y se edita con cualquier editor de SVG (Inkscape, Figma) |
| Archivos STL de la carcasa: [`prototipo2_Base_arriba.stl`](archivos/carcasa/prototipo2_Base_arriba.stl), [`prototipo2_Carcasa.stl`](archivos/carcasa/prototipo2_Carcasa.stl), [`prototipo2_Chasis.stl`](archivos/carcasa/prototipo2_Chasis.stl), [`prototipo2_Contenedor.stl`](archivos/carcasa/prototipo2_Contenedor.stl) | Modelo 3D para impresión. GitHub los muestra en un visor 3D al abrirlos |

## 3. Carcasa del prototipo

| | |
|---|---|
| ![Render de la carcasa sin componentes](images/carcasa_render_1.jpeg) | ![Render de la carcasa con los módulos](images/carcasa_render_2.jpeg) |
| Carcasa con las aberturas para los sensores, el LCD y los LEDs | Ubicación de los módulos: HC-SR04, LDR, DHT22, LCD, LEDs y buzzer |

Esta carcasa es para el prototipo de laboratorio: tiene aberturas para los sensores y el LCD y **no es IP67**. La carcasa IP67 para campo está en el [modelo de negocio](02h-Modelo-de-Negocio#31-costo-de-un-nodo) y el [trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro#3-trabajo-futuro).

## 4. Fotografías del prototipo

Esta entrega no incluye fotos del montaje real del nodo ni de la Raspberry Pi. La ubicación de cada módulo se ve en los renders de la sección 3 y en el [esquemático](#1-esquemático-de-interconexión-del-nodo).

## 5. Versión del Challenge 1 (histórico)

El diagrama de conexión de la primera entrega se conserva como registro de la evolución del diseño. **No corresponde al prototipo actual**: incluía BME280, OLED, LED RGB, relé de 12 V, panel solar con LiPo y un caudalímetro opcional.

- [`esquematico_esp32.png`](https://github.com/laurareyma/IoT/blob/main/Anexos/esquematico_esp32.png)

---

## Navegación

- ⬅️ [Anexos](08a-Anexos)
- ➡️ [Actas de Reunión](08c-Actas-de-Reunion)
- 🏠 [Home](Home)
