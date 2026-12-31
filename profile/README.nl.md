<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/isit-logo-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/isit-logo-couleur.svg" alt="ISIT, Institute for Sustainable IT" width="300">
  </picture>
</p>

<h1 align="center">Vrije tools voor zuinige, toegankelijke en ethische IT</h1>

<p align="center">
  <a href="https://github.com/Institut-du-Numerique-Responsable">Français</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.en.md">English</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <strong>Nederlands</strong> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.es.md">Español</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.it.md">Italiano</a>
</p>

Het **Institut du Numérique Responsable (INR, Instituut voor Duurzame IT)** is een Franse vereniging zonder winstoogmerk (loi 1901), opgericht in 2018. Samen met ISIT België en ISIT Zwitserland vormt het het Europese netwerk van de Institutes for Sustainable IT (**ISIT**).

Wij publiceren hier **26 open source-repository's**. Uw teams vinden er wat ze nodig hebben om zuinige code te schrijven, de energie en de CO₂ van software te meten, een website te auditen, een duurzame architectuur te ontwerpen en een overheidsopdracht op te stellen.

[institutnr.org](https://institutnr.org) · [isit-europe.org](https://isit-europe.org) · [isit-be.org](https://isit-be.org/) · [isit-ch.org](https://isit-ch.org) · [contact@institutnr.org](mailto:contact@institutnr.org)

## Begin bij uw behoefte

| U wilt | Open |
|---|---|
| Uw AI-assistent zuinige en toegankelijke code laten schrijven | [green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) voor Claude Code, [green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) voor Codex, [green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) voor Mistral Vibe, [green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill) voor 11 andere assistenten |
| Uw SQL-query's en schema's lichter maken | [green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql) |
| Een website auditen volgens het RGESN (het Franse overheidskader voor ecodesign van digitale diensten) | [nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli) |
| Een toegankelijkheidsverklaring opstellen volgens het RGAA (het Franse toegankelijkheidskader) | [claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite) |
| Verspilling opsporen in een applicatie in productie | [perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel) |
| De impact van generatieve AI schatten | [eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia) |
| Het verbruik van een processor onder Linux meten | [CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL) |
| Een zuinige architectuur ontwerpen | [architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable) |
| De maturiteit van uw organisatie beoordelen | [GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR) |
| Een overheidsopdracht voor duurzame IT opstellen | [clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2) |
| Uw persoonlijke digitale voetafdruk berekenen | [myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact) |
| Uw gegevens laten wissen bij datahandelaren | [libroubli](https://github.com/gridboy/libroubli) |

## Onze projecten

### Verantwoorde code schrijven met AI

Wij passen één gemeenschappelijke set regels (RGESN, GR491, Opquast, RGAA) aan elke assistent aan.

- **[green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude)** ([site](https://institut-du-numerique-responsable.github.io/green-claude/)): skill, lokale audit en hooks voor Claude Code.
- **[green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex)** ([site](https://institut-du-numerique-responsable.github.io/green-codex/)): ontwerp, ontwikkeling en review in Codex, met een balans voor duurzame IT.
- **[green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe)**: plug-in voor Mistral Vibe, die alleen de regels laadt die nuttig zijn voor de context.
- **[green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill)** ([site](https://institut-du-numerique-responsable.github.io/green-skill/)): dezelfde regels voor 11 andere assistenten, waaronder Cursor, GitHub Copilot en Gemini CLI.
- **[green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql)** ([site](https://institut-du-numerique-responsable.github.io/green-sql/)): 128 regels om SQL-query's, PL/SQL, indexen en schema's te auditen en lichter te maken.
- **[perf-sentinel-claude](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-claude)**: plug-in voor Claude Code die prestatietests schrijft voor de lopende wijziging.
- **[claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite)** ([site](https://institut-du-numerique-responsable.github.io/claude_skill_accessibilite/)): genereert een RGAA-toegankelijkheidsverklaring volgens het officiële model.

### De impact meten

- **[perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel)** ([site](https://perf-sentinel.dev)): detecteert N+1-query's en overbodige aanroepen in OpenTelemetry-traces en berekent daarna voor elke vermijdbare aanroep de energie en de CO₂.
- **[PerfSentinelHub](https://github.com/Institut-du-Numerique-Responsable/PerfSentinelHub)**: historiek van de bevindingen van Perf Sentinel, met een interface om een analyse te starten zonder terminal.
- **[perf-sentinel-simulation-lab](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-simulation-lab)**: lokaal Kubernetes-lab dat Perf Sentinel valideert vóór elke versie.
- **[eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia)**: berekent de CO₂, de energie, het water en de abiotische grondstoffen van generatieve AI.
- **[Energy-Languages](https://github.com/Institut-du-Numerique-Responsable/Energy-Languages)** ([site](https://institut-du-numerique-responsable.github.io/Energy-Languages/)): vergelijkt het energieverbruik van programmeertalen.
- **[CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL)** ([site](https://institut-du-numerique-responsable.github.io/CO2_RAPL/en/)): meet het vermogen van de processor onder Linux en schat de CO₂-uitstoot ervan.
- **[myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact)** ([site](https://myimpact.isit-europe.org/)): rekentool voor uw persoonlijke digitale impact.

### Auditen en sturen

- **[nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli)** ([site](https://institut-du-numerique-responsable.github.io/nr-analysis-cli/)): audit het ecodesign en de toegankelijkheid van webpagina's volgens het RGESN.
- **[GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR)** ([site](https://institut-du-numerique-responsable.github.io/GPC-ONR/)): zelfevaluatierooster dat een organisatie helpt haar prioriteiten te kiezen.
- **[guide-maturite-parties-prenantes](https://github.com/Institut-du-Numerique-Responsable/guide-maturite-parties-prenantes)** ([site](https://institut-du-numerique-responsable.github.io/guide-maturite-parties-prenantes/)): 48 vragen om de maturiteit van uw leveranciers te beoordelen.

### Ontwerpen en inkopen

- **[architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable)** ([site](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)): een gids en 20 fiches met goede praktijken van de werkgroep AIR.
- **[clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2)** ([site](https://institutnr.org/clausier-numerique-ecoresponsable)): clausules die u direct in een overheidsopdracht kunt opnemen.
- **[bw_camera](https://github.com/Institut-du-Numerique-Responsable/bw_camera)** ([site](https://institut-du-numerique-responsable.github.io/bw_camera/)): virtuele zwart-witcamera voor Linux, die de bandbreedte van een videovergadering verlaagt.

### Kennis delen

- **[wiki-nr](https://github.com/Institut-du-Numerique-Responsable/wiki-nr)** ([site](https://nl.wiki.isit-europe.org/nr/Duurzame_IT)): bronnen van de Wiki over duurzame IT, in vijf talen.
- **[boite_a_outils](https://github.com/Institut-du-Numerique-Responsable/boite_a_outils)** ([site](https://sustainableit-tools.isit-europe.org/)): catalogus van tools voor duurzame IT.
- **[charte_benr](https://github.com/Institut-du-Numerique-Responsable/charte_benr)** ([site](https://institut-du-numerique-responsable.github.io/charte_benr/)): handvest van de vrijwilligers van het INR.

### Digitaal opruimen

- **[boitenette](https://github.com/Institut-du-Numerique-Responsable/boitenette)**: Boîte Nette spoort overbodige e-mails in uw mailbox op, verplaatst ze naar de prullenbak en toont de vrijgemaakte opslagruimte. Project in de ontwerpfase voor de Digital Cleanup Day, nog zonder code.

### Persoonsgegevens beschermen

- **[libroubli](https://github.com/gridboy/libroubli)**: vraagt bijna 500 datahandelaren om uw persoonsgegevens te wissen, vanuit uw eigen mailbox.

Onze partners publiceren tools die deze tool aanvullen: zie [Tools van onze partners](#tools-van-onze-partners).

## Referentiekaders en onlinediensten

| Bron | Adres |
|---|---|
| **GR491**, gids voor verantwoord ontwerp van digitale diensten | [gr491.isit-europe.org](https://gr491.isit-europe.org) |
| **RIA31**, referentiekader voor verantwoorde AI | [ref-ia.isit-europe.org](https://ref-ia.isit-europe.org) |
| **WeNR**, meting van de digitale voetafdruk van organisaties | [wenr.isit-europe.org](https://wenr.isit-europe.org) |
| **Handvesten** Duurzame IT en Verantwoorde AI | [charter.isit-europe.org](https://charter.isit-europe.org/?lang=nl_NL) |
| **Académie NR**, MOOC's en opleidingen | [academie-nr.org](https://www.academie-nr.org) |
| **Wiki NR**, encyclopedie over duurzame IT | [nl.wiki.isit-europe.org](https://nl.wiki.isit-europe.org/nr/Duurzame_IT) |
| **Digital Cleanup Day** | [digital-cleanup-day.fr](https://digital-cleanup-day.fr) |

## Tools van onze partners

<details>
<summary>Gegevensbescherming, meting van AI, kantoorsoftware</summary>

<br>

- **[Unlock My Data](https://github.com/les-enovateurs/unlock-my-data)** ([site](https://unlock-my-data.com/)), door Les e-novateurs: vergelijkt hoe applicaties met privacy omgaan en helpt u uw AVG-rechten uit te oefenen.
- **[app-privacy-timeline](https://github.com/les-enovateurs/app-privacy-timeline)**, door Les e-novateurs: analyseert de machtigingen en de trackers van een Android-applicatie, versie na versie.
- **[cleanup-web](https://github.com/les-enovateurs/cleanup-web)**, door Les e-novateurs: bereidt AVG-verwijderingsverzoeken voor op basis van een export van uw mailbox.
- **[EcoSurf Analyser](https://github.com/les-enovateurs/estimate-good-website)**, door Les e-novateurs: browserextensie die de EcoIndex-score van de bezochte pagina toont.
- **[EcoTech Knowledge](https://github.com/les-enovateurs/eco-tech-knowledge)** ([site](https://knowledge.les-enovateurs.com/)), door Les e-novateurs: gezamenlijke bibliotheek met studies over duurzame IT.
- **[The Lasting Phone](https://github.com/les-enovateurs/the-lasting-phone)**, door Les e-novateurs: spel voor evenementen dat mensen bewust maakt van de levensduur van smartphones.
- **[ImpactIA](https://github.com/SNCFdevelopers/ImpactIA)**, door de SNCF met Resilio en Wavestone: rekentool voor de voetafdruk van generatieve AI, voor 50 modellen.
- **[EcoLogits](https://github.com/mlco2/ecologits)** ([site](https://ecologits.ai/)), door de vereniging CodeCarbon: meet de energie en de impact van elke API-aanroep van generatieve AI.
- **[oPPTimiz](https://github.com/groupe-edf/oPPTimiz)**, door EDF: PowerPoint-invoegtoepassing die uw presentaties lichter maakt.

</details>

## Het team

- **Vincent Courboulay**, wetenschappelijk directeur van het INR, docent-onderzoeker aan La Rochelle Université.
- **Guillaume Gallon** ([@gridboy](https://github.com/gridboy)), architect en ontwikkelaar, hoofdbeheerder van de repository's.
- **Robin Trassard** ([@robintra](https://github.com/robintra)), Tech Lead Green IT, maker van Perf Sentinel.

Dank aan iedereen die bijdraagt, in het bijzonder [@jpreisner](https://github.com/jpreisner), [@jules-delecour-dav](https://github.com/jules-delecour-dav), [@overgeynst](https://github.com/overgeynst), [@GChapel](https://github.com/GChapel), [@GaelGirodon](https://github.com/GaelGirodon), [@benoittisserand](https://github.com/benoittisserand), [@onyrakotoarivelo](https://github.com/onyrakotoarivelo), [@Damien-Ar](https://github.com/Damien-Ar) en [@jenovateurs](https://github.com/jenovateurs). U vindt de bijdragers van elke repository in het bestand `CITATION.cff`.

## Meedoen

- **Ons werk volgen:** klik op *Follow* bovenaan deze pagina.
- **Bijdragen:** open een *issue* of een *pull request* in de repository van uw keuze.
- **Uw account beveiligen:** tweestapsverificatie (2FA) is verplicht voor leden en medewerkers van onze repository's ([handleiding, in het Engels](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)).
- **Lid of vrijwilliger worden:** [institutnr.org](https://institutnr.org).
- **Ons schrijven:** [contact@institutnr.org](mailto:contact@institutnr.org).

## Veelgestelde vragen

<details>
<summary><strong>Wat is duurzame IT?</strong></summary>

<br>

Duurzame IT verkleint de ecologische en sociale voetafdruk van digitale technologie, zet die technologie in voor de ecologische transitie en maakt diensten toegankelijk voor iedereen.
</details>

<details>
<summary><strong>Wat zijn het RGESN en de GR491?</strong></summary>

<br>

Het **RGESN** (Référentiel général d'écoconception de services numériques) is het Franse overheidskader voor ecodesign. De **GR491**, gepubliceerd door het INR, behandelt milieu, toegankelijkheid en ethiek. Onze tools voor AI-assistenten en onze audittool passen beide kaders toe.
</details>

<details>
<summary><strong>Zijn deze tools vrij?</strong></summary>

<br>

Ja. U mag elk van de 26 openbare repository's gebruiken, wijzigen en verder verspreiden volgens de licentie die in de repository staat.
</details>

<sub>Lijst van repository's gecontroleerd op 20-12-2026.</sub>
