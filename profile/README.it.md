<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/isit-logo-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/isit-logo-couleur.svg" alt="ISIT, Institute for Sustainable IT" width="300">
  </picture>
</p>

<h1 align="center">Strumenti liberi per un digitale sobrio, accessibile ed etico</h1>

<p align="center">
  <a href="https://github.com/Institut-du-Numerique-Responsable">Français</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.en.md">English</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.de.md">Deutsch</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.nl.md">Nederlands</a> ·
  <a href="https://github.com/Institut-du-Numerique-Responsable/.github/blob/main/profile/README.es.md">Español</a> ·
  <strong>Italiano</strong>
</p>

L'**Institut du Numérique Responsable (INR, Istituto per il digitale responsabile)** è un'associazione francese senza scopo di lucro (loi 1901) fondata nel 2018. Con ISIT Belgique e ISIT Suisse forma la rete europea degli Institutes for Sustainable IT (**ISIT**).

Qui pubblichiamo **26 repository open source**. I vostri team vi trovano il necessario per scrivere codice sobrio, misurare l'energia e il carbonio di un software, verificare un sito, progettare un'architettura responsabile e redigere un appalto pubblico.

[institutnr.org](https://institutnr.org) · [isit-europe.org](https://isit-europe.org) · [isit-be.org](https://isit-be.org/) · [isit-ch.org](https://isit-ch.org) · [contact@institutnr.org](mailto:contact@institutnr.org)

## Iniziare dal proprio bisogno

| Volete | Aprite |
|---|---|
| Far scrivere codice sobrio e accessibile al vostro assistente IA | [green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) per Claude Code, [green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) per Codex, [green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) per Mistral Vibe, [green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill) per altri 11 assistenti |
| Alleggerire le vostre query SQL e i vostri schemi | [green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql) |
| Verificare un sito web secondo il RGESN (il quadro pubblico francese di ecoprogettazione dei servizi digitali) | [nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli) |
| Redigere una dichiarazione di accessibilità RGAA (il quadro francese per l'accessibilità) | [claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite) |
| Individuare gli sprechi di un'applicazione in produzione | [perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel) |
| Stimare l'impatto di un'IA generativa | [eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia) |
| Misurare il consumo di un processore su Linux | [CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL) |
| Progettare un'architettura sobria | [architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable) |
| Valutare la maturità della vostra organizzazione | [GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR) |
| Redigere un appalto pubblico per il digitale responsabile | [clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2) |
| Calcolare la vostra impronta digitale personale | [myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact) |
| Far cancellare i vostri dati presso i data broker | [libroubli](https://github.com/gridboy/libroubli) |

## I nostri progetti

### Scrivere codice responsabile con un'IA

Adattiamo una stessa base di regole (RGESN, GR491, Opquast, RGAA) a ogni assistente.

- **[green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude)** ([sito](https://institut-du-numerique-responsable.github.io/green-claude/)): skill, audit locale e hook per Claude Code.
- **[green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex)** ([sito](https://institut-du-numerique-responsable.github.io/green-codex/)): progettazione, sviluppo e revisione in Codex, con un bilancio di digitale responsabile.
- **[green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe)**: plugin per Mistral Vibe, che carica solo le regole utili al contesto.
- **[green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill)** ([sito](https://institut-du-numerique-responsable.github.io/green-skill/)): le stesse regole per altri 11 assistenti, tra cui Cursor, GitHub Copilot e Gemini CLI.
- **[green-sql](https://github.com/Institut-du-Numerique-Responsable/green-sql)** ([sito](https://institut-du-numerique-responsable.github.io/green-sql/)): 128 regole per verificare e alleggerire query SQL, PL/SQL, indici e schemi.
- **[perf-sentinel-claude](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-claude)**: plugin Claude Code che scrive test di prestazioni per la modifica in corso.
- **[claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite)** ([sito](https://institut-du-numerique-responsable.github.io/claude_skill_accessibilite/)): genera una dichiarazione di accessibilità RGAA secondo il modello ufficiale.

### Misurare l'impatto

- **[perf-sentinel](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel)** ([sito](https://perf-sentinel.dev)): rileva le query N+1 e le chiamate ridondanti nelle tracce OpenTelemetry, poi quantifica ogni chiamata evitabile in energia e in CO₂.
- **[PerfSentinelHub](https://github.com/Institut-du-Numerique-Responsable/PerfSentinelHub)**: storico dei rilievi di Perf Sentinel, con un'interfaccia per avviare un'analisi senza terminale.
- **[perf-sentinel-simulation-lab](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-simulation-lab)**: laboratorio Kubernetes locale che convalida Perf Sentinel prima di ogni versione.
- **[eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia)**: calcola il carbonio, l'energia, l'acqua e le risorse abiotiche di un'IA generativa.
- **[Energy-Languages](https://github.com/Institut-du-Numerique-Responsable/Energy-Languages)** ([sito](https://institut-du-numerique-responsable.github.io/Energy-Languages/)): confronta il consumo di energia dei linguaggi di programmazione.
- **[CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL)** ([sito](https://institut-du-numerique-responsable.github.io/CO2_RAPL/en/)): misura la potenza del processore su Linux e stima le sue emissioni di CO₂.
- **[myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact)** ([sito](https://myimpact.isit-europe.org/)): calcolatrice dei vostri impatti digitali personali.

### Verificare e governare

- **[nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli)** ([sito](https://institut-du-numerique-responsable.github.io/nr-analysis-cli/)): verifica l'ecoprogettazione e l'accessibilità di pagine web secondo il RGESN.
- **[GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR)** ([sito](https://institut-du-numerique-responsable.github.io/GPC-ONR/)): griglia di autovalutazione che aiuta un'organizzazione a scegliere le sue priorità.
- **[guide-maturite-parties-prenantes](https://github.com/Institut-du-Numerique-Responsable/guide-maturite-parties-prenantes)** ([sito](https://institut-du-numerique-responsable.github.io/guide-maturite-parties-prenantes/)): 48 domande per valutare la maturità dei vostri fornitori.

### Progettare e acquistare

- **[architecture-informatique-responsable](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable)** ([sito](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)): una guida e 20 schede di buone pratiche del gruppo di lavoro AIR.
- **[clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2)** ([sito](https://institutnr.org/clausier-numerique-ecoresponsable)): clausole pronte da inserire in un appalto pubblico.
- **[bw_camera](https://github.com/Institut-du-Numerique-Responsable/bw_camera)** ([sito](https://institut-du-numerique-responsable.github.io/bw_camera/)): videocamera virtuale in bianco e nero per Linux, che riduce la banda usata da una videoconferenza.

### Condividere le conoscenze

- **[wiki-nr](https://github.com/Institut-du-Numerique-Responsable/wiki-nr)** ([sito](https://en.wiki.isit-europe.org/nr/Sustainable_IT)) (in inglese): sorgenti del Wiki del digitale responsabile, in cinque lingue.
- **[boite_a_outils](https://github.com/Institut-du-Numerique-Responsable/boite_a_outils)** ([sito](https://sustainableit-tools.isit-europe.org/)): catalogo di strumenti del digitale responsabile.
- **[charte_benr](https://github.com/Institut-du-Numerique-Responsable/charte_benr)** ([sito](https://institut-du-numerique-responsable.github.io/charte_benr/)): carta dei volontari dell'INR.

### Fare pulizia digitale

- **[boitenette](https://github.com/Institut-du-Numerique-Responsable/boitenette)**: Boîte Nette individua le email inutili della vostra casella di posta, le sposta nel cestino e mostra lo spazio liberato. Progetto in fase di progettazione per il Digital Cleanup Day, ancora senza codice.

### Proteggere i propri dati personali

- **[libroubli](https://github.com/gridboy/libroubli)**: chiede la cancellazione dei vostri dati personali a quasi 500 data broker, dalla vostra casella di posta.

I nostri partner pubblicano strumenti che completano questo: vedete [Strumenti dei nostri partner](#strumenti-dei-nostri-partner).

## Quadri di riferimento e servizi online

| Risorsa | Indirizzo |
|---|---|
| **GR491**, guida alla progettazione responsabile di servizi digitali | [gr491.isit-europe.org](https://gr491.isit-europe.org) |
| **RIA31**, quadro di riferimento per un'IA responsabile | [ref-ia.isit-europe.org](https://ref-ia.isit-europe.org) |
| **WeNR**, misura dell'impronta digitale delle organizzazioni | [wenr.isit-europe.org](https://wenr.isit-europe.org) |
| **Carte** del digitale responsabile e dell'IA responsabile | [charter.isit-europe.org](https://charter.isit-europe.org/?lang=it_IT) |
| **Académie NR**, MOOC e corsi di formazione | [academie-nr.org](https://www.academie-nr.org) |
| **Wiki NR**, enciclopedia del digitale responsabile (in inglese) | [en.wiki.isit-europe.org](https://en.wiki.isit-europe.org/nr/Sustainable_IT) |
| **Digital Cleanup Day** | [digital-cleanup-day.fr](https://digital-cleanup-day.fr) |

## Strumenti dei nostri partner

<details>
<summary>Protezione dei dati, misura dell'IA, strumenti per l'ufficio</summary>

<br>

- **[Unlock My Data](https://github.com/les-enovateurs/unlock-my-data)** ([sito](https://unlock-my-data.com/)), di Les e-novateurs: confronta le pratiche delle applicazioni in materia di privacy e aiuta a esercitare i propri diritti GDPR.
- **[app-privacy-timeline](https://github.com/les-enovateurs/app-privacy-timeline)**, di Les e-novateurs: analizza i permessi e i tracker di un'applicazione Android, versione dopo versione.
- **[cleanup-web](https://github.com/les-enovateurs/cleanup-web)**, di Les e-novateurs: prepara le richieste di cancellazione GDPR a partire da un'esportazione della casella di posta.
- **[EcoSurf Analyser](https://github.com/les-enovateurs/estimate-good-website)**, di Les e-novateurs: estensione per browser che mostra il punteggio EcoIndex della pagina visitata.
- **[EcoTech Knowledge](https://github.com/les-enovateurs/eco-tech-knowledge)** ([sito](https://knowledge.les-enovateurs.com/)), di Les e-novateurs: biblioteca collaborativa di studi sul digitale responsabile.
- **[The Lasting Phone](https://github.com/les-enovateurs/the-lasting-phone)**, di Les e-novateurs: gioco per eventi che sensibilizza sulla durata di vita degli smartphone.
- **[ImpactIA](https://github.com/SNCFdevelopers/ImpactIA)**, della SNCF con Resilio e Wavestone: calcolatore dell'impronta dell'IA generativa per 50 modelli.
- **[EcoLogits](https://github.com/mlco2/ecologits)** ([sito](https://ecologits.ai/)), dell'associazione CodeCarbon: misura l'energia e gli impatti di ogni chiamata di IA generativa via API.
- **[oPPTimiz](https://github.com/groupe-edf/oPPTimiz)**, di EDF: componente aggiuntivo per PowerPoint che alleggerisce le vostre presentazioni.

</details>

## Il team

- **Vincent Courboulay**, direttore scientifico dell'INR, docente e ricercatore a La Rochelle Université.
- **Guillaume Gallon** ([@gridboy](https://github.com/gridboy)), architetto e sviluppatore, manutentore principale dei repository.
- **Robin Trassard** ([@robintra](https://github.com/robintra)), Tech Lead Green IT, creatore di Perf Sentinel.

Grazie a chi contribuisce, in particolare a [@jpreisner](https://github.com/jpreisner), [@jules-delecour-dav](https://github.com/jules-delecour-dav), [@overgeynst](https://github.com/overgeynst), [@GChapel](https://github.com/GChapel), [@GaelGirodon](https://github.com/GaelGirodon), [@benoittisserand](https://github.com/benoittisserand), [@onyrakotoarivelo](https://github.com/onyrakotoarivelo), [@Damien-Ar](https://github.com/Damien-Ar) e [@jenovateurs](https://github.com/jenovateurs). Trovate i contributori di ogni repository nel suo file `CITATION.cff`.

## Partecipare

- **Seguire i nostri lavori:** cliccate su *Follow* in cima a questa pagina.
- **Contribuire:** aprite una *issue* o una *pull request* nel repository che preferite.
- **Proteggere il vostro account:** l'autenticazione a due fattori (2FA) è obbligatoria per i membri e i collaboratori dei nostri repository ([istruzioni, in inglese](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)).
- **Aderire o diventare volontari:** [institutnr.org](https://institutnr.org).
- **Scriverci:** [contact@institutnr.org](mailto:contact@institutnr.org).

## Domande frequenti

<details>
<summary><strong>Che cos'è il digitale responsabile?</strong></summary>

<br>

Il digitale responsabile riduce l'impronta ambientale e sociale del digitale, mette il digitale al servizio della transizione ecologica e rende i servizi accessibili a tutte e tutti.
</details>

<details>
<summary><strong>Che cosa sono il RGESN e il GR491?</strong></summary>

<br>

Il **RGESN** (Référentiel général d'écoconception de services numériques) è il quadro pubblico francese di ecoprogettazione. Il **GR491**, pubblicato dall'INR, copre l'ambiente, l'accessibilità e l'etica. I nostri strumenti per assistenti IA e il nostro strumento di audit applicano questi due quadri di riferimento.
</details>

<details>
<summary><strong>Questi strumenti sono liberi?</strong></summary>

<br>

Sì. Potete usare, modificare e ridistribuire ciascuno dei 26 repository pubblici secondo la licenza indicata nel repository.
</details>

<sub>Elenco dei repository verificato il 20/12/2026.</sub>
