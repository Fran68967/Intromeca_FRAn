# Clase 11 — Escaneo 3D de bustos e impresión de alta resolución

## 1. Captura con el escáner 3D

### 1.1 Preparación y forma de escanear

Se digitalizó en 3D a cada integrante del equipo con el escáner prestado en clase y el software **Creality Scan / RealityScan**.

1. **Proyecto nuevo:** se conectó el escáner a la computadora y se creó un proyecto por persona.
2. **Distancia correcta:** mientras se rodeaba al modelo, el software mostraba un indicador de color que ayudaba a mantener la distancia:
    - **Azul:** el escáner está demasiado cerca.
    - **Verde:** distancia ideal, el escaneo avanza sin problema.
    - **Amarillo / rojo:** demasiado lejos; baja la precisión y el escáner puede perder el rastreo.

> **Observación:** cuando el escáner perdía el rastreo, se regresaba a una zona ya capturada para que el programa se reubicara y se pudiera continuar sin duplicar capas.

![Proceso de escaneo](img/escaner/escaneo_proceso.jpeg)

---

## 2. Procesamiento de la nube de puntos

Con los escaneos en crudo se trabajó en dos etapas dentro del mismo software para quitar ruido y obtener una superficie sólida.

### 2.1 Fusión de la nube de puntos

- **Resolución:** 0.5 mm, que promedia los 13,175 cuadros capturados y conserva el detalle de la cara.
- **Eliminación de ruido:** 50 %, para quitar los puntos sueltos alrededor del cabello y el pecho.

### 2.2 Generación de la malla

- **Triángulos:** 0.2 M.
- **Suavizado de malla y de límites:** medio.
- **Quitar piezas aisladas:** 5 %.
- **Rellenar agujeros pequeños:** activado, con perímetro de 35 a 40.
- **Totalmente cerrado:** desactivado.

![Escaneo crudo](img/escaner/crudo.png)
![Modelo fusionado](img/escaner/fusion.png)
![Malla final](img/escaner/malla.png)

---

## 3. Preparación en Bambu Studio

La malla de 0.2 M de triángulos era demasiado pesada para SolidWorks (tardaba mucho y se cerraba), por lo que se llevó directamente a **Bambu Studio** sin reducir su calidad.

1. **Combinar:** se importaron la base y el busto y se unieron en un solo objeto.
2. **Escala:** la altura de la cabeza se ajustó a 50 para que quedara proporcionada con la base.
3. **Ensamblar:** con la herramienta *Assemble* se unió la cara superior de la base con la cara inferior del busto.
4. **Soportes:** se activaron para sostener las zonas con voladizo (mentón, nariz y orejas).

![Antes del ensamble](img/escaner/antes.png)
![Ensamble final](img/escaner/armado.png)

---

## 4. Impresión: boquilla de 0.4 mm contra 0.2 mm

### 4.1 Prueba con boquilla de 0.4 mm

La primera impresión sirvió para revisar soportes y proporciones. Terminó más rápido, pero las líneas de capa se notaban mucho en la cara.

### 4.2 Impresión final con boquilla de 0.2 mm

Con la boquilla de 0.2 mm el tiempo de impresión subió bastante, pero el acabado mejoró: los rasgos de la cara se ven mejor definidos y el escalonado entre capas se reduce.

**Resultado final (impresión en filamento rojo)**

![Busto impreso, vista frontal](img/escaner/busto_frente.jpeg)
![Busto impreso, vista de perfil](img/escaner/busto_perfil.jpeg)

**Qué se observa en la pieza:**

- La cabeza, con gorra, quedó con buen detalle en nariz, ojos y orejas.
- El cuerpo es una placa plana con ranuras que forman brazos y piernas, y la cabeza se une al cuello sobre esa placa.
- En la vista de perfil se aprecia el grosor de la placa y la línea de unión entre cabeza y cuerpo.
- Aún se alcanzan a ver algunas líneas de capa en la cara; **[COMPLETAR: qué mejorarías, por ejemplo menor altura de capa u otra orientación]**.

**Comparativa de boquillas**

![Comparativa de boquillas](img/escaner/boquillas.png)

> El archivo ZIP no se incluye porque excede el tamaño máximo permitido.

## Aprendizajes

Hay que evitar escanear algo con luz ya que esta puede interferiri buscar un buen lugar.
