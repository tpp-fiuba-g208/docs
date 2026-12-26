---
layout: default
title: 2. Noticias no meteorológicas
parent: Decisiones
nav_order: 2
---

# Avisar, no descartar, cuando una noticia no parece meteorológica

**Estado:** aceptada · **Fecha:** 21/11/2026

## Contexto

Si alguien cargaba el enlace de una noticia de otro tema, el modelo completaba la ficha igual:
inventaba un fenómeno o ponía «otro». El resultado se guardaba como cualquier otro y nada le avisaba a
quien revisaba.

## Opciones

- **Descartar la noticia** y devolver un error. Mantiene limpio el listado, pero si el modelo se
  equivoca se pierde un evento real. Fue la propuesta inicial.
- **Guardarla y mostrar un aviso.** Pueden quedar fichas que no corresponden, pero una persona decide.

## Decisión

Guardar la ficha y mostrar un aviso en el detalle. Perder una noticia meteorológica es peor que revisar
una que no lo es.

La ficha incluye un campo que indica si la noticia trata sobre un evento meteorológico
(`is_weather_event`). Por el mismo criterio, el prompt le pide al modelo que ante la duda responda que
sí.

## Consecuencias

- Las noticias de otros temas aparecen en el listado de pendientes hasta que alguien las rechaza.
- El aviso se ve en el detalle de la ficha, no en el listado.
- La misma noticia puede dar resultados distintos entre corridas, porque el modelo no es determinista.

Lo probamos con nueve noticias. Las de deportes, política y espectáculos quedaron marcadas como no
meteorológicas; las de granizo, viento, ola de calor, inundación y nevada, como meteorológicas.

## Fuentes

- [Discusión y cambio de enfoque (ai-report-service#15)](https://github.com/tpp-fiuba-g208/ai-report-service/issues/15)
- Implementación: [ai-report-service#16](https://github.com/tpp-fiuba-g208/ai-report-service/pull/16),
  [backend#11](https://github.com/tpp-fiuba-g208/backend/pull/11) y
  [frontend#8](https://github.com/tpp-fiuba-g208/frontend/pull/8)
