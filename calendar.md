---
layout: page
title: Calendario
nav_order: 3
description: Fechas de clases, evaluaciones y entregas.
# Opcional: pega entre las comillas el "ID del calendario" de Google Calendar
# y aparecerá aquí automáticamente. Déjalo vacío si no lo usas.
calendario_google: ""
---

# Calendario de clases y entregas
{: .no_toc }

{% if page.calendario_google != "" %}
<iframe src="https://calendar.google.com/calendar/embed?src={{ page.calendario_google | url_encode }}&ctz=America%2FBogota&mode=AGENDA&hl=es" style="border:0" width="100%" height="500" title="Calendario de Mate Sandra"></iframe>

[Abrir o agregar este calendario](https://calendar.google.com/calendar/embed?src={{ page.calendario_google | url_encode }}&ctz=America%2FBogota&hl=es){: .btn .btn-outline }
{% endif %}

{% comment %}
  Para agregar una fecha, copia una fila completa de la tabla y cámbiala.
  Cada fila empieza y termina con la barra |
{% endcomment %}

## Fechas importantes

| Fecha | Grado | Tema o actividad | Tipo |
|:------|:------|:-----------------|:-----|
| DD/MM | 6° | Tema pendiente | Clase |
| DD/MM | 7° | Taller 1 | **Entrega** |
| DD/MM | 8° | Quiz 1 | **Evaluación** |
| DD/MM | 9° | Tema pendiente | Clase |
| DD/MM | 10° | Proyecto 1 | **Entrega** |
| DD/MM | 11° | Simulacro | **Evaluación** |
