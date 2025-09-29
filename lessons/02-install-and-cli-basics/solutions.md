# Lección 2 — Soluciones

## Ejercicio 1: Soluciones de comandos

```bash
# Verificación
docker version
docker info

# Hola Docker
docker run hello-world
docker run hello-world

# Interactivo efímero
docker run -it --rm alpine sh
uname -a
exit

# Gestión
docker run -d --name siesta alpine sleep 1000
docker ps
docker stop siesta
docker rm siesta
```
