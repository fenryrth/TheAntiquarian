# The Antiquarian · Arbejdsregler for udviklingsagenter

Gælder hele repoet. Læs [GAME_DESIGN.md](GAME_DESIGN.md), [TECHNICAL_DESIGN.md](TECHNICAL_DESIGN.md) og [ROADMAP.md](ROADMAP.md) før ændringer. [MASTER_PROMPT.md](MASTER_PROMPT.md) beskriver første opgave og genoptagelse. Følg den aktuelle brugeropgave. Ved mindre uklarheder vælger du den enkleste reversible løsning og dokumenterer valget.

## Før du skriver

1. Kontrollér arbejdsmappe, git-status, eksisterende filer, pakkehåndtering og eventuelle lokale instruktioner. Bevar brugerens ændringer. Brug aldrig en generator, der tømmer en eksisterende mappe.
2. Find første uafsluttede milepæl og sammenhold den med koden. Vælg et gennemspilleligt forløb og beskriv det kort.
3. Ved en fejl, skriv en lille reproducerbar test. Ved en ny funktion, fastlæg forventet tilstand før og efter spillerens valg.

## Projektets faste rammer

- Dansk brugerflade, vejledning og status. Engelske kodeidentifikatorer. Formatér beløb med da-DK og kr. Hold tekster ude af reglerne.
- Singleplayer, lokalt, turbaseret og uden krav om login, netværkstjenester, telemetri, realtidsfrister eller AI under spillet.
- TypeScript strict. Ren simulation, seedet tilfældighed, stabile id'er og data i JSON. UI sender kommandoer og læser den filtrerede spillermodel. Penge, tid og ejerskab ændres kun i simulationen.
- Bevar kompatibilitet med gemte spil. Ved formatændring, hæv formatversionen, tilføj migrering og test med en gammel fil. Aftal enhver nødvendig nulstilling med ejeren.
- Modpakker er data. Vis aldrig importeret tekst som aktiv HTML. Giv præcise valideringsfejl. Eksempler og skema skal følge samme version.
- Skab original grafik og egne tekster. Brug kun ressourcer med dokumenteret oprindelse og passende rettigheder. Registrér ophav, kilde, licens og ændringer. MIT til kode og CC BY 4.0 til egne aktiver er forslag, som afventer ejerens valg.
- Undgå nye afhængigheder uden konkret behov. Bevar låsefilen. Commit aldrig lokale spil, nøgler, node_modules eller dist.
- Hold hver ændring afgrænset. Undlad automatisk publicering, releases og ændringer af repoindstillinger.

## Kontrol og overdragelse

Ved første opsætning oprettes npm-scripts for `dev`, `typecheck`, `test` (enkelt kørsel), `build` og `preview`. Tilføj `test:e2e` ved første automatiserede browserprøve. Dokumentér nødvendige browserinstallationer. Ved en ren installation med låsefil bruges `npm ci`.

Kør `npm run typecheck`, `npm test` og `npm run build`. Afprøv berørte skærme i browser og kontrollér konsollen. Kør `npm run test:e2e`, når tilgængelig. Hvis noget fejler, undersøg årsagen og prøv igen. Angiv eksplicit hvad der ikke blev kørt, og hvorfor.

Opdatér README ved ændret opstart, ROADMAP ved verificeret fremdrift og designfiler ved ændrede kontrakter. Afslut med fungerende funktioner, testresultater, lokal startkommando, kendte begrænsninger og næste lille opgave. Sæt aldrig flueben alene på baggrund af en plan.
