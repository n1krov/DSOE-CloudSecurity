---
tipo: apunte
materia: Fundamentos de DevSecOps
fuente: "[[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf]]"
---
# ED1 — Clase 2: Por qué DevSecOps

Docente: Martín Ambort (`@mambort2014`) · Ekoparty Hackademy (diapositivas 1–2).

## Ideas principales

- [[DevSecOps]] **no es un puesto de trabajo** ni **un producto/herramienta** específica (diapositivas 4–5).
- Es una filosofía nacida de la fusión de DevOps y SecOps que une **personas, procesos y herramientas** bajo los pilares [[CALMS|CAMS]] (*Culture, Automation, Measurement, Sharing*) (diapositivas 7 y 11).
- La seguridad tradicional suele operar fuera del ciclo de desarrollo, decir «NO» a casi todo y descubrir vulnerabilidades recién en producción (diapositivas 8–9).
- Su objetivo es desplegar automáticamente aplicaciones **razonablemente seguras** en minutos, asumiendo que la seguridad total no existe y que lo que se busca es minimizar el riesgo (diapositiva 11).
- Incidentes reales como la brecha de Equifax (CVE-2017-5638) y ataques posteriores muestran que adoptar [[DevSecOps]] dejó de ser opcional: es inevitable (diapositivas 13–14).

## Desarrollo

### Qué NO es DevSecOps

Antes de definirlo, la clase descarta dos malentendidos habituales:

![[ed1-c2-p04-devsecops-no-es-trabajo.png]]
Capturas de ofertas laborales (*Junior DevSecOps Engineer*, *DevSecOps Engineer*, *Sr. Dev SecOps*) tachadas con un gran «NO!» para subrayar que [[DevSecOps]] no se reduce a un cargo o rol aislado.
Fuente: [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=4]] (diapositiva 4).

![[ed1-c2-p05-tabla-periodica-devops-no-es-producto.png]]
La *Periodic Table of DevOps Tools (v2)* de XebiaLabs tachada con «NO!» para remarcar que [[DevSecOps]] tampoco equivale a comprar o instalar un producto o herramienta concreta.
Fuente: [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=5]] (diapositiva 5).

### Breve historia de DevOps

![[ed1-c2-p06-historia-devops.png]]
Línea de tiempo *A Short History of DevOps* (2007–2016) que recorre hitos clave: el grupo ágil de administradores de sistemas impulsado por Patrick Debois/Dubois (2007), la charla de Andrew Shafer en Agile Conference Toronto (2008), la presentación de John Allspaw y Paul Hammond (Flickr) en Velocity y el primer *DevOps Days* en Bélgica (2009), el crecimiento de herramientas como Puppet, Chef, Juju, [[Docker]] y Jenkins, el término *NoOps* (Forrester, 2011), la publicación de *The Phoenix Project* (2013), el *DevOps Enterprise Summit* (2014) y el lanzamiento del *DevOps Handbook* y *The Phoenix Project Game* (2016).
Fuente: [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=6]] (diapositiva 6).

> [!note] Agregado por el agente
> En el gráfico de la diapositiva 6 aparece escrito «Patrick Dubois»; la grafía habitual de su apellido es **Patrick Debois**.

### Definición a través de CAMS

El modelo **CAMS** (ampliado en la Clase 4 como [[CALMS]] al incorporar *Lean*) resume cuatro pilares sobre el ciclo de entrega continua (*Plan & Track* → *Develop* → *Build & Test* → *Deploy* → *Operate* → *Monitor & Learn*):

- **Culture (Cultura):** romper las barreras entre equipos; sin cultura, las demás prácticas fallan.
- **Automation (Automatización):** suele confundirse con DevOps en sí mismo, pero es un aspecto clave dentro de la iniciativa.
- **Measurement (Medición):** medir en [[CI-CD]] ayuda a tomar decisiones informadas entre los equipos.
- **Sharing (Compartir):** compartir herramientas y buenas prácticas mejora la confianza y la colaboración.

![[ed1-c2-p07-cams-devsecops-ciclo.png]]
Diagrama de los pilares CAMS alrededor del ciclo de [[Entrega Continua]], rematado con la cita: *«DevOps es la unión de personas, procesos y herramientas para permitir la entrega continua de valor a sus usuarios finales.»*
Fuente: [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=7]] (diapositiva 7).

> [!note] Agregado por el agente
> La captura de la diapositiva 7 contiene marcas rojas del corrector ortográfico y el texto invertido «Delivery Continuous» en lugar de «Continuous Delivery».

### Desafíos actuales y limitaciones de la seguridad tradicional

En el enfoque tradicional, la seguridad se contempla **fuera del ciclo de desarrollo**: al principio depende de la experiencia de cada desarrollador, y recién al final se aplican pruebas de penetración o *hacking* ético (interno o externo) para descubrir vulnerabilidades (diapositiva 8).

La diapositiva 9 sintetiza tres fricciones típicas de la seguridad tradicional:
- «Normalmente los equipos de seguridad tradicional dice NO a casi todo».
- «Seguridad Tradicional: Descubre las vulnerabilidades tarde (En Producción)».
- «Seguridad Tradicional: Les cuesta mucho acercarse al equipo de DEV / DEVOPS».

> [!note] Agregado por el agente
> En la diapositiva 9 hay un error de concordancia («los equipos… dice NO» en lugar de «dicen NO»). En la diapositiva 12 el título dice «¿Por qué DevSecOps es Importantes?» (en lugar de «Importante?»).

### Sinónimos y definición de DevSecOps

La diapositiva 10 enumera varios nombres utilizados en la industria para referirse al mismo concepto:
- *SecDevOps*
- *Agile sSDLC*
- *Agile Security*
- *Rugged DevOps*
- *DevOps Security*

![[ed1-c2-p10-diagrama-venn-devsecops.png]]
Diagrama de Venn que representa a [[DevSecOps]] como la intersección entre **Development**, **Security** y **Operations**.
Fuente: [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=10]] (diapositiva 10).

La diapositiva 11 consolida la definición formal de [[DevSecOps]]:
- Es una nueva filosofía generada por la fusión de **DevOps** y **SecOps**.
- Integra la seguridad de manera sistemática en el ciclo de desarrollo y explotación de aplicaciones, buscando automatizarla o sistematizarla en gran medida (al igual que las operaciones en DevOps).
- El objetivo final es poder pasar a producción de forma automática una aplicación **razonablemente segura** en cuestión de minutos, asumiendo siempre que la seguridad total no existe y que lo que se minimiza es el **riesgo**.

### Por qué es inevitable: casos reales

El caso emblemático presentado es la brecha de **Equifax** causada por la vulnerabilidad **CVE-2017-5638** en Apache Struts2:

![[ed1-c2-p13-linea-de-tiempo-equifax.png]]
Línea de tiempo comparativa de la brecha de Equifax (2017): el **7 de marzo** se divulga la CVE-2017-5638 y Apache publica el parche; el **8 de marzo** ya se observan sondas de ataque masivas; a **mediados de mayo** ocurre la intrusión mientras Equifax ignora la vulnerabilidad; el **29 de julio** la empresa descubre la brecha; y el **7 de septiembre** la hace pública junto con otras cuatro CVEs de Struts2. La barra inferior (*Prepared → Protected*) contrasta lo que ocurre cuando se responde a tiempo.
Fuente: [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=13]] (diapositiva 13).

![[ed1-c2-p14-incidentes-devsecops-inevitable.png]]
Collage de titulares de incidentes de seguridad de alto impacto —incluido el fallo en macOS High Sierra, la filtración de 30 millones de cuentas de Facebook (octubre de 2018), la fuga de 590 millones de datos en China y el ataque de *ransomware* a la red de gasoductos de EE. UU. (12 de mayo de 2021)— sobre el mensaje irónico «DevSecOps no es necesario» contrapuesto a «es ¡INEVITABLE!».
Fuente: [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=14]] (diapositiva 14).

> [!note] Agregado por el agente
> El titular «EEUU: hackeo a red de combustible provoca un histórico desabastecimiento» (12 de mayo de 2021) corresponde al ataque de *ransomware* contra **Colonial Pipeline**; en el recorte de la diapositiva no figura el nombre de la empresa.

## Preguntas de repaso

> [!question]- ¿Por qué se afirma que DevSecOps no es un puesto de trabajo ni un producto?
> Porque no se resuelve contratando un único perfil aislado ni comprando herramientas, sino adoptando una filosofía que une personas, procesos y herramientas para integrar la seguridad de forma sistemática en todo el ciclo de vida (diapositivas 4, 5, 7 y 11).

> [!question]- ¿Qué cuatro pilares componen el acrónimo CAMS?
> *Culture* (cultura), *Automation* (automatización), *Measurement* (medición) y *Sharing* (compartir) (diapositiva 7).

> [!question]- ¿Cuáles son los tres problemas principales de la seguridad tradicional según la clase?
> Suele decir «NO» a casi todo, descubre las vulnerabilidades demasiado tarde (recién en producción) y tiene dificultades para integrarse con los equipos de desarrollo y DevOps (diapositiva 9).

> [!question]- ¿Cuál es el objetivo final de DevSecOps respecto a la seguridad?
> Pasar a producción de forma automática una aplicación **razonablemente segura** en cuestión de minutos, entendiendo que la seguridad total no existe y que el foco está en minimizar el riesgo (diapositiva 11).

> [!question]- ¿Qué lección deja la línea de tiempo de Equifax (CVE-2017-5638)?
> Que entre la divulgación de un parche (7 de marzo) y las sondas de ataque masivas (8 de marzo) pasa apenas un día; no detectar ni parchear rápido expone a la organización durante meses hasta sufrir una brecha grave (diapositiva 13).
