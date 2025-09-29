# 03. Imágenes: búsqueda, descarga y gestión. Capas y caché

- [Introducción](#introducción)
- [Búsqueda y confianza](#búsqueda-y-confianza)
- [Gestión local de imágenes](#gestión-local-de-imágenes)
- [Capas y caché](#capas-y-caché)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Aprendemos a encontrar imágenes confiables, gestionarlas localmente y entender la lógica de capas y caché que acelera las construcciones.

## Búsqueda y confianza
El primer criterio al elegir una imagen es su procedencia. Las **Official Images** y las de editores verificados en Docker Hub reducen riesgos. Revisa la descripción, etiquetas disponibles (tags) y política de actualización. Evita `latest` en producción: es ambiguo y dificulta reproducir estados.

Para explorar y seleccionar, usa el sitio de Docker Hub y fija un tag concreto, por ejemplo `node:20-alpine` o `postgres:16`.

## Gestión local de imágenes
Usa `docker pull` para descargar, `docker images` para listar y `docker rmi` para eliminar. Recuerda que no puedes borrar una imagen si existe un contenedor que la usa. Para liberar espacio, también puedes purgar capas no referenciadas con `docker image prune`, aunque conviene entender qué se elimina para no penalizar builds futuros.

Ejemplo:
```bash
docker pull alpine:3.19
docker images
docker rmi alpine:3.19
```

## Capas y caché
Una imagen se compone de capas inmutables apiladas. Cuando construyes o descargas, Docker reutiliza capas idénticas, acelerando la operación. Esta caché es determinista: si el contenido de una instrucción cambia, se invalida desde ese punto en adelante. Entender esto será clave al escribir Dockerfiles eficientes y ordenados.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://hub.docker.com/" target="_blank">Docker Hub</a>
- <a href="https://docs.docker.com/get-started/overview/" target="_blank">Imágenes y capas (Overview)</a>
- <a href="https://docs.docker.com/engine/reference/commandline/" target="_blank">CLI: images, pull, rmi</a>
