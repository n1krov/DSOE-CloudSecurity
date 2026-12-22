---
tipo: concepto
aliases: []
materia: [Kubernetes y Docker, Seguridad en APIs]
estado: por-repasar
---
# Dockerfile

Archivo de texto con instrucciones que describe cómo construir una [[Imagen de Docker]] a partir de un entorno base, dependencias y archivos de una aplicación. Es el punto de partida del flujo `Dockerfile → BUILD → Docker Image → RUN → Docker Container`.

## Explicación
En el módulo *Seguridad en APIs* (Clase 2, p. 13) aparece explícitamente en el diagrama del proceso de creación de un contenedor de Docker. En *Kubernetes y Docker*, el material muestra el comando `docker build` dentro del diagrama de arquitectura (p. 14), aunque no desarrolla la sintaxis interna de un Dockerfile.

> [!note] Agregado por el agente
> La referencia de ED2 Parte 1 se incluyó como nota aclaratoria para contextualizar el comando `docker build`; en ED4 sí figura de forma directa en el diagrama de la diapositiva 13.

## Relaciones
- Produce [[Imagen de Docker]]: al ejecutar `docker build`, las instrucciones del Dockerfile generan una imagen reutilizable.
- Parte del flujo de [[Docker]]: antecede a la ejecución de un [[Contenedor]].

## Fuentes
- [[2.- De arquitectura monolítica a microservicios.pdf#page=13]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=14]]

> [!question]- ¿Qué lugar ocupa el Dockerfile en el flujo de creación de un contenedor?
> Es la definición previa al comando `BUILD`, que lo transforma en una [[Imagen de Docker]]; luego `RUN` instancia el [[Contenedor]] desde esa imagen.
