---
tipo: apunte
materia: Fundamentos de DevSecOps
fuente: "[[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf]]"
---
# ED1 — Clase 5: ¿Cuánta Seguridad es Suficiente?

Docente: Martín Ambort (`@mambort2014`) · Ekoparty Hackademy (diapositivas 1–2).

## Ideas principales

- La seguridad debe tratarse como un elemento independiente en la cadena de valor —**activador** del negocio, no inhibidor— y justificarse financieramente mediante [[ROSI]] (diapositivas 6–8).
- A diferencia del ROI tradicional (flujos de caja/ingresos directos), [[ROSI]] mide el retorno en términos de **reducción de pérdidas**: $\text{ROSI (\%)} = \frac{\text{Valor} - \text{Costo}}{\text{Costo}}$ (diapositiva 8).
- Las medidas de seguridad **nunca deben exceder el valor del sistema protegido**: se busca el punto óptimo al mínimo costo total (diapositiva 7).
- El contexto define qué significa «SEC»: la [[Seguridad por diseño]] integra la seguridad como disciplina central desde el inicio del desarrollo de sistemas, APIs y [[Microservicios]] (diapositivas 10–12).
- La [[Gestión de riesgos ágil]] complementa a las metodologías ágiles porque estas solo gestionan el riesgo de ejecución del proyecto, mientras que el riesgo de seguridad perdura en producción (diapositivas 14–18).

## Desarrollo

### Preguntas clave y justificación financiera (ROI vs. ROSI)

La diapositiva 4 plantea las preguntas ejecutivas habituales frente a la seguridad: ¿qué tan seguro estoy?, ¿cómo medirlo?, ¿estoy mejor que el año pasado?, ¿gasto demasiado o muy poco?, ¿cómo me comparo con pares?, ¿qué opciones de transferencia/reducción de riesgo existen?, ¿cómo estimar daños? y **¿cuál es el retorno sobre mis inversiones de seguridad?**

Aunque muchas empresas ubican la seguridad dentro del presupuesto de TI, debe considerarse un **elemento independiente de la cadena de valor**, actuando como habilitador del negocio y no como freno (diapositiva 6).

![[ed1-c5-p07-grafico-rosi-nivel-optimo.png]]
Curva de [[ROSI]] (*Return of Security Investment*): a medida que aumenta el nivel de seguridad (eje horizontal, 0% a 100%), el **costo del impacto si ocurre un incidente** disminuye (curva naranja), mientras que el **costo de las medidas de seguridad** crece (curva amarilla). La curva superior (azul) representa el costo total y marca el **óptimo nivel de seguridad al mínimo costo**.
Fuente: [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=7]] (diapositiva 7).

Regla clave de negocio: *«Las medidas de seguridad nunca deben exceder el valor del sistema protegido»* (diapositiva 7).

Antes de decidir una inversión, conviene responder (diapositiva 7):
- ¿Se conoce la importancia real de los activos de información?
- ¿Qué podría ocurrir que los afectara y cuán grave sería?
- ¿Podría repetirse? ¿Qué se puede hacer para evitarlo?
- ¿Cuánto cuesta su remediación y es costo-efectivo?

| Métrica | Significado | Origen del beneficio |
|---|---|---|
| **ROI** | Retorno sobre la Inversión | Ingresos monetarios y flujos de caja directos |
| **[[ROSI]]** | Retorno sobre la Inversión de Seguridad | **Reducción de pérdidas** (no beneficio contable directo) |

Fórmula presentada en clase (diapositiva 8):
- $\text{Retorno} = \text{Valor} - \text{Costo}$
- $\text{ROSI (\%)} = \frac{\text{Valor} - \text{Costo}}{\text{Costo}}$

Fuente: [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=8]] (diapositiva 8).

> [!note] Agregado por el agente
> La diapositiva 5 incluye únicamente un meme humorístico de palomas explicando la sigla *ROSI = Return of Security Investment* (omitido como imagen decorativa). También en la diapositiva 7 hay dos detalles menores de redacción: «afectará» (por «afectara») y «cuan» (por «cuán»).

### El contexto es TODO: «SEC» y Seguridad por diseño

Históricamente, gestionar la seguridad dentro de la red corporativa era complejo pero relativamente estable: se evaluaban riesgos, se clasificaban datos/aplicaciones y se diseñaban controles a costo aceptable (diapositiva 10).

![[ed1-c5-p10-sec-definido-por-contexto.png]]
Diagrama **Internal drivers and context**: ubica a **Sec** entre **Dev** (*Speed / Agile*) y **Ops** (*Stable / Predictable*), apoyado en *Secure by design*. Alrededor actúan impulsores **externos** (cambios legislativos/regulatorios, evolución tecnológica, mayor sofisticación de ataques, «security as a code» inconsistente, ecosistemas de socios) e **internos** (velocidad de desarrollo/agilidad de negocio, mayor uso de *open source*, seguridad como flujo de valor, responsabilidades cambiantes/confusas, deuda técnica de seguridad, estabilidad y aseguramiento de sistemas).
Fuente: [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=10]] (diapositiva 10).

![[ed1-c5-p11-preocupaciones-seguridad-tradicional.png]]
Resumen de preocupaciones de seguridad en el diseño temprano de sistemas e infraestructura (ámbito que suelen consumir las aplicaciones): identidad (autenticación, autorización, auditoría), privacidad/confidencialidad/integridad (cifrado en reposo/tránsito, firmas digitales), disponibilidad, seguridad de red (DDoS, límites), seguridad de infraestructura (servidores, almacenamiento, BD, *middleware*), seguridad de aplicaciones (código fuente, IDAM, manejo de fallas), seguridad empresarial (confianza, auditorías), prevención de pérdida de datos (DLP) y seguridad física/ambiental.
Fuente: [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=11]] (diapositiva 11).

La **[[Seguridad por diseño]]** exige un nivel continuo y diligente de atención, integrando la seguridad como disciplina central en el desarrollo de cualquier sistema de TI (diapositiva 12).

![[ed1-c5-p12-seguridad-por-diseno-elementos.png]]
Elementos concretos que diseñadores y desarrolladores deben considerar bajo [[Seguridad por diseño]]: clasificación de datos y dominios de confianza, cifrado por defecto acorde a clasificación, tokenización para reducir exposición de privacidad, arquitecturas de [[Microservicios]] (OAuth) para defensa en profundidad y segmentación, fortalecimiento de seguridad del [[Contenedor]] en tiempo de ejecución y políticas, entrega automatizada de verificación de políticas y pruebas, *gateways*/interfaces internas y externas (cumplimiento, protocolos, políticas), SIEM por defecto, recopilación persistente de eventos para análisis forense, diseño y prueba de conformidad, buenas prácticas, y automatización con controles autónomos no humanos para tareas repetitivas.
Fuente: [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=12]] (diapositiva 12).

### Gestión del riesgo: un modelo de alta velocidad

Los enfoques ágiles tienden a gestionar el riesgo de forma **implícita**, pero una identificación y gestión **explícitas** mejoran aún más la tasa de éxito (diapositiva 14). La diapositiva 15 refuta la idea de que *«la gestión de riesgos es intrínseca al proceso ágil»*:
- Las metodologías ágiles abordan principalmente el **riesgo de ejecución del proyecto**, no el **riesgo de seguridad de la información**.
- El riesgo de seguridad **perdura** mucho después de que finaliza el desarrollo, mientras la aplicación siga en producción.
- El riesgo puede **aumentar** con nuevos casos de uso (por ejemplo, un sistema interno que se expone a Internet y se carga con datos de clientes).

![[ed1-c5-p16-iso31000-vs-agile-risk-management.png]]
Comparación entre el marco tradicional basado en **ISO 31000** (izquierda, con referencias a COBIT/EDM/APO, *Open FAIR* y *NIST CSF*) y el **[[Gestión de riesgos ágil|Agile Risk Management Framework]]** basado en ISO 31000 (derecha), que resalta en rojo las adaptaciones ágiles: *Agile Risk Analysis Taxonomy* en el contexto, *Agile Risk Profiling* y *Agile Risk Assessment* dentro de la evaluación, resolución local por *Agile Crews* para riesgos dentro de la tolerancia (escalando los demás), *Agile Risk Management Training* en comunicación y un *Agile Issues Backlog* conectado al monitoreo y revisión (junto con gestión de vulnerabilidades, inteligencia de amenazas y registros de riesgo operativo/empresarial).
Fuente: [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=16]] (diapositiva 16).

> [!note] Agregado por el agente
> Algunos rótulos secundarios en gris claro dentro del diagrama derecho de la diapositiva 16 tienen bajo contraste, pero son legibles a mayor resolución (por ejemplo: *Audit/Regulatory Reporting*, *Risk Advisory Memos*, *Vulnerability Management / Threat Intelligence*, *Operational Risk Register* y *Enterprise Risk Register*).

### Riesgos vs. problemas (*issues*)

- Los **riesgos** pueden poner en peligro los objetivos del proyecto, pero **no son lo peor** que puede ocurrir.
- Los **problemas (*issues*)** son eventos no identificados previamente que no pudieron prevenirse y cuyo impacto en forma de crisis sobre el equipo es mayor (diapositiva 17).
- *«El mero hecho de identificar un riesgo reduce su impacto y/o probabilidad, si se actúa de forma proactiva»* (diapositiva 18).
- No hace falta implementar procesos burocráticos complejos, sino los **mínimos necesarios** aplicados de forma consensuada y sólida para asegurar control (diapositiva 18).

### Ejercicio duplicado

- La diapositiva 19 repite textualmente el ejercicio de la Clase 4: **Influencia de la cultura «What's in it form Me?»** (`[[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=19]]`).

> [!note] Agregado por el agente
> La diapositiva 19 de la Clase 5 parece haber quedado copiada por error desde la Clase 4 (diapositiva 18), incluyendo el mismo error tipográfico «form Me?» y sin relación directa con ROSI o gestión de riesgos.

## Preguntas de repaso

> [!question]- ¿Qué diferencia al ROSI del ROI tradicional?
> El ROI calcula retornos a partir de ingresos o flujos de caja directos; el ROSI busca justificar inversiones de seguridad en términos monetarios midiendo beneficios como **reducción de pérdidas** (`ROSI (%) = (Valor - Costo) / Costo`) (diapositiva 8).

> [!question]- ¿Qué regla financiera limita el gasto en controles de seguridad?
> Las medidas de seguridad **nunca deben exceder el valor del sistema protegido**; se busca equilibrar el costo de los controles con el costo potencial de los incidentes para hallar el punto óptimo (diapositiva 7).

> [!question]- ¿Por qué la gestión de riesgos no es intrínseca al proceso ágil?
> Porque las metodologías ágiles suelen gestionar únicamente el riesgo de ejecución del proyecto, mientras que el riesgo de seguridad de la información persiste en producción y puede crecer con nuevos usos o exposiciones (diapositiva 15).

> [!question]- ¿En qué se diferencia un riesgo de un problema (*issue*)?
> El riesgo se identifica con anticipación y puede mitigarse de forma proactiva; el problema (*issue*) no fue identificado ni prevenido, por lo que suele derivar en una crisis de mayor impacto para el equipo (diapositiva 17).

> [!question]- Mencione tres elementos concretos de la Seguridad por diseño en entornos modernos.
> Entre los listados en la diapositiva 12: cifrado por defecto en reposo y tránsito, tokenización de datos, seguridad en tiempo de ejecución de contenedores, microservicios con OAuth, verificación automatizada de políticas, SIEM por defecto y registro persistente para fines forenses.
