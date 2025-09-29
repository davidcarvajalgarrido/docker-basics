# Lección 4 — Ejercicios

## Ejercicio 1: Servicio web local

1. Ejecuta `nginx` en segundo plano mapeando `8080:80`.
2. Verifica logs y accede desde el navegador a `http://localhost:8080`.

## Ejercicio 2: Variables de entorno

1. Arranca `redis` definiendo `--name cache` y una variable `ALLOW_EMPTY_PASSWORD=yes` (imagen bitnami/redis o redis oficial según notes locales).
2. Comprueba con `docker logs cache` que arrancó correctamente.

## Ejercicio 3: Diagnóstico de salida

1. Lanza un contenedor que termine enseguida (`alpine echo hola`) y consulta su `ExitCode`.
