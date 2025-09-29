# 01. Qué es Docker: contenedores vs. máquinas virtuales, casos de uso y ecosistema

- [Introducción](#introducción)
- [Problema y propuesta de valor](#problema-y-propuesta-de-valor)
- [Contenedores vs. máquinas virtuales](#contenedores-vs-máquinas-virtuales)
- [Ecosistema Docker](#ecosistema-docker)
- [Casos de uso habituales](#casos-de-uso-habituales)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
En esta lección situamos Docker en el mapa: qué problema resuelve, en qué se diferencia de las máquinas virtuales y cómo encaja su ecosistema de herramientas.

## Problema y propuesta de valor
Antes de aprender comandos, conviene entender el “por qué”. Desplegar software en diferentes equipos suele romperse por pequeñas diferencias de entorno: versiones de librerías, sistema operativo o variables de configuración. Docker propone encapsular aplicación y dependencias en una imagen inmutable que, al ejecutarse, crea un contenedor aislado y reproducible. El objetivo no es simular una máquina completa, sino empaquetar lo justo para que tu proceso arranque igual en cualquier host con Docker.

Este aislamiento favorece la portabilidad (desarrollas en tu equipo, despliegas en CI/CD o en producción sin sorpresas) y acelera los ciclos de desarrollo: crear y destruir entornos es barato y rápido. La contrapartida es que hay que comprender bien cómo persisten los datos, cómo se exponen puertos y cómo se gestionan credenciales, porque el contenedor por defecto es efímero.

## Contenedores vs. máquinas virtuales
Una máquina virtual virtualiza hardware y ejecuta un sistema operativo completo; un contenedor comparte el kernel del host y aísla procesos mediante namespaces y cgroups. Por eso, un contenedor arranca en segundos y consume menos recursos, a costa de no ofrecer el mismo aislamiento que un hipervisor. Para una base de datos de pruebas o un microservicio, un contenedor es ideal; para emular arquitecturas de CPU o aislar kernels distintos, una VM puede ser más adecuada.

En la práctica, las organizaciones combinan ambos: VMs como sustrato (cloud o on-prem) y contenedores para empaquetar y operar servicios. Entender esta capa de abstracción explica la rapidez de “docker run” frente a iniciar una VM completa y también por qué la seguridad requiere buenas prácticas específicas (usuarios no root, imágenes mínimas, escaneo de vulnerabilidades).

## Ecosistema Docker
Docker no es solo el motor de contenedores. El ecosistema incluye el Engine (daemon y CLI), el formato de imágenes, Docker Hub como registro público, Docker Build para construir imágenes a partir de un Dockerfile y Docker Compose para definir aplicaciones multi-contenedor. A esto se suman redes, volúmenes y la integración con pipelines de CI/CD.

Un flujo típico es: escoger base “official”, escribir un Dockerfile declarando dependencias y comandos, construir la imagen, etiquetarla y publicarla en un registro. Después, con Compose, levantar servicios conectados por redes lógicas y con volúmenes para la persistencia, reproduciendo localmente un escenario cercano a producción.

## Casos de uso habituales
Para desarrollo, Docker permite levantar dependencias (bases de datos, colas, proxies) con un comando y sin “ensuciar” tu máquina. En pruebas, el aislamiento evita interferencias entre suites y versiones. En despliegue, las imágenes versionadas aportan repetibilidad y retrocesos más seguros. También es útil para formación: cada alumno ejecuta el mismo entorno, evitando variabilidad.

Como regla de oro, piensa en contenedores para procesos (un servicio por contenedor, preferiblemente) y en Compose para la aplicación completa. No conviertas contenedores en VMs “generalistas”: cuanto más pequeña y específica sea la imagen, más fácil será mantenerla y securizarla.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/get-started/" target="_blank">Get Started</a>
- <a href="https://docs.docker.com/get-started/overview/" target="_blank">Docker Overview</a>
