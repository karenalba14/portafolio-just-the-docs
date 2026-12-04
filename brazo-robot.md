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

<div style="display:flex; flex-wrap:wrap; gap:1rem; margin:1rem 0;">
  <figure style="flex:1 1 145px; max-width:230px; margin:0;">
    <img src="{{ '/assets/brazo-robot/primera-version-ensamblaje.jpg' | relative_url }}" alt="Primera versión del brazo robótico durante el ensamblaje." loading="lazy" style="display:block; width:100%; aspect-ratio:3 / 4; object-fit:contain;">
    <figcaption style="margin-top:.5rem;">Primera versión del brazo robótico durante el ensamblaje.</figcaption>
  </figure>
  <figure style="flex:1 1 145px; max-width:230px; margin:0;">
    <img src="{{ '/assets/brazo-robot/primera-version-pinza.jpg' | relative_url }}" alt="Primera versión del brazo con el mecanismo de agarre integrado." loading="lazy" style="display:block; width:100%; aspect-ratio:3 / 4; object-fit:contain;">
    <figcaption style="margin-top:.5rem;">Primera versión del brazo con el mecanismo de agarre integrado.</figcaption>
  </figure>
</div>

## Segunda versión del brazo robótico

En el segundo ensamblaje, comprobamos que las piezas corregidas facilitaban el montaje y mejoraban el ajuste de los servomotores en la estructura.

<div style="display:flex; flex-wrap:wrap; gap:1rem; margin:1rem 0;">
  <figure style="flex:1 1 145px; max-width:230px; margin:0;">
    <img src="{{ '/assets/brazo-robot/segunda-version-soporte.jpg' | relative_url }}" alt="Montaje del servomotor en el soporte de la base." loading="lazy" style="display:block; width:100%; aspect-ratio:3 / 4; object-fit:contain;">
    <figcaption style="margin-top:.5rem;">Montaje del servomotor en el soporte de la base.</figcaption>
  </figure>
  <figure style="flex:1 1 145px; max-width:230px; margin:0;">
    <img src="{{ '/assets/brazo-robot/segunda-version-articulacion.jpg' | relative_url }}" alt="Integración del servomotor en una de las articulaciones." loading="lazy" style="display:block; width:100%; aspect-ratio:3 / 4; object-fit:contain;">
    <figcaption style="margin-top:.5rem;">Integración del servomotor en una de las articulaciones.</figcaption>
  </figure>
  <figure style="flex:1 1 145px; max-width:230px; margin:0;">
    <img src="{{ '/assets/brazo-robot/segunda-version-base.jpg' | relative_url }}" alt="Montaje del servomotor dentro de la base circular." loading="lazy" style="display:block; width:100%; aspect-ratio:3 / 4; object-fit:contain;">
    <figcaption style="margin-top:.5rem;">Montaje del servomotor dentro de la base circular.</figcaption>
  </figure>
</div>

## Fabricación del gripper experimental

Fabricamos un primer mecanismo de agarre mediante corte láser en MDF. Incorporamos engranajes y elementos articulados para abrir y cerrar la pinza.

<div style="display:flex; flex-wrap:wrap; gap:1rem; margin:1rem 0;">
  <figure style="flex:1 1 145px; max-width:230px; margin:0;">
    <img src="{{ '/assets/brazo-robot/gripper-piezas-mdf.jpg' | relative_url }}" alt="Componentes del primer gripper de MDF antes del ensamblaje." loading="lazy" style="display:block; width:100%; aspect-ratio:3 / 4; object-fit:contain;">
    <figcaption style="margin-top:.5rem;">Piezas del primer gripper de MDF. Este gripper se rompió y por eso fabricamos uno experimental.</figcaption>
  </figure>
</div>

{% assign evidencia = site.static_files | where: "path", "/assets/brazo-robot/gripper.jpeg" | first %}
{% if evidencia %}
<figure style="margin:1rem 0;">
  <img src="{{ '/assets/brazo-robot/gripper.jpeg' | relative_url }}" alt="Gripper experimental de MDF montado en el brazo robótico.">
  <figcaption>Gripper experimental de MDF montado en el brazo robótico.</figcaption>
</figure>
{% endif %}

## Resultados

Comprobamos que el brazo se movía mediante los servomotores. Con el tiempo que teníamos entre las entregas de otros proyectos, no pudimos realizar la prueba de agarre con la pelota.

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

## Video final

Y entonces, después de todos los aprendizajes que tuvimos, logramos hacer que nuestro robot se moviera.

<video controls playsinline preload="metadata" style="max-width:100%;max-height:480px;">
  <source src="{{ '/assets/brazo-robot/video-final.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/assets/brazo-robot/video-final.mp4' | relative_url }}">Ver el video final</a>
</video>
