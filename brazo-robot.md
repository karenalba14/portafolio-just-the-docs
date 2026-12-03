---
layout: default
title: "Brazo robot"
nav_order: 5
---

# Brazo robot

## Objetivo

Construir un brazo robótico capaz de sujetar y levantar una pelota mediante movimientos controlados por servomotores.

## Diseño y fabricación

Diseñamos las piezas en Autodesk Inventor y las imprimimos en PLA utilizando una Creality K2 Plus.

Nuestra intención era optimizar el diseño, pero terminamos consiguiendo todo lo contrario. Nuestro principal error fue no leer las especificaciones del proyecto, ya que el profesor había indicado que debíamos utilizar corte láser. Al optar por la impresión 3D, complicamos innecesariamente el proyecto.

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/ensamble.jpeg" | first %}
{% if evidencia %}
![Ensamble digital en Inventor]({{ '/assets/brazo-robot/ensamble.jpeg' | relative_url }})
{% endif %}

Preparamos las cuatro piezas en Creality Print con una boquilla de 0.4 mm.

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/impresion.jpeg" | first %}
{% if evidencia %}
![Preparación de las piezas para impresión 3D]({{ '/assets/brazo-robot/impresion.jpeg' | relative_url }})
{% endif %}

## Ensamblaje y gripper

Una vez impresas las piezas, ensamblamos la estructura e instalamos los servomotores. Al final agregamos un gripper de MDF fabricado mediante corte láser.

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/gripper.jpeg" | first %}
{% if evidencia %}
![Gripper de MDF]({{ '/assets/brazo-robot/gripper.jpeg' | relative_url }})
{% endif %}

## Resultados

Logramos que el brazo se moviera mediante los servomotores. Sin embargo, debido a las entregas de otros proyectos y a la falta de tiempo, no pudimos probar si era capaz de sujetar y levantar la pelota.

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/funcionamiento.mp4" | first %}
{% if evidencia %}
<video controls playsinline preload="metadata" style="max-width:100%;max-height:480px;">
  <source src="{{ '/assets/brazo-robot/funcionamiento.mp4' | relative_url }}" type="video/mp4">
</video>
{% endif %}

## Conclusión

Nuestro mayor aprendizaje fue la importancia de leer las especificaciones antes de comenzar. En nuestro intento por optimizar el diseño, terminamos complicando algo que podía haber sido mucho más sencillo.

Si volviera a realizar este proyecto, utilizaría corte láser desde el principio y organizaría mejor los tiempos de trabajo.
