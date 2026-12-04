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

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/ensamble.jpeg" | first %}
{% if evidencia %}
![Ensamble digital en Inventor]({{ '/assets/brazo-robot/ensamble.jpeg' | relative_url }})
{% endif %}

Preparamos las cuatro piezas en Creality Print con una boquilla de 0.4 mm.

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/impresion.jpeg" | first %}
{% if evidencia %}
![Preparación de las piezas para impresión 3D]({{ '/assets/brazo-robot/impresion.jpeg' | relative_url }})
{% endif %}

## Primera versión del brazo robótico

Durante el primer ensamblaje, identificamos que las dimensiones de algunas piezas dificultaban el montaje de los componentes. Por ello, corregimos el diseño y volvimos a imprimir las piezas.

## Segunda versión del brazo robótico

En el segundo ensamblaje, comprobamos que las piezas corregidas facilitaban el montaje y mejoraban el ajuste de los servomotores en la estructura.

## Fabricación del gripper experimental

En la etapa final, añadimos un mecanismo de agarre fabricado mediante corte láser en MDF. Incorporamos engranajes y elementos articulados para abrir y cerrar la pinza.

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/gripper.jpeg" | first %}
{% if evidencia %}
![Gripper de MDF]({{ '/assets/brazo-robot/gripper.jpeg' | relative_url }})
{% endif %}

## Resultados

Comprobamos que el brazo se movía mediante los servomotores. El mecanismo de agarre se rompió y, debido al tiempo disponible entre las entregas de otros proyectos, no pudimos realizar la prueba con la pelota.

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/funcionamiento.mp4" | first %}
{% if evidencia %}
<video controls playsinline preload="metadata" style="max-width:100%;max-height:480px;">
  <source src="{{ '/assets/brazo-robot/funcionamiento.mp4' | relative_url }}" type="video/mp4">
</video>
{% endif %}

## Conclusión

### Reflexión sobre el proceso

Nuestro principal error fue pasar por alto que las especificaciones exigían fabricar el brazo mediante corte láser. Elegimos la impresión 3D con la intención de optimizar el diseño, pero esa decisión aumentó la complejidad del proyecto y el tiempo de fabricación.

Aprendimos a verificar los requerimientos antes de diseñar, validar las dimensiones de los componentes y realizar pruebas en cada etapa. Si repitiéramos el proyecto, aplicaríamos el corte láser desde el inicio y planificaríamos los tiempos de fabricación y prueba.
