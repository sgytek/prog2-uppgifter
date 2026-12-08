# Kursplan och vidareutveckling (utkast)

Anteckningar om kursens upplägg och vad som återstår att bygga. Kursen följer ämnesplanen för Programmering nivå 2 och samläses med Digitalt skapande (Unity och Blender). Upplägget bygger på [Programmering 1](https://github.com/sgytek/prog1-uppgifter): egen takt, ett repo per elev, Copilot som handledare i uppgifterna och som utvecklare i projekten, automatiska tester i GitHub Actions och individuella prov.

## Profil

- **C# i Unity från första lektionen.** All kod skrivs i C#, och varje övning gör något synligt i Unity 6. 3D-modellerna görs i Blender i Digitalt skapande.
- **Ett spel som växer genom kursen.** Övningarna bygger steg för steg ett litet top-down-arenaspel med en spelare och fiender. Kursen slutar med att samma spel klarar 10, sedan 1 000, sedan 100 000 fiender.
- **Data först.** Den röda tråden är hur data ligger i minnet och hur det påverkar prestanda. Det täcker datastrukturer och minneshantering.
- **OOP och DOD sida vid sida.** Objektorienterad programmering (klasser, arv, gränssnitt, `MonoBehaviour`) lärs ut som en egen modell. Sedan ser eleverna OOP-versionen av spelet börja hacka, och gör om den med dataorienterad design (DOD) och Unitys ECS (Entities). Eleven ska kunna förklara när den ena modellen passar bättre än den andra, och mäta skillnaden.
- **Mät, gissa inte.** Varje steg mot DOD motiveras med en mätning: fps i spelet, `Stopwatch` och Unity Profiler.
- **Logik skild från motorn.** Eleverna skriver spelets logik i ren C#, utan beroende till Unity. Den testas automatiskt på GitHub och anropas från scenen. Det är både ett sätt att testa och god design att lära ut.

## Repon

| Repo | Ägare | Innehåll | Uppdateringar |
|---|---|---|---|
| `sgytek/prog2-uppgifter` | Skolan, publikt | Kurstext, anteckningar, tester och skript | Läraren pushar som vanligt |
| `sgytek/prog2-<elev>` | Skolan, privat | Ett Unity-projekt med övningarna, en mapp per föreläsning | Läraren pushar direkt till `main` med ett skript |
| `<elev>/prog2-project` | Eleven | Spelprojektet med riktiga assets | Sällan, i så fall som pull request |

**Övningsrepot** skapas av ett skript från en mall i organisationen (`sgytek/prog2-mall`), ett per elev, och eleven läggs till med skrivrätt. Läraren är admin på alla och pushar ändringar i Copilot-instruktioner, anteckningar och CI direkt till `main`, utan pull requests som eleven måste merga. Repona är små (kod och enkla scener, ingen LFS), så organisationens Actions-minuter och lagring räcker. En regel för organisationen hindrar eleverna från att radera repot eller force-pusha.

**Projektrepot** ägs av eleven och skapas från en publik mall (`sgytek/prog2-project-template`), som i Programmering 1. Eleven bjuder in läraren, varje projektsteg är en pull request med läraren som granskare (CODEOWNERS), och länken lämnas in i Google Classroom. Storleken är okänd, så LFS, lagring och Actions-minuter går på elevens eget konto (verifierade elever har GitHub Pro). Eleven behåller spelet efter kursen. Mallen har färdiga inställningar för Unity och LFS (`.gitignore`, `.gitattributes`, Force Text, UnityYAMLMerge), och `.blend`-källfiler ligger kvar i Digitalt skapande. Bara exporterade modeller committas. Eleven tar med sig kod från övningsrepot genom att kopiera den.

**Copilot i projektet** följer elevens instruktioner och kan bara kursens ramar och logistik, som i Programmering 1. Därför behöver projektmallen sällan uppdateras.

**Inlämning:** länk till föreläsningsmappen i övningsrepot, och länk till pull requesten för projekten, i Google Classroom.

## Övningarna: synliga i Unity, testade på GitHub

Varje övning ger två resultat: något händer i scenen, och testerna blir gröna på GitHub.

- **Logiken** skriver eleven i ren C#, i en egen assembly (`.asmdef` med *No Engine References*), till exempel `Damage.Apply(health, damage, armor)`. GitHub Actions kompilerar och testar den med `dotnet test`, utan Unity och utan licens, på några sekunder. Samma tester kan köras i Unitys Test Runner.
- **Limkoden** (en `MonoBehaviour` som anropar logiken och visar resultatet i scenen) skriver vi i Del 1. Från Del 2 skriver eleven den själv.
- **Vektorer** skrivs med `float3` från Unity.Mathematics i stället för `UnityEngine.Vector3`. Det är ren C# och går att testa utanför Unity, och det är samma typ som ECS använder. *Ska provas.*
- **Mallen** har en färdig grundscen med spelare, kamera och arena, byggd av en byggsats med rutor på ett rutnät och ett delat material. Elevernas egna modeller från Blender kan ersätta delarna efter hand. Se [grundscen.md](grundscen.md).
- **Del 4 (ECS)** går inte att testa utanför Unity, eftersom systemen beror på `Unity.Entities`. Där bedöms arbetet med Profiler-mätningar och redovisning, och eventuellt lokala tester i Test Runner.

## Upplägg

### Del 1: C# från Python

| Föreläsning | Eleven skriver (testas på GitHub) | Syns i Unity |
|---|---|---|
| Typer och variabler | `Damage.Apply(health, damage, armor)` | Hälsomätaren sjunker när spelaren träffas |
| Villkor | `Door.ShouldOpen(hasKey, isLocked, enemiesLeft)` | Dörren öppnas eller förblir stängd |
| Loopar | `Spawner.GridPositions(rows, cols, spacing)` | En våg fiender dyker upp i formation |
| Arrayer, `List` och `Dictionary` | `Inventory.Add(...)`, `HighScore.Top(5)` | Plocka upp föremål, visa topplistan |
| `struct` och `class` | En `Bullet` som klass och som struct | 10 000 kulor med fps på skärmen: första mötet med minnet |

**Projekt 1:** en egen liten Unity-scen eller ett minispel i projektrepot.

### Del 2: OOP i Unity

- Klasser och inkapsling.
- Arv, gränssnitt och polymorfism: fiendetyper som ärver, och `IDamageable`.
- `MonoBehaviour`, GameObjects och prefabs. Eleven skriver nu limkoden själv.
- Mönster: Component, Observer och State. Fiendernas AI som tillståndsmaskin (`Patrol → Chase → Attack`), där övergångarna testas i ren C#.

**Projekt 2:** ett litet spel med GameObjects och egna modeller från Blender.

### Del 3: Data och minne

- Hur minnet och cachen fungerar. Stack och heap.
- Array of Structs och Struct of Arrays.
- Mäta prestanda: `Stopwatch`, fps och Profiler.
- Fiendernas rörelse (svärmbeteende) som en klass per fiende och som struct-arrayer, uppmätt med 1 000 fiender. Logiken är fortfarande ren C# och testas.

**Projekt 3:** mät och optimera spelet från Projekt 2.

### Del 4: Entity Component System

- Entities, komponenter och system.
- Baking och authoring.
- Jobs och Burst.
- `NativeArray`, `NativeHashMap` och spatial hashing.
- Samma svärm i ECS, med 100 000 fiender.

**Projekt 4:** spelet, eller en del av det, i ECS.

Datastrukturer och algoritmer (sortering, sökning, hashtabeller, köer) vävs in där spelet behöver dem: topplistan, inventariet, spatial hashing.

## Grundmaterial (fritt tillgängligt)

Det finns inget enda CS50P för C#, Unity och ECS. Kursen bygger därför på några fria källor. Microsoft Learn och Unity Learn får inte kopieras, så anteckningarna i `notes/` blir våra egna, med länkar till källorna. Copilot undervisar från dem, som i Programmering 1.

| Del | Källa | Vad den täcker |
|---|---|---|
| C#-grunder | [Foundational C# with Microsoft](https://www.freecodecamp.org/learn/foundational-c-sharp-with-microsoft/) (Microsoft Learn och freeCodeCamp, cirka 35 h, gratis certifikat) | Variabler, typer, villkor, loopar, metoder, felsökning. Närmast CS50P i formen. |
| OOP och mönster | [Game Programming Patterns](https://gameprogrammingpatterns.com/) (Robert Nystrom, fri online) | Klassiska OOP-mönster i spel. Kapitlen *Component* och *Data Locality* är bron till DOD. |
| Unity (OOP-sättet) | [Unity Learn](https://learn.unity.com/) | GameObjects, `MonoBehaviour`, prefabs, input, fysik. |
| DOD | [Data-Oriented Design](https://www.dataorienteddesign.com/dodbook/) (Richard Fabian, fri online, förkortad) | Tänkandet bakom DOD: data i tabeller, cache, att utgå från datat och inte från objekten. |
| ECS | [Basics of DOTS: Jobs and Entities](https://learn.unity.com/course/basics-dots-jobs-entities) (Unity Learn, cirka 2 h, Unity 6) | Entities, komponenter, system, jobs. Börjar med HelloCube. |
| ECS, exempel | [EntityComponentSystemSamples](https://github.com/Unity-Technologies/EntityComponentSystemSamples) (Unity, officiell) | HelloCube steg för steg, och tutorials (*Kickball*, *Tanks*) med video. Unity 6 och Entities 1.3. |
| ECS, fördjupning | [Introduction to DOTS concepts, features & samples (Unity 6 edition)](https://unity.com/resources/dots-concepts-features-samples-resources-unity-6) (e-bok från Unity, gratis) | Hela DOTS-stacken, skriven för den som kan OOP i Unity. |
| ECS, video | [Code Monkey](https://unitycodemonkey.com/freecourses.php) (gratis) | Kortare videor om DOTS. |
| Föreläsning om DOD | Mike Acton, *Data-Oriented Design and C++* (CppCon 2014, YouTube) | Klassikern som argumenterar för DOD. Koden är C++, men resonemanget gäller lika mycket i C#. |
| Blender | [Blender-manualen](https://docs.blender.org/manual/en/latest/) och [Blender Studio](https://studio.blender.org/) | Används i Digitalt skapande. Kopplingen hit är export av modeller (FBX och glTF) till Unity. |

## Att kontrollera och prova

- **Organisationens kvoter:** hur många platser (seats) utbildningsuppgraderingen ger, Actions-minuter för privata repon (cirka 3 000 per månad på Team), och LFS-lagring.
- **Provbygge:** ett Unity-projekt med den första övningen (`Damage.Apply`, hälsomätaren), en logik-assembly med `float3` och en GitHub Action som kör `dotnet test` på den.
- **Versioner:** lås Unity-version (6.0 LTS eller senare) och Entities-version för hela klassen, så att exemplen stämmer.
- **Ämnesplanen:** stäm av mot centralt innehåll och betygskriterier i Programmering 2, särskilt vad som krävs om OOP och datastrukturer.
