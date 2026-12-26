---
layout: default
title: Frontend
parent: Servicios
nav_order: 1
---

# Frontend

Es la interfaz web del sistema. Permite cargar el enlace de una noticia, consultar las fichas generadas
y ver el detalle de cada una. Solo se comunica con el backend.

## Cómo funciona

La aplicación tiene una única pantalla con tres partes.

**Panel de carga.** Se carga un enlace por vez. Mientras se analiza, el panel muestra el tiempo
transcurrido y el listado se puede seguir usando. Al terminar, la ficha se abre sola. Si algo falla, se
muestra el motivo y se puede reintentar. También quedan a mano los enlaces enviados en la sesión.

**Listado.** Muestra las fichas de la más nueva a la más vieja, en páginas. Por defecto aparecen las
pendientes, y se puede filtrar por estado, fecha del evento, provincia, localidad y fenómeno. Las fichas
sin fecha del evento no aparecen cuando se filtra por fecha.

**Detalle.** Reúne lo necesario para revisar una ficha:

- los datos que extrajo la IA, marcados como generados automáticamente;
- las imágenes de la noticia y lo que la IA vio en ellas;
- el texto original y el enlace a la fuente;
- el modelo y la versión del prompt que generaron la ficha.

Si la IA considera que la noticia no trata sobre un evento meteorológico, el detalle muestra un
[aviso]({% link decisiones/0002-noticias-no-meteorologicas.md %}).

## Estado actual

Los botones para validar, editar y descartar una ficha ya están en el detalle, pero todavía
deshabilitados. El backend ya permite cambiar el estado; falta conectarlo y sumar la edición.

## Cómo está organizado

| Carpeta | Contenido |
|---|---|
| `design-system/` | Colores, tipografía, íconos y componentes reutilizables |
| `api/` | Cliente HTTP y tipos de los datos que devuelve el backend |
| `features/` | Las partes de la pantalla: carga y resultados |

- El design system no conoce la API: recibe los datos listos para mostrar.
- Los tipos de la API son una copia manual de los del backend. Si cambian allá, hay que cambiarlos acá.
