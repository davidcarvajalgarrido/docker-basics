# 04. Contenedores: ciclo de vida, logs, puertos, variables y E/S

- [Introducción](#introducción)
- [Ciclo de vida y estados](#ciclo-de-vida-y-estados)
- [Logs y diagnóstico rápido](#logs-y-diagnóstico-rápido)
- [Puertos y variables de entorno](#puertos-y-variables-de-entorno)
- [Entrada/salida y archivos](#entrada/salida-y-archivos)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Operamos contenedores de forma segura: entender estados, inspeccionar logs, exponer servicios, configurar variables y manejar la entrada/salida.

## Ciclo de vida y estados
Un contenedor nace con `docker run`, puede ejecutarse en primer plano o en background (`-d`), detenerse (`docker stop`) y eliminarse (`docker rm`). La inspección con `docker ps -a` y `docker inspect <id>` ayuda a entender su configuración efectiva. Nombrarlos (`--name`) facilita la gestión y los enlaces con otros servicios.

## Logs y diagnóstico rápido
Los logs son la primera ventana de observabilidad. `docker logs <name>` muestra la salida estándar del proceso; añade `-f` para seguir en tiempo real. Si el contenedor se detiene de inmediato, revisa logs y el código de salida (`docker inspect -f '{{.State.ExitCode}}' <name>`). Un contenedor que “no hace nada” termina: asegúrate de ejecutar un proceso que quede en primer plano.

## Puertos y variables de entorno
Para exponer un servicio hacia el host, mapea puertos con `-p host:container`. Las variables se inyectan con `-e` y son la vía preferida para parametrizar contenedores. Un ejemplo con nginx:
```bash
docker run -d --name web -p 8080:80 nginx:alpine
docker logs -f web
```
En bases de datos, variables como `POSTGRES_PASSWORD` o `MYSQL_ROOT_PASSWORD` inicializan credenciales; nunca las hardcodes en imágenes.

## Entrada/salida y archivos
Puedes pasar datos por stdin (`echo 'hi' | docker run -i ...`) o montar directorios (lo veremos en detalle con volúmenes). Recuerda: el sistema de archivos del contenedor es efímero salvo que utilices volúmenes o bind mounts. Planifica dónde persisten datos y cómo respaldarlos.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/engine/reference/commandline/" target="_blank">CLI: run, ps, logs, stop, rm</a>
- <a href="https://docs.docker.com/network/" target="_blank">Puertos y redes (Overview)</a>
