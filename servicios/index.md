---
layout: default
title: Servicios
nav_order: 3
has_toc: false
---

# Servicios

El sistema se divide en cuatro componentes, cada uno en su propio repositorio. Se comunican por HTTP y
se pueden cambiar por separado mientras respeten el formato de los datos que intercambian.

| Componente | Responsabilidad |
|---|---|
| [Frontend]({% link servicios/frontend.md %}) | Cargar enlaces, consultar las fichas con filtros y ver cada una con su evidencia |
| [Backend]({% link servicios/backend.md %}) | Coordinar los otros servicios, guardar las fichas y servirlas al frontend junto con sus imágenes |
| [Extracción]({% link servicios/extraccion.md %}) | Obtener el texto, la fecha de publicación y las imágenes a partir de un enlace |
| [IA]({% link servicios/ia.md %}) | Convertir ese contenido en una ficha estructurada |

Para ver cómo se conectan, está la página de [Arquitectura]({% link arquitectura.md %}).
