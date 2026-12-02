---
title: Programar Rondas
subtitle: Se explica cómo definir la plantilla, actividades y frecuencia de las rondas de mantenimiento.
tags: [programas, rondas]
author: win
order: '11_05'
media: "../../assets/images/docs/"
---

En esta opción se define la plantilla de la ronda: qué se hace, quién la hace, las actividades que la componen y la frecuencia con la que se programa.

## Ingreso al submódulo

Ingresar al módulo de <a class="btn cl-white bg-blue px-3">Programas</a> y dar clic en **Programar Rondas**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_73.png"
  alt:"Módulo Programas - Programar Rondas"
%}

Dar clic en <a class="btn cl-blue bg-white px-3">NUEVO</a> para crear una ronda.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_74.png"
  alt:"Visor de Programar Rondas - Nuevo"
%}

## Información General

Diligenciar los datos de la nueva ronda y dar clic en <a class="btn blue">INSERTAR</a>. En la pestaña **Información General** se registran:

- **Qué Hacer:** el Título, el Tipo y la Norma de la ronda, así como si se programa en días festivos o en fines de semana.
- **Quién Hace y Para Quién:** el Centro Responsable, el Responsable, el Supervisor, el Centro de Costo y la Ubicación Física. Al marcar **Filtrar por CR**, la lista de Responsable muestra únicamente los asociados al Centro Responsable seleccionado.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_75.png"
  alt:"Detalle de la Ronda - Información General"
%}

## Detalle de Ronda

Una vez insertada la ronda, en la pestaña **Detalle de Ronda**, dar clic en **Adicionar Actividad**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_76.png"
  alt:"Detalle de la Ronda - Adicionar Actividad"
%}

### Agregar actividades

En el formulario de la derecha se registran las actividades que componen la ronda:

- **Activo (AC):** con la casilla marcada se selecciona un Activo de la lista; sin marcar, se escribe la actividad en lenguaje natural (por ejemplo, *"Concepto estado general del área"*).
- **Acción de Ronda:** se elige la acción correspondiente (Registrar, Medir, Revisar, Verificar, etc.) y, si aplica, se indica la **Norma/Regla**.
- **Agregar o descartar:** se da clic en **⊕** para agregar la actividad a la tabla, o en **Cancelar** para descartarla.

Las actividades se listan con su **Nro. Ordinal**, que define el orden de ejecución. Con el ícono **≡** se puede arrastrar una fila para cambiar su orden, y con el ícono de papelera se elimina.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_77.png"
  alt:"Agregar actividades de la ronda"
%}

### Actualizar o eliminar una actividad

Al dar clic sobre una actividad de la tabla, la fila se resalta y sus datos (Activo o Actividad, Acción de Ronda y Norma/Regla) se cargan en el formulario para modificarlos:

- **Actualizar:** guarda los cambios realizados en la actividad.
- **Cancelar:** descarta las modificaciones.
- **Eliminar:** con el ícono de papelera de la fila se elimina la actividad.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_78.png"
  alt:"Actualizar o eliminar actividad de la ronda"
%}

## Criterios

En la pestaña **Criterios**, con la casilla **Criterio por Frecuencia** marcada, se configura cada cuánto se ejecuta la ronda:

- **Unidad:** Días (1-365), Semanas (1-52) o Meses (1-180).
- **Periodicidad:** indica cada cuántas unidades se repite la ronda. Por ejemplo, **Días** con Periodicidad **1** programa la ronda todos los días.
- **Fecha de Inicio de Período (FIP):** fecha desde la cual empieza a contar la frecuencia configurada.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_79.png"
  alt:"Detalle de la Ronda - Criterios de Frecuencia"
%}

## Multimedia

En la pestaña **Multimedia** se pueden adjuntar documentos, imágenes o videos relacionados con la ronda como material de apoyo (opcional).

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_80.png"
  alt:"Detalle de la Ronda - Multimedia"
%}
