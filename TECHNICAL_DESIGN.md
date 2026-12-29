# The Antiquarian · Teknisk design

Dette er den foreslåede kontrakt for implementeringen. [Spildesign](GAME_DESIGN.md) fastlægger reglerne. [Roadmap](ROADMAP.md) angiver, hvornår de skal virke.

## Arkitektur

Byg en dansk singleplayer-app med Vite, TypeScript i strict-tilstand, HTML og CSS. Brug DOM til al tekst, tabeller, formularer og dialoger. Tilføj PixiJS til bykortet i M3. Vitest tester simulationen, Playwright tester browserforløb. Brug npm og medtag låsefilen. Fastlæg understøttet Node-version efter en vellykket lokal build.

| Placering | Ansvar |
| --- | --- |
| `src/core/` | Typer, kalender, tilfældighed, kommandoer og validering |
| `src/systems/` | Økonomi, handel, spor, auktion, samling og historier |
| `src/content/` | Indlæsning, skemakontrol, register og modpakker |
| `src/storage/` | IndexedDB, eksport, sikkerhedskopi og migrering |
| `src/ui/` | Danske vinduer, tastatur, formatering og tilgængelighed |
| `src/city/` | Projektion, kamera, grafik og hit-test |
| `data/core/` | Udgaver, personer, steder, begivenheder, sprog og mysterier |
| `public/assets/` | Lokale sprites, skrifter, lyde og kreditering |
| `mods/examples/` | Små selvstændige JSON-pakker |
| `tests/` | Faste scenarier, gamle gemmeformater og browsertest |

Opret mapper, efterhånden som de får indhold. Kun startmodulet forbinder simulation, lager og visning. Ingen DOM, netværk, lyd eller systemur i reglerne. Alle spilfunktioner skal virke uden konto, serverberegning eller AI.

## Tilstand og kommandoer

Brug almindelige JSON-værdier. Følgende udsnit beskriver grænserne. Udvid typerne ved den relevante milepæl.

```ts
type CopyId = string
type Evidence = 'neutral' | 'supports' | 'contradicts'
type Place = 'estate' | 'stock' | 'private' | 'auction' | 'seller' | 'sold'
interface Copy {
  id: CopyId
  editionId: string
  place: Place
  condition: number
  binding: string
  paid: number | null
  genuine: boolean
  clues: Record<string, { text: string, evidence: Evidence, group: string }>
  examined: string[]
}
type Command =
  | { type: 'BUY', offerId: string }
  | { type: 'INSPECT', copyId: CopyId, method: string }
  | { type: 'MOVE', copyId: CopyId, to: 'stock' | 'private' }
  | { type: 'NEGOTIATE', offerId: string, price: number | null }
  | { type: 'BID', lotId: string, expectedPrice: number }
  | { type: 'PASS', lotId: string }
  | { type: 'END_DAY' }
```

GameState indeholder dagnummer (1 = 1932-12-29), hel time, kasse, restance, renommé, PRNG-tilstand, næste objekt-id, eksemplarer efter id, tilbud, aktiv samtale eller auktion, marked, journal, postkø, historieflag, indløste belønninger og finansposter. Gem introduktionens status. Afled dato fra dagnummer med UTC-kalender. Gem aldrig lokale tidszoner i reglerne.

1. UI sender en kommando med forventet `revision`. Afvis forældet revision, udløbne tilbud, forkert ejer, utilstrækkelig tid eller saldo og ugyldige beløb. Genberegn alle priser i simulationen.
2. `apply(state, command, registry)` returnerer enten ny tilstand med hændelser eller en fejlkode og den uændrede tilstand. Et afslag fra en kunde er et gyldigt resultat. En ugyldig kommando bruger ingen tid, id'er eller tilfældige tal.
3. Opdater ejerskab, timer, kasse, finanspost, tilbud og journal i samme overgang. Øg revision én gang. Fjern alle købstilbud på solgte eller private bøger. Genberegn relevante tilbud ved ny vurdering. Gem aldrig to uafhængige lister over samme beholdning.
4. Afled `PlayerView` uden hemmelige felter, rivalers lofter eller uopdagede spor. Render kun denne model. Hold kamera og åbne faner uden for reglerne. Autosave går gennem én ordnet skrivekø.

`NEGOTIATE` med null betyder afslag, det aktuelle bud betyder accept, andre priser er modbud. Brug et særskilt valg til at åbne samtalen. Gem budgiver, tur, pris, reserveret time og loft ved aktive auktioner. En time reserveres ved start og forbruges ved afgørelse. Et afsluttet nummer afviser gentagne klik.

## Reproducerbare regler

- Brug én seedet 32-bit generator, fx Mulberry32 med fast algoritmeversion. Gem den aktuelle interne værdi. Et nyt spil får valgfrit seed. Brug 19321229 til referenceprøven. Sortér id'er stabilt før lodtrækning. Animationer må aldrig trække fra spillets generator.
- Brug hele kroner og heltalsprocenter. Beregn V som brøken `baseValue * (100 + condition) * demandPct / 20000`. Brug yderligere faktorer før afrunding. Validér sikre heltal. Ved grundværdi 100, stand 100 og efterspørgsel 100 % er V = 100. Ved stand 60 er V = 80.
- Opret spor én gang. Tæl højst ét bevis pr. gruppe, så to beskrivelser af samme vandmærke kun tæller én gang. Et nyt ejerforhold nulstiller ingen spor.
- Dagslukning sker i rækkefølgen luk tilbud, afregn restance og drift, skriv dagsrapport, øg dag, sæt klokken til 08, behandl klager og post, vælg marked, opret tilbud og kontrollér nødhjælp. Gem samlet. Brug entydige hændelses-id'er ved engangsbelønninger.
- Historier består af noder med id, betingelser, tekstnøgle, valg og effekter. Start med en lukket liste over betingelser som `hasFlag` og effekter som `setFlag`, `addReputation` og `queueLetter`. Test at alle henvisninger findes, at slutninger kan nås og at genindlæsning ikke gentager en effekt.

## Indhold og modformat 1

Hold udgaver i JSON fra første dag. Genbrug samme validator til grundspil og tilføjelser. Målet er, at en bog kan tilføjes uden kompilering. Eksempel på en komplet enkeltfil til M4 med en opdigtet titel.

```json
{
  "schemaVersion": 1,
  "id": "nord",
  "version": "1.0.0",
  "name": "Nordiske vintertryk",
  "requires": ["core"],
  "books": [
    {
      "id": "nord.frost",
      "title": "Om frostens skrift på glas",
      "author": "E. Birk",
      "year": 1896,
      "language": "da",
      "category": "core.science",
      "baseValue": 120,
      "rarity": 3,
      "binding": "core.cloth",
      "forgeryChance": 0.1
    }
  ]
}
```

- Registrér `core.science` og `core.cloth` i grundspillet. Pakke-id følger `^[a-z][a-z0-9_-]{0,39}$`, objekt-id er pakke-id, punktum og lokalt id i samme format. Reservér core. Version har tre heltalsled. Kræv eksisterende afhængigheder uden cykler. Indlæs core først og derefter afhængigheder før brugere, alfabetisk ved lighed.
- Kræv alle viste felter. Årstal 1–9999, sjældenhed 1–10, grundværdi 1–1.000.000 som heltal, sandsynlighed 0–1. Tillad fremtidige årstal for fiktion. Test tværreferencer efter registrering. Standardspor vælges lokalt fra kategori og ægthed. Forslag til lodvægt er 11 minus sjældenhed.
- Importér lokal UTF-8 JSON via filvælger, højst 2 MiB pr. pakke i v1. Afvis ukendte felter, dublerede objekt-id'er, ugyldige typer og manglende referencer med fil, felt og dansk fejl. Validér hele pakken før aktivering. Ingen scripts, HTML, fjernadresser eller dynamisk kode. Vis tekst med textContent.
- Gem valgte pakker i IndexedDB. Frys et registersnapshot med spillet. Ændringer i aktive mods gælder nye spil. Et eksisterende spil bruger sit eget validerede snapshot, også efter fjernelse af en mod. V1 åbner kun for bogudgaver. Steder, dialoger og historier kan få egne skemaer senere.

## Gemning og offlinebrug

Brug IndexedDB-databasen `the-antiquarian` med stores `slots` og `packs`. Hvert spil gemmes som `{saveVersion, gameVersion, rngVersion, revision, packs, registry, state}`. Pakkeoversigten indeholder id og version. Hold saveVersion og indholdets schemaVersion uafhængige.

- Automatisk slot, forrige gyldige autosave og tre manuelle pladser. Skriv forrige og ny værdi i samme transaktion. Vis først »Gemt« ved commit. Beskyt mod overskrivning fra en anden fane via revisionskontrol og spil-id. Nyt spil kræver bekræftelse ved eksisterende fremdrift.
- Eksportér som JSON. Ved import læses en kopi, format og referencer kontrolleres, derefter migreres én version ad gangen og sluttilstanden valideres. En nyere ukendt version eller beskadiget fil må aldrig erstatte fungerende spil. Tilbyd backup. Ved lagerfejl kan man stadig spille i hukommelsen med tydelig advarsel og eksport.
- Brug relative ressourceveje. Produktionsbygningen skal cache hele appen og alle kernedata via en versioneret service worker efter første indlæsning på HTTPS eller localhost. Vis »Klar offline« efter vellykket cache. Aktivér opdateringer mellem sessioner. Test genstart uden netværk. Direkte åbning af index.html via file-protokollen er ikke målet.

## Kort og rendering

Brug 64 × 32 logiske pixel pr. flise. Projektér `x = (i - j) * 32` og `y = (i + j) * 16 - højde`. Sortér efter fodpunktets dybde, derefter stabilt id. For en flad flise efter omvendt kameratransformation er `i = x/64 + y/32` og `j = y/32 - x/64`. Vælg bygninger med polygoner fra forreste til bageste lag. Test tagudhæng.

Brug heltalszoom 1×, 2× og 3×, afrund kameraets pixelposition og brug nearest-neighbour. Genbrug sprites. Stop animationsløkken i skjulte faner. Ved utilgængelig grafik skal stedlisten stadig kunne gennemføre hele spillet. Hold lyd og bevægelse valgfri.

## Testkontrakt

| Prøve | Forventning |
| --- | --- |
| Fast seed, samme kommandoer, også med gem/indlæs midtvejs | Identisk spiltilstand og næste lodtrækning |
| Køb to gange med samme tilbud | Kun én debitering og ét eksemplar |
| Privat bind, gammelt salgsbud | Afvist uden ændringer |
| Næste bud større end kassen | Afvist uden at flytte rivalens tur |
| Kopi med to spor fra samme gruppe | Mistanke, ingen endelig dom |
| 0 kr., ingen salgsbøger, dagslukning | 15 kr. restance ved gældfri start og mulighed for kommission |
| 31. december, dagslukning | 1. januar 1933 kl. 08 |
| Beskadiget gemt spil eller pakket id-konflikt | Dansk fejl, tidligere data bevaret |
| 100 simulerede dage med fast seed | Ingen negative saldi, dobbeltejere eller døde dage uden mulighed for dagslukning |
