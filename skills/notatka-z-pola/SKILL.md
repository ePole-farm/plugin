---
name: notatka-z-pola
description: "Zapisuje w Ploryn notatkę z pola (obserwację z lustracji: szkodniki, choroby, chwasty, wschody, faza BBCH) oraz ważenie zbioru (przyczepa: waga netto, wilgotność, zanieczyszczenia, miejsce składowania). Użyj, gdy rolnik mówi „na rzepaku jest słodyszek”, „zapisz, że pszenica w fazie 32”, „zjechała przyczepa 12 ton z Dużego pola”, „wilgotność 16%”."
---

# Notatka z pola i ważenie zbioru

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

**Link do rekordu:** odpowiedź narzędzia zawiera `path` (np. `/orgs/…/procedures/…`) —
ścieżkę strony w aplikacji Ploryn. Podawaj rolnikowi pełny adres do kliknięcia: adres
aplikacji z instrukcji serwera `ploryn`, a zaraz za nim `path`. Nie podawaj samej
ścieżki i nie zgaduj adresu.

Rolnik często mówi z pola, krótko. Twoim zadaniem jest ułożyć z tego poprawny zapis
i potwierdzić go jednym zdaniem.

## Obserwacja — `record_observation`

1. `list_lands` → ustal pola. Nazwa niejednoznaczna lub nieznana → zapytaj.
2. Treść notatki: to, co rolnik zobaczył, jego słowami (np. „słodyszek, ok. 3 szt.
   na roślinę, brzegi pola”). Nie dopisuj diagnoz ani zaleceń, których nie było.
3. Faza **BBCH** (`bbchMin`, przy nierównym łanie także `bbchMax`) — podaj, jeśli rolnik
   ją wymienił albo jasno opisał (np. „pierwsze kolanko” → 31). Gdy nie jesteś pewien,
   zapytaj zamiast zgadywać.
4. Data i godzina — domyślnie teraz; jeśli rolnik mówi o innym dniu, ustal datę.
5. Jeśli notatka dotyczy konkretnego zabiegu (np. sprawdzenie skuteczności oprysku),
   znajdź go w `list_procedures` i powiąż.
6. Potwierdź: pola, data, treść, BBCH → zapis → podaj link.

Zdjęć nie da się tu dołączyć — rolnik dodaje je w aplikacji pod linkiem.

Jeśli obserwacja wskazuje na potrzebę zabiegu (np. przekroczony próg szkodliwości),
możesz to powiedzieć i zaproponować zaplanowanie zabiegu (skill `zapis-zabiegu`),
ale nie zapisuj go bez prośby.

## Ważenie zbioru — `record_harvest`

Jedno ważenie = zwykle jedna przyczepa.

1. `list_lands` → pola, z których pochodzi zbiór.
2. Wymagane: dzień, pola, **waga netto w kilogramach** („12 ton” = 12000 kg — pokaż
   przeliczenie). Opcjonalnie: brutto i tara, wilgotność, zanieczyszczenia,
   temperatura, miejsce składowania — tylko jeśli rolnik je podał.
3. Potwierdź pola, datę i wagę → zapis.
4. Odpowiedź zawiera plon z hektara wynikający z tej wagi — podaj go rolnikowi
   razem z linkiem. Przy kolejnych przyczepach z tego samego pola możesz podać sumę
   z `list_harvests`.

## Zasady

- Zapisuj tylko to, co rolnik powiedział; niczego nie uzupełniaj „na oko”.
- Odmowa z powodu uprawnień → przekaż i nie ponawiaj.
- Usunięcie lub poprawka istniejącego zapisu — tylko w aplikacji.
