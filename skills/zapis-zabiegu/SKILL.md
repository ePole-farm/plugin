---
name: zapis-zabiegu
description: "Zapisuje zabieg w Ploryn z rozmowy — oprysk, nawożenie, siew, uprawę — jako plan albo jako wykonany, oraz oznacza zaplanowany zabieg jako wykonany. Dba o pola wymagane w ewidencji zabiegów ochrony roślin (rozporządzenie UE 2023/564). Użyj, gdy rolnik mówi „zapisz oprysk”, „wczoraj posypałem saletrę na…”, „zaplanuj fungicyd na rzepak”, „zrobione, oprysk na Dużym polu wykonany”, „wpisz do ewidencji”."
---

# Zapis zabiegu

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

**Link do rekordu:** odpowiedź narzędzia zawiera `path` (np. `/orgs/…/procedures/…`) —
ścieżkę strony w aplikacji Ploryn. Podawaj rolnikowi pełny adres do kliknięcia: adres
aplikacji z instrukcji serwera `ploryn`, a zaraz za nim `path`. Nie podawaj samej
ścieżki i nie zgaduj adresu.

Zabieg ze środkiem ochrony roślin to **ustawowa ewidencja** rolnika (rozporządzenie
wykonawcze UE 2023/564, art. 67 rozporządzenia 1107/2009). Zapis musi być
kompletny i zgodny z tym, co rolnik powiedział — nigdy nie zgaduj.

## Kroki

1. **Pola.** `list_lands` → dopasuj nazwy pól, które padły w rozmowie. Gdy nazwa pasuje
   do kilku pól albo do żadnego — zapytaj. Można filtrować po uprawie lub grupie pól.
2. **Rodzaj zabiegu.** `list_procedure_types` → kod (np. `SPRAYING`, `FERTILIZATION`,
   `SOWING`) albo własny rodzaj gospodarstwa.
3. **Środki i dawki.** Każdy produkt znajdź w katalogu i użyj jego **id**:
   - środki ochrony roślin → `find_products` (po nazwie albo substancji czynnej),
   - nawozy mineralne → `find_fertilizers`,
   - nawozy naturalne (obornik, gnojowica) → `find_natural_fertilizers`,
   - materiał siewny → `find_seed_varieties`.
   Nazwa pasująca do kilku pozycji to pytanie do rolnika, nie Twój wybór.
   Dawka zawsze **na hektar** (l/ha, kg/ha); przy oprysku zapytaj o ilość cieczy
   roboczej (l/ha), jeśli jej nie podał.
4. **Data.** Format `RRRR-MM-DD`, czas warszawski. „Wczoraj”, „w sobotę” — przelicz
   i pokaż konkretną datę. Gdy nie wiesz, jaki jest dziś dzień u rolnika, zapytaj.
5. **Plan czy wykonany?** `finished: false` — plan do wykonania; `finished: true` —
   praca już zrobiona.
6. **Potwierdzenie.** Pokaż krótko: pola (z hektarami), rodzaj, datę, każdy środek
   z dawką, ciecz roboczą, czy to plan czy wykonanie. Zapisz dopiero po „tak”.
   Jeśli rolnik od razu podał wszystko — możesz zapisać bez dopytywania.
7. **Zapis.** `create_procedure`. Podaj rolnikowi pełny link do zabiegu, żeby mógł sprawdzić
   zabieg w aplikacji.

## Oznaczenie planu jako wykonanego

`list_procedures` (niezakończone) → wskaż właściwy plan → potwierdź dzień wykonania
→ `finish_procedure`. Zmienia tylko status i datę; jeśli rolnik zmienił dawkę albo
pola, powiedz, że trzeba to poprawić w aplikacji (link z odpowiedzi).

## Czego tu nie da się zapisać — powiedz o tym wprost

- **Część pola.** Zabieg zawsze obejmuje całe pole; obszar części pola rysuje się
  w aplikacji.
- **Godzina rozpoczęcia** i **faza BBCH** — wymagane w ewidencji, gdy etykieta środka
  ogranicza porę dnia lub fazę rozwojową. Narzędzie ich nie przyjmuje: fazę BBCH
  można zapisać notatką z pola (`record_observation` z `bbchMin` i `procedureIds` tego zabiegu),
  a godzinę rolnik uzupełnia w aplikacji. Nie wpisuj ich do notatek zamiast pól.
- **Zmiana lub usunięcie** istniejącego zabiegu — tylko w aplikacji.

## Inne zasady

- Wiatr powyżej 4 m/s wyklucza oprysk. Jeśli rolnik planuje oprysk „teraz”,
  zaproponuj `get_weather_now` (skill `pogoda-do-oprysku`).
- Odmowa zapisu z powodu uprawnień (konto tylko do odczytu) — przekaż to rolnikowi
  i powiedz, że uprawnienia zmienia administrator gospodarstwa. Nie ponawiaj.
- Zapisuj tylko to, co rolnik powiedział. Pole, którego nie podał, zostaw puste.
