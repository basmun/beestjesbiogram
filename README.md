# Antibiogram-naslag

Een interactief, Nederlandstalig overzicht van welke antibiotica doorgaans werken tegen welke bacteriën, en vooral **waarom**. Het overzicht is bedoeld als leermiddel en is toegespitst op de Nederlandse situatie.

> [!WARNING]
> **Alleen voor educatief gebruik, niet voor klinische besluitvorming.**
> Dit overzicht is een vereenvoudigde, gegeneraliseerde inschatting van de verwachte activiteit van antibiotica. Het is niet gevalideerd voor de behandeling van individuele patiënten en vervangt geen kweek met gevoeligheidsbepaling, geen lokaal antibiogram, geen actuele SWAB-richtlijn of SWAB-ID en geen overleg met de arts-microbioloog of ziekenhuisapotheker. Resistentie verschilt per ziekenhuis, afdeling en patiënt. Er worden bewust **geen doseringen** genoemd. Gebruik in de kliniek altijd de officiële bronnen.

## Doelgroep

(Senior) geneeskundestudenten, bijvoorbeeld tijdens de coschappen of de voorbereiding daarop, die het verband willen leren zien tussen micro-organisme, werkingsmechanisme, resistentie en de plek van de infectie. Het overzicht is een studiehulp en geen behandelprotocol.

## Inhoud

| Bestand | Beschrijving |
|---|---|
| `index.html` | Interactieve naslag (één losstaand bestand, werkt offline in elke browser) |
| `antibiogram-print.html` | Printversie op A4 liggend (4 pagina's) |

**Interactieve naslag (`index.html`)**

- **Spectrumweergave (standaard):** per middel een gekleurde balk over de verwekkers waartegen het doorgaans werkt (gestreept = wisselend) en leeg waar het niet betrouwbaar is, zodat je in één oogopslag ziet wat een middel kan. Met de knop "Tabel" krijg je de gedetailleerde tabel met tekens terug.
- **Antibiogram:** 46 middelen in 17 middelgroepen × 34 verwekkers. Elke middelgroep is uitgesplitst in losse middelen (bv. benzylpenicilline, feneticilline, flucloxacilline, amoxicilline, amoxicilline-clavulaanzuur, piperacilline-tazobactam en temocilline; cefazoline tot en met cefiderocol), inclusief de nieuwe β-lactam/β-lactamaseremmer-combinaties en reservemiddelen. Verwekkers omvatten o.a. *P. mirabilis*, *P. vulgaris*, *Enterobacter*, *C. freundii*, *Serratia*, *Morganella*, ESBL, CPE, *Salmonella*, *Shigella*, *Moraxella*, *Campylobacter* en *C. difficile*. Klik op een verwekker om te zien welke middelen werken, of op een cel voor de reden waarom een middel daar wel of niet werkt. Een ster markeert de gebruikelijke eerste keus bij gerichte therapie.
- **Spectra vergelijken:** met "Vergelijk twee middelen" zet je twee antibiotica (A en B) boven in de tabel, met daaronder per verwekker welk middel beter werkt en een samenvatting van de verschillen. Ook bereikbaar via de knop "Vergelijk met een ander middel" als je op een middel klikt.
- **Mobiele weergave:** op een telefoon opent de pagina automatisch in de mobiele weergave (en via de knop "Mobiele weergave" kan het altijd). De spectra staan daar rechtop: verwekkers onder elkaar, per middelgroep een handvol middelen naast elkaar, zodat opzij schuiven niet nodig is. Verder een lijst per verwekker en een vergelijking van twee middelen als twee staande balken. "Volledige weergave" zet de brede kaart terug.
- **Waarom het werkt:** per middelgroep het werkingsmechanisme, de logica achter het spectrum, resistentiemechanismen, farmacokinetiek en Nederlandse aandachtspunten.
- **Resistentiemechanismen:** β-lactamasen, MRSA (PBP2a), ESBL, AmpC, carbapenemasen, porineverlies/efflux, MLSB en VRE.
- **Intrinsieke resistentie:** per regel staat of die uit EUCAST komt of uit het werkingsmechanisme volgt.
- **Weefselpenetratie:** liquor, long, urine, bot, prostaat, gal, abces en intracellulair.
- **Infectiehaard → verwekkers.**
- **Nederlandse resistentiecijfers** uit NethMap One Health 2026 (data 2025), gecontroleerd tegen het volledige rapport (RIVM 2026-0124).
- Lichte kleurstelling.

**Printversie (`antibiogram-print.html`)**

- Pagina 1 en 2 bevatten de tabel (pagina 1: β-lactams; pagina 2: de overige middelgroepen).
- Pagina 3 bevat intrinsieke resistentie en vuistregels.
- Pagina 4 bevat weefselpenetratie, NethMap-cijfers en de β-lactamasetabel.
- Zet bij het printen "Achtergrondafbeeldingen" aan, anders vallen de kleuren weg.

## Gebruik

Open `index.html` in een browser, of bekijk de online versie via GitHub Pages (`https://<gebruikersnaam>.github.io/<repo-naam>/`; de printversie staat op `.../antibiogram-print.html`). Lokaal is geen installatie of internetverbinding nodig. Beide bestanden werken los van elkaar.

## Legenda

| Teken | Betekenis |
|---|---|
| **+** | Doorgaans actief (in Nederland meestal < ~10% resistent) |
| **±** | Wisselend: verworven resistentie is relevant of het middel is alleen in specifieke situaties geschikt |
| **−** | Niet betrouwbaar of niet gebruiken. Dit omvat ook combinaties waarvoor EUCAST "–" geeft (testen niet aanbevolen) en functioneel intrinsieke resistentie die EUCAST niet als fenotype vermeldt |
| **⊘** | In vitro actief, maar klinisch ongeschikt (het middel bereikt de infectie niet of de bacterie omzeilt de werking) |
| **IR** | Verwacht resistent fenotype volgens EUCAST (Expected Resistant Phenotypes v1.2) |
| **★** | Gebruikelijke eerste keus bij gerichte therapie in Nederland (verwekker bekend en gevoelig) |
| **·** | Niet van toepassing |

## Methode

- **Basis:** de indeling is opgesteld vanuit algemene microbiologische kennis en Nederlandse richtlijnen.
- **Controle tegen EUCAST:** daarna is de tabel cel voor cel gecontroleerd tegen de **EUCAST Clinical Breakpoint Tables v16.1 (2026)** en de **EUCAST Expected Resistant Phenotypes v1.2**. Daarvoor is de machineleesbare versie van deze tabellen uit het AMR-pakket voor R gebruikt.
  - "IR" staat alleen bij combinaties die EUCAST als verwacht resistent noemt.
  - Waar EUCAST "–", onvoldoende bewijs (IE) of alleen een UWI-breekpunt geeft, staat dat in de toelichting bij de cel.
- **Nederlandse context:** resistentiepercentages zijn afgeronde waarden uit NethMap One Health 2026 (data 2025; RIVM-rapport 2026-0124). NethMap 2025 is alleen gebruikt om trends te controleren.
- **Reservemiddelen en CPE:** de plaats van temocilline, ceftazidim-avibactam, ceftolozaan-tazobactam, meropenem-vaborbactam, imipenem-relebactam, aztreonam-avibactam en cefiderocol volgt de SWAB-plaatsbepaling "Alternatieven voor carbapenems en behandelopties bij carbapenemresistentie" (2022, update januari 2025).
- **Diarree en C. difficile:** SWAB-richtlijn Acute infectieuze diarree en CDI (2023).
- **Richtlijnen:** keuzes bij resistente Gram-negatieven volgen de IDSA-guidance 2024 en de ESCMID-richtlijn 2022; meningitis ESCMID 2016 en de Nederlandse richtlijn; endocarditis ESC 2023; soa NHG.

**Beperkingen**

- Anaeroben en atypische verwekkers vallen grotendeels buiten de EUCAST-fenotypelijst. Voor deze kolommen berust de indeling op het werkingsmechanisme.
- De indeling in +/± is een didactische vereenvoudiging en geen officiële categorie.

## Bronnen

1. EUCAST. Clinical Breakpoint Tables v16.1 (2026). https://www.eucast.org/clinical_breakpoints
2. EUCAST. Expected Resistant Phenotypes v1.2 (2023). https://www.eucast.org/expert_rules_and_expected_phenotypes/expected_phenotypes
3. SWAB – Stichting Werkgroep Antibioticabeleid. Richtlijnen. https://swab.nl
4. SWAB. Plaatsbepaling "Alternatieven voor carbapenems en behandelopties bij carbapenemresistentie" (mei 2022, update 29 januari 2025). https://swab.nl
5. SWAB. Richtlijn Acute infectieuze diarree en *Clostridioides difficile*-infectie (2023). https://swab.nl
6. SWAB-ID – Nationaal Antibioticaboekje. https://swabid.nl
7. RIVM/SWAB. NethMap One Health 2026 (data 2025), RIVM-rapport 2026-0124. https://www.rivm.nl/publicaties/nethmap-one-health-2026
8. RIVM/SWAB. NethMap 2025 (data 2024), RIVM-rapport 2025-0122 (trendvergelijking). https://www.rivm.nl/bibliotheek/rapporten/2025-0122.pdf
9. NHG-Standaarden. https://richtlijnen.nhg.org
10. Tamma PD et al. IDSA 2024 Guidance on the Treatment of Antimicrobial-Resistant Gram-Negative Infections. *Clin Infect Dis* 2024. https://www.idsociety.org/practice-guideline/amr-guidance/
11. Paul M et al. ESCMID guidelines for the treatment of infections caused by multidrug-resistant Gram-negative bacilli. *Clin Microbiol Infect* 2022;28:521–547.
12. Harris PNA et al. Piperacillin-tazobactam vs meropenem for E. coli or K. pneumoniae bloodstream infection with ceftriaxone resistance (MERINO). *JAMA* 2018;320:984–994.
13. Berends MS et al. AMR – An R package for working with antimicrobial resistance data. *J Stat Softw* 2022;104(3). https://github.com/msberends/AMR
14. Inspiratie voor de opzet: [aetherist/antibiogram](https://github.com/aetherist/antibiogram) (Engelstalig, VS-georiënteerd).

## Bijdragen en fouten melden

Zie je een fout of een verouderde bewering? Open een issue met de bron (bij voorkeur EUCAST, SWAB of NethMap). Wijzigingen in de tabel moeten met een bron onderbouwd worden.
