---
tipo: apunte
materia: Fundamentos de DevSecOps
fuente: "[[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf]]"
---
# ED1 — Clase 3: 3 maneras de pensar DevOps + Security

Docente: Martín Ambort (`@mambort2014`) · Ekoparty Hackademy (diapositivas 1–2).

## Ideas principales

- Las **Tres Formas** ([[The Three Ways]]), popularizadas en la novela *The Phoenix Project* (basada en el enfoque de Goldratt en *The Goal*, 1984) y en el blog de Gene Kim, ofrecen el marco conceptual para llevar seguridad al ritmo de DevOps (diapositivas 4–5).
- **Primera Forma (*Flow / Systems Thinking*):** priorizar el rendimiento de todo el sistema y dividir la seguridad en tareas pequeñas, visibles y continuas dentro del flujo normal (diapositivas 6–7).
- **Segunda Forma (*Amplify Feedback Loops*):** crear bucles de retroalimentación rápidos de derecha a izquierda mediante automatización en las herramientas que el equipo ya usa (diapositivas 8–9).
- **Tercera Forma (*Culture of Experimentation / Security Culture*):** aparece presentada en el esquema general para DevSecOps, pero el PDF no incluye diapositivas de desarrollo propio para ella (diapositiva 5).
- El ciclo infinito de [[DevSecOps]] combina técnicas en **pre-producción** y **producción**, apoyado en la pirámide de herramientas [[AST (Application Security Testing)]] (diapositivas 12–13).

## Desarrollo

### El desafío de velocidad: *The Phoenix Project*

La clase recomienda leer *El Proyecto Fénix* (*The Phoenix Project*, de Gene Kim, Kevin Behr y George Spafford), que refleja en formato novela el método de *The Goal* de Eliyahu Goldratt (1984). Allí se introducen [[The Three Ways]] (diapositiva 4).

![[ed1-c3-p04-tabla-frecuencia-despliegue.png]]
Comparación de frecuencia de despliegue, tiempo de entrega (*lead time*), confiabilidad y capacidad de respuesta entre referentes de la industria y una empresa tradicional: Amazon despliega 23.000 veces/día, Google 5.500/día, Netflix 500/día, Facebook 1/día y Twitter 3/semana (todos con *lead time* en minutos y alta confiabilidad), frente a una empresa típica que despliega una vez cada 9 meses. Esto plantea la pregunta central: *¿cómo puede la seguridad mantenerse al día con esta velocidad?*
Fuente: [[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf#page=4]] (diapositiva 4).

### Las Tres Formas en DevOps y DevSecOps

![[ed1-c3-p05-the-three-ways-devops-devsecops.png]]
Comparación de [[The Three Ways]] adaptadas de DevOps a [[DevSecOps]] (referencia citada: `https://itrevolution.com/the-three-ways-principles-underpinning-devops/`):
1. *Establish work flow* → **Establish security work flow**.
2. *Ensure instant feedback* → **Ensure instant security feedback**.
3. *Culture of experimentation* → **Build a security culture**.
Fuente: [[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf#page=5]] (diapositiva 5).

#### The First Way: Systems Thinking / Flow

La Primera Forma enfatiza el rendimiento de **todo el sistema**, no de un silo o departamento aislado (como Desarrollo u Operaciones) ni de un contribuyente individual. El foco está en toda la cadena de valor habilitada por TI: desde que se identifican los requisitos en el negocio, pasan a Desarrollo y llegan a Operaciones para entregar valor al cliente. La diapositiva señala que *«Systems Thinking, ahora se llama Flow»* (diapositiva 6).

Aplicada a la seguridad (diapositiva 7):
- Tradicionalmente se abordaba mediante tareas masivas imposibles de completar de una vez (requisitos exhaustivos, arquitectura integral o auditorías monolíticas).
- La Primera Forma indica **dividir el trabajo de seguridad en partes pequeñas** para mejorar de forma continua.
- Al hacer visible el trabajo de seguridad para todos, puede priorizarse, medirse y completarse como parte del desarrollo normal.

#### The Second Way: Amplify Feedback Loops

La Segunda Forma consiste en crear bucles de retroalimentación de **derecha a izquierda**, acortándolos y amplificándolos para realizar correcciones continuas (diapositiva 8).

Aplicada a la seguridad (diapositiva 9):
- La seguridad es una de las causas más frecuentes de **deuda técnica**, y su costo aumenta drásticamente cuanto más avanza el problema en el ciclo de vida del software (*SLC*).
- Para evitarlo, las organizaciones deben **automatizar la seguridad** tanto como sea posible y entregar retroalimentación instantánea a través de las **herramientas que el equipo ya utiliza**.

> [!note] Agregado por el agente
> La **Tercera Forma** (*Culture of experimentation* / *Build a security culture*) aparece en el gráfico general de la diapositiva 5, pero este PDF no incluye diapositivas individuales que la desarrollen en profundidad. La temática cultural se retoma en la Clase 4.

La diapositiva 10 refuerza esta idea con una cita atribuida a Gene Kim: *«DevSecOps and Why It's More Important Than Ever — but DevSecOps must steal all the lessons that Ops learned from DevOps — put developers first»*.

### Técnicas y prácticas en el ciclo DevSecOps

![[ed1-c3-p12-ciclo-infinito-devsecops.png]]
Ciclo infinito de [[DevSecOps]] dividido en **Pre-production** y **Production**, detallando controles y prácticas en cada fase:
- **Pre-production:**
  - *Plan:* modelado de amenazas (ítems de backlog), analizar/predecir backlog, verificar si el diseño cumple la política.
  - *Develop Code/Tests:* análisis estático (SAST), análisis interactivo (IAST), pruebas de casos de abuso y revisión de código.
  - *Build:* romper el análisis del código de compilación (*break build* ante fallos).
  - *Test:* prueba de funciones de seguridad y casos de abuso comunes.
  - *Validate More:* *Pen Testing*, validación de *compliance* (PCI, etc.) y *Fuzzing*.
- **Production:**
  - *Configure & Deploy:* validación de configuración, características alternas/configuración de tráfico y gestión de claves criptográficas.
  - *Monitor:* información de registros (*logs*) para análisis posterior.
  - *Detect:* detección de intrusos y detección de ataques.
  - *Contain:* *RASP Responder*, bloquear atacante y servicios de apagado.
  - *Stabilize:* restaurar/mantener el servicio disponible sin ataques.
  - *Analyze & Learn:* análisis → aprendizaje, defecto/incidente en 3 pasos, evaluar nueva superficie de ataque y planificar actualización del modelo de amenazas.
  - *Predict & Prepare:* hipótesis «si hacemos X, ¿mitigará Y?», previsión de capacidad y aprendizaje/entrenamiento.
Fuente: [[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf#page=12]] (diapositiva 12).

### Pirámide de herramientas AST

![[ed1-c3-p13-piramide-ast-tools.png]]
Pirámide de herramientas [[AST (Application Security Testing)]] (*Application Security Testing Tools*) organizada en cuatro niveles:
1. **Base:** *Static Application Security Testing* (**SAST**), *Dynamic Application Security Testing* (**DAST**), *Software Composition Analysis* (**SCA**) y *Database Security Scanning*.
2. **Segundo nivel:** *Interactive Application Security Testing* (**IAST**), *Mobile Application Security Testing* (**MAST**) y *Application Security Testing as a Service* (**ASTaaS**).
3. **Tercer nivel:** *Correlation Tools* y *Test-Coverage Analyzers*.
4. **Cúspide:** *Application Security Testing Orchestration* (**ASTO**).
Fuente: [[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf#page=13]] (diapositiva 13).

> [!note] Agregado por el agente
> La diapositiva 13 muestra únicamente los nombres de las categorías en la pirámide sin definir cada sigla. Los detalles sobre cómo funciona cada tipo de prueba (por ejemplo, análisis de código fuente en SAST frente a pruebas en ejecución en DAST o dependencias de terceros en SCA) corresponden al estudio complementario de [[AST (Application Security Testing)]].

### Ejercicio propuesto

- **Describan para ustedes los principios claves de DevSecOps** (`[[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf#page=14]]`, diapositiva 14).

## Preguntas de repaso

> [!question]- ¿Cuáles son las Tres Formas (The Three Ways) adaptadas de DevOps a DevSecOps?
> 1. Establecer un flujo de trabajo de seguridad (*Flow / Systems Thinking*). 2. Garantizar retroalimentación instantánea de seguridad (*Amplify Feedback Loops*). 3. Construir una cultura de seguridad y experimentación (diapositiva 5).

> [!question]- ¿Qué cambia al aplicar la Primera Forma al trabajo de seguridad?
> En lugar de tareas masivas e inmanejables al final del proyecto, la seguridad se divide en partes pequeñas y visibles que se priorizan, miden y ejecutan dentro del proceso de desarrollo normal (diapositiva 7).

> [!question]- ¿Por qué la Segunda Forma busca automatizar y dar feedback instantáneo en las herramientas del equipo?
> Porque la seguridad es una causa frecuente de deuda técnica cuyo costo crece drásticamente a medida que avanza por el ciclo de vida del software; el *feedback* inmediato permite corregir antes y más barato (diapositiva 9).

> [!question]- ¿Qué capas componen la pirámide AST presentada en la clase?
> Base: SAST, DAST, SCA y Database Security Scanning. Segundo nivel: IAST, MAST y ASTaaS. Tercer nivel: Correlation Tools y Test-Coverage Analyzers. Cúspide: ASTO (*Application Security Testing Orchestration*) (diapositiva 13).

> [!question]- ¿Qué fases forman la parte de producción del ciclo infinito de DevSecOps mostrado en la diapositiva 12?
> *Configure & Deploy*, *Monitor*, *Detect*, *Contain*, *Stabilize*, *Analyze & Learn* y *Predict & Prepare* (diapositiva 12).
