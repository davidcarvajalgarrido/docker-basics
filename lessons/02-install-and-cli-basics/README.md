# 02. Instalación y primeros pasos con la CLI

- [Introducción](#introducción)
- [Comprobación de instalación](#comprobación-de-instalación)
- [Primer contenedor y ciclo básico](#primer-contenedor-y-ciclo-básico)
- [Listado y limpieza](#listado-y-limpieza)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Verificamos la instalación y practicamos los comandos esenciales para listar, ejecutar, detener y eliminar contenedores.

## Comprobación de instalación
Tras instalar Docker Desktop o Docker Engine, valida que la CLI puede hablar con el daemon. Los comandos `docker version` y `docker info` confirman compatibilidad de cliente/servidor y muestran detalles del sistema (drivers, almacén de imágenes, redes disponibles). Si `Server` no aparece, el daemon no está corriendo y conviene revisar la instalación o permisos.

Ejecuta:
```bash
docker version
docker info
```
Si la salida indica errores de conexión (por ejemplo, permisos de socket en Linux), arranca el servicio o añade tu usuario al grupo `docker` según la guía oficial.

## Primer contenedor y ciclo básico
El comando `docker run` crea y arranca un contenedor a partir de una imagen. Si la imagen no existe localmente, Docker la descarga. En ejecución, el contenedor aparece en `docker ps`; si termina, pasa a `docker ps -a`. Practica con una imagen pequeña como `hello-world` o `alpine`:
```bash
docker run hello-world
docker run -it --rm alpine sh
```
El flag `-it` adjunta terminal interactivo; `--rm` elimina el contenedor al salir, útil para pruebas. Para detener procesos en segundo plano, usa `docker stop <id>` y, si necesitas liberar artefactos, `docker rm <id>`.

## Listado y limpieza
Con el tiempo acumularás contenedores e imágenes. `docker ps` lista contenedores en ejecución; `docker ps -a` incluye los finalizados. Para borrar contenedores detenidos: `docker rm`. La eliminación de imágenes (`docker rmi`) requiere que no estén en uso por ningún contenedor. En fases iniciales, conviene revisar qué eliminas para no volver a descargar innecesariamente.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/get-docker/" target="_blank">Get Docker</a>
- <a href="https://docs.docker.com/engine/reference/commandline/" target="_blank">CLI Reference</a>
