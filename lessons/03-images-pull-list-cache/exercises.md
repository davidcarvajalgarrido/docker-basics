# Lección 3 — Ejercicios

## Ejercicio 1: Explora imágenes

1. Localiza en Docker Hub una imagen official de `nginx` y anota un tag estable.
2. Descárgala con `docker pull nginx:<tag>` y verifica con `docker images`.

## Ejercicio 2: Prueba la caché

1. Descarga `alpine:3.19` dos veces y observa que la segunda no baja capas.

## Ejercicio 3: Limpieza segura

1. Elimina una imagen no usada con `docker rmi` y valida el espacio con `docker images`.
