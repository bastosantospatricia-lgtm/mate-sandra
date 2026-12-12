---
layout: page
title: Contacto
nav_order: 7
description: Datos de contacto y horario de atención.
---

{% comment %}
  Estos datos se cambian en el archivo _config.yml, en la sección "profesora".
{% endcomment %}

# Contacto
{: .no_toc }

| Dato | Información |
|:-----|:------------|
| Profesora | {{ site.profesora.nombre }} |
| Correo | [{{ site.profesora.correo }}](mailto:{{ site.profesora.correo }}) |
| Horario de atención | {{ site.profesora.atencion }} |
| Lugar | {{ site.profesora.lugar }} |

## Antes de escribir

1. Revisa los [anuncios](announcements.md) y el [calendario](calendar.md).
2. En el asunto del correo indica tu **grado** y el tema.
3. Los padres o acudientes pueden solicitar cita por el mismo correo.
