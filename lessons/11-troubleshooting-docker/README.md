# 11. Solución de problemas: inspección, exec, recursos, limpieza y diagnósticos

- [Introducción](#introducción)
- [Método de diagnóstico](#método-de-diagnóstico)
- [Herramientas clave](#herramientas-clave)
- [Patrones de error comunes](#patrones-de-error-comunes)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Desarrollamos un método sistemático para diagnosticar fallos y recuperar entornos, sin perder tiempo ni datos.

## Método de diagnóstico
Empieza por lo observable: `docker ps` y `docker logs`. Si el proceso cae, mira el código de salida y la configuración efectiva con `docker inspect`. Reproduce el fallo minimizando variables: arranca la imagen con el comando por defecto, luego añade variables y montajes uno a uno hasta aislar la causa.

## Herramientas clave
`docker exec -it <name> sh` abre una shell dentro del contenedor (si existe). `docker stats` muestra consumo de CPU y memoria en tiempo real; límites mal ajustados pueden matar procesos (OOMKilled). Para limpiar artefactos, `docker system df` y `docker system prune` ayudan, pero úsalo con cuidado: podrías borrar capas necesarias.

## Patrones de error comunes
Errores de permisos en bind mounts (UID/GID), puertos ocupados, variables mal definidas o diferencias entre entornos (Windows vs. Linux path). Documenta en el repositorio un “playbook” de comandos de verificación para tu equipo.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/engine/reference/commandline/" target="_blank">CLI: inspect, logs, exec, stats, system</a>
