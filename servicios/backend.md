---
layout: default
title: Backend
parent: Servicios
nav_order: 2
---

# Backend

Coordina el proceso completo: recibe enlaces, pide la extracción y el análisis, guarda las fichas y las
sirve al frontend. Es el único componente que habla con todos los demás y el único que usa la base de
datos.

## Cómo procesa un enlace

1. Le pide al servicio de extracción el contenido del enlace. Si la extracción falla, anota el motivo y
   sigue con el próximo enlace.
2. Arma un único texto con el título, la bajada, el cuerpo, los tags y las categorías de la noticia.
3. Le manda ese texto y la lista de imágenes al servicio de IA, que devuelve la ficha.
4. Guarda la ficha como pendiente, junto con los datos de la noticia, y devuelve su identificador.

Los enlaces se procesan de a uno y la respuesta llega cuando terminan todos. Por eso un pedido puede
tardar varios minutos.

## API

| Endpoint | Qué hace |
|---|---|
| `POST /v1/process` | Procesa una lista de enlaces y devuelve, por cada uno, la ficha o los errores |
| `GET /v1/results` | Lista las fichas, con filtros y paginación. Por defecto, las pendientes |
| `GET /v1/results/{id}` | Devuelve una ficha |
| `PATCH /v1/results/{id}` | Cambia el estado de una ficha |
| `GET /v1/images/{storage_key}` | Devuelve una imagen del bucket |
| `GET /health` | Indica si el servicio está funcionando |

Una ficha puede estar pendiente (`pending`), aceptada (`accepted`) o rechazada (`rejected`), y siempre
puede volver a pendiente.

## Qué se guarda

- **De la noticia:** enlace, título, bajada, texto, tags, medios, fuente y fecha de publicación.
- **De la ficha:** todos sus campos, el análisis de las imágenes, y el modelo y la versión del prompt que
  la generaron.

Las imágenes quedan en el bucket; la base guarda solo la clave de cada una.

## A tener en cuenta

- Los enlaces que fallan no se guardan.
- Una noticia sin texto no genera ficha, aunque tenga imágenes. Tampoco una que supere los 50.000
  caracteres o los 50 medios.
- Si se procesa dos veces el mismo enlace, se guardan dos fichas.
- Todavía no hay migraciones: si cambia la estructura de la tabla, hay que recrear la base o modificarla
  a mano.
- Los filtros de provincia y localidad ignoran mayúsculas y minúsculas, pero no las tildes: `Cordoba` no
  encuentra `Córdoba`.
