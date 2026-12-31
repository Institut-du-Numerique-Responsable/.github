<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/isit-logo-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/isit-logo-couleur.svg" alt="ISIT, Institute for Sustainable IT" width="300">
  </picture>
</p>

<h1 align="center">Herramientas libres para una TI sobria, accesible y ética</h1>

<p align="center">
  <a href="https://github.com/Institut-du-Numerique-Responsable">Français</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.en.md">English</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.nl.md">Nederlands</a> ·
  <strong>Español</strong> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.it.md">Italiano</a>
</p>

El **Institut du Numérique Responsable (INR, Instituto de TI Responsable)** es una asociación francesa sin ánimo de lucro (loi 1901) creada en 2018. Con ISIT Belgique e ISIT Suisse forma la red europea de los Institutes for Sustainable IT (**ISIT**).

Publicamos aquí **26 repositorios de código abierto**. Sus equipos encuentran en ellos lo necesario para escribir código sobrio, medir la energía y el carbono de un software, auditar un sitio web, diseñar una arquitectura responsable y redactar un contrato público.

[institutnr.org](https://institutnr.org) · [isit-europe.org](https://isit-europe.org) · [isit-be.org](https://isit-be.org/) · [isit-ch.org](https://isit-ch.org) · [contact@institutnr.org](mailto:contact@institutnr.org)

## Empezar por su necesidad

| Usted quiere | Abra |
|---|---|
| Hacer que su asistente de IA escriba código sobrio y accesible | [green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) para Claude Code, [green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) para Codex, [green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) para Mistral Vibe, [green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill) para otros 11 asistentes |
| Aligerar sus consultas SQL y sus esquemas | [green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql) |
| Auditar un sitio web según el RGESN (el marco público francés de ecodiseño de servicios digitales) | [nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli) |
| Redactar una declaración de accesibilidad RGAA (el marco francés de accesibilidad) | [claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite) |
| Detectar el derroche de una aplicación en producción | [perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel) |
| Estimar el impacto de una IA generativa | [eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia) |
| Medir el consumo de un procesador en Linux | [CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL) |
| Diseñar una arquitectura sobria | [architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable) |
| Evaluar la madurez de su organización | [GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR) |
| Redactar un contrato público de TI responsable | [clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2) |
| Calcular su huella digital personal | [myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact) |
| Hacer que los corredores de datos borren sus datos | [libroubli](https://github.com/gridboy/libroubli) |

## Nuestros proyectos

### Escribir código responsable con una IA

Adaptamos una misma base de reglas (RGESN, GR491, Opquast, RGAA) a cada asistente.

- **[green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude)** ([sitio](https://institut-du-numerique-responsable.github.io/green-claude/)): skill, auditoría local y hooks para Claude Code.
- **[green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex)** ([sitio](https://institut-du-numerique-responsable.github.io/green-codex/)): diseño, desarrollo y revisión en Codex, con un balance de TI responsable.
- **[green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe)**: plugin para Mistral Vibe, que solo carga las reglas útiles para el contexto.
- **[green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill)** ([sitio](https://institut-du-numerique-responsable.github.io/green-skill/)): las mismas reglas para otros 11 asistentes, entre ellos Cursor, GitHub Copilot y Gemini CLI.
- **[green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql)** ([sitio](https://institut-du-numerique-responsable.github.io/green-sql/)): 128 reglas para auditar y aligerar consultas SQL, PL/SQL, índices y esquemas.
- **[perf-sentinel-claude](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-claude)**: plugin de Claude Code que escribe pruebas de rendimiento para el cambio en curso.
- **[claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite)** ([sitio](https://institut-du-numerique-responsable.github.io/claude_skill_accessibilite/)): genera una declaración de accesibilidad RGAA según el modelo oficial.

### Medir el impacto

- **[perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel)** ([sitio](https://perf-sentinel.dev)): detecta las consultas N+1 y las llamadas redundantes en las trazas de OpenTelemetry, y luego cuantifica cada llamada evitable en energía y en CO₂.
- **[PerfSentinelHub](https://github.com/Institut-du-Numerique-Responsable/PerfSentinelHub)**: historial de los hallazgos de Perf Sentinel, con una interfaz para lanzar un análisis sin terminal.
- **[perf-sentinel-simulation-lab](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-simulation-lab)**: laboratorio local de Kubernetes que valida Perf Sentinel antes de cada versión.
- **[eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia)**: calcula el carbono, la energía, el agua y los recursos abióticos de una IA generativa.
- **[Energy-Languages](https://github.com/Institut-du-Numerique-Responsable/Energy-Languages)** ([sitio](https://institut-du-numerique-responsable.github.io/Energy-Languages/)): compara el consumo de energía de los lenguajes de programación.
- **[CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL)** ([sitio](https://institut-du-numerique-responsable.github.io/CO2_RAPL/en/)): mide la potencia del procesador en Linux y estima sus emisiones de CO₂.
- **[myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact)** ([sitio](https://myimpact.isit-europe.org/)): calculadora de sus impactos digitales personales.

### Auditar y dirigir

- **[nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli)** ([sitio](https://institut-du-numerique-responsable.github.io/nr-analysis-cli/)): audita el ecodiseño y la accesibilidad de páginas web según el RGESN.
- **[GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR)** ([sitio](https://institut-du-numerique-responsable.github.io/GPC-ONR/)): cuadro de autoevaluación que ayuda a una organización a elegir sus prioridades.
- **[guide-maturite-parties-prenantes](https://github.com/Institut-du-Numerique-Responsable/guide-maturite-parties-prenantes)** ([sitio](https://institut-du-numerique-responsable.github.io/guide-maturite-parties-prenantes/)): 48 preguntas para evaluar la madurez de sus proveedores.

### Diseñar y comprar

- **[architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable)** ([sitio](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)): una guía y 20 fichas de buenas prácticas del grupo de trabajo AIR.
- **[clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2)** ([sitio](https://institutnr.org/clausier-numerique-ecoresponsable)): cláusulas listas para incluir en un contrato público.
- **[bw_camera](https://github.com/Institut-du-Numerique-Responsable/bw_camera)** ([sitio](https://institut-du-numerique-responsable.github.io/bw_camera/)): cámara virtual en blanco y negro para Linux, que reduce el ancho de banda de una videoconferencia.

### Compartir el conocimiento

- **[wiki-nr](https://github.com/Institut-du-Numerique-Responsable/wiki-nr)** ([sitio](https://es.wiki.isit-europe.org/nr/TI_Responsable)): fuentes del Wiki de la TI responsable, en cinco idiomas.
- **[boite_a_outils](https://github.com/Institut-du-Numerique-Responsable/boite_a_outils)** ([sitio](https://sustainableit-tools.isit-europe.org/)): catálogo de herramientas de TI responsable.
- **[charte_benr](https://github.com/Institut-du-Numerique-Responsable/charte_benr)** ([sitio](https://institut-du-numerique-responsable.github.io/charte_benr/)): carta de los voluntarios del INR.

### Hacer limpieza digital

- **[boitenette](https://github.com/Institut-du-Numerique-Responsable/boitenette)**: Boîte Nette localiza los correos inútiles de su buzón, los mueve a la papelera y muestra el espacio liberado. Proyecto en fase de diseño para el Digital Cleanup Day, todavía sin código.

### Proteger sus datos personales

- **[libroubli](https://github.com/gridboy/libroubli)**: solicita el borrado de sus datos personales a cerca de 500 corredores de datos, desde su propio correo electrónico.

Nuestros socios publican herramientas que complementan esta: vea [Herramientas de nuestros socios](#herramientas-de-nuestros-socios).

## Marcos de referencia y servicios en línea

| Recurso | Dirección |
|---|---|
| **GR491**, guía de diseño responsable de servicios digitales | [gr491.isit-europe.org](https://gr491.isit-europe.org) |
| **RIA31**, marco de referencia para una IA responsable | [ref-ia.isit-europe.org](https://ref-ia.isit-europe.org) |
| **WeNR**, medición de la huella digital de las organizaciones | [wenr.isit-europe.org](https://wenr.isit-europe.org) |
| **Cartas** de TI Responsable e IA Responsable | [charter.isit-europe.org](https://charter.isit-europe.org/?lang=es_ES) |
| **Académie NR**, MOOC y formaciones | [academie-nr.org](https://www.academie-nr.org) |
| **Wiki NR**, enciclopedia de la TI responsable | [es.wiki.isit-europe.org](https://es.wiki.isit-europe.org/nr/TI_Responsable) |
| **Digital Cleanup Day** | [digital-cleanup-day.fr](https://digital-cleanup-day.fr) |

## Herramientas de nuestros socios

<details>
<summary>Protección de datos, medición de la IA, ofimática</summary>

<br>

- **[Unlock My Data](https://github.com/les-enovateurs/unlock-my-data)** ([sitio](https://unlock-my-data.com/)), de Les e-novateurs: compara las prácticas de las aplicaciones en materia de privacidad y ayuda a ejercer los derechos del RGPD.
- **[app-privacy-timeline](https://github.com/les-enovateurs/app-privacy-timeline)**, de Les e-novateurs: analiza los permisos y los rastreadores de una aplicación Android, versión tras versión.
- **[cleanup-web](https://github.com/les-enovateurs/cleanup-web)**, de Les e-novateurs: prepara las solicitudes de supresión RGPD a partir de una exportación del correo electrónico.
- **[EcoSurf Analyser](https://github.com/les-enovateurs/estimate-good-website)**, de Les e-novateurs: extensión de navegador que muestra la nota EcoIndex de la página visitada.
- **[EcoTech Knowledge](https://github.com/les-enovateurs/eco-tech-knowledge)** ([sitio](https://knowledge.les-enovateurs.com/)), de Les e-novateurs: biblioteca colaborativa de estudios sobre la TI responsable.
- **[The Lasting Phone](https://github.com/les-enovateurs/the-lasting-phone)**, de Les e-novateurs: juego para eventos que sensibiliza sobre la vida útil de los smartphones.
- **[ImpactIA](https://github.com/SNCFdevelopers/ImpactIA)**, de la SNCF con Resilio y Wavestone: calculadora de la huella de la IA generativa para 50 modelos.
- **[EcoLogits](https://github.com/mlco2/ecologits)** ([sitio](https://ecologits.ai/)), de la asociación CodeCarbon: mide la energía y los impactos de cada llamada de IA generativa por API.
- **[oPPTimiz](https://github.com/groupe-edf/oPPTimiz)**, de EDF: complemento de PowerPoint que aligera sus presentaciones.

</details>

## El equipo

- **Vincent Courboulay**, director científico del INR, profesor e investigador en La Rochelle Université.
- **Guillaume Gallon** ([@gridboy](https://github.com/gridboy)), arquitecto y desarrollador, mantenedor principal de los repositorios.
- **Robin Trassard** ([@robintra](https://github.com/robintra)), Tech Lead Green IT, creador de Perf Sentinel.

Gracias a las personas que contribuyen, en especial a [@jpreisner](https://github.com/jpreisner), [@jules-delecour-dav](https://github.com/jules-delecour-dav), [@overgeynst](https://github.com/overgeynst), [@GChapel](https://github.com/GChapel), [@GaelGirodon](https://github.com/GaelGirodon), [@benoittisserand](https://github.com/benoittisserand), [@onyrakotoarivelo](https://github.com/onyrakotoarivelo), [@Damien-Ar](https://github.com/Damien-Ar) y [@jenovateurs](https://github.com/jenovateurs). Encontrará a los contribuidores de cada repositorio en su archivo `CITATION.cff`.

## Participar

- **Seguir nuestro trabajo:** haga clic en *Follow* en la parte superior de esta página.
- **Contribuir:** abra una *issue* o una *pull request* en el repositorio que prefiera.
- **Proteger su cuenta:** la autenticación en dos fases (2FA) es obligatoria para los miembros y colaboradores de nuestros repositorios ([instrucciones](https://docs.github.com/es/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)).
- **Afiliarse o hacerse voluntario:** [institutnr.org](https://institutnr.org).
- **Escribirnos:** [contact@institutnr.org](mailto:contact@institutnr.org).

## Preguntas frecuentes

<details>
<summary><strong>¿Qué es la TI responsable?</strong></summary>

<br>

La TI responsable reduce la huella ambiental y social de lo digital, pone lo digital al servicio de la transición ecológica y hace que los servicios sean accesibles para todas las personas.
</details>

<details>
<summary><strong>¿Qué son el RGESN y el GR491?</strong></summary>

<br>

El **RGESN** (Référentiel général d'écoconception de services numériques) es el marco público francés de ecodiseño. El **GR491**, publicado por el INR, abarca el medio ambiente, la accesibilidad y la ética. Nuestras herramientas para asistentes de IA y nuestra herramienta de auditoría aplican estos dos marcos.
</details>

<details>
<summary><strong>¿Son libres estas herramientas?</strong></summary>

<br>

Sí. Puede usar, modificar y redistribuir cada uno de los 26 repositorios públicos según la licencia indicada en el repositorio.
</details>

<sub>Lista de repositorios verificada el 20/12/2026.</sub>
