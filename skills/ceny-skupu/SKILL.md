---
name: ceny-skupu
description: "Ceny skupu zbóż i rzepaku w Polsce z bazy Ploryn: aktualne ceny, najlepsza oferta w okolicy lub województwie, porównanie regionów, historia cen, lista skupów, wycena zbiorów i alerty cenowe. Użyj, gdy rolnik pyta „ile płacą za pszenicę”, „gdzie najlepiej sprzedać rzepak”, „jak zmieniła się cena kukurydzy”, „ile jest wart mój zbiór”, „daj znać, gdy pszenica przekroczy 1000 zł”."
---

# Ceny skupu zbóż

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

**Link do alertów:** narzędzia alertów zwracają `appPath` (np. `/orgs/…/tracker`) —
ścieżkę strony w aplikacji Ploryn. Podawaj rolnikowi pełny adres do kliknięcia: adres
aplikacji z instrukcji serwera `ploryn`, a zaraz za nim `appPath`. Nie podawaj samej
ścieżki i nie zgaduj adresu.

Ceny skupu to dane rynkowe, nie dane gospodarstwa — ale serwer wymaga zalogowania
(darmowe konto Ploryn). Odpowiadaj po polsku.

## Które narzędzie

| Pytanie rolnika | Narzędzie |
|---|---|
| „Jakie uprawy śledzicie?” | `list_crop_prices` |
| „Ile płacą za pszenicę?” | `get_crop_prices` (crop, opcjonalnie region) |
| „Gdzie najlepiej sprzedać?” | `find_best_price` |
| „W którym województwie najdrożej?” | `compare_regional_prices` |
| „Jak cena szła w ostatnich miesiącach?” | `get_price_history` |
| „Jakie skupy są koło mnie?” | `list_grain_buyers` |
| „Ile dostanę za 80 t rzepaku?” | `value_harvest` |
| Alerty cenowe | `list_price_alerts`, `create_price_alert`, `update_price_alert`, `delete_price_alert` |

## Zasady odpowiedzi

- Ceny są **w zł za tonę**, bez transportu — chyba że oferta ma `withLoco` (cena
  z dowozem do skupu). Zawsze to zaznacz.
- Skupy publikują ceny nieregularnie. Przy każdej cenie podaj **datę notowania**
  i ile dni ma; ceny starsze niż tydzień oznacz jako nieaktualne.
- Nazwy upraw w bazie są po polsku i mogą mieć klasę jakości („Pszenica konsumpcyjna”,
  „Pszenica paszowa”). Gdy narzędzie dopasowało kilka upraw, zapytaj, o którą chodzi,
  albo pokaż obie.
- Województwa podaje się małymi literami, np. `wielkopolskie`, `kujawsko-pomorskie`.
- Średnie są orientacyjne — to skupy śledzone przez Ploryn, nie cały rynek ani
  oficjalna statystyka GUS. Podaj źródło: **Ploryn**.
- Nie przeglądaj całej bazy strona po stronie i nie kopiuj jej — pobieraj tylko to,
  czego wymaga pytanie (regulamin Ploryn zastrzega bazy danych).

## Alerty cenowe (zapis)

Alert wymaga zalogowania. Przed `create_price_alert` potwierdź z rolnikiem:
- uprawę i próg w zł/t,
- kierunek: `ABOVE` — cena wzrośnie do progu (domyślnie, alert sprzedającego),
  `BELOW` — spadnie do progu,
- co obserwować: `BEST` — najlepsza bieżąca oferta (domyślnie), `AVERAGE` — średnia
  dnia, `BUYER` — jeden skup (`buyerId` z `list_grain_buyers` lub `get_crop_prices`).

Po zapisaniu podaj link z odpowiedzi. Usuwasz alert tylko na wyraźną prośbę.

## Wycena zbiorów

`value_harvest` liczy wartość podanej ilości po bieżących cenach. Jeśli rolnik nie
podał ilości, a jest zalogowany, możesz ją wziąć z `list_harvests` (suma ważeń
danej uprawy) — powiedz wtedy, skąd jest liczba.
