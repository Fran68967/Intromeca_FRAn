# Clase 9 — Contramolde, molde de silicón y figura del patito

## 1. Contramolde impreso en resina

### 1.1 Modelo de partida

Se partió de un modelo 3D del patito, descargado en formato `.STL`.

![Patito original](img/moldes/contramolde/patito_og.jpeg)

### 1.2 Diseño en SolidWorks

1. **Malla a sólido:** el `.STL` se importó a SolidWorks y se convirtió en un cuerpo sólido editable.
2. **Caja de contención:** se modeló el bloque exterior que contiene la mezcla de silicón.
3. **Pivotes de alineación:** una mitad tiene salientes esféricas y la otra los huecos correspondientes, para que las dos partes encajen sin desfase.

![Solid 1](img/moldes/contramolde/solid_1.jpeg)
![Solid 2](img/moldes/contramolde/solid_2.jpeg)

### 1.3 Preparación en Bambu Studio

1. **Escala y orientación:** se probó el tamaño correcto y se acostó la pieza sobre la plataforma.
2. **Espejeado:** las dos mitades se modelaron en el mismo sentido, así que se usó *Mirror* en el slicer para obtener las caras opuestas. Cada mitad se exportó por separado como `.STL`.

![Sin escalar](img/moldes/contramolde/no%20escala.jpeg)
![Escalado](img/moldes/contramolde/escala.jpeg)
![Espejeado](img/moldes/contramolde/espejeado.jpeg)

### 1.4 Slicer para resina

Los archivos se cargaron al slicer de la impresora **Phrozen Sonic XL 2022 4K**.

> Las capturas muestran el modelo antes de corregir el espejeado. El error se detectó antes de imprimir, así que las piezas finales quedaron bien.

**Posición y ángulo:** en resina cada capa se despega del fondo de la cubeta (FEP), lo que genera una fuerza de succión. Para reducir esa fuerza y las marcas de soportes se inclinó la pieza (a criterio, por prueba) y se elevó **4 mm** sobre la plataforma.

![Plataforma 1](img/moldes/contramolde/plataforma_1.jpeg)
![Plataforma 2](img/moldes/contramolde/plataforma_2.jpeg)

### 1.5 Impresora y material

1. La Sonic XL se precalentó a **30 °C**.
2. El archivo cortado se pasó por USB y se inició desde *Print File*.
3. Se usó resina **JAYO Water Washable Standard Solid Gray**, agitada antes de iniciar para evitar sedimentos.

![Impresora](img/moldes/contramolde/impresora.jpeg)
![Resina](img/moldes/contramolde/resina_1.jpeg)

### 1.6 Impresión y lavado

La impresión duró de 4 a 5 horas. Las piezas salen con resina líquida sin curar, que es tóxica e irritante, así que se lavaron en alcohol isopropílico con un ciclo de lavadora.

![Impreso](img/moldes/contramolde/impreso_1.jpeg)
![Lavado](img/moldes/contramolde/lavado_1.jpeg)

### 1.7 Postprocesado

1. **Soportes:** se retiraron con guantes y herramienta de corte.
2. **Lijado:** la cara inferior quedó rugosa por los soportes y se lijó al agua. Es la parte exterior de la caja, así que no afecta la cavidad.
3. **Curado UV:** 10 minutos en la cámara Elegoo Mercury para endurecer completamente la resina.

![Curado](img/moldes/contramolde/curado_1.jpeg)
![Contramolde terminado](img/moldes/contramolde/contramolde.jpeg)

---

## 2. Molde de silicón

### 2.1 Volumen de la mezcla

Se llenó la cavidad con agua, se vació en un vaso medidor y se anotó el volumen necesario.

### 2.2 Preparación

1. **Silicón base:** 80 % del volumen calculado.
2. **Diluyente:** 20 %, para bajar la viscosidad y que fluya por los detalles y suelte burbujas.
3. **Catalizador:** se agregó en la proporción del fabricante una vez mezclado sin burbujas visibles.

![Silicón](img/moldes/molde/silicon.jpeg)
![Mezcla](img/moldes/molde/mezcla_1.jpeg)

### Resultado del molde

En la foto se ven las dos mitades del molde en blanco. La de abajo todavía tiene el material de colada en azul oscuro dentro de la cavidad del patito, y en la de arriba quedan restos de pigmento azul. También se notan las marcas redondas de los pivotes de alineación en las esquinas.

![Mitades del molde](img/moldes/molde/molde_abierto.jpeg)

---

## 3. Figura final

### 3.1 Material y dosificación

Para el yeso se usó **yeso dental tipo MDC**: **50 g** de yeso por **10 ml** de agua. **[Verifica estas cantidades con tu libreta, la proporción parece de agua muy baja.]**

### 3.2 Molde listo para colar

Se aplicó spray desengrasante (rompe la tensión superficial) en la cavidad del molde para que el material moje bien el silicón y evitar microburbujas en los detalles.

### 3.3 Colada

1. Se mezcló al vacío durante 1 minuto para sacar el aire.
2. Con una espátula se rellenaron los detalles finos antes de cerrar.
3. Se cerró el molde con 3 ligas y se llenó sobre una mesa vibradora.

### 3.4 Desmolde y acabado

Las piezas salieron con rebabas pequeñas en la línea de partición, que se pulieron con una herramienta de grano fino. **[COMPLETAR: cuántas piezas hiciste.]**

**Pieza obtenida:** el patito terminado en color morado/azul oscuro, brillante. Tiene la cabeza redonda sobre el cuerpo; la superficie muestra algunas burbujas y rebabas que quedaron en el acabado.

![Patito final](img/moldes/figura/patito_final.jpeg)

[**Descargar archivos del contramolde (.ZIP)**](archivos/Contramolde.zip)

## Aprendizajes

Repetimos el molde como 4 veces y de esto aprendimos que verter rapido el liquido ayuda a no generar burbujas.
