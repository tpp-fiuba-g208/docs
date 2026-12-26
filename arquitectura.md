---
layout: default
title: Arquitectura
nav_order: 2
---

# Arquitectura

El sistema tiene cuatro componentes. El backend coordina: recibe el enlace, pide la extracción y el
análisis, y guarda el resultado.

```mermaid
flowchart TD
    usuario([Usuario]) --> frontend("<b>Frontend</b><br>carga y revisión")
    frontend <--> backend("<b>Backend</b><br>coordina el proceso")

    backend -->|1 · enlace| extraccion("<b>Extracción</b><br>obtiene texto e imágenes")
    backend -->|2 · noticia| ia("<b>IA</b><br>arma la ficha")
    backend -->|3 · ficha| base[("<b>Base de datos</b><br>fichas")]

    extraccion -->|guarda| bucket[("<b>Bucket</b><br>imágenes")]
    ia -->|lee| bucket

    subgraph modelos [Modelos]
        gemini("<b>Gemini</b><br>describe las imágenes")
        ollama("<b>Ollama</b><br>genera la ficha")
    end
    ia --> gemini
    ia --> ollama

    classDef usuario fill:#1d4f86,stroke:#1d4f86,color:#ffffff
    classDef datos fill:#ffffff,stroke:#7d8794
    classDef modelo fill:#ffffff,stroke:#1d4f86
    class usuario usuario
    class base,bucket datos
    class gemini,ollama modelo
```

La sección [Servicios]({% link servicios/index.md %}) explica cómo funciona cada uno por dentro.

## Recorrido de una noticia

1. El usuario carga un enlace en el frontend, que se lo manda al backend.
2. El servicio de extracción descarga la noticia, limpia el texto y guarda las imágenes en el bucket.
   Devuelve el contenido y la clave de cada imagen.
3. El servicio de IA lee las imágenes del bucket y se las manda juntas a Gemini, que describe lo que
   muestran.
4. Un segundo modelo, que corre localmente en Ollama, recibe el texto de la noticia y la descripción de
   las imágenes, y genera la ficha. Las imágenes solo complementan al texto: no se usan para la fecha ni
   el lugar y, si la noticia habla de viento pero en la foto parece haber granizo, el modelo tiene la
   indicación de quedarse con viento.
5. El backend guarda la ficha como pendiente, para que una persona la revise.

## Cuando algo falla

- **Falla un enlace:** se informa el motivo y los demás siguen su curso. No se guarda ninguna ficha
  para ese enlace.
- **No se puede descargar una imagen:** la ficha se genera igual, sin esa imagen.
- **Falla el análisis de imágenes:** no se genera la ficha.
- **El modelo devuelve una respuesta inválida:** el servicio de IA reintenta. Si sigue fallando, el
  enlace se informa como fallido.
