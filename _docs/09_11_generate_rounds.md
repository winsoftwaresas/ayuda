---
title: Generar Rondas
subtitle: Se explica cómo analizar, previsualizar en reportes y generar rondas programadas en un rango de fechas.
tags: [ordenes, rondas, generar]
author: win
order: '09_11'
media: "../../assets/images/docs/"
---

En esta opción se analizan las rondas programadas para un rango de fechas y se generan automáticamente los registros de ejecución en el visor de **Rondas**.

## Analizar las rondas

1. En el menú principal, ir a <a class="btn cl-white bg-blue px-3">Órdenes</a> y dar clic en **Generar Rondas**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_114.png"
  alt:"Módulo Órdenes - Generar Rondas"
%}

2. En **Rango de fechas a Analizar**, seleccionar las fechas **Desde** y **Hasta** (se sugiere un rango de una semana) y dar clic en <a class="btn cl-blue bg-white px-3">ANALIZAR</a>.

Al terminar el análisis, el sistema muestra el resumen:

- **Total de Rondas seleccionadas:** rondas incluidas en el análisis.
- **Total de Rondas inactivas:** rondas excluidas por estar inactivas.
- **Total de Rondas analizadas:** rondas activas que se evaluaron.
- **Total de Rondas que proyectaron labores:** rondas que generaron al menos una labor en el rango de fechas.
- **Total de labores presupuestadas para el período:** cantidad de labores que se van a generar.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_115.png"
  alt:"Pantalla Analizar y Generar Rondas"
%}

## Consultar reportes antes de generar

Dar clic en **Ver Reportes** para consultar el detalle de las labores analizadas antes de generarlas.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_116.png"
  alt:"Resultados del análisis - Ver Reportes"
%}

Se abre el **Generador de Reportes Proyección de Rondas**:

- En **Registros a incluir en el reporte** se elige el alcance: *Registros del Visor*, *Todos los Registros* o *Registro seleccionado*.
- En la tabla se selecciona el reporte **PRD-PRYAMD – Resumen de Proyección de Rondas**.
- Dar clic en **Imprimir** para visualizar el reporte, en **Exportar** para descargarlo o en **Cerrar** para salir.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_117.png"
  alt:"Generador de Reportes Proyección de Rondas"
%}

A continuación se muestra el reporte **Resumen de Proyección de Rondas**:

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_118.png"
  alt:"Reporte Resumen de Proyección de Rondas"
%}

## Generar las rondas

Cuando los resultados del análisis sean satisfactorios, dar clic en **Generar**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_119.png"
  alt:"Botón Generar Rondas"
%}

El sistema muestra un mensaje de confirmación con la cantidad de rondas que se van a generar, advirtiendo que el proceso puede durar algunos minutos y no podrá ser detenido:

- Dar clic en **Aceptar** para iniciar la generación y esperar a que finalice.
- Dar clic en **Cancelar** para volver sin generar.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"09_120.png"
  alt:"Confirmación de generación de rondas"
%}

Al terminar, se recomienda verificar en el visor de **Rondas** (menú **Órdenes > Rondas**) que las rondas proyectadas se encuentren creadas.
