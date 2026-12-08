# Grundscenens assets (utkast)

Assets till mallens grundscen. De görs med samma regler som ett semiprocedurellt ECS-spel i stor skala (se DOTSLORD och planen *Retro ECS MMO in Unity*), så att eleverna börjar med samma byggsatser som de slutar med. Samma filer fungerar med GameObjects i Del 1–3 och med ECS i Del 4.

## Principer

- **Ett rutnät.** Allt står på samma rutnät: en ruta är 2 × 2 m och en chunk är 16 × 16 rutor. Banan är data (en `int[,]` och senare en `NativeArray`), och modellerna visar bara datat. Det ger loop-övningen (`Spawner.GridPositions`), Del 3:s första dataorienterade struktur och Del 4:s chunkar.
- **Ett material.** Alla modeller delar en palettextur, där varje rad är en färgvariant. Färg byts med UV eller per instans, aldrig med fler material. Då batchas tusentals objekt till ett fåtal anrop.
- **Inga skelett.** Poser och variationer är *shape keys* på en låst grundmesh. I Del 1–3 sätter eleven vikterna med `SkinnedMeshRenderer.SetBlendShapeWeight`. I Del 4 bakas samma shape keys till en deltatextur som en vertex-shader summerar. Rigida föremål sitter i sockets.
- **Retrostil som budget.** Låg upplösning, platt skuggning (normaler räknas i shadern), korta siktavstånd och stegvisa poser. Varje stilval minskar också arbetet för datorn.
- **Skript, inte handarbete.** Byggsatsen genereras av ett Python-skript som körs av Blender i bakgrunden. Den kan alltid byggas om, och skriptet visar reglerna. Elevernas egna modeller från Digitalt skapande ersätter delar och följer samma regler.

## Byggsatsen

| Grupp | Delar | Anmärkning |
|---|---|---|
| Bana | golvruta (slät, sprucken), vägg, hörn, väggslut, pelare, dörrkarm, dörr, spawnplatta | Pivot i rutans hörn, exakt 2 m |
| Varelser | spelare, fiende | En grundmesh var med shape keys `pose_idle_0`, `pose_walk_0`–`pose_walk_3`, `pose_attack_0` och `var_bulk`, `var_tall` |
| Föremål | kula, pickup, nyckel | Rigida, inga shape keys |
| Rekvisita | de fem platonska kropparna (kristaller, totem) | Billiga meshar, tetraeder till dodekaeder |
| Palett | en PNG med en rad per variant | Egen palett, så att den får ligga i ett publikt repo |

## Regler för export

- 1 enhet = 1 m, Y uppåt i Unity, transformer applicerade.
- Pivot vid fötterna för varelser och i hörnet för rutor.
- Exportera FBX (eller glTF) uttryckligen. Lägg aldrig `.blend` direkt i Unity, för då försvinner shape keys.
- Ingen Triangulate-modifier vid export, och topologin låses innan shape keys görs.
- Inga egna normaler för shape keys. Platt skuggning räknas i shadern.
- Ungefärlig budget: under 200 trianglar per ruta och under 300 per varelse.
- Namn: `tile_floor`, `tile_wall`, `actor_player`, `actor_enemy`, `item_key`, `prop_tetra` och så vidare.

## Versioner

Unity 6.3 LTS (6000.3.x), som stöds till december 2027 och redan används i DOTSLORD. Undvik det som Unity tar bort i senare versioner: managed components (klass-`IComponentData`), write groups och journaling. Referera meshar och material med `UnityObjectRef<T>` i Del 4.

## Att bestämma

- Rutstorlek: 2 m är förslaget. 1 m passar om rörelsen ska gå ruta för ruta.
- Rörelsemodell: fri rörelse (WASD) eller klicka-för-att-gå. Det påverkar fiendernas AI och, långt senare, nätverket.
