---
layout: default
title: 3. Imágenes en base64
parent: Decisiones
nav_order: 3
---

# Mandar las imágenes a Gemini en base64

**Estado:** aceptada · **Fecha:** 22/10/2026

## Contexto

El servicio de IA manda las imágenes de cada noticia a Gemini dentro del mismo pedido, codificadas en
base64, un formato que ocupa un 33 % más que el archivo original. Gemini también ofrece la Files API,
que permite subir el archivo primero y después referenciarlo.

## Opciones

Mandamos la misma foto de 146 KB cinco veces de cada forma. Los tiempos son la mediana:

| | Base64 en el pedido | Files API |
|---|--:|--:|
| Datos enviados | 195 KB | 147 KB |
| Tiempo total | 1,76 s | 4,22 s |
| Tokens del prompt | 1109 | 1109 |

## Decisión

Seguir con base64. Para una imagen que se usa una sola vez es unas 2,4 veces más rápido, y el costo del
modelo es el mismo. La Files API pierde tiempo en los pedidos adicionales de la subida.

El tamaño no es un problema: Gemini acepta pedidos de hasta 20 MB, y las 19 imágenes de la prueba de
concepto pesan 48 KB de mediana y 267 KB como máximo.

## Consecuencias

- Se analizan hasta 10 imágenes por noticia y hasta 14 MB en total. Las que exceden esos límites se
  omiten.
- Habría que revisar la decisión si empezamos a analizar videos o si la misma imagen se usa en varios
  pedidos. Estimamos que la Files API convendría a partir de unos cinco usos.

## Fuentes

- [Prueba comparativa (ai-report-service#11)](https://github.com/tpp-fiuba-g208/ai-report-service/issues/11)
