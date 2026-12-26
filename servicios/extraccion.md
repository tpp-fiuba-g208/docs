---
layout: default
title: Extracción
parent: Servicios
nav_order: 3
---

# Servicio de extracción

Recibe enlaces y devuelve, por cada uno, el contenido limpio de la noticia: título, bajada, texto, fecha
de publicación, tags, categorías e imágenes. No interpreta el contenido; de eso se ocupa el
[servicio de IA]({% link servicios/ia.md %}).

Admite notas de portales de noticias y publicaciones de Facebook. Esta página detalla el recorrido de las
notas de portales.

## Cómo procesa una nota

1. **Descarga la página.** Si hay un fallo transitorio, como un corte de conexión o un servidor
   saturado, reintenta hasta dos veces con una espera creciente.
2. **Extrae el contenido.** Separa la noticia del resto de la página y descarta las tarjetas de notas
   recomendadas y las frases como «Leé también» o «Suscribite».
3. **Normaliza la fecha de publicación.** La pasa a la hora de Argentina. Si no la puede interpretar, la
   deja vacía y agrega un aviso.
4. **Procesa las imágenes.** Descarga la principal y las del cuerpo, comprueba que sean válidas y achica
   las muy grandes.
5. **Guarda las imágenes en el bucket.** El nombre de cada archivo se calcula a partir de su contenido,
   así que una misma imagen no se guarda dos veces.

## API

| Endpoint | Qué hace |
|---|---|
| `POST /v1/extractions` | Recibe hasta 50 enlaces y devuelve un resultado por cada uno, en el mismo orden |
| `GET /health` | Indica si el servicio está funcionando |

Cada resultado indica si la extracción salió bien (`ok`) o falló (`failed`), con la lista de errores o
avisos.

## Límites por defecto

| Límite | Valor |
|---|--:|
| Tamaño de la página | 5 MB |
| Imágenes por enlace | 10 |
| Tamaño de cada imagen | 5 MB |
| Resolución original | 20 megapíxeles |
| Lado máximo al guardar | 1536 píxeles |

## A tener en cuenta

- Un enlace que falla no interrumpe a los demás.
- Si una imagen no se puede descargar, la noticia se devuelve igual, con un aviso.
- El bucket no se limpia solo: las imágenes quedan hasta que alguien las borre.

## Cómo está organizado

Cada herramienta externa está detrás de una interfaz propia. Para reemplazar una alcanza con escribir
otra implementación y elegirla al arrancar el servicio, sin tocar el resto del código.
