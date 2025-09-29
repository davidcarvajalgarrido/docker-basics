# 09. Publicación y distribución: Docker Hub, tags, versiones y credenciales

- [Introducción](#introducción)
- [Estrategia de etiquetado](#estrategia-de-etiquetado)
- [Autenticación y push](#autenticación-y-push)
- [Automatización básica](#automatización-básica)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Aprendemos a etiquetar, autenticar y publicar imágenes en un registro, manteniendo una estrategia de versiones clara.

## Estrategia de etiquetado
Usa etiquetas semánticas (p. ej., `1.2.0`) y, opcionalmente, un alias estable (`1.2`, `1`, `latest`) si mantienes compatibilidad. Incluye metadatos de build (labels) y fija la plataforma si compilas multi-arch. Evita sobrescribir tags sin control: dificulta auditoría.

## Autenticación y push
Etiqueta tu imagen con el namespace de tu cuenta u organización y haz login:
```bash
docker tag http-ok:1.0 usuario/http-ok:1.0
docker login
docker push usuario/http-ok:1.0
```
Revisa las políticas de tokens y usa credenciales de solo push en CI/CD. En repos privados, valida los permisos de lectura para despliegues.

## Automatización básica
En pipelines, combina `docker build`, `docker tag` y `docker push`, almacenando credenciales en secreto. Considera firmar imágenes (cosign) o usar contenido verificado cuando esté disponible.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://hub.docker.com/" target="_blank">Docker Hub</a>
- <a href="https://docs.docker.com/engine/reference/commandline/" target="_blank">Docker Login / Push / Tag</a>
