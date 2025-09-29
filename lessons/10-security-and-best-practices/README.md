# 10. Seguridad y buenas prácticas básicas

- [Introducción](#introducción)
- [Imágenes mínimas y dependencia explícita](#imágenes-mínimas-y-dependencia-explícita)
- [Usuario no root](#usuario-no-root)
- [Escaneo y actualización](#escaneo-y-actualización)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Reducimos superficie de ataque: imágenes mínimas, usuario no root, escaneo de vulnerabilidades y actualización controlada.

## Imágenes mínimas y dependencia explícita
Menos es más: bases `-alpine` o distros mínimas reducen tamaño y CVEs potenciales. Instala solo lo imprescindible y limpia caches en la misma capa (`RUN apk add ... && rm -rf /var/cache/...`). Congela versiones y revisa periódicamente. Evita shells y utilidades innecesarias en producción.

## Usuario no root
Ejecutar como root dentro del contenedor expone riesgos. Crea un usuario específico y cambia con `USER`. Ejemplo:
```dockerfile
RUN addgroup -S app && adduser -S app -G app
USER app
```
Ajusta permisos de carpetas y puertos si es necesario. Comprueba en runtime con `id` que no eres root.

## Escaneo y actualización
Integra escaneo de vulnerabilidades durante el build y antes del push. Mantén un ciclo de actualización: reconstruye imágenes periódicamente para heredar parches de la base. Documenta cómo reproducir la build para auditorías.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/develop/dev-best-practices/" target="_blank">Buenas prácticas de imágenes</a>
- <a href="https://docs.docker.com/engine/security/" target="_blank">User namespaces / rootless (overview)</a>
