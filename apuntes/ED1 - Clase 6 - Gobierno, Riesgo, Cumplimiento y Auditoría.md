---
tipo: apunte
materia: Fundamentos de DevSecOps
fuente: "[[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf]]"
---
# ED1 — Clase 6: Gobernanza, Riesgo, Cumplimiento (GRC) y Auditoría

Docente: Martín Ambort (`@mambort2014`) · Ekoparty Hackademy (diapositivas 1–2).

## Ideas principales

- [[GRC]] (Gobernanza, Riesgo y Cumplimiento) alinea los objetivos de negocio con la gestión de riesgos y las obligaciones legales y normativas (diapositivas 4–5).
- En implementaciones maduras de [[DevSecOps]], cuatro desafíos persisten: gobernanza (fallos de pipeline por criterios personalizados), gestión de la liberación (*release management* frente al «muro de cumplimiento»), riesgo gestionado aún en hojas de Excel y cumplimiento/auditoría manual (diapositivas 7–10).
- [[Policy as Code]] extiende los beneficios de la [[Infraestructura como código]] a las políticas (pruebas, revisión por pares, versionado, automatización y reutilización), ejemplificado con **HashiCorp Sentinel** y **Terraform Enterprise** (diapositivas 12–17).
- [[Compliance as Code]] y la [[Seguridad como código]] aplican [[Shift Left]] para codificar, versionar, probar y mitigar requisitos de seguridad y cumplimiento desde etapas tempranas del pipeline, en lugar de mantener documentos Word o PDF estáticos (diapositivas 19–23).

## Desarrollo

### Definición e importancia de GRC

[[GRC]] es la estrategia organizacional que integra en una misma metodología la administración del gobierno corporativo, los riesgos empresariales y las obligaciones regulatorias (diapositiva 4):

- **Gobernabilidad (Gobernanza):** garantizar que las actividades de la organización (como las operaciones) apoyen sus objetivos empresariales.
- **Riesgo:** identificar y abordar los riesgos (u oportunidades) asociados a las actividades tecnológicas y de negocio.
- **Cumplimiento:** asegurar que las actividades cumplan las leyes y regulaciones aplicables.

Las exigencias regulatorias obligan a controlar los costos de cumplimiento y optimizar la gestión del riesgo; hacerlo con silos ineficaces provoca altos costos, poca visibilidad, incapacidad de gestionar riesgos de terceros y dificultad para medir desempeño ajustado al riesgo (diapositiva 5).

En la prisa de DevOps, omitir [[GRC]] puede volver peligrosos o inutilizables los productos (diapositiva 6). Como ejemplo concreto, la diapositiva cita que **Dwolla** recibió una multa de **$100.000** de la *Consumer Financial Protection Bureau* (CFPB) por mentir a los clientes sobre los riesgos de sus datos —la primera multa de ese organismo—.

### Desafíos de GRC en implementaciones DevSecOps

1. **Gobernanza** (diapositiva 7): encabeza la lista de desafíos en equipos maduros. Fallar un pipeline solo por cantidad/gravedad de vulnerabilidades sirve para organizaciones pequeñas, pero sectores financieros, de salud o gobierno requieren criterios personalizados y evitar la «abominación de las políticas» (*policy sprawl*) difícil de mantener manualmente.
2. **Gestión de la liberación (*Release Management*)** (diapositiva 8): existe un «muro de cumplimiento» entre DevOps y Seguridad; los equipos ven a la seguridad como barrera en lugar de *barandillas* (*guardrails*). Aun integrando SAST/DAST/IAST o herramientas de *Application Release Automation* (ARA), la decisión del *Release Manager* suele seguir siendo manual porque debe ponderar impacto financiero, reputacional, operativo, de cumplimiento, tecnológico y de [[DevSecOps]].
3. **Riesgo** (diapositiva 9): muchas organizaciones grandes siguen evaluando el riesgo en hojas de Excel con macros. Además, se plantea quién debe aceptar o rechazar el riesgo: si bien los equipos de desarrollo/seguridad entienden su naturaleza e impacto técnico, la mayoría de los pipelines requieren aceptación formal por parte de *product managers* o líderes (*leads*).
4. **Cumplimiento y auditorías** (diapositiva 10): el cumplimiento manual genera retrasos y caos. Integrar herramientas adecuadas y un panel centralizado para almacenar pistas de auditoría (*audit trails*) de cada etapa del pipeline resuelve la auditoría y facilita compartir información.

> [!note] Agregado por el agente
> Varias diapositivas de esta clase contienen traducciones literales del inglés (por ejemplo, «abominación de las políticas» en diap. 7, «clientes potenciales» por *leads* en diap. 9, «fondo limitado en programación» en diap. 14, «tuberías» por *pipelines*, «prueba de lápiz» en diap. 19 y «prueba de bolígrafos web» en diap. 22 por *pen testing*, «recetas» por *Chef recipes* y «depósitos de s3» por *S3 buckets* en diap. 23).

### Política como código (*Policy as Code*)

La diapositiva 12 distingue tres categorías de políticas:
- **Políticas de cumplimiento:** estándares externos como PCI-DSS, SOC o GDPR.
- **Políticas de seguridad:** controles internos para privacidad de datos e integridad de infraestructura (p. ej., qué aplicaciones exponen puertos a Internet).
- **Excelencia operacional:** evitan interrupciones o degradaciones (p. ej., exigir al menos dos instancias de servicio o validar configuraciones).

![[ed1-c6-p12-flujo-cumplimiento-manual.png]]
Flujo tradicional y manual de políticas: un *Operator* envía un ticket (*Submit Ticket*), el *Compliance Team* lo revisa (*Review Ticket*), define la política (*Define Policy*) y verifica manualmente una lista de control (*Verify Checklist*).
Fuente: [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=12]] (diapositiva 12).

[[Policy as Code]] se apoya en la [[Infraestructura como código]] (herramientas como Terraform y Nomad): al codificar las políticas, obtienen las mismas ventajas que el código de aplicación —pueden ser **probadas, revisadas por pares, versionadas, automatizadas y reutilizadas** (diapositiva 13).

El ejemplo práctico de las diapositivas 14–16 utiliza **HashiCorp Sentinel**, cuyo lenguaje está diseñado para ser sencillo de leer y escribir incluso para personas con experiencia limitada en programación:

![[ed1-c6-p14-sentinel-regla-tfplan.png]]
Regla en **Sentinel** que importa `tfplan`, define regiones válidas de AWS por entorno (`production`: `us-west-1`, `staging`: `us-east-1`) y valida en la regla `main` que cada proveedor AWS coincida con la región asignada a su entorno.
Fuente: [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=14]] (diapositiva 14).

![[ed1-c6-p15-sentinel-mock-prueba.png]]
Caso de prueba (*mock*) en formato JSON para validar la política de Sentinel simulando `tfplan` con `env: "production"` y región `us-west-1`, esperando `"main": true`.
Fuente: [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=15]] (diapositiva 15).

![[ed1-c6-p16-sentinel-test-verbose.png]]
Ejecución del comando `$ sentinel test -verbose` comprobando múltiples escenarios (`pass_not_aws.json`, `pass.json` y `fail_aws_invalid_region.json`) para validar cambios en la política sin introducir regresiones.
Fuente: [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=16]] (diapositiva 16).

Una vez escrita, la política se aplica **automáticamente en la ruta de cambio** (*in the change path*), previniendo violaciones antes de que ocurran en lugar de limitarse a detectarlas después (diapositiva 17).

![[ed1-c6-p17-terraform-enterprise-policy-enforcement.png]]
Flujo automatizado con **Terraform Enterprise**: el *Compliance Team* define la política y la instala (*Install Policy*) en Terraform Enterprise; cuando el *Operator* envía un cambio (*Submit Change*), la plataforma aplica la política automáticamente (*Enforce Policy*) sin revisión manual por tickets.
Fuente: [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=17]] (diapositiva 17).

### Shift Left: Cumplimiento y Seguridad como código

La seguridad tradicional actúa al final, frenando lanzamientos durante semanas o meses al encontrar fallos críticos (diapositiva 19). El principio de **[[Seguridad como código]]** y **[[Compliance as Code]]** aplica [[Shift Left]]: almacena políticas, pruebas y resultados dentro del repositorio y el pipeline de DevOps para medir y mitigar riesgos desde diseño, desarrollo y pruebas.

![[ed1-c6-p20-cinco-puntos-shift-left-compliance.png]]
Diagrama *«5 ways to do shift-left DevOps for security and compliance»* que muestra cinco puntos de aplicación sobre una aplicación nativa en la nube (AWS):
- **a)** Definir y codificar políticas de seguridad (*Infra + Security as Code*).
- **b)** Historias de usuario de seguridad y evaluaciones de arquitectura (*Security user stories and security architecture assessments*).
- **c)** Probar seguridad de la aplicación en cada *check-in* de código (*Test application security at code check-ins*).
- **d)** Pruebas de seguridad y cumplimiento sobre artefactos de [[Infraestructura como código]] (*Infrastructure-as-Code security and compliance tests*).
- **e)** Pruebas de seguridad y cumplimiento en producción (*Production Security and Compliance Tests*).
Fuente: [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=20]] (diapositiva 20).

> [!note] Agregado por el agente
> En la imagen original de la diapositiva 20 figura el error tipográfico «assements» (en lugar de *assessments*). Además, las diapositivas 21–23 desarrollan en detalle únicamente los puntos **a**, **c** y **d**; los puntos **b** y **e** no tienen diapositiva propia en el PDF.

Desarrollo de los tres puntos ampliados en el material (ejemplo en AWS):
1. **Codificación inicial de políticas (diapositiva 21):** versionadas en repositorio en lugar de documentos Word/PDF. Ejemplos AWS v1.0: sin reglas de ingreso `0.0.0.0` en grupos de seguridad/*firewalls*; VPC, ELB y NACL aseguradas; recursos EC2 dentro de VPC; cifrado de EC2, EBS, RDS, DynamoDB, S3 y *logs* con KMS.
2. **Pruebas al registrar código (*code check-in*, diapositiva 22):** disparan análisis automatizados (Nessus, recetas Chef de código abierto, pruebas web, SAST/DAST, escáneres de infraestructura). Si aparecen vulnerabilidades críticas o altas, la automatización abre tickets/defectos en **JIRA** asignados al propietario del [[Microservicios|microservicio]].
3. **Pruebas sobre artefactos de [[Infraestructura como código]] (diapositiva 23):** recetas Chef, plantillas AWS CloudFormation (CFN) o Azure incluyen políticas (p. ej., IAM). Se prueban automáticamente contra violaciones (buckets S3 abiertos o grupos con `0.0.0.0`) usando herramientas como **CloudCheckr** o **AWS Config**; para cumplimiento normativo CIS/DISA en servidores, bases de datos y redes se menciona **BMC BladeLogic**.

### Ejercicio propuesto

- **Shift-Left-Cumplimiento** (`[[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=24]]`, diapositiva 24).

## Preguntas de repaso

> [!question]- ¿Qué significa GRC y qué busca cada uno de sus tres componentes?
> **Gobernabilidad** (alinear actividades con los objetivos del negocio), **Riesgo** (identificar y tratar riesgos/oportunidades) y **Cumplimiento** (respetar leyes y regulaciones aplicables) (diapositiva 4).

> [!question]- ¿Por qué la diapositiva menciona el «muro de cumplimiento» en Release Management?
> Porque los equipos de DevOps suelen percibir a la seguridad como una barrera que ralentiza el pipeline en vez de barandillas (*guardrails*), y la aprobación de pases a producción continúa siendo manual pese a las herramientas automatizadas (diapositiva 8).

> [!question]- ¿Qué ventajas hereda Policy as Code de la Infraestructura como código?
> Permite que las políticas sean probadas, revisadas por pares, versionadas, automatizadas y reutilizadas del mismo modo que el código de la aplicación (diapositiva 13).

> [!question]- ¿Por qué es preferible aplicar las políticas en la ruta de cambio en vez de solo detectar violaciones?
> Porque previene el problema antes de que ocurra, evitando flujos de trabajo de remediación posteriores que son más lentos y engorrosos (diapositiva 17).

> [!question]- ¿Qué diferencia hay entre gestionar políticas de seguridad en un PDF/Word y usar Seguridad/Cumplimiento como código?
> En el enfoque tradicional son documentos estáticos que frenan el lanzamiento al final; como código, las políticas se versionan en el repositorio y se evalúan automáticamente en cualquier etapa del pipeline al instante (diapositivas 19 y 21).
