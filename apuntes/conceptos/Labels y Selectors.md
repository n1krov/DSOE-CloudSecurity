---
tipo: concepto
aliases: [Etiquetas, Labels, Selectors]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Labels y Selectors

Pares clave-valor (`Labels`) adjuntos a objetos de [[Kubernetes]] (como [[Pod|pods]]) y expresiones de consulta (`Selectors`) utilizadas por controladores y [[Service (Kubernetes)|servicios]] para identificar dinámicamente a qué recursos deben apuntar.

## Explicación
Dado que los pods nacen y mueren constantemente cambiando de IP, Kubernetes evita referencias rígidas por dirección IP. En su lugar, un Service o un Deployment declara un `selector` (por ejemplo, `app: simple-web`) que selecciona automáticamente todos los pods que porten esa etiqueta.

## Relaciones
- Utilizados por [[Service (Kubernetes)]]: permiten descubrir y balancear tráfico hacia un conjunto dinámico de [[Pod|pods]].
- Utilizados por [[Deployment]] y [[ReplicaSet]]: determinan qué pods pertenecen a un controlador determinado.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=5]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=53]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=65]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=66]]

> [!question]- ¿Por qué los Services seleccionan Pods mediante labels y selectors en lugar de usar sus IPs?
> Porque los pods son efímeros y reciben una IP distinta cada vez que se recrean; las etiquetas desacoplan el enrutamiento del ciclo de vida individual de cada pod.
