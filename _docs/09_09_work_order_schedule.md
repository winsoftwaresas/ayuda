---
title: Cronograma de OT
subtitle: Se explica cómo consultar las órdenes de trabajo programadas en un diagrama de Gantt y configurar su columna adicional.
tags: [ordenes, cronograma]
author: win
order: '09_09'
media: "../../assets/images/docs/"
---

En esta opción se muestran las órdenes de trabajo programadas dentro de un rango de fechas. Cada orden aparece en un diagrama de Gantt con un color según su tipo de mantenimiento.

## Consultar el Cronograma de OT

**1. Ingresar al módulo de Órdenes:** en el menú principal ir a <a class="btn cl-white bg-blue px-3">Órdenes</a> y dar clic en **Cronograma de OT**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_97.png"
  alt:"Módulo Órdenes - Cronograma de OT"
%}

**2. Seleccionar el Rango de Fecha y dar clic en Aplicar:** en **Desde** y **Hasta** elegir el período a consultar y dar clic en **Aplicar**. El cronograma se carga con las órdenes de trabajo cuya fecha programada se encuentra dentro de ese rango.

En la pantalla se encuentran los siguientes elementos:

- **Escala:** muestra la línea de tiempo por *Días*, *Semanas* o *Meses*.
- **Zoom:** amplía o reduce el ancho de las columnas de tiempo.
- **Leyenda:** indica el color de cada tipo de mantenimiento: *Programado* (verde), *Metrología* (naranja), *Lubricación* (azul) y *Correctivas* (rojo).
- **Resumen:** muestra el total de OT del rango y cuántas hay de cada tipo.
- **Tabla de órdenes:** presenta el Nro. OT, Tarea – Descripción, Activo, Responsable y Criterio; al lado de cada orden aparece su barra en la fecha programada.
- **Descargar Excel:** exporta el cronograma a un archivo Excel.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_98.png"
  alt:"Pantalla Cronograma de Órdenes de Trabajo"
%}

## Configurar la columna adicional del cronograma

El cronograma puede mostrar una columna adicional con el **Serial**, el **Activo Fijo** o el **Alias** del activo. Esta configuración se realiza en el módulo de **Administración** y aplica únicamente al Cronograma de OT.

**1. Abrir Valores por Defecto:** ingresar a <a class="btn cl-white bg-blue px-3">Administración</a> y dar clic en **Valores por Defecto**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_99.png"
  alt:"Administración - Valores por Defecto"
%}

**2. Abrir la sección Órdenes:** en **Valores por defecto**, dar clic en la sección **Órdenes**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_100.png"
  alt:"Valores por defecto - Sección Órdenes"
%}

**3. Activar la columna adicional:** en la opción **¿Agregar columna adicional en el Cronograma de Órdenes?**, marcar **Sí** y elegir en **Columna** el campo que se va a mostrar (*Serial*, *Activo Fijo* o *Alias*). Si se marca **No**, el cronograma no muestra la columna adicional. Dar clic en **Actualizar** para guardar los cambios.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_101.png"
  alt:"Configuración de columna adicional en Cronograma de Órdenes"
%}

**4. Verificar en el Cronograma de OT:** al ingresar nuevamente al **Cronograma de OT** y dar clic en **Aplicar**, la columna adicional aparece en la tabla de órdenes con el nombre del campo elegido (por ejemplo, *Serial*). Si una OT no tiene ese dato, la columna muestra un guion (`—`).

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_102.png"
  alt:"Columna adicional visible en Cronograma de OT"
%}
