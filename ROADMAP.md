# ROADMAP — MountainsSimulator

Roblox hra o létání nad reálným terénem pěti pohoří (Go tool `terrain-fetch` → heightmapy, Luau skripty)

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: spí (rozestavěné)
- Poslední commit 2026-11-20

## Zbývá

- [ ] Import heightmapy do Studia (ruční krok) a kalibrace měřítek letu; hotová je jen PNG a hillshade (`TERRAIN_PLAN.md` krok 4, `roblox/IMPORT.md`)
- [ ] Publikovat 5 Places + lobby a doplnit `placeId` pro `TeleportService` (`TERRAIN_PLAN.md` krok 7)
- [ ] Polish: materiály, atribuce dat v popisu hry (povinná licenčně); skybox a fog per pohoří jsou hotové (`TERRAIN_PLAN.md` krok 8, Fáze 3)
- [ ] Volitelně OSM vektory (řeky, ledovce) jako dekorace (`TERRAIN_PLAN.md` Fáze 3)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
