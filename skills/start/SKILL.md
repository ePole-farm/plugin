---
name: start
description: "Pierwsze uruchomienie pluginu Ploryn: sprawdza połączenie z kontem, pokazuje, które gospodarstwo (organizacja) jest podłączone i co można zrobić w rozmowie. Użyj, gdy użytkownik pisze „zacznijmy”, „połącz Ploryn”, „czy widzisz moje pola”, „co potrafisz z Ploryn” albo wywołuje /ploryn:start."
---

# Start z Ploryn

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

Ploryn to darmowa aplikacja do prowadzenia gospodarstwa rolnego (https://ploryn.pl).
Ten plugin łączy Claude z serwerem MCP Ploryn. Rozmawiaj z użytkownikiem **po polsku**,
prostym językiem rolnika, bez żargonu informatycznego.

## Kroki

1. Wywołaj `whoami`.
   - Jeśli narzędzie nie odpowiada albo zwraca brak autoryzacji: wyjaśnij, że trzeba się
     zalogować do Ploryn. W Claude Code: `/mcp` → `ploryn` → **Authenticate**. Otworzy się
     przeglądarka; użytkownik loguje się na swoje konto, wybiera gospodarstwo
     (organizację) i zatwierdza „Dostęp asystenta AI”. Kto nie ma konta, zakłada je
     za darmo na https://app.ploryn.pl/register.
   - Bez logowania nie działa żadne narzędzie — także ceny skupu.
2. Wywołaj `list_organizations` i powiedz, które gospodarstwo jest podłączone.
   Połączenie widzi **tylko to jedno** gospodarstwo; żeby pracować na innym, trzeba
   zalogować się ponownie i wybrać je na ekranie zgody.
3. Wywołaj `get_farm_overview` i podsumuj w 3–5 zdaniach: sezon, ile hektarów,
   główne uprawy, liczba pól. Uprawy zwracane są jako kody (np. `WINTER_WHEAT`) —
   tłumacz je na polskie nazwy („pszenica ozima”).
4. Zaproponuj, co można zrobić dalej, np.:
   - „Ile dziś płacą za pszenicę w moim województwie?” — ceny skupu,
   - „Zapisz oprysk na Za stodołą wczoraj” — ewidencja zabiegów,
   - „Czy mogę teraz pryskać?” — pogoda przy polach,
   - „Jaki jest bilans azotu?” / „Co posiać po rzepaku?”,
   - „Jak dodać działki z eWniosku?” — instrukcja obsługi Ploryn.

Nie zapisuj niczego w tym kroku — to tylko sprawdzenie połączenia.
