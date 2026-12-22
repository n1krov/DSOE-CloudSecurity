# Estado del proyecto

Se procesaron los 14 PDFs únicos disponibles en `material/` (359 páginas únicas en total, más 1 duplicado exacto detectado). Se generaron 16 apuntes, 89 notas de conceptos, 4 índices por materia y 92 imágenes extraídas y verificadas visualmente en `material/img/`.

## Material procesado
| Archivo | Fecha | Apunte | Imágenes | Notas |
|---|---|---|---|---|
| `material/ED1/HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf` | 2026-12-22 | [[ED1 - Clase 1 - Introducción y CI-CD]] | 7 (`material/img/ED1/`) | 18 págs. El gráfico InfoQ de p. 6 muestra tendencias de arquitectura y no específicamente CI/CD; p. 15 carece de leyenda textual para logos pequeños. |
| `material/ED1/HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf` | 2026-12-22 | [[ED1 - Clase 2 - Por qué DevSecOps]] | 7 (`material/img/ED1/`) | 15 págs. CAMS en p. 7; brecha de Equifax y titulares de incidentes (incl. Colonial Pipeline sin nombrar en p. 14). |
| `material/ED1/HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf` | 2026-12-22 | [[ED1 - Clase 3 - 3 maneras de pensar DevOps más Security]] | 4 (`material/img/ED1/`) | 15 págs. *Third Way* solo figura en el esquema de p. 5; pirámide AST en p. 13 sin definiciones técnicas en las slides (aclaradas en callout). |
| `material/ED1/HackademyFundamentosdeDevSecOpsClase4CulturayGestinpptx-220420-131929.pdf` | 2026-12-22 | [[ED1 - Clase 4 - Cultura y Gestión]] | 6 (`material/img/ED1/`) | 19 págs. Tabla CALMS en p. 4 (solo imagen); *Autonomous Squads* de Spotify, generatividad y liderazgo motivacional. |
| `material/ED1/HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf` | 2026-12-22 | [[ED1 - Clase 5 - Cuánta Seguridad es Suficiente]] | 5 (`material/img/ED1/`) | 20 págs. ROSI, seguridad por diseño e ISO 31000 vs. *Agile Risk Management*. Ejercicio de p. 19 duplicado de Clase 4 p. 18. |
| `material/ED1/HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf` | 2026-12-22 | [[ED1 - Clase 6 - Gobierno, Riesgo, Cumplimiento y Auditoría]] | 6 (`material/img/ED1/`) | 25 págs. GRC, Sentinel/Terraform Enterprise y *Shift Left* de cumplimiento (el esquema lista 5 puntos, pero solo desarrolla a, c y d). |
| `material/ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf` | 2026-12-22 | [[ED2 - Parte 1 - Docker y Contenedores]], [[ED2 - Parte 2 - Kubernetes Conceptos, Storage y Arquitectura]], [[ED2 - Parte 3 - Kubernetes Local y en Producción]] | 19 (`material/img/ED2/`) | 111 págs. (>60 sin texto extraíble; inspeccionadas visualmente en su totalidad). Capturas recortadas en origen en pp. 66, 69, 82 y 84; error «AWS AKS» en p. 110. |
| `material/ED3Hackademy Kubernetes y Docker Fundamentals.pptx.pdf` | 2026-12-22 | *(Sin apunte propio — duplicado de ED2)* | 0 | **Duplicado idéntico** byte-a-byte de `material/ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf` (SHA-256 `765f8e665a71d8e41a06e09a4eced37f91d4792f9dcbe278803abdb0ea6f4892`). Conservado intacto en `material/`. |
| `material/ED4/1.- Introducción a la seguridad en APIs.pdf` | 2026-12-22 | [[ED4 - Clase 1 - Introducción a la seguridad en APIs]] | 0 (`material/img/ED4/`) | 9 págs. Solo portada, bio y hoja de ruta; no hay gráficos útiles para extraer. |
| `material/ED4/2.- De arquitectura monolítica a microservicios.pdf` | 2026-12-22 | [[ED4 - Clase 2 - De arquitectura monolítica a microservicios]] | 6 (`material/img/ED4/`) | 15 págs. Monolito vs. microservicios, Docker vs. VM y flujo `Dockerfile`. Flechas cruzadas hacia BDs vecinas en diagramas de pp. 10 y 14. |
| `material/ED4/3.- Trabajando con APIs.pdf` | 2026-12-22 | [[ED4 - Clase 3 - Trabajando con APIs]] | 3 (`material/img/ED4/`) | 19 págs. Erratas técnicas en slides: `PATCH → DELETE` (p. 5) y `400 OK` (p. 9), aclaradas en callouts. Incluye patrón BFF. |
| `material/ED4/4.- Json Web Tokens.pdf` | 2026-12-22 | [[ED4 - Clase 4 - JSON Web Tokens (JWT)]] | 3 (`material/img/ED4/`) | 9 págs. Diapositivas de HMAC (p. 7) y RSASSA (p. 8) vacías (solo título); cadena JWT truncada y uso de `Base64` en vez de `Base64URL` en pp. 5–6. |
| `material/ED4/5.- Autenticación en APIs.pdf` | 2026-12-22 | [[ED4 - Clase 5 - Autenticación en APIs]] | 11 (`material/img/ED4/`) | 20 págs. B2C/B2B, IdP, SSO, SAML, OpenID Connect y Social Login (botón obsoleto Google+). Etiquetas confusas en diagrama ROPC (p. 16). |
| `material/ED4/6.- Autorización.pdf` | 2026-12-22 | [[ED4 - Clase 6 - Autorización]] | 4 (`material/img/ED4/`) | 12 págs. pp. 9–11 idénticas a Clase 5 pp. 5–7 (se reutilizan sus PNGs). Falta comilla de cierre en `"aud"` en capturas de pp. 7, 8 y 12. |
| `material/ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf` | 2026-12-22 | [[ED5 - Cloud Security Fundamentals]] | 11 (`material/img/ED5/`) | 52 págs. Docente: Eric Balderrama. Incluye matriz IaaS/PaaS/SaaS sin texto en p. 10, pilares de Cloud Security, IAM/MFA, regiones y AZs, IR, pentesting cloud y roadmap. |

## Pendientes y dudas
- **Duplicado ED2 / ED3:** `material/ED3Hackademy Kubernetes y Docker Fundamentals.pptx.pdf` tiene exactamente el mismo SHA-256 (`765f8e665a71d8e41a06e09a4eced37f91d4792f9dcbe278803abdb0ea6f4892`) que `material/ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf`. ¿El módulo **ED3** correspondía a otro archivo distinto que faltó subir, o simplemente se copió dos veces? No se borró ni modificó ningún archivo original.
- **Temas anunciados en ED4 Clase 1 sin PDF propio:** *Monetización de APIs* (p. 7), *Arquitectura de referencia* (p. 8: API Gateway externo/interno, IDP externo/interno, Developer portal) y *OWASP API Security Top 10* (p. 9) no cuentan con presentaciones propias en `material/ED4/`.
- **Diapositivas vacías o incompletas en el material original:**
  - ED1 Clase 3 (p. 5–9): *The Third Way* no tiene diapositivas de desarrollo propio.
  - ED1 Clase 6 (p. 20–23): de los 5 puntos de *Shift-Left Compliance*, el PDF solo desarrolla los puntos *a*, *c* y *d*.
  - ED4 Clase 4 (pp. 7–8): diapositivas de *HMAC* y *RSASSA* contienen únicamente el título (se agregó explicación breve en callout).
  - ED4: 8 diapositivas de «Demo» (Clase 2 p. 15; Clase 3 pp. 6, 10, 13, 18; Clase 4 p. 9; Clase 5 pp. 18–19) contienen solo el título, sin código ni capturas.
- **Capturas recortadas o difuminadas en origen:**
  - ED2: `simple-web.yml` (p. 66), `ping-deploy.yml` (p. 69), `kubectl get pv` (p. 82) y línea inferior de p. 84 aparecen cortadas en el PDF.
  - ED4 Clase 4 (p. 4): marca de agua ilegible al pie del mini-diagrama HTTP.
  - ED4 Clase 5 (pp. 12–13, 17): identificadores de *tenant*/`iss` difuminados intencionalmente y líneas XML largas cortadas a la derecha en p. 13.
  - ED4 Clase 5 (p. 13): la captura original deja visible un correo electrónico personal (`Arsenio.AGUIRRE@...`).
- **Erratas y desactualizaciones relevantes en los originales:**
  - ED2 p. 110 menciona «AWS AKS» en lugar de **Azure AKS** (en AWS es **EKS**); p. 97 marca AWS Fargate como «no disponible» (material ~2018).
  - ED4 Clase 3 p. 5 etiqueta `PATCH → DELETE` (corresponde a `UPDATE` parcial) y p. 9 dice `400 OK` (corresponde a `400 Bad Request`).
  - ED4 Clase 6 p. 6 atribuye «larga duración» a tokens OAuth frente a «corta duración» a OpenID (aclarado en callout).
  - ED5 (`ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf`): erratas menores (`RECAPT` en p. 6, `Compilance` en imagen p. 14, `ACCESSO` en p. 19, `Accesibilidad` en vez de *Disponibilidad* en tríada CIA p. 24, `en la cara de contención` p. 42, correo `ericbaderrama@gmail.com` en p. 51), ícono que cubre parcialmente `tarjeta de ID.` en p. 18 y frase incompleta en p. 12. En metadatos del PDF figuran también 2 URLs a `docs.google.com/file/...` sin texto visible en las láminas revisadas.
- **Herramienta opcional ausente:** `libreoffice`/`soffice` no está instalado, aunque no fue necesario porque todo el material actual está en PDF.
