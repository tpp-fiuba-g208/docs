---
layout: default
title: Tech stack
nav_order: 4
---

# Tech stack

## Servicios

El backend, la extracción y la IA comparten la misma base.

| Tecnología | Para qué la usamos |
|---|---|
| Python | Lenguaje de los tres servicios: 3.12 en backend y extracción, 3.14 en IA |
| FastAPI y Uvicorn | Exponer las API HTTP, con documentación interactiva generada desde el código |
| Pydantic | Validar los pedidos, la configuración y las respuestas de los modelos |

## Extracción

| Tecnología | Para qué la usamos |
|---|---|
| requests | Descargar páginas e imágenes |
| trafilatura | Separar el contenido de la noticia del resto de la página |
| Pillow | Validar, achicar y convertir imágenes |

## Inteligencia artificial

| Tecnología | Para qué la usamos |
|---|---|
| Ollama | Correr localmente el modelo de texto que genera la ficha |
| `gemma4:e4b` y `llama3.1:8b` | Modelos de texto, [según el hardware]({% link decisiones/0001-modelos-de-texto.md %}) |
| API de Gemini | Describir las imágenes, con `gemini-3.5-flash-lite` |

## Almacenamiento

| Tecnología | Para qué la usamos |
|---|---|
| SQLite | Guardar las fichas. Está previsto pasar a PostgreSQL para el despliegue compartido |
| SQLAlchemy | Acceder a la base desde el backend |
| Bucket en el sistema de archivos | Compartir las imágenes entre los servicios y conservarlas como evidencia |

## Frontend

| Tecnología | Para qué la usamos |
|---|---|
| React y TypeScript | Construir la interfaz |
| Vite | Servidor de desarrollo y build de producción |
| Design system propio | Componentes, colores e íconos. No usamos una librería de componentes externa |

## Infraestructura y calidad

| Tecnología | Para qué la usamos |
|---|---|
| Docker Compose | Levantar juntos los tres servicios y Ollama |
| GitHub Actions | Integración continua en extracción e IA, y publicación de este sitio |
| Ruff | Estilo y errores comunes en Python |
| mypy | Chequeo de tipos en el servicio de IA |
| pytest | Pruebas de backend e IA |
| Vitest y oxlint | Pruebas y estilo en el frontend |
| Just the Docs y Mermaid | Este sitio y sus diagramas |
