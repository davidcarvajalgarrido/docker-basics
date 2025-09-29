# Lección 5 — Ejercicios

## Ejercicio 1: Tu primera imagen

1. Crea un `Dockerfile` para una app HTTP mínima (Node o Python) que responda “OK” en `/`.
2. Construye con `docker build -t http-ok:1.0 .` y arráncala mapeando `8081:3000` (o el puerto de tu app).

## Ejercicio 2: Prueba la caché

1. Modifica solo el código de la app y vuelve a construir. Observa qué capas se reutilizan.
