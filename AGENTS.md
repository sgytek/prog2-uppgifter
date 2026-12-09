# Instruktioner för AI-assistenter

Gemensamma instruktioner för alla AI-verktyg som arbetar i repot (Claude Code, Codex/ChatGPT med flera). `CLAUDE.md` importerar den här filen. Skriv regler här, inte i en verktygsspecifik fil, så att alla verktyg följer samma regler.

## Repot

`prog2-uppgifter` är lärarens repo för kursen Programmering 2 (C#, Unity och ECS): kurstext, anteckningar, tester och skript. Eleverna arbetar i egna repon som skapas från mallen `sgytek/prog2-mall`. Copilot-instruktionerna för eleverna ligger i mallen, inte här.

Läs först:

- [info/kursplan.md](info/kursplan.md): upplägg, repon och övningar.
- [info/grundscen.md](info/grundscen.md): byggsatsen av assets och reglerna för export.
- [info/holloway.md](info/holloway.md): planen att bygga kursen på lärarens projekt Holloway, och öppna frågor mot kursplanen.

## Arbetssätt

- **Små steg.** Bygg en sak i taget och kontrollera att den fungerar innan nästa. Målet är att grunderna fungerar och att det har provats hur elever arbetar, innan kursen byggs ut.
- **Fråga vid vägval.** Föreslå ett alternativ och fråga innan större ändringar av upplägget, verktygen eller repostrukturen.
- **Enkla lösningar.** Ingen överdesign och ingen defensiv kod i förväg.

## Språk och stil

- Kurstext, anteckningar och dokument skrivs på svenska. Kod, identifierare och filnamn för kod skrivs på engelska.
- Korta meningar och vanliga ord. Inga utfyllnadsfraser.
- Kodkommentarer förklarar *varför*, inte *vad*. Namn ska göra koden självförklarande.

## Kursens tekniska ramar

- **Unity 6.3 LTS** (6000.3.x) för hela klassen. Lås versioner av Unity och Entities.
- **Logik i ren C#.** Spellogiken ligger i en egen assembly (`.asmdef` med *No Engine References*) och testas med `dotnet test` i GitHub Actions. Limkoden i Unity anropar logiken.
- **Vektorer med `float3`** från Unity.Mathematics, inte `Vector3`, i logik och ECS.
- **ECS (Del 4):** bara unmanaged komponenter (`struct`). Inga managed components, write groups eller journaling. `[BurstCompile]` på system och jobb, `IJobEntity` med `ScheduleParallel()`, ingen allokering i jobb. Använd enableable components för av/på-tillstånd.
- **Assets:** följ reglerna i [info/grundscen.md](info/grundscen.md): ett rutnät, ett delat material med palett, shape keys i stället för skelett, uttrycklig FBX/glTF-export.

## Git

- Committa bara när användaren ber om det.
- Committa aldrig hemligheter, `Library/`, byggen eller `.blend1`-filer.
