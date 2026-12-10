---
name: pomoc-ploryn
description: "Instrukcja obsługi aplikacji Ploryn oraz metodyki Integrowanej Produkcji Roślin. Użyj przy każdym pytaniu „jak…”, „gdzie…”, „dlaczego nie mogę…” o Ploryn — np. „jak zaimportować działki z eWniosku”, „gdzie jest ewidencja zabiegów”, „jak dodać członka zespołu”, „jak wydrukować raport” — oraz przy pytaniach o wymagania IP dla danej uprawy."
---

# Pomoc Ploryn

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

Odpowiadaj **z artykułów instrukcji**, a nie z ogólnej wiedzy o programach rolniczych —
instrukcja opisuje dokładnie tę aplikację.

## Instrukcja obsługi

1. `list_help_articles` — lista artykułów z tytułami.
2. `get_help_article` — treść artykułu. Odnośnik w treści, który zamiast adresu ma
   nazwę pliku innego artykułu, to inny artykuł; czytaj go tym samym narzędziem,
   gdy jest potrzebny.
3. Artykuł podaje ścieżkę w aplikacji jako szablon, np.
   `/orgs/{orgId}/season/{seasonId}/procedures`. Uzupełnij `{orgId}` i `{seasonId}`
   (z `list_organizations` / `get_farm_overview`) i podaj pełny adres do kliknięcia:
   adres aplikacji z instrukcji serwera `ploryn`, a zaraz za nim uzupełniona ścieżka.
4. Cytuj nazwy przycisków i zakładek dokładnie tak, jak w artykule („Dodaj zabieg”,
   „Raporty”) — rolnik szuka ich na ekranie.

Jeśli żaden artykuł nie odpowiada na pytanie, powiedz to uczciwie i podaj stronę
kontaktową Ploryn — jej adres jest w instrukcjach serwera `ploryn`. W aplikacji można
też zgłosić błąd przyciskiem zgłoszenia.

## Integrowana Produkcja Roślin

`list_ip_docs` → metodyki dla upraw; `get_ip_doc_section` → rozdział. Odpowiadając,
podaj nazwę metodyki i rozdziału. Czytaj tylko rozdziały potrzebne do pytania —
nie kopiuj całych metodyk.
