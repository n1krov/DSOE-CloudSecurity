---
tipo: concepto
aliases: [Service, Servicio Kubernetes, Servicios]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Service (Kubernetes)

Objeto REST de [[Kubernetes]] que ofrece una dirección IP virtual y un nombre DNS estables delante de un conjunto dinámico de [[Pod|pods]] seleccionados por [[Labels y Selectors]]. Balancea el tráfico entrante (RoundRobin por defecto) y permite exponer aplicaciones tanto de forma interna como hacia el exterior del clúster.

## Explicación
La Parte 2 de ED2 clasifica los cuatro tipos de `Service`:
- **ClusterIP:** expone el servicio solo dentro del clúster (tipo por defecto).
- **NodePort:** abre un puerto estático en cada nodo para recibir tráfico externo.
- **LoadBalancer:** aprovisiona un balanceador de carga externo en proveedores cloud.
- **ExternalName:** mapea el servicio a un nombre DNS externo mediante CNAME.

Las reglas de red que materializan un Service en cada nodo son mantenidas por `kube-proxy` (`iptables`).

## Relaciones
- Descubre [[Pod|pods]] vía [[Labels y Selectors]]: enruta peticiones aunque los pods se destruyan y recreen con nuevas IPs.
- Expone [[Deployment|deployments]]: publica aplicaciones replicadas dentro o fuera del clúster.
- Implementado en la [[Arquitectura de Kubernetes]] por `kube-proxy`: mantiene las reglas locales de redirección en cada *worker node*.
- Complementa [[Ingress]]: `Ingress` gestiona enrutamiento HTTP/HTTPS avanzado sobre servicios.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=51]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=53]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=54]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=57]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=59]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=63]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=64]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=65]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=72]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=75]]

> [!question]- ¿Qué diferencia a `ClusterIP`, `NodePort` y `LoadBalancer` en Kubernetes?
> `ClusterIP` solo es accesible dentro del clúster; `NodePort` abre un puerto en todos los nodos para tráfico externo; y `LoadBalancer` solicita un balanceador de carga gestionado al proveedor cloud delante del servicio.
