# Clase 12 — Catapulta: diseño, escala y fabricación en 3D

## 1. Diseño en SolidWorks

### 1.1 Modelo de referencia

Se partió de un modelo 3D de referencia encontrado en línea, del que se estudió la forma general, cómo se reparten las cargas y cómo funciona el mecanismo.

### 1.2 Modelado de piezas

1. **Piezas por separado:** con el modelo como guía, se dibujó cada pieza en **SolidWorks**, cuidando las tolerancias entre la estructura y las partes móviles.
2. **Exportación:** cada pieza se exportó como `.STL` para pasarla al slicer.

![Piezas en SolidWorks](img/catapulta/solid_1.jpeg)

---

## 2. Preparación en Bambu Studio

1. **Prueba de escala:** el primer prototipo, con las medidas originales, salió demasiado pequeño. Se escaló en el slicer: dos conjuntos al **135 %** y uno al **110 %**.
2. **Espejeado:** para las piezas simétricas (lado izquierdo y derecho) se usó *Mirror* en Bambu Studio, sin duplicar archivos en CAD.
3. **Tandas y colores:** las piezas se repartieron en placas, separando la estructura del mecanismo y usando colores distintos de filamento.

![Bambu Studio](img/catapulta/bambu_1.jpeg)

---

## 3. Impresión

Las piezas se imprimieron en impresoras Bambu Lab, por lotes: base, soportes, brazo con cuchara y piezas de unión.

![Impresión en proceso](img/catapulta/imprimiendo_1.jpeg)
![Piezas listas](img/catapulta/piezas_listas_1.jpeg)

---

## 4. Fallas y mejoras

### 4.1 Falla de filamento

**Problema:** en una tanda la impresora dejó de detectar filamento a la mitad y varias piezas quedaron incompletas.
**Solución:** se revisaron el carrete y el sensor y se reimprimieron las piezas desde cero.

![Piezas incompletas](img/catapulta/falla_impresion.jpeg)

### 4.2 Piezas rotas

- **Armado a presión:** se aplicó demasiada fuerza en una unión y una pieza se fracturó.
- **Tope frágil:** el tope que frena el brazo se rompió en uso, el brazo siguió su recorrido y golpeó la estructura. Se rompieron dos soportes, dos brazos y la pieza que sostiene el tope.

> **Corrección:** en Bambu Studio se aumentó el **número de paredes (perímetros)** del tope y de las piezas críticas para hacerlas más resistentes, y se volvió a espejear para reponer las piezas dañadas.

![Piezas rotas](img/catapulta/piezas_rotas.jpeg)

---

## 5. Armado final

Con las piezas reforzadas se armó la catapulta completa, revisando que el brazo se moviera libre, que los soportes laterales estuvieran firmes y que el tope absorbiera el impacto.

![Catapulta armada](img/catapulta/armada.jpeg)



![Estructura roja en traslado](img/catapulta/estructura_roja.jpeg)

## Entrega final

![Entrega final](img/catapulta/fin.jpeg)

[*Prueba de distancia*](img/catapulta/distancia.mp4)


## Aprendizajes

Aunque perdimos, y la catapulta no haya funcionado fue una buena experiencia desde aprender a modelar y a imprimir.
