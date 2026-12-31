<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-couleur.svg" alt="Institut du Numérique Responsable" width="300">
  </picture>
</p>

<h1 align="center">Des outils libres pour un numérique sobre, accessible et éthique</h1>

<p align="center">
  <strong>Français</strong> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.en.md">English</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.nl.md">Nederlands</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.es.md">Español</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.it.md">Italiano</a>
</p>

L'**Institut du Numérique Responsable (INR)** est une association française loi 1901 créée en 2018. Avec ISIT Belgique et ISIT Suisse, il forme le réseau européen des Institutes for Sustainable IT (**ISIT**).

Nous publions ici **26 dépôts open source**. Vos équipes y trouvent de quoi écrire du code sobre, mesurer l'énergie et le carbone d'un logiciel, auditer un site, concevoir une architecture responsable et rédiger un marché public.

[institutnr.org](https://institutnr.org) · [isit-europe.org](https://isit-europe.org) · [isit-be.org](https://isit-be.org/) · [isit-ch.org](https://isit-ch.org) · [contact@institutnr.org](mailto:contact@institutnr.org)

## Commencer par votre besoin

| Vous voulez | Ouvrez |
|---|---|
| Faire écrire du code sobre et accessible à votre assistant IA | [green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) pour Claude Code, [green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) pour Codex, [green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) pour Mistral Vibe, [green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill) pour 11 autres assistants |
| Alléger vos requêtes SQL et vos schémas | [green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql) |
| Auditer un site web selon le RGESN | [nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli) |
| Rédiger une déclaration d'accessibilité RGAA | [claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite) |
| Repérer le gaspillage d'une application en production | [perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel) |
| Estimer l'impact d'une IA générative | [eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia) |
| Mesurer la consommation d'un processeur sous Linux | [CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL) |
| Concevoir une architecture sobre | [architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable) |
| Évaluer la maturité de votre organisation | [GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR) |
| Rédiger un marché public numérique responsable | [clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2) |
| Calculer votre empreinte numérique personnelle | [myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact) |
| Faire effacer vos données chez les courtiers en données | [libroubli](https://github.com/gridboy/libroubli) |

## Nos projets

### Écrire du code responsable avec une IA

Nous adaptons un même socle de règles (RGESN, GR491, Opquast, RGAA) à chaque assistant.

- **[green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude)** ([site](https://institut-du-numerique-responsable.github.io/green-claude/)) : skill, audit local et hooks pour Claude Code.
- **[green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex)** ([site](https://institut-du-numerique-responsable.github.io/green-codex/)) : conception, développement et revue dans Codex, avec un bilan numérique responsable.
- **[green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe)** : plugin pour Mistral Vibe, qui ne charge que les règles utiles au contexte.
- **[green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill)** ([site](https://institut-du-numerique-responsable.github.io/green-skill/)) : les mêmes règles pour 11 autres assistants, dont Cursor, GitHub Copilot et Gemini CLI.
- **[green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql)** ([site](https://institut-du-numerique-responsable.github.io/green-sql/)) : 128 règles pour auditer et alléger requêtes SQL, PL/SQL, index et schémas.
- **[perf-sentinel-claude](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-claude)** : plugin Claude Code qui écrit des tests de performance pour le changement en cours.
- **[claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite)** ([site](https://institut-du-numerique-responsable.github.io/claude_skill_accessibilite/)) : génère une déclaration d'accessibilité RGAA au modèle officiel.

### Mesurer l'impact

- **[perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel)** ([site](https://perf-sentinel.dev)) : détecte les requêtes N+1 et les appels redondants dans les traces OpenTelemetry, puis chiffre chaque appel évitable en énergie et en CO₂.
- **[PerfSentinelHub](https://github.com/Institut-du-Numerique-Responsable/PerfSentinelHub)** : historique des constats de Perf Sentinel, avec une interface pour lancer une analyse sans terminal.
- **[perf-sentinel-simulation-lab](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-simulation-lab)** : laboratoire Kubernetes local qui valide Perf Sentinel avant chaque version.
- **[eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia)** : calcule le carbone, l'énergie, l'eau et les ressources abiotiques d'une IA générative.
- **[Energy-Languages](https://github.com/Institut-du-Numerique-Responsable/Energy-Languages)** ([site](https://institut-du-numerique-responsable.github.io/Energy-Languages/)) : compare la consommation d'énergie des langages de programmation.
- **[CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL)** ([site](https://institut-du-numerique-responsable.github.io/CO2_RAPL/)) : mesure la puissance du processeur sous Linux et estime ses émissions de CO₂.
- **[myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact)** ([site](https://myimpact.isit-europe.org/)) : calculatrice de vos impacts numériques personnels.

### Auditer et piloter

- **[nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli)** ([site](https://institut-du-numerique-responsable.github.io/nr-analysis-cli/)) : audite l'écoconception et l'accessibilité de pages web selon le RGESN.
- **[GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR)** ([site](https://institut-du-numerique-responsable.github.io/GPC-ONR/)) : grille d'auto-évaluation qui aide une organisation à choisir ses priorités.
- **[guide-maturite-parties-prenantes](https://github.com/Institut-du-Numerique-Responsable/guide-maturite-parties-prenantes)** ([site](https://institut-du-numerique-responsable.github.io/guide-maturite-parties-prenantes/)) : 48 questions pour évaluer la maturité de vos fournisseurs.

### Concevoir et acheter

- **[architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable)** ([site](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)) : un guide et 20 fiches de bonnes pratiques du groupe de travail AIR.
- **[clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2)** ([site](https://institutnr.org/clausier-numerique-ecoresponsable)) : des clauses prêtes à intégrer dans un marché public.
- **[bw_camera](https://github.com/Institut-du-Numerique-Responsable/bw_camera)** ([site](https://institut-du-numerique-responsable.github.io/bw_camera/)) : caméra virtuelle noir et blanc pour Linux, qui réduit la bande passante d'une visioconférence.

### Partager les savoirs

- **[wiki-nr](https://github.com/Institut-du-Numerique-Responsable/wiki-nr)** ([site](https://fr.wiki.isit-europe.org/nr/Accueil)) : sources du Wiki du numérique responsable, en cinq langues.
- **[boite_a_outils](https://github.com/Institut-du-Numerique-Responsable/boite_a_outils)** ([site](https://sustainableit-tools.isit-europe.org/)) : catalogue d'outils du numérique responsable.
- **[charte_benr](https://github.com/Institut-du-Numerique-Responsable/charte_benr)** ([site](https://institut-du-numerique-responsable.github.io/charte_benr/)) : charte des bénévoles de l'INR.

### Faire le ménage numérique

- **[boitenette](https://github.com/Institut-du-Numerique-Responsable/boitenette)** : Boîte Nette repère les emails inutiles de votre messagerie, les déplace vers la corbeille et affiche le poids libéré. Projet en conception pour le Digital Cleanup Day, sans code pour l'instant.

### Protéger ses données personnelles

- **[libroubli](https://github.com/gridboy/libroubli)** : demande l'effacement de vos données personnelles à près de 500 courtiers en données, depuis votre propre messagerie.

Nos partenaires publient des outils qui complètent celui-ci : voir [Outils de nos partenaires](#outils-de-nos-partenaires).

## Référentiels et services en ligne

| Ressource | Adresse |
|---|---|
| **GR491**, guide de conception responsable de services numériques | [gr491.isit-europe.org](https://gr491.isit-europe.org) |
| **RIA31**, référentiel pour une IA responsable | [ref-ia.isit-europe.org](https://ref-ia.isit-europe.org) |
| **WeNR**, mesure de l'empreinte numérique des organisations | [wenr.isit-europe.org](https://wenr.isit-europe.org) |
| **Chartes** Numérique Responsable et IA Responsable | [charter.isit-europe.org](https://charter.isit-europe.org/?lang=fr_FR) |
| **Académie NR**, MOOC et formations | [academie-nr.org](https://www.academie-nr.org) |
| **Wiki NR**, encyclopédie du numérique responsable | [fr.wiki.isit-europe.org](https://fr.wiki.isit-europe.org/nr/Accueil) |
| **Digital Cleanup Day** | [digital-cleanup-day.fr](https://digital-cleanup-day.fr) |

## Outils de nos partenaires

<details>
<summary>Protection des données, mesure de l'IA, bureautique</summary>

<br>

- **[Unlock My Data](https://github.com/les-enovateurs/unlock-my-data)** ([site](https://unlock-my-data.com/)), par Les e-novateurs : compare les pratiques des applications en matière de vie privée et aide à exercer ses droits RGPD.
- **[app-privacy-timeline](https://github.com/les-enovateurs/app-privacy-timeline)**, par Les e-novateurs : analyse les permissions et les traceurs d'une application Android, version après version.
- **[cleanup-web](https://github.com/les-enovateurs/cleanup-web)**, par Les e-novateurs : prépare les demandes de suppression RGPD à partir d'un export de messagerie.
- **[EcoSurf Analyser](https://github.com/les-enovateurs/estimate-good-website)**, par Les e-novateurs : extension de navigateur qui affiche la note EcoIndex de la page visitée.
- **[EcoTech Knowledge](https://github.com/les-enovateurs/eco-tech-knowledge)** ([site](https://knowledge.les-enovateurs.com/)), par Les e-novateurs : bibliothèque collaborative d'études sur le numérique responsable.
- **[The Lasting Phone](https://github.com/les-enovateurs/the-lasting-phone)**, par Les e-novateurs : jeu pour événements qui sensibilise à la durée de vie des smartphones.
- **[ImpactIA](https://github.com/SNCFdevelopers/ImpactIA)**, par la SNCF avec Resilio et Wavestone : calculateur d'empreinte de l'IA générative pour 50 modèles.
- **[EcoLogits](https://github.com/mlco2/ecologits)** ([site](https://ecologits.ai/)), par l'association CodeCarbon : mesure l'énergie et les impacts de chaque appel d'IA générative par API.
- **[oPPTimiz](https://github.com/groupe-edf/oPPTimiz)**, par EDF : complément PowerPoint qui allège vos présentations.

</details>

## L'équipe

- **Vincent Courboulay**, directeur scientifique de l'INR, enseignant-chercheur à La Rochelle Université.
- **Guillaume Gallon** ([@gridboy](https://github.com/gridboy)), architecte et développeur, mainteneur principal des dépôts.
- **Robin Trassard** ([@robintra](https://github.com/robintra)), Tech Lead Green IT, créateur de Perf Sentinel.

Merci aux contributrices et contributeurs, en particulier [@jpreisner](https://github.com/jpreisner), [@jules-delecour-dav](https://github.com/jules-delecour-dav), [@overgeynst](https://github.com/overgeynst), [@GChapel](https://github.com/GChapel), [@GaelGirodon](https://github.com/GaelGirodon), [@benoittisserand](https://github.com/benoittisserand), [@onyrakotoarivelo](https://github.com/onyrakotoarivelo), [@Damien-Ar](https://github.com/Damien-Ar) et [@jenovateurs](https://github.com/jenovateurs). Vous trouvez les contributeurs de chaque dépôt dans son fichier `CITATION.cff`.

## Participer

- **Suivre nos travaux :** cliquez sur *Follow* en haut de cette page.
- **Contribuer :** ouvrez une *issue* ou une *pull request* dans le dépôt de votre choix.
- **Sécuriser votre compte :** la double authentification (2FA) est obligatoire pour les membres et collaborateurs de nos dépôts ([mode d'emploi](https://docs.github.com/fr/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)).
- **Adhérer ou devenir bénévole :** [institutnr.org](https://institutnr.org).
- **Nous écrire :** [contact@institutnr.org](mailto:contact@institutnr.org).

## Questions fréquentes

<details>
<summary><strong>Qu'est-ce que le numérique responsable ?</strong></summary>

<br>

Le numérique responsable réduit l'empreinte environnementale et sociale du numérique, met le numérique au service de la transition écologique et rend les services accessibles à toutes et tous.
</details>

<details>
<summary><strong>Qu'est-ce que le RGESN et le GR491 ?</strong></summary>

<br>

Le **RGESN** (Référentiel général d'écoconception de services numériques) est le référentiel public français d'écoconception. Le **GR491**, publié par l'INR, couvre l'environnement, l'accessibilité et l'éthique. Nos outils pour assistants IA et notre outil d'audit appliquent ces deux référentiels.
</details>

<details>
<summary><strong>Ces outils sont-ils libres ?</strong></summary>

<br>

Oui. Vous pouvez utiliser, modifier et redistribuer chacun des 26 dépôts publics selon la licence indiquée dans le dépôt.
</details>

<sub>Liste des dépôts vérifiée le 20/12/2026.</sub>
