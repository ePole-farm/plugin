---
name: przeglad-gospodarstwa
description: "Odpowiada na pytania o gospodarstwo w Ploryn: struktura upraw i hektary, lista pól, zabiegi wykonane i zaplanowane, zbiory i plony, porównanie rok do roku, magazyn i zapotrzebowanie na środki, maszyny i operatorzy, warstwy GIS. Użyj, gdy rolnik pyta „co mam w tym sezonie”, „ile hektarów pszenicy”, „co było pryskane na Dużym polu”, „jakie plony w porównaniu z zeszłym rokiem”, „ile mi brakuje nawozu”, „co mam w magazynie”."
---

# Przegląd gospodarstwa

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

Tylko odczyt — ten skill niczego nie zapisuje.

## Pojęcia

- **Organizacja** = gospodarstwo w Ploryn. Połączenie widzi jedną, wybraną przy logowaniu.
- **Sezon** = rok rolniczy zapisany jako `2024_2025`. Domyślnie najnowszy z polami.
  Gdy rolnik mówi „zeszły rok”, użyj poprzedniego sezonu po nazwie — nie zakładaj
  roku kalendarzowego.
- **Pole uprawne** (pole) ≠ **działka** ewidencyjna. Pole ma nazwę nadaną przez rolnika.
- **Gmina** — gospodarstwa raportuje się w podziale na gminy, tak jak w dokumentach.
- Uprawy przychodzą jako kody (`WINTER_WHEAT`, `RAPESEED`) — zawsze tłumacz na polski.
- Powierzchnie w hektarach; podawaj z dwoma miejscami po przecinku.

## Które narzędzie

| Pytanie | Narzędzie |
|---|---|
| Ogólny obraz sezonu | `get_farm_overview` |
| Lista pól, uprawy, grupy pól | `list_lands` |
| Zabiegi (wykonane / plany) | `list_procedures` |
| Zbiory, ważenia | `list_harvests` |
| Plony w podziale na gospodarstwa | `get_harvests_by_farm` |
| Rok do roku | `get_year_over_year` |
| Notatki z pola | `list_observations` |
| Co kupić na sezon / zużycie | `get_input_demand` |
| Stan magazynu | `list_warehouses`, `get_stock_balance` |
| Maszyny i operatorzy | `list_equipment`, `list_operators` |
| Mapy, warstwy GIS, analizy | `list_gis_layers`, `get_plot_map_stats`, `list_gis_analyses` |

Pytanie o konkretne pole: najpierw `list_lands`, potem filtruj innymi narzędziami
po `landIds`.

## Odpowiedź

- Najpierw konkretna odpowiedź (liczba, lista), potem krótki komentarz.
- Dłuższe zestawienia — tabela: pole, uprawa, ha, wartość.
- Ujemny stan magazynu to nie błąd odczytu: zwykle nikt nie zaksięgował przyjęcia.
  Powiedz to rolnikowi.
- Brak uprawnień do modułu (np. magazyn) → powiedz, że dostęp nadaje administrator
  gospodarstwa w Ploryn.
- Jeśli lista została obcięta (narzędzie to zaznacza), powiedz o tym i zaproponuj
  zawężenie (pole, uprawa, okres).

Maszyny i operatorów można też dopisać (`create_equipment`, `create_operator`) lub
zmienić (`update_equipment`, `update_operator`) — ale tylko na wyraźną prośbę.
Zmiana działa w dwóch krokach: pierwsze wywołanie bez `confirmationToken` niczego
nie zapisuje i zwraca listę zmian; pokaż ją rolnikowi i wywołaj ponownie z tokenem
dopiero po akceptacji.
