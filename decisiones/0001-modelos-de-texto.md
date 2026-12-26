---
layout: default
title: 1. Modelos de texto
parent: Decisiones
nav_order: 1
---

# Usar dos modelos de texto según el hardware

**Estado:** aceptada · **Fecha:** 26/12/2026

## Contexto

El servicio de IA genera cada ficha con un modelo open source que corre localmente en Ollama. Hay que
elegir uno que entre en los recursos disponibles y responda rápido sin sacrificar calidad.

En octubre de 2026 comparamos ocho modelos, en GPU y en CPU, con y sin razonamiento. La calidad es el
promedio de seis campos de la ficha y el tiempo es por noticia.

## Opciones

Estos son los cuatro modelos con mejor puntaje:

| Modelo | Con GPU | Sin GPU | VRAM en GPU | RAM en CPU |
|---|---|---|--:|--:|
| `gemma4:e4b` con razonamiento | 91 % · 12,6 s | 90 % · 40,7 s | 5,3 GB | 7,9 GB |
| `gemma4:e4b` sin razonamiento | 73 % · 1,5 s | 81 % · 5,3 s | 5,3 GB | 7,9 GB |
| `llama3.1:8b` (no razona) | 86-89 % · 2,5 s | 86-87 % · 13,5 s | 6,2 GB | 6,4 GB |
| `gemma4:12b` con razonamiento | 93 % · 27,8 s | 92 % · 125,3 s | 9,6 GB | 10,8 GB |
| `gemma4:12b` sin razonamiento | 88 % · 3,1 s | 90 % · 13,6 s | 9,6 GB | 10,8 GB |
| `gpt-oss:20b` (siempre razona) | 92-97 % · 12,7-16,4 s | 94-95 % · 58,4-77,2 s | 13,3 GB | 13,5-14,4 GB |

## Decisión

- **Con GPU:** `gemma4:e4b`, con razonamiento.
- **Sin GPU:** `llama3.1:8b`.

`gemma4:e4b` es el que menos VRAM ocupa de los cuatro y queda a dos puntos de `gemma4:12b` con
razonamiento, en menos de la mitad del tiempo. Sin GPU tarda 41 segundos por noticia, y ahí conviene
`llama3.1:8b`, que baja a 13,5 con unos puntos menos de calidad.

Descartamos `gemma4:12b` y `gpt-oss:20b` por la memoria que necesitan. Si hay unos 10 GB disponibles,
`gemma4:12b` sin razonamiento es la primera alternativa a evaluar: tiene una calidad parecida y tarda
3 segundos con GPU y 14 sin ella.

## Consecuencias

- El modelo se elige por configuración en cada ambiente, sin cambiar código. El valor por defecto es
  `llama3.1:8b`.
- **No hay que desactivar el razonamiento de `gemma4:e4b`.** Sin él inventa fechas y clasifica mal los
  fenómenos.
- `llama3.1:8b` omite impactos con frecuencia. La revisión humana tiene que prestarles atención.
- La evidencia es limitada: cinco noticias, un solo juez y la primera versión del prompt, que después
  cambió. Conviene repetir la medición con más noticias y el prompt actual.

## Fuentes

- [Benchmark de modelos (ai-report-service#2)](https://github.com/tpp-fiuba-g208/ai-report-service/pull/2)
