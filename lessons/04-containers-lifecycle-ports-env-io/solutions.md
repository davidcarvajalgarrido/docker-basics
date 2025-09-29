# Lección 4 — Soluciones

## Ejercicio 1: Comandos propuestos

```bash
docker run -d --name web -p 8080:80 nginx:alpine
docker logs -f web

docker run -d --name cache redis:7-alpine
docker logs cache

docker run --name breve --rm alpine echo hola
docker inspect -f '{{.State.ExitCode}}' breve || true
```
