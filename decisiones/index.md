---
layout: default
title: Decisiones
nav_order: 5
has_toc: false
---

# Decisiones

Cada página registra una decisión de arquitectura (ADR): el contexto, las opciones que evaluamos, qué
elegimos y qué consecuencias tiene.

| N.º | Decisión | Estado | Fecha |
|---|---|---|---|
| 1 | [Usar dos modelos de texto según el hardware]({% link decisiones/0001-modelos-de-texto.md %}) | Aceptada | 26/12/2026 |
| 2 | [Avisar, no descartar, cuando una noticia no parece meteorológica]({% link decisiones/0002-noticias-no-meteorologicas.md %}) | Aceptada | 21/11/2026 |
| 3 | [Mandar las imágenes a Gemini en base64]({% link decisiones/0003-imagenes-en-base64.md %}) | Aceptada | 22/10/2026 |

Las fuentes de cada decisión enlazan a repositorios privados: para abrirlas hace falta acceso a la
organización.

## Cómo sumar una decisión

1. Copiar la última página de `decisiones/` con el número siguiente y completar las mismas secciones.
2. Agregarla a la tabla de arriba.
3. Si reemplaza a otra, no borrar la anterior: cambiar su estado a «Reemplazada por la N.º X».

El sitio es público: no incluir datos del SMN, credenciales ni configuración interna.
