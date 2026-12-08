# Kursplan och vidareutveckling (utkast)

Anteckningar om kursens upplägg och vad som återstår att bygga. Kursen följer ämnesplanen för Programmering nivå 2 och samläses med Digitalt skapande (Unity och Blender). Upplägget följer [Programmering 1](https://github.com/sgytek/prog1-uppgifter): egen takt, GitHub-repo per elev, Copilot som handledare i uppgifterna och som utvecklare i projekten.

## Profil

- **C# och Unity.** All kod skrivs i C#. Spelmotorn är Unity 6, och 3D-modellerna görs i Blender i Digitalt skapande.
- **Data först.** Kursens röda tråd är hur data ligger i minnet och hur det påverkar prestanda. Det täcker datastrukturer och minneshantering.
- **OOP och DOD sida vid sida.** Objektorienterad programmering (klasser, arv, gränssnitt, `MonoBehaviour`) lärs ut som en egen modell och jämförs sedan med dataorienterad design (DOD) och Unitys ECS (Entities). Eleven ska kunna förklara när den ena passar bättre än den andra, och mäta skillnaden.
- **Mät, gissa inte.** Varje steg mot DOD motiveras med en mätning: `Stopwatch` i ren C#, Unity Profiler i spelet.
- **Egen takt och individuella prov**, som i Programmering 1.

## Grundmaterial (fritt tillgängligt)

Det finns inget enda CS50P för C#, Unity och ECS. Kursen bygger därför på några fria källor, en per del.

| Del | Källa | Vad den täcker |
|---|---|---|
| C#-grunder | [Foundational C# with Microsoft](https://www.freecodecamp.org/learn/foundational-c-sharp-with-microsoft/) (Microsoft Learn och freeCodeCamp, cirka 35 h, gratis certifikat) | Variabler, typer, villkor, loopar, metoder, felsökning. Närmast CS50P i formen: moduler med övningar och ett avslutande prov. |
| OOP och mönster | [Game Programming Patterns](https://gameprogrammingpatterns.com/) (Robert Nystrom, fri online) | Klassiska OOP-mönster i spel. Kapitlen *Component* och *Data Locality* är bron till DOD. |
| Unity (OOP-sättet) | [Unity Learn](https://learn.unity.com/) | GameObjects, `MonoBehaviour`, prefabs, input, fysik. |
| DOD | [Data-Oriented Design](https://www.dataorienteddesign.com/dodbook/) (Richard Fabian, fri online, förkortad) | Tänkandet bakom DOD: data i tabeller, cache, att utgå från datat och inte från objekten. |
| ECS | [Basics of DOTS: Jobs and Entities](https://learn.unity.com/course/basics-dots-jobs-entities) (Unity Learn, cirka 2 h, Unity 6) | Entities, komponenter, system, jobs. Börjar med HelloCube. |
| ECS, exempel | [EntityComponentSystemSamples](https://github.com/Unity-Technologies/EntityComponentSystemSamples) (Unity, officiell) | HelloCube steg för steg, och tutorials (*Kickball*, *Tanks*) med video. Unity 6 och Entities 1.3. |
| ECS, fördjupning | [Introduction to DOTS concepts, features & samples (Unity 6 edition)](https://unity.com/resources/dots-concepts-features-samples-resources-unity-6) (e-bok från Unity, gratis) | Hela DOTS-stacken med bakgrund om DOD. Skriven för den som kan OOP i Unity, alltså precis där eleverna är när de börjar med ECS. |
| ECS, video | [Code Monkey](https://unitycodemonkey.com/freecourses.php) (gratis) | Kortare videor om DOTS. |
| Föreläsning om DOD | Mike Acton, *Data-Oriented Design and C++* (CppCon 2014, YouTube) | Klassikern som argumenterar för DOD. Koden är C++, men resonemanget gäller lika mycket i C#. |
| Blender | [Blender-manualen](https://docs.blender.org/manual/en/latest/) och [Blender Studio](https://studio.blender.org/) | Används i Digitalt skapande. Kopplingen hit är export av modeller (FBX och glTF) till Unity. |

Precis som i Programmering 1 kan vi skriva egna anteckningar per föreläsning i `notes/` utifrån källorna, så att Copilot har något att undervisa från. Microsoft Learn och Unity Learn är inte fria att kopiera, så anteckningarna ska vara våra egna, med länkar till källan.

## Förslag på upplägg

| Del | Föreläsningar | Projekt |
|---|---|---|
| **1: C# från Python** | Typer och variabler · Villkor, loopar och metoder · Arrayer, `List<T>` och `Dictionary` · Värdetyper och referenstyper (`struct` och `class`, stack och heap) | Ett konsolprogram i C# |
| **2: OOP i Unity** | Klasser och inkapsling · Arv, gränssnitt och polymorfism · `MonoBehaviour`, GameObjects och prefabs · Mönster: Component, Observer, State | Ett litet spel med GameObjects och egna modeller från Blender |
| **3: Data och minne** | Hur minnet och cachen fungerar · Array of Structs och Struct of Arrays · Mäta prestanda (`Stopwatch`, Profiler) · Samma simulering i OOP och i DOD | Mät och optimera spelet från Del 2 |
| **4: ECS** | Entities, komponenter och system · Baking och authoring · Jobs och Burst · `NativeArray`, `NativeHashMap` och spatial hashing | Spelet eller en del av det i ECS, med tusentals entiteter |

Datastrukturer och algoritmer (sortering, sökning, hashtabeller, köer) vävs in där de behövs, till exempel spatial hashing i Del 4.

## Öppna frågor

- **Automatiska tester.** check50 fungerar inte för C#. Del 1 kan testas med `dotnet test` (xUnit eller NUnit) i GitHub Actions utan Unity. Unity-delarna kan testas med Unity Test Framework, men att köra Unity i Actions (GameCI) kräver en Unity-licens i CI. Förslag: automatiska tester för Del 1 och för ren C#-logik, redovisning och Profiler-mätningar för Unity-delarna.
- **Repo per elev.** Unity-projekt är stora. Ett repo per elev med `.gitignore` för Unity fungerar, men Blender-filer och texturer kan behöva Git LFS.
- **Versioner.** Lås Unity-version (6.0 LTS eller senare) och Entities-version för hela klassen, så att exemplen stämmer.
- **Ämnesplanen.** Stäm av förslaget mot centralt innehåll och betygskriterier i Programmering 2, särskilt vad som krävs om OOP och datastrukturer.
