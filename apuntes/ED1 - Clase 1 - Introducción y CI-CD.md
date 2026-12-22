---
tipo: apunte
materia: Fundamentos de DevSecOps
fuente: "[[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf]]"
---
# ED1 — Clase 1: Introducción y CI/CD

Docente: Martín Ambort (`@mambort2014`) · Ekoparty Hackademy (diapositivas 1–2).

## Ideas principales

- Las empresas despliegan código cada vez más rápido y con mayor frecuencia, lo que acelera la tasa de vulnerabilidades; la seguridad debe integrarse como componente estratégico dentro de DevOps para aumentar la productividad, reducir el riesgo y optimizar costos (`[[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=4]]`).
- [[CI-CD]] constituye la columna vertebral del entorno moderno de DevOps y [[DevSecOps]] (diapositiva 6).
- [[Integración Continua]] (CI) consiste en integrar código en un repositorio compartido varias veces al día y verificar cada cambio mediante una compilación automatizada (diapositivas 8–10).
- [[Entrega Continua]] (CD) extiende la CI asegurando que cada cambio sea liberable en todo momento, con el paso a producción realizado de forma **manual** (diapositivas 11–12).
- [[Despliegue Continuo]] (CD) automatiza también el paso a producción de todo cambio que supera las pruebas automatizadas (diapositiva 13).
- No existe una única implementación canónica de un pipeline de [[CI-CD]]: cada equipo selecciona las herramientas según sus necesidades y tamaño organizacional (diapositivas 15–16).

## Desarrollo

### Objetivo y contexto de la materia

A medida que las organizaciones impulsan el código con mayor velocidad y frecuencia, la tasa de vulnerabilidades en los sistemas se acelera. Frente a la exigencia de hacer más con menos, DevOps demuestra un gran valor comercial, pero la seguridad debe integrarse como componente integral de la estrategia (`[[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=4]]`).

La materia aborda cómo [[DevSecOps]] potencia el valor comercial de DevOps, habilita al negocio y respalda la transformación organizacional con tres objetivos finales:
1. Aumentar la productividad.
2. Reducir el riesgo.
3. Optimizar el costo en la organización.

Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=4]] (diapositiva 4).

### Contexto de CI/CD

Tanto CI como CD forman la columna vertebral de los entornos modernos de DevOps y [[DevSecOps]]. Cuando la comunidad discute sobre [[CI-CD]] y vanguardia, el foco ya no está en su importancia —que se da por sentada—, sino en los detalles de implementación del pipeline (diapositiva 6).

![[ed1-c1-p06-curva-adopcion-infoq.png]]
Curva de adopción tecnológica (Innovators, Early Adopters, Chasm, Early Majority, Late Majority) presentada para ilustrar la madurez de tendencias de arquitectura y desarrollo moderno (incluyendo [[Microservicios]] en *Late Majority* junto con DDD, BDD, TDD y REST).
Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=6]] (diapositiva 6).

> [!note] Agregado por el agente
> El texto de la diapositiva 6 afirma que en el informe de tendencias de InfoQ sobre DevOps aparecen cuatro temas de CI/CD en *early* y *late majority* (más un quinto sobre código frente a configuración en el pipeline de CD). Sin embargo, el gráfico incrustado en la diapositiva muestra en realidad tendencias de **arquitectura y desarrollo de software** (Blockchain, Service meshes, HTTP/3, Serverless, GraphQL, Event-Driven Architecture, Microservices, DDD, BDD, TDD, REST) y no enumera explícitamente temas de CI/CD.

![[ed1-c1-p07-flujo-ci-cd-deployment.png]]
Panorama de las tres etapas encadenadas del flujo [[CI-CD]]: **[[Integración Continua]]** (repositorio/control de versiones y automatización de compilación y pruebas), **[[Entrega Continua]]** (automatización de *release*, almacenamiento de artefactos y despliegue en entornos) y **[[Despliegue Continuo]]** (promoción automatizada a producción en entornos *on-prem*, nube pública o híbrida).
Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=7]] (diapositiva 7).

### Integración Continua (CI)

El término proviene de **ThoughtWorks**. La definición oficial citada en clase establece:

> «La integración continua (CI) es una práctica de desarrollo que requiere que los desarrolladores integren el código en un repositorio compartido varias veces al día. Cada registro se verifica luego mediante una compilación automatizada, lo que permite a los equipos detectar problemas en una etapa temprana.»

Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=8]] (diapositiva 8).

**Prácticas que respaldan la [[Integración Continua]]** (diapositiva 9):
- Mantener un repositorio fuente único.
- Automatizar el *build* (compilación).
- Mantener un *build* optimizado que se construya rápidamente.
- Revisar los *logs* y prestar atención a la salida (*output*) del pipeline.

**Flujo de trabajo paso a paso** (diapositiva 10):
1. Los desarrolladores validan el código en su espacio de trabajo (IDE).
2. Al terminar, hacen *push* de los cambios al repositorio compartido.
3. El servidor de CI supervisa el repositorio y detecta los cambios.
4. El servidor de CI ejecuta el *build* y corre las pruebas de integración.
5. El servidor de CI libera artefactos desplegables para pruebas y posterior despliegue.
6. El pipeline alerta si ocurre algún error en la etapa de *build*.

### Entrega Continua (CD)

La entrega de software suele ser un proceso lento, riesgoso y doloroso. La [[Entrega Continua]] (*Continuous Delivery*) permite a las organizaciones lanzar versiones confiables y de bajo riesgo, adaptando el software con rapidez a los comentarios de los usuarios, cambios del mercado o estrategia comercial. Pruebas, soporte, desarrollo y operaciones trabajan en conjunto como equipo de entrega (diapositiva 11).

El concepto fue descrito originalmente en el libro homónimo *Continuous Delivery* (2010) (diapositiva 12). Su objetivo es «hacer que los lanzamientos sean aburridos», asegurando que cada cambio en el sistema sea liberable con solo presionar un botón.

![[ed1-c1-p11-ciclo-entrega-continua.png]]
Ciclo de la [[Entrega Continua]] con sus cinco fases encadenadas: *Develop* → *Build* → *Test* → *Deploy* → *Release*.
Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=11]] (diapositiva 11).

**Etapas abarcadas por la [[Entrega Continua]]** (diapositiva 12):
- **Control de cambios (*Source Control*):** *commits* que se suben al repositorio.
- **Construcción y pruebas (*Build and Tests*):** compilaciones, copiado de archivos, creación de esquemas de bases de datos, etc., seguidos de pruebas unitarias.
- **Puesta en escena (*Staging*):** despliegue de la versión en un ambiente aislado.
- **Producción (*Production*):** esta etapa se realiza de forma **manual**.

### Despliegue Continuo (CD)

El [[Despliegue Continuo]] (*Continuous Deployment*) es el paso siguiente a la [[Entrega Continua]]: cada cambio que supera las pruebas automatizadas se despliega **automáticamente** en producción, lo que permite múltiples despliegues diarios (diapositiva 13).

> [!note] Agregado por el agente
> En la diapositiva 13 el título figura con un error de concordancia: «Despliegue Continua (CD)». La forma correcta es «Despliegue Continuo».

Debería ser el objetivo de la mayoría de las empresas que no estén limitadas por requisitos regulatorios u otros factores; la decisión debe basarse en las necesidades del negocio y no en limitaciones de TI (diapositiva 13).

| Característica | [[Entrega Continua]] | [[Despliegue Continuo]] |
|---|---|---|
| Frecuencia de actualización | Casi constante (siempre liberable) | Cada cambio aprobado se libera |
| Paso a producción | **Manual** (aprobación humana) | **Automático** |
| Restricciones regulatorias | Permite puntos de control humanos | Puede estar limitado por regulación |

Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=13]] (diapositiva 13).

![[ed1-c1-p13-delivery-vs-deployment.png]]
Comparativa entre [[Entrega Continua]] (*Continuous Delivery*) y [[Despliegue Continuo]] (*Continuous Deployment*): ambas automatizan desde *Dev* hasta *Acceptance Test*, pero difieren en la transición final hacia *Production* (**Manual** vs. **AUTO**).
Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=13]] (diapositiva 13).

### ¿Por qué aplicar CI/CD?

La diapositiva 14 destaca tres beneficios principales:
- **Mejora de la productividad de desarrollo:** libera al equipo de tareas manuales y fomenta un entorno ágil centrado en requisitos e historias de usuario.
- **Detección y corrección rápida de errores:** detecta fallos pequeños antes de que crezcan como una «bola de nieve» y lleguen a la versión final.
- **Actualizaciones más rápidas:** lleva nuevas funcionalidades con mayor frecuencia a los clientes y habilita *feedback* instantáneo.

> [!note] Agregado por el agente
> En la diapositiva 14 aparece el error tipográfico «inmeso» (en lugar de «inmenso»).

![[ed1-c1-p14-comparativa-ci-cd-manual-auto.png]]
Esquema comparativo que refuerza la diferencia entre una etapa de *Producción* con aprobación manual (icono de mano, izquierda) y una etapa automatizada (icono de rayo «A», derecha) dentro de un flujo de [[CI-CD]].
Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=14]] (diapositiva 14).

### Herramientas según tamaño del negocio y ejemplo de pipeline

![[ed1-c1-p15-g2-grid-cicd-tamano-negocio.png]]
Cuadrantes comparativos (estilo G2 Grid: ejes *Satisfacción* y *Presencia del mercado*) que distribuyen herramientas de [[CI-CD]] según el tamaño de la organización: **Negocios pequeños**, **Negocios medianos** y **Empresas grandes**.
Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=15]] (diapositiva 15).

> [!note] Agregado por el agente
> La diapositiva 15 no incluye leyenda textual para los logotipos de los cuadrantes. Se distinguen visualmente algunos iconos conocidos (por ejemplo, TeamCity, Chef y Visual Studio/Azure DevOps), pero otros iconos pequeños no se detallan para evitar adivinar marcas incorrectas.

Un pipeline de [[CI-CD]] es la ruta de proceso mediante la cual se entrega una unidad de software lista para producción. No existe una única implementación canónica (diapositiva 16).

![[ed1-c1-p16-pipeline-cicd-gitlab.png]]
Ejemplo de pipeline de [[CI-CD]] basado en GitLab: desde el código y su *commit* (más código relacionado), pasa por el **CI Pipeline** (*Build*, *Unit Tests*, *Integration Tests*) y continúa hacia el **CD Pipeline** (*Review*, *Staging*, *Production*).
Fuente: [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=16]] (diapositiva 16).

### Ejercicio propuesto

- **Diagramación de su CI/CD Pipeline** (`[[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=17]]`, diapositiva 17). La diapositiva solo presenta la consigna sin detalle adicional.

## Preguntas de repaso

> [!question]- ¿Cuál es la diferencia fundamental entre Entrega Continua y Despliegue Continuo?
> En la Entrega Continua cada cambio queda listo para liberarse pero el paso a **producción es manual**; en el Despliegue Continuo todo cambio que supera las pruebas automatizadas se despliega **automáticamente en producción** (diapositiva 13).

> [!question]- ¿Cómo define ThoughtWorks a la Integración Continua (CI)?
> Como una práctica de desarrollo que requiere que los desarrolladores integren su código en un repositorio compartido varias veces al día, verificando cada integración mediante una compilación automatizada para detectar problemas de forma temprana (diapositiva 8).

> [!question]- ¿Qué cuatro prácticas respaldan la Integración Continua según el material?
> Mantener un repositorio fuente único, automatizar el *build*, mantener un *build* optimizado y rápido, y revisar los *logs* y salidas (*output*) del pipeline (diapositiva 9).

> [!question]- ¿Por qué se dice que no hay una única implementación canónica de un pipeline CI/CD?
> Porque el pipeline es una ruta de proceso adaptable y cada equipo elige las herramientas y servicios adecuados según sus necesidades técnicas, regulatorias y tamaño de negocio (diapositivas 13, 15 y 16).

> [!question]- ¿Qué tres objetivos finales persigue la adopción de DevSecOps según la introducción de la materia?
> Aumentar la productividad, reducir el riesgo y optimizar el costo en la organización (diapositiva 4).
