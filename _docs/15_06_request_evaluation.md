---
title: Evaluar Servicio
subtitle: Este capítulo guía para realizar la evaluación de Solicitudes/Órdenes
  creadas desde **AMsi**.
tags:
  - AMsi
  - Evaluar Solicitudes
  - Evaluar Órdenes
author: win
order: '15_06'
date: 2022-06-21T21:55:17.852Z
media: "../../assets/images/docs/"
---
Es posible realizar la Evaluación del Servicio únicamente a todas las SS/OT que tengan el estado CE (Cerrada Ejecutada) y debe cumplirse la condición de que el campo solicitante coincida con el usuario logueado. Para continuar, dar clic a la opción de **Consultar Mis Solicitudes** o **Consultas Mis Órdenes** según la configuración; luego, dar clic al registro de la SS/OT que se desea evaluar y en la ventana Detalle, en la sección de Evaluar Servicio, se encuentran habilitadas las preguntas y las opciones de respuesta. Para finalizar, se debe dar clic al botón  <a class="btn blue">GUARDAR EVALUACIÓN</a>.

{% set_image
  path:""
  css_class:""
  number:""
  filename:"15_31.png"
  alt:"Evaluar Servicio"
%}

Una vez guardada la evaluación del servicio, se muestra un mensaje de confirmación de la transacción:

{% set_image
  path:""
  css_class:""
  number:""
  filename:"15_32.png"
  alt:"Mensaje confirmación Evaluación del Servicio"
%}

> **Nota:** Las SS que se hayan **Cerrado con OT (CO)**, poseen un link en color azul que conduce a la OT, una vez que ésta tenga el estado **Cerrada Ejecutada** puede evaluarse. Cuando la Orden de Trabajo es enviada a **Historia**, la evaluación del servicio y los comentarios registrados en la OT se transfieren automáticamente a la Solicitud de Servicio asociada para que puedan consultarse directamente desde **AMsi**. 
