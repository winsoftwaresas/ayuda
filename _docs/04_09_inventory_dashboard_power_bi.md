---
title: Dashboard de Inventario – Power BI
subtitle: Se explica cómo consultar, actualizar y filtrar el inventario de repuestos del almacén en Power BI Desktop.
tags: [almacen, power-bi, inventario]
author: win
order: '04_09'
media: "../../assets/images/docs/"
---

En esta opción se consulta el inventario de repuestos del almacén desde **Power BI Desktop**, con la información que se obtiene directamente de **AM4G**. Permite filtrar por bodega, ubicación, categoría, elemento y otros campos, y revisar el detalle en una tabla interactiva.

## Abrir el dashboard

Abrir el archivo del dashboard en **Power BI Desktop**. En la parte superior se encuentran los filtros disponibles: **Cantidad**, **Elemento**, **Categoría**, **Subcategoría**, **Tipología**, **Serie**, **Familia**, **Bodega**, **Ubicación**, **Fecha Inventario**, **Mes**, **Observaciones** y **Marca**. En la parte inferior aparece la tabla con el detalle de los repuestos del almacén.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"04_70.png"
  alt:"Dashboard de Inventario en Power BI Desktop"
%}

## Actualizar la información

Para traer los datos más recientes del almacén desde AM4G, en la pestaña **Inicio** dar clic en **Consultas** y luego en **Actualizar**.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"04_71.png"
  alt:"Actualizar consultas en Power BI Desktop"
%}

## Filtrar la información

Desplegar el filtro deseado y marcar uno o varios valores. La tabla se actualiza automáticamente para mostrar únicamente los registros seleccionados. Para encontrar un valor específico con mayor rapidez, puede escribirlo en el buscador interno del filtro.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"04_72.png"
  alt:"Selección y búsqueda en filtros de Power BI"
%}

## Combinar filtros

Es posible aplicar varios filtros al mismo tiempo (por ejemplo, una **Bodega** y una **Familia**). La tabla mostrará únicamente los registros que cumplan con todos los criterios seleccionados.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"04_73.png"
  alt:"Combinación de múltiples filtros en el Dashboard de Inventario"
%}

## Quitar los filtros

Para borrar la selección de un filtro, pasar el puntero sobre él y dar clic en el ícono del borrador (**Borrar selecciones**). El filtro vuelve a mostrar **Todas** y la tabla despliega nuevamente todos los registros.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"04_74.png"
  alt:"Borrar selecciones de filtro en Power BI"
%}
