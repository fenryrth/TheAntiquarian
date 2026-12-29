# The Antiquarian · Udviklingsplan

**Udgangspunkt** er et dokumenteret koncept. Afkryds først en milepæl, når dens prøve er bestået. Skriv dato, testresultat og eventuelle kendte fejl under milepælen. Arbejd i rækkefølge. Der er ingen lovet leveringsdato.

## M1 · Første handelsdag

- [ ] Opret Vite, TypeScript, Vitest og en dansk brugerflade med bogliste, undersøgelsesbord, kundekort og regnskab.
- [ ] Indlæs mindst seks JSON-udgaver, herunder Catalogus og Gartnerens vinterbog. Generér 24 arvede eksemplarer med egne id'er. Tilføj tre tilbud fra dødsboet og to kunder.
- [ ] Implementér køb, papirundersøgelse, salg, ét modbud, privat hylde, dagslukning og nye tilbud. Brug den faste introduktion i [spildesignet](GAME_DESIGN.md).
- [ ] Gem automatisk i IndexedDB, fortsæt efter genindlæsning og understøt JSON-eksport ved lagerfejl. Dokumentér lokal start i README.
- [ ] Kør typekontrol, enhedstest, build og browserprøven nedenfor. Registrér præcis hvilke trin der er gennemført.

**Prøve A**. Start med seed 19321229. Køb for 60, undersøg papiret og sælg for 105. Se 795 kr., kl. 11, renommé 11 og 24 salgsbøger. Luk dagen. Forvent 780 kr. den 30. december kl. 08. Genindlæs. Find tegningen i journalen og kontrollér, at bogen er væk fra lageret.

**Prøve B**. Start forfra, køb, undersøg og flyt bogen til privatbiblioteket før forhandling. Salgstilbuddet forsvinder. Luk dagen og genindlæs. Forvent 675 kr., 24 salgsbøger og ét privat bind. Spil gennem nytår.

## M2 · Risiko og fortjeneste

- [ ] Udvid til 24 udgaver i seks kategorier, seks undersøgelser, private sælgere, marked, kopier, klager og kommission.
- [ ] Byg katalog, tre numre, fire rivaler og gemning midt i budrunden. Tilføj backup, manuelle pladser, import og migrationsprøver.
- [ ] Afprøv bogbinderen, Café Meridian, biblioteket og den okkulte handel via stedlisten. Implementér samlingen Vinterhaven.

**Prøve**. Vind en bog, tab en anden og pas på tredje. Genindlæs midtvejs og sammenlign med uafbrudt spil. Dokumentér en kopi, sælg den som kopi og prøv separat en uopdaget kopi med klage. Afprøv tom kasse. Gennemfør 100 simulerede dage.

## M3 · Vesperstadt i sne

- [ ] Tegn otte originale bygninger på et isometrisk bykort med panorering, zoom, sne og vindueslys.
- [ ] Giv alle steder en funktion og tastaturadgang. Bevar stedlisten. Tilføj reduceret bevægelse og et startbillede med Nyt spil og Fortsæt.
- [ ] Gennemfør Kataloget fra 1937 med to slutninger, journal, alternativt nøglefund og nytårsskifte.

**Prøve**. Gennemfør begge slutninger i separate spil, herunder ét med tidligt salg. Se efter dobbelt belønning ved genindlæsning. Kontrollér kort og tekster i 1280 × 720 og 1920 × 1080 samt ved 200 % tekstzoom. Spil en hel dag udelukkende med tastaturet.

## M4 · Winter Edition v0.1

- [ ] Gør spillet klar til offlinebrug. Importér og deaktivér en lokal bogmod. Lever JSON-skema, eksempelpakken nord og MODDING.md med en trinvis opskrift.
- [ ] Udvid til mindst 36 titler, otte kategorier og ti begivenheder. Kontrollér historiske oplysninger, og mærk opdigtede værker i redaktionelle data.
- [ ] Spiltest mindst syv sammenhængende dage. Registrér kasse, køb, salg, klager og oplevede gentagelser. Justér én balancevariabel ad gangen.
- [ ] Dokumentér installation, platformsbegrænsninger, eksport, gendannelse, bidrag og ressourcekilder. Afklar licenser med ejeren inden udgivelse.
- [ ] Kør hele testpakken, inklusive import af ældre spil, defekt mod og offline genstart. Ret fejl med datatab eller fastlåst spil før udgivelse.

**Prøve**. Start et spil med nord, erhverv en modbog, eksportér, deaktivér pakken og indlæs igen. Bogen findes stadig dér. Start et nyt spil uden nord og kontrollér registret. Genåbn den cachede produktionsversion uden net. Gennemfør en handel.

## Efter v0.1

Sigt efter 150 titler, 12 kategorier, otte rivaler, ti kundetyper, 40 begivenheder, otte butiksforbedringer og tre mysterier i alt. Tilføj derefter oversættelser, nye byer og en eventuel desktopudgave. Afprøv modformatet med en lille Københavnerpakke, før det udvides til hele byer.

Ved begrænset tid prioriteres en fungerende M1, derefter risiko og auktioner. Skær først ned på antal titler og animationer. Bevar gemning, forståelig økonomi og friheden til at spille videre.
