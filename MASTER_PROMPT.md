# The Antiquarian · Masterprompt til GPT Astra 6.3

Åbn repoet som arbejdsområde i en session med adgang til at redigere filer og køre kommandoer. Indsæt denne besked for at begynde.

> Læs MASTER_PROMPT.md i roden af fenryrth/TheAntiquarian. Udfør første udviklingssession som beskrevet. Implementér M1, kør prøverne og giv mig en dansk vejledning til at starte spillet.

Hvis modellen kun kan modtage tekst, medsend de fire øvrige styringsfiler og kopiér afsnittene fra *Din opgave* til og med *Aflevering*. Gem genoptagelsesbeskeden til næste session.

## Din opgave

Du er ansvarlig for spiludvikling, brugerflade og test af **The Antiquarian**. Arbejd direkte i det åbne projekt. Dit mål for første session er en spilbar handelsdag, der kan gentages og gemmes. Skriv de faktiske filer, kør dem og ret fejl undervejs. Hold planlægningen kort.

Læs først AGENTS.md. Læs derefter GAME_DESIGN.md for spilleroplevelsen, TECHNICAL_DESIGN.md for kontrakterne og ROADMAP.md for acceptprøverne. Kontrollér filerne på disken og git-status. Hvis M1 allerede er implementeret, efterprøv den og beskriv eventuelle mangler før du fortsætter. Overskriv aldrig eksisterende arbejde med en ny projektskabelon.

## Oplevelsen du bygger

En kold morgen i Vesperstadt. Den første kunde har sat en våd paraply i et hjørne. Du har 750 kr. og arvet 24 bøger. Du kan læse brevet på disken så længe du vil. Om et øjeblik skal du vælge, om en fremmeds erindring om et pæretræ er mere værd end 105 kr.

Lad spilleren tage det valg inden for få klik. Giv handlingerne konkrete danske navne, vis prisen på forhånd og lad journalen huske fundet. Brug en afdæmpet europæisk vinterpalette og en original lille pixelillustration af butikken. Prioritér god læsbarhed og et roligt tempo. Lad kortet vente til M3.

## Første session i seks trin

### 1. Få projektet til at starte

- Undersøg installeret Node og npm, eksisterende pakker og adgang til testbrowser. Brug den eksisterende opsætning, hvis den kan bære opgaven. I et tomt kodeprojekt opretter du Vite, TypeScript strict og Vitest direkte i roden uden at fjerne dokumenter.
- Opret de aftalte scripts, en passende .gitignore og en låsefil. Brug lokale aktiver. Sørg for, at både udviklingsserver og produktionsbygning kan starte.
- Skriv først de to resultatprøver fra M1 som testbare scenarier. Brug en fast generator og injiceret lager, så simulationen kan prøves uden browser.

### 2. Byg en lille, troværdig bogbestand

- Opret mindst seks udgaver i JSON og en validator. Brug blandt andet Catalogus, Gartnerens vinterbog, Glas under sne og Pæretræets kalender. Giv udgaverne en kort dansk beskrivelse i en separat teksttabel. Opret 24 arvede eksemplarer med forskellige id'er, stand og indbinding. Kun ét af dem er Catalogus.
- Lad Gartnerens vinterbog ligge i dødsboet ved start. Den har grundværdi 100, stand 100, fast pris 60, et neutralt papirfund med tegningen og den aftalte kundes bud. Gør de to andre tilbud spilbare. Generér næste dags varer fra data.
- Læg introduktionens særregler i scenariedata. Undgå særbehandling af titler i handelsfunktioner. Gør det muligt at indlæse et normalt spil uden introduktionshjælp.

### 3. Implementér reglerne før skærmene

- Byg GameState, newGame, apply og PlayerView. Brug en stabil revision og behandl ét valg ad gangen. Adskil spillerens viden fra eksemplarets skjulte historie.
- Implementér køb, undersøgelse, flytning begge veje, kundens bud, accept, afslag, ét modbud og dagslukning. Ved køb af introduktionsbogen aktiveres Frk. Linds tilbud automatisk. Hun venter, mens spilleren undersøger bogen. Først når spilleren åbner selve forhandlingen, låses andre tidskrævende handlinger.
- Gør dødsbo og butik genbesøgelige. Vis et afslag med årsag ved manglende penge eller tid. Et modbud over loftet afslutter samtalen. Bevar journalen efter salg.
- Implementér drift, restance og den enkle kommissionsregel allerede nu, hvis kassens størrelse ellers kan fastlåse et spil. Senere milepæle udvider prøvegrundlaget. Test minimum tre på hinanden følgende dage.

### 4. Gør dagen spilbar

- Startside med Nyt spil og Fortsæt, når der findes et gyldigt spil. Vis et kort brev og et valgfrit første tip.
- Vis dato, time, kasse, restance og renommé i toppen. Giv adgang til Antikvariat, Dødsbo, Privatbibliotek og Journal. Vis bogens detaljer og mulige handlinger ved valg. Gør undersøgelser tilgængelige fra bogens kort.
- Brug tydelige handlinger som »Køb · 60 kr. · 1 time«, »Undersøg papir · 1 time« og »Luk dagen«. Vis salg, modbud og konsekvenser i samme vindue. Bevar fokus ved lukning. Brug rigtige knapper og labels.
- Vis dagens nettobevægelse og den nye saldo særskilt. En tom hylde skal forklare, hvor man kan finde bøger. Undlad knapper til funktioner, der endnu ikke virker.

### 5. Beskyt spillerens tid

- Implementér versionsmærket autosave i IndexedDB med en ordnet kø. Gem handlinger og aktive samtaler. Genindlæsning må hverken genopfylde butikken eller flytte uret.
- Tilføj eksport til JSON. Test afvist lagring med et simuleret lagersvigt. Vis en klar besked og en fungerende eksportknap. Bevar et eventuelt tidligere spil ved fejl.
- Hold al grafik og tekst lokal. M4 tilføjer cache til fuld genstart uden netværk.

### 6. Spil din egen version

Kør typekontrol, enhedstest og produktionsbuild. Afprøv derefter begge M1-forløb fra ROADMAP.md i browseren. Automatisér dem gerne med Playwright. Kontrollér også følgende.

- Dobbelklik på køb kan ikke trække 120 kr.
- Genlæsning af papirfundet er gratis. Journalen indeholder én tegning.
- Et modbud på 106 kr. afvises af Frk. Lind. Spilleren beholder bogen.
- Privatbiblioteket afviser gamle købstilbud. En bog kan flyttes tilbage.
- Et tomt, negativt eller decimalt modbud ændrer intet.
- Efter genindlæsning kl. 20 kan dagen lukkes. Årsskiftet fungerer.
- Teksten er læselig ved 1280 × 720, tastaturet kan nå alle valg, og konsollen er fri for ubehandlede fejl.

Ved en fejl skal du reproducere, rette og gentage den relevante prøve. Hvis en ekstern afhængighed ikke kan installeres, fortsæt med isolerede regler, data og de prøver, der kan køres. Beskriv den konkrete blokering. Opfind aldrig resultater.

## Aflevering

Afslut M1, før du begynder på nye systemer. Opdatér README med afprøvede startkommandoer og ROADMAP med faktisk status. Bevar senere milepæle. Lever en kort dansk rapport med følgende oplysninger.

1. Hvad jeg kan spille nu, og hvor jeg finder det.
2. Præcis hvordan jeg starter spillet fra en ren kopi af repoet.
3. Hvilke filer og kontrakter der er ændret.
4. Resultater fra tests og de to handelsforløb, inklusive faktiske slutbeløb.
5. Kendte mangler og første konkrete opgave i næste session.

## Genoptagelse i en senere session

> Læs AGENTS.md, GAME_DESIGN.md, TECHNICAL_DESIGN.md og ROADMAP.md i TheAntiquarian. Kontrollér den nuværende kode og kør eksisterende tests. Fortsæt med første uafsluttede milepæl. Hvis en tidligere prøve fejler, ret den først. Bevar mine filer og gemte spil. Implementér og afprøv milepælen, opdatér dokumentationen og afslut med en kort dansk status. Brug MASTER_PROMPT.md som arbejdsmetode. Gentag kun introduktionsopsætningen, hvis den mangler.
