# Lección 10 — Ejercicios

## Ejercicio 1: No root por defecto

1. Modifica tu Dockerfile para crear un usuario `app` y usar `USER app`.
2. Verifica con `docker run` y `id` que el proceso no es root.

## Ejercicio 2: Reducir tamaño

1. Cambia la base a `-alpine` y mide `docker image ls` antes y después.
