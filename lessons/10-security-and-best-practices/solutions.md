# Lección 10 — Soluciones

## Ejercicio 1: Snippets útiles

```dockerfile
RUN addgroup -S app && adduser -S app -G app
USER app
```
```bash
docker run --rm http-ok:1.0 id
docker image ls http-ok
```
