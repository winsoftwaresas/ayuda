---
title: Proyectar Rondas
subtitle: Se explica cómo proyectar rondas en un rango de fechas, consultar su cronograma visual y generar reportes.
tags: [programas, rondas, proyectar]
author: win
order: '11_06'
media: "../../assets/images/docs/"
---

En esta opción se proyectan en el tiempo las rondas configuradas en **Programar Rondas** para un período determinado, permitiendo revisar el cronograma visual y generar reportes de proyección.

## Ingreso y rango de proyección

En el menú principal, ir a <a class="btn cl-white bg-blue px-3">Programas</a> y dar clic en **Proyectar Rondas**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_81.png"
  alt:"Módulo Programas - Proyectar Rondas"
%}

En **Rango de fechas a proyectar**, seleccionar las fechas **Desde** y **Hasta** del período deseado y dar clic en <a class="btn cl-blue bg-white px-3">PROYECTAR</a>.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_82.png"
  alt:"Definir rango de fechas y proyectar rondas"
%}

## Resumen de la proyección

Al finalizar, el sistema presenta el resumen de resultados:

- **Total de Rondas seleccionadas:** rondas incluidas en la proyección.
- **Total de Rondas inactivas:** rondas excluidas por estar inactivas.
- **Total de Rondas analizadas:** rondas activas que se evaluaron.
- **Total de Rondas que proyectaron labores:** rondas que generaron al menos una labor en el rango de fechas.
- **Total de labores presupuestadas para el período:** cantidad total de labores proyectadas.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_83.png"
  alt:"Resumen de la proyección de rondas"
%}

## Ver Diagrama

Al dar clic en **Ver Diagrama**, se abre el **Cronograma de Rondas Proyectadas**, donde se visualizan en el tiempo las labores de cada ronda dentro del rango proyectado:

- **Escala:** define la unidad de tiempo del cronograma: *Días*, *Semanas* o *Meses*.
- **Tamaño (Zoom):** la barra deslizante amplía o reduce la vista del cronograma.
- **Descargar Excel:** exporta el cronograma a un archivo de Excel.
- **Leyenda:** identifica con colores el tipo de ronda (*verde* para Inspección biomédica y *azul* para Inspección infraestructura o equipos).
- **Resumen:** muestra el total de rondas, la cantidad por tipo (Biomédicas e Infraestructura) y el total de labores proyectadas.
- **Tabla de rondas:** lista cada ronda con su Tipo, Ubicación y Responsable.
- **Cronograma:** cada barra representa una labor proyectada en su fecha, según la frecuencia configurada en la ronda.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_84.png"
  alt:"Cronograma de Rondas Proyectadas"
%}

## Ver Reportes

En la pantalla de resultados de la proyección, dar clic en **Ver Reportes** para abrir el **Generador de Reportes Proyección de Rondas de Mantenimiento**:

- En **Registros a incluir en el reporte** se elige el alcance: *Registros del Visor*, *Todos los Registros* o *Registro seleccionado*.
- En la tabla se selecciona el reporte **PRD-PRYAMD – Resumen de Proyección de Rondas**.
- Dar clic en **Imprimir** para visualizar el reporte, en **Exportar** para descargarlo o en **Cerrar** para salir.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_85.png"
  alt:"Generador de Reportes Proyección de Rondas"
%}

A continuación se muestra el reporte **Resumen de Proyección de Rondas**:

{% set_image
  path:""
  css_class:""
  number:""
  filename:"11_86.png"
  alt:"Reporte Resumen de Proyección de Rondas"
%}
