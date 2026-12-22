---
tipo: concepto
aliases: [AST, herramientas AST, SAST, DAST, IAST, SCA, MAST, ASTaaS, ASTO]
materia: [Fundamentos de DevSecOps]
estado: por-repasar
---
# AST (Application Security Testing)

Conjunto de metodologías y herramientas automatizadas diseñadas para detectar vulnerabilidades de seguridad en aplicaciones a lo largo del ciclo de vida de software. En el material de *Fundamentos de DevSecOps* se presenta organizado en una pirámide de cuatro niveles de madurez.

## Explicación
La pirámide mostrada en la Clase 3 (p. 13) distribuye las herramientas en:
1. **Base:** SAST, DAST, SCA y *Database Security Scanning*.
2. **Nivel 2:** IAST, MAST y ASTaaS.
3. **Nivel 3:** *Correlation Tools* y *Test-Coverage Analyzers*.
4. **Cúspide:** ASTO (*Application Security Testing Orchestration*).

> [!note] Agregado por el agente
> Las diapositivas nombran las siglas sin desarrollar su significado técnico. De forma resumida: **SAST** analiza código fuente en reposo (caja blanca), **DAST** prueba la aplicación en ejecución (caja negra), **SCA** revisa dependencias/librerías de terceros, **IAST** combina análisis dinámico e instrumentación interna, **MAST** se enfoca en apps móviles, **ASTaaS** se consume como servicio y **ASTO** orquesta y correlaciona los resultados de múltiples herramientas.

## Relaciones
- Se integra en [[CI-CD]] y [[DevSecOps]]: automatiza la evaluación de seguridad en distintas fases del ciclo infinito.
- Habilita [[Shift Left]]: permite detectar fallas en el código antes de llegar a producción.
- Soporta la Segunda Forma de [[The Three Ways]]: entrega retroalimentación rápida sobre vulnerabilidades.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf#page=12]]
- [[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf#page=13]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=8]]

> [!question]- ¿Qué niveles componen la pirámide de herramientas AST presentada en la Clase 3?
> La base incluye SAST, DAST, SCA y escaneo de bases de datos; el nivel 2 suma IAST, MAST y ASTaaS; el nivel 3 añade correlación y analizadores de cobertura; y la cúspide la ocupa ASTO.
