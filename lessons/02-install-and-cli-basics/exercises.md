# Lección 2 — Ejercicios

## Ejercicio 1: Verifica tu entorno

1. Ejecuta `docker version` y confirma que hay secciones de Client y Server.
2. Lista información del sistema con `docker info`.

## Ejercicio 2: Hola Docker

1. Ejecuta `docker run hello-world` y observa el flujo de descarga y ejecución.
2. Vuelve a ejecutarlo y nota que ya no descarga la imagen.

## Ejercicio 3: Sesión interactiva efímera

1. Arranca `alpine` en modo interactivo con `-it` y `--rm`.
2. Dentro del contenedor, ejecuta `uname -a` y `exit` para salir.

## Ejercicio 4: Gestión básica

1. Lanza `alpine` en segundo plano `-d` corriendo `sleep 1000`.
2. Comprueba con `docker ps`, detén con `docker stop`, elimina con `docker rm`.
