<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/isit-logo-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/isit-logo-couleur.svg" alt="ISIT, Institute for Sustainable IT" width="300">
  </picture>
</p>

<h1 align="center">Open source tools for frugal, accessible and ethical IT</h1>

<p align="center">
  <a href="https://github.com/Institut-du-Numerique-Responsable">Français</a> ·
  <strong>English</strong> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.nl.md">Nederlands</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.es.md">Español</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.it.md">Italiano</a>
</p>

The **Institut du Numérique Responsable (INR, Institute for Sustainable IT)** is a French non-profit association (loi 1901) founded in 2018. With ISIT Belgium and ISIT Switzerland, it forms the European network of Institutes for Sustainable IT (**ISIT**).

We publish **26 open source repositories** here. Your teams can use them to write frugal code, measure the energy and carbon of software, audit a website, design a sustainable architecture and draft a public procurement contract.

[institutnr.org](https://institutnr.org) · [isit-europe.org](https://isit-europe.org) · [isit-be.org](https://isit-be.org/) · [isit-ch.org](https://isit-ch.org) · [contact@institutnr.org](mailto:contact@institutnr.org)

## Start from your need

| You want to | Open |
|---|---|
| Get your AI assistant to write frugal, accessible code | [green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) for Claude Code, [green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) for Codex, [green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) for Mistral Vibe, [green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill) for 11 other assistants |
| Lighten your SQL queries and schemas | [green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql) |
| Audit a website against the RGESN (the French public eco-design framework for digital services) | [nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli) |
| Write an accessibility statement under the RGAA (the French accessibility framework) | [claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite) |
| Spot waste in an application in production | [perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel) |
| Estimate the impact of a generative AI | [eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia) |
| Measure CPU power consumption on Linux | [CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL) |
| Design a frugal architecture | [architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable) |
| Assess the maturity of your organisation | [GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR) |
| Draft a sustainable IT public procurement contract | [clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2) |
| Calculate your personal digital footprint | [myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact) |
| Have data brokers erase your data | [libroubli](https://github.com/gridboy/libroubli) |

## Our projects

### Write responsible code with an AI

We adapt one shared set of rules (RGESN, GR491, Opquast, RGAA) to each assistant.

- **[green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude)** ([site](https://institut-du-numerique-responsable.github.io/green-claude/)): skill, local audit and hooks for Claude Code.
- **[green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex)** ([site](https://institut-du-numerique-responsable.github.io/green-codex/)): design, development and review in Codex, with a sustainable IT report.
- **[green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe)**: plugin for Mistral Vibe that loads only the rules relevant to the context.
- **[green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill)** ([site](https://institut-du-numerique-responsable.github.io/green-skill/)): the same rules for 11 other assistants, including Cursor, GitHub Copilot and Gemini CLI.
- **[green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql)** ([site](https://institut-du-numerique-responsable.github.io/green-sql/)): 128 rules to audit and lighten SQL queries, PL/SQL, indexes and schemas.
- **[perf-sentinel-claude](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-claude)**: Claude Code plugin that writes performance tests for the change in progress.
- **[claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite)** ([site](https://institut-du-numerique-responsable.github.io/claude_skill_accessibilite/)): generates an RGAA accessibility statement that follows the official template.

### Measure the impact

- **[perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel)** ([site](https://perf-sentinel.dev)): detects N+1 queries and redundant calls in OpenTelemetry traces, then puts an energy and CO₂ figure on each avoidable call.
- **[PerfSentinelHub](https://github.com/Institut-du-Numerique-Responsable/PerfSentinelHub)**: history of Perf Sentinel findings, with an interface to start an analysis without a terminal.
- **[perf-sentinel-simulation-lab](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-simulation-lab)**: local Kubernetes lab that validates Perf Sentinel before each release.
- **[eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia)**: calculates the carbon, energy, water and abiotic resources of a generative AI.
- **[Energy-Languages](https://github.com/Institut-du-Numerique-Responsable/Energy-Languages)** ([site](https://institut-du-numerique-responsable.github.io/Energy-Languages/)): compares the energy consumption of programming languages.
- **[CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL)** ([site](https://institut-du-numerique-responsable.github.io/CO2_RAPL/en/)): measures CPU power on Linux and estimates its CO₂ emissions.
- **[myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact)** ([site](https://myimpact.isit-europe.org/)): calculator for your personal digital impacts.

### Audit and steer

- **[nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli)** ([site](https://institut-du-numerique-responsable.github.io/nr-analysis-cli/)): audits the eco-design and accessibility of web pages against the RGESN.
- **[GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR)** ([site](https://institut-du-numerique-responsable.github.io/GPC-ONR/)): self-assessment grid that helps an organisation choose its priorities.
- **[guide-maturite-parties-prenantes](https://github.com/Institut-du-Numerique-Responsable/guide-maturite-parties-prenantes)** ([site](https://institut-du-numerique-responsable.github.io/guide-maturite-parties-prenantes/)): 48 questions to assess the maturity of your suppliers.

### Design and buy

- **[architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable)** ([site](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)): a guide and 20 best-practice sheets from the AIR working group.
- **[clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2)** ([site](https://institutnr.org/clausier-numerique-ecoresponsable)): clauses ready to insert into a public procurement contract.
- **[bw_camera](https://github.com/Institut-du-Numerique-Responsable/bw_camera)** ([site](https://institut-du-numerique-responsable.github.io/bw_camera/)): black-and-white virtual camera for Linux that reduces the bandwidth of a video call.

### Share knowledge

- **[wiki-nr](https://github.com/Institut-du-Numerique-Responsable/wiki-nr)** ([site](https://en.wiki.isit-europe.org/nr/Sustainable_IT)): sources of the Sustainable IT Wiki, in five languages.
- **[boite_a_outils](https://github.com/Institut-du-Numerique-Responsable/boite_a_outils)** ([site](https://sustainableit-tools.isit-europe.org/)): catalogue of sustainable IT tools.
- **[charte_benr](https://github.com/Institut-du-Numerique-Responsable/charte_benr)** ([site](https://institut-du-numerique-responsable.github.io/charte_benr/)): charter for INR volunteers.

### Clean up your digital life

- **[boitenette](https://github.com/Institut-du-Numerique-Responsable/boitenette)**: Boîte Nette finds the useless emails in your mailbox, moves them to the trash and shows the space freed. Project at design stage for the Digital Cleanup Day, with no code yet.

### Protect your personal data

- **[libroubli](https://github.com/gridboy/libroubli)**: asks nearly 500 data brokers to erase your personal data, from your own mailbox.

Our partners publish tools that complement this one: see [Tools from our partners](#tools-from-our-partners).

## Frameworks and online services

| Resource | Address |
|---|---|
| **GR491**, guide to the responsible design of digital services | [gr491.isit-europe.org](https://gr491.isit-europe.org) |
| **RIA31**, framework for responsible AI | [ref-ia.isit-europe.org](https://ref-ia.isit-europe.org) |
| **WeNR**, measurement of the digital footprint of organisations | [wenr.isit-europe.org](https://wenr.isit-europe.org) |
| **Charters** for Sustainable IT and Responsible AI | [charter.isit-europe.org](https://charter.isit-europe.org/?lang=en_GB) |
| **Académie NR**, MOOCs and training courses | [academie-nr.org](https://www.academie-nr.org) |
| **Wiki NR**, encyclopaedia of sustainable IT | [en.wiki.isit-europe.org](https://en.wiki.isit-europe.org/nr/Sustainable_IT) |
| **Digital Cleanup Day** | [digital-cleanup-day.fr](https://digital-cleanup-day.fr) |

## Tools from our partners

<details>
<summary>Data protection, AI measurement, office software</summary>

<br>

- **[Unlock My Data](https://github.com/les-enovateurs/unlock-my-data)** ([site](https://unlock-my-data.com/)), by Les e-novateurs: compares the privacy practices of applications and helps you exercise your GDPR rights.
- **[app-privacy-timeline](https://github.com/les-enovateurs/app-privacy-timeline)**, by Les e-novateurs: analyses the permissions and trackers of an Android application, version after version.
- **[cleanup-web](https://github.com/les-enovateurs/cleanup-web)**, by Les e-novateurs: prepares GDPR deletion requests from a mailbox export.
- **[EcoSurf Analyser](https://github.com/les-enovateurs/estimate-good-website)**, by Les e-novateurs: browser extension that shows the EcoIndex score of the page you visit.
- **[EcoTech Knowledge](https://github.com/les-enovateurs/eco-tech-knowledge)** ([site](https://knowledge.les-enovateurs.com/)), by Les e-novateurs: collaborative library of studies on sustainable IT.
- **[The Lasting Phone](https://github.com/les-enovateurs/the-lasting-phone)**, by Les e-novateurs: event game that raises awareness of smartphone lifespan.
- **[ImpactIA](https://github.com/SNCFdevelopers/ImpactIA)**, by SNCF with Resilio and Wavestone: footprint calculator for generative AI covering 50 models.
- **[EcoLogits](https://github.com/mlco2/ecologits)** ([site](https://ecologits.ai/)), by the CodeCarbon association: measures the energy and impacts of each generative AI call made through an API.
- **[oPPTimiz](https://github.com/groupe-edf/oPPTimiz)**, by EDF: PowerPoint add-in that lightens your presentations.

</details>

## The team

- **Vincent Courboulay**, scientific director of INR, lecturer and researcher at La Rochelle Université.
- **Guillaume Gallon** ([@gridboy](https://github.com/gridboy)), architect and developer, lead maintainer of the repositories.
- **Robin Trassard** ([@robintra](https://github.com/robintra)), Tech Lead Green IT, creator of Perf Sentinel.

Thank you to all contributors, in particular [@jpreisner](https://github.com/jpreisner), [@jules-delecour-dav](https://github.com/jules-delecour-dav), [@overgeynst](https://github.com/overgeynst), [@GChapel](https://github.com/GChapel), [@GaelGirodon](https://github.com/GaelGirodon), [@benoittisserand](https://github.com/benoittisserand), [@onyrakotoarivelo](https://github.com/onyrakotoarivelo), [@Damien-Ar](https://github.com/Damien-Ar) and [@jenovateurs](https://github.com/jenovateurs). You will find the contributors of each repository in its `CITATION.cff` file.

## Get involved

- **Follow our work:** click *Follow* at the top of this page.
- **Contribute:** open an *issue* or a *pull request* in the repository of your choice.
- **Secure your account:** two-factor authentication (2FA) is required for members and collaborators of our repositories ([instructions](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)).
- **Join or volunteer:** [institutnr.org](https://institutnr.org).
- **Write to us:** [contact@institutnr.org](mailto:contact@institutnr.org).

## Frequently asked questions

<details>
<summary><strong>What is sustainable IT?</strong></summary>

<br>

Sustainable IT reduces the environmental and social footprint of digital technology, puts digital technology at the service of the ecological transition and makes services accessible to everyone.
</details>

<details>
<summary><strong>What are the RGESN and the GR491?</strong></summary>

<br>

The **RGESN** (Référentiel général d'écoconception de services numériques) is the French public eco-design framework for digital services. The **GR491**, published by INR, covers the environment, accessibility and ethics. Our tools for AI assistants and our audit tool apply both frameworks.
</details>

<details>
<summary><strong>Are these tools free and open source?</strong></summary>

<br>

Yes. You can use, modify and redistribute each of the 26 public repositories under the licence stated in the repository.
</details>

<sub>Repository list checked on 20 December 2026.</sub>
