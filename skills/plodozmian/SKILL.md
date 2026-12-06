---
name: plodozmian
description: "Płodozmian w Ploryn: co posiać w następnym sezonie na każdym polu, na podstawie historii upraw i schematów płodozmianu gospodarstwa. Użyj, gdy rolnik pyta „co posiać po rzepaku”, „co dać na Dużym polu w przyszłym roku”, „jak ułożyć płodozmian”, „czy mogę dać pszenicę po pszenicy”."
---

# Płodozmian

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

Tylko odczyt i doradztwo.

## Kroki

1. `list_crop_rotation_schemes` — czy gospodarstwo ma własne schematy płodozmianu.
   Jeśli ma, propozycje wynikają z nich; powiedz który schemat obowiązuje.
2. `suggest_next_crops` — propozycje następnej uprawy dla pól (cały sezon albo
   `landIds` z `list_lands`). Zwraca uzasadnienie na podstawie historii pola.
3. `list_crop_types` — gdy potrzebujesz nazwy lub kodu uprawy, której rolnik użył.

## Odpowiedź

- Tabela: pole, ha, obecna uprawa, proponowana uprawa, dlaczego.
- Tłumacz kody upraw na polskie nazwy.
- Gdy pole nie ma historii z poprzednich sezonów, powiedz, że propozycja jest
  słabiej uzasadniona, i zapytaj o przedplony.
- Uprawę w kolejnym sezonie rolnik ustawia w aplikacji; ten skill niczego nie zapisuje.
