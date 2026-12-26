---
layout: default
title: IA
parent: Servicios
nav_order: 4
---

# Servicio de IA

Recibe el texto de una noticia y sus imágenes, y devuelve una ficha estructurada. Usa dos modelos: uno
describe las imágenes y otro escribe la ficha.

## Cómo genera una ficha

```mermaid
flowchart TD
    imagenes([Imágenes]) --> gemini("<b>Gemini</b><br>describe lo que se ve")
    texto([Texto de la noticia]) --> ollama("<b>Modelo en Ollama</b><br>completa la ficha")
    gemini -->|descripción| ollama
    ollama --> valida{"¿Es válida?"}
    valida -->|sí| ficha([Ficha])
    valida -->|no: reintenta| ollama

    classDef dato fill:#1d4f86,stroke:#1d4f86,color:#ffffff
    class imagenes,texto,ficha dato
```

1. Si la noticia tiene imágenes, las lee del bucket y las manda todas juntas a Gemini, que devuelve una
   única descripción: fenómenos, daños y textos visibles.
2. El modelo de texto recibe la noticia y esa descripción, y completa los campos de la ficha.
3. El servicio comprueba que la respuesta tenga el formato esperado. Si no, vuelve a intentarlo: hasta
   tres intentos en total. Lo mismo vale para la respuesta de Gemini.

## La ficha

| Campo | Cómo se completa |
|---|---|
| Fecha del evento | Solo si la noticia dice día, mes y año. «Ayer» o «el martes» no alcanzan |
| Localidad y provincia | Solo si están claras en el texto |
| Fenómeno | El principal, elegido de una lista cerrada |
| Impactos | Daños, evacuados, cortes de luz y otras consecuencias reportadas |
| Resumen | Una o dos oraciones |
| ¿Es un evento meteorológico? | Ante la duda, sí. [Ver la decisión]({% link decisiones/0002-noticias-no-meteorologicas.md %}) |

El modelo tiene la indicación de no completar datos por su cuenta: lo que no está en la noticia queda
vacío. Las imágenes solo ayudan con el fenómeno, los impactos y el resumen.

La lista de fenómenos es provisoria: granizo, lluvia intensa, viento fuerte, tormenta eléctrica, nieve,
inundación, tornado, calor extremo, helada, tormenta de tierra, sismo y otro.

## API

| Endpoint | Qué hace |
|---|---|
| `POST /v1/reports` | Recibe una noticia y devuelve su ficha |
| `GET /health` | Indica si el servicio está funcionando. No consulta a los modelos |

| Error | Cuándo |
|---|---|
| `422` | El pedido es inválido o una imagen no está en el bucket |
| `502` | Un modelo siguió dando respuestas inválidas después de los reintentos |
| `503` | Un modelo no está disponible. Se puede volver a intentar más tarde |

Si falla el análisis de las imágenes, no se genera la ficha.

## Trazabilidad

Cada ficha registra qué modelo y qué versión del prompt la generaron. Por eso un prompt no se edita: se
crea una versión nueva y la anterior se conserva.

## Cómo está organizado

El servicio no depende de un modelo en particular. El modelo de texto, el de imágenes, los prompts y el
almacenamiento están detrás de interfaces:

- **Otro modelo de Ollama:** se cambia en la configuración.
- **Otro proveedor:** se escribe una clase que implemente la interfaz y se registra al arrancar.

## Decisiones relacionadas

- [Usar dos modelos de texto según el hardware]({% link decisiones/0001-modelos-de-texto.md %})
- [Avisar, no descartar, cuando una noticia no parece meteorológica]({% link decisiones/0002-noticias-no-meteorologicas.md %})
- [Mandar las imágenes a Gemini en base64]({% link decisiones/0003-imagenes-en-base64.md %})
