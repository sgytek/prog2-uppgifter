# Holloway som kursens bas (anteckningar)

Anteckningar från planeringen 2026-12-09. Inget är bestämt ännu. Punkterna under *Öppna frågor* krockar delvis med [kursplan.md](kursplan.md) och ska stämmas av innan något ändras där.

## Holloway

- Lärarens Unity-projekt: `Desktop/Holloway`, repo `MGArts/Holloway`. Ett semiprocedurellt retrospel i ECS, med ett MMO som långsiktigt mål.
- Efterföljare till DOTSLORD (`Desktop/DOTSLORD`). DOTSLORD är en fungerande men inte optimal referens. Den ska inte kopieras in.
- Designdokumentet *Retro ECS MMO in Unity — How to Think About It* finns bara i en tidigare chatt. Det ska exporteras och läggas i Holloway-repot.
- Regler i `Assets/Logic` (ren C#, testas med `dotnet test`). ECS och Unity är bara lim.
- Råmaterial för grafik och ljud ligger i `ArtSource/`. Färdiga filer finns bara en gång, i `Assets/`. WAV och `.blend` går via Git LFS.

## Riktning: motorn byggs genom ett första spel

- Först en grund som klarar det alla spel behöver: ljud, enheter som tar order, rörelse, val av enheter, kamera.
- Grunden byggs *genom* ett första spel, inte före det. Spelet är motorns första kund, så motorn får bara det som visat sig behövas.
- Först ett mindre spel som går att bli klar med. MMO:t kommer senare.

| Ordning | Spel | Vad det bygger |
|---|---|---|
| 1 | Bakteriespelet: RTS i massiv skala | Världsskapande, svärmar, ekonomi, utveckling, många enheter, ljud, mobil |
| 2 | *Valfritt:* klassiskt RTS med enskilda enheter | Val av enskilda enheter, ordrar per enhet |
| 3 | MMO | Senare |

### Första spelet: bakteriespelet

Ett förenklat realtidsstrategispel (RTS) i en petriskål. Spelaren bygger upp en koloni och styr svärmar med tusentals bakterier, inte enskilda enheter. Det *är* arenaspelet i [kursplan.md](kursplan.md), som växer från 10 till 1 000 och sedan 100 000 enheter, och samtidigt RTS:et med en ras och utvecklingsgrenar.

Mekaniken är genrens vanliga: hitta resurser, samla, producera, utveckla, strida. Temat, enheterna och utseendet är våra egna. Inga namn, raser eller bilder från befintliga spel.

| Del | I bakteriespelet |
|---|---|
| Hitta resurser | Sockerfläckar i skålen är dolda i dimma tills kolonin upptäcker dem |
| Samla | Spelaren placerar en **klump** på en fläck. Den matar kolonin, utan arbetare att sköta |
| Producera | Klumparna delar ut bakterier hela tiden, fler ju fler klumpar |
| Utveckla | Spelaren väljer vad svärmen blir: krigare, skjutande, tåliga och så vidare |
| Strida | Spelaren styr **svärmar**: drar en grupp mot ett mål |

**Massa i stället för detaljstyrning.** Spelaren styr tre eller fyra svärmar med tusentals bakterier i varje, inte 200 enskilda enheter. Ett finger per order. Det passar både ECS och mobil.

**En ras med utvecklingsgrenar.** Alla börjar lika, så balansen blir enklare. Variationen kommer från vad svärmarna utvecklas till. Balansen flyttar till grenarna. Tre saker gör den hanterbar:

1. Grenarna slår varandra som sten–sax–påse, så att ingen gren alltid vinner.
2. Värden för enheter och utvecklingar ligger som data i tabeller i `Logic`. Att balansera är att ändra siffror.
3. Strider simuleras i `dotnet test`. Tusentals strider mellan svärmar visar om en gren dominerar.

**Byggs i tre steg som alla går att spela:**

1. **Sandlåda:** svärmen följer fingret, äter mat och delar sig.
2. **Ekonomi:** klumpar på fläckar, dimma, produktion.
3. **Krig:** en enkel skriptad AI-koloni, utvecklingar, vinst och förlust.

**Varför först:**

- Det stora antalet enheter *är* spelet. OOP-versionen hackar vid 1 000 bakterier, ECS-versionen klarar 100 000. Det ger kursens *mät, gissa inte* en tydlig belöning.
- Svärmbeteende (Del 3) och spatial hashing (Del 4) finns redan i kursplanen och är kärnan i spelet.
- Allt som ett RTS behöver finns med, i en form som går att bli klar med.

**Mobil:**

- Att styra en svärm med ett finger passar pekskärm. Det fungerar lika bra med mus.
- Byggs för pekskärm från början: ett finger, stora knappar, korta matcher.
- Entities Graphics kräver moderna grafik-API:er (Vulkan eller Metal). Äldre Android-telefoner kanske inte klarar det. *Prova på en riktig telefon tidigt.*
- Webben är osäker. Stödet för DOTS och Entities Graphics i webbyggen har varit begränsat. *Kontrollera innan spelet ska delas som länk.*

## Färdigbyggt och elevernas delar

Vi bygger hela spelet själva först. Sedan *skär vi ut* elevernas delar. Eleverna får en fungerande maskin med hål i, inte en ofärdig maskin.

| Färdigbyggt (läraren) | Eleverna |
|---|---|
| ECS-system, rendering, Burst och jobb | Regler i `Logic`: rörelse, kollision, strid |
| Kamera, input, ljuduppspelning | Värden för enheter, uppgraderingar, utvecklingsval |
| Scenbyggare, importörer, palett | Egen karaktär: modell, shape keys, import |
| Nätverk och server (senare) | Tester som visar att reglerna fungerar |

**En utskuren uppgift:** en färdig regel, till exempel `Movement.Step(...)`, får sin kropp borttagen. Signaturen och testerna står kvar, och testerna blir röda. Eleven gör dem gröna, och då rör sig enheten i spelet. I git kan det vara en gren `solution` för läraren och en gren `student` med hålen.

## Två kurser, ett projekt

Programmering 2 och Digitalt skapande läses parallellt av samma elever. Eleven väljer fritt vilken kurs hen fokuserar på för stunden. Båda kurserna leder mot samma resultat: *min enhet i spelet*.

| Digitalt skapande | Programmering 2 |
|---|---|
| Modellera karaktären i Blender | Regler i `Logic`: rörelse, kollision, strid |
| Leranimation (claymation) som shape keys | Animationslogik: tillståndsmaskin, 8 riktningar |
| Ljud och musik, hela vägen in i spelet | Datastrukturer och algoritmer: ordrar, vägsökning, utvecklingsträd |
| Enklare programmering: ändra värdetabeller, små skript | Tester och kodkvalitet |

- **Två nivåer av utskurna uppgifter.** Digitalt skapande får enklare ingrepp, som att ändra värden eller lägga till en enhet efter ett recept. Programmering 2 skriver själva reglerna med tester.
- **Importkedjan är en del av kursen.** En importör som kontrollerar skala, pivot och palett-UV och ger tydliga fel sparar mycket felsökning. Den ska ha en steg-för-steg-guide.

### Spelet som kursinnehåll

| Del av spelet | Kursinnehåll |
|---|---|
| Svärmar som följer fingret | Svärmbeteende, vektorer (Del 3) |
| 100 000 bakterier | Spatial hashing, ECS (Del 4) |
| Dimma och upptäckt | Rutnät, tvådimensionella arrayer |
| Resursflöde och produktion | Värdetabeller, köer |
| Utvecklingsträd för svärmar | Träd och rekursion |
| Vägsökning | Grafer och A* |
| Simulerade strider för balans | Algoritmer, slump med frö, tester |
| Procedurell petriskål, spara kartan | Slump med frö, filhantering, serialisering |
| Skriptad AI-koloni | Tillståndsmaskin |
| Verktyg och server | OOP: klasser, gränssnitt, arv jämfört med komposition |

## Öppna frågor

- ~~Arena eller RTS?~~ Besvarad: bakteriespelet är båda. Det är arenaspelet med 100 000 enheter och ett RTS i massiv skala. [kursplan.md](kursplan.md) är inte uppdaterad ännu.
- **Klassiskt RTS efteråt?** Behövs ett RTS med enskilda enheter mellan bakteriespelet och MMO:t, eller räcker bakteriespelet?
- **Hur långt i kursen?** Räcker steg 1–2 (sandlåda och ekonomi) för eleverna, medan steg 3 (krig mot AI) blir lärarens färdiga del eller en fördjupning?
- **Mobil och webb.** Ska spelet byggas för telefon i kursen, eller bara vara mobilvänligt? Klarar elevernas telefoner Entities Graphics?
- **Unity-version.** Kursplanen säger Unity 6.3 LTS för klassen. Holloway använder 6.7 beta.
- **Logik-assembly.** Kursplanen säger *No Engine References* i `.asmdef`. I Unity 6.7 blockerar det också `Unity.Mathematics`, så Holloway stänger av inställningen och låter `dotnet test` vakta i stället.
- **Repostorlek och LFS.** Kursplanen räknar med små övningsrepon utan LFS. Holloway använder LFS för WAV och `.blend`.
- **Var Blender-filerna bor.** Kursplanen säger att `.blend`-filer stannar i Digitalt skapande. Holloway har dem i `ArtSource/`.
