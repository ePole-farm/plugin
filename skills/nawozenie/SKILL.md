---
name: nawozenie
description: "Nawożenie i gleba w Ploryn: wyniki badań gleby (pH, P, K, Mg, Nmin, klasy zasobności), normy pobrania składników przez uprawy, limit azotu z programu azotanowego, bilans składników na polach, dobór nawozu z katalogu. Użyj, gdy rolnik pyta „ile azotu pod pszenicę”, „czy mam niski fosfor”, „które pola nie mają badań gleby”, „ile potasu pod 4 t rzepaku”, „jaki nawóz ma najwięcej siarki”, „czy nie przekroczę 170 kg N”."
---

# Nawożenie i gleba

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

Tylko odczyt i doradztwo. Zapis nawożenia → skill `zapis-zabiegu`.

## Które narzędzie

| Pytanie | Narzędzie |
|---|---|
| Wyniki badań gleby, pola bez badań | `list_soil_tests` |
| Ile składnika potrzebuje uprawa | `get_nutrient_norms` (uprawa + planowany plon) |
| Bilans na polach sezonu | `get_nutrient_balance` |
| Nawozy mineralne w katalogu | `find_fertilizers` |
| Nawozy naturalne | `find_natural_fertilizers` |
| Metodyki Integrowanej Produkcji | `list_ip_docs`, `get_ip_doc_section` |

## Jak liczyć i mówić

- `get_nutrient_norms` liczy potrzeby w kg/ha dla gleby o **średniej** zasobności.
  Plan nawożenia w Ploryn skaluje to klasą zasobności z badań gleby danego pola —
  jeśli rolnik pyta o konkretne pole, sprawdź `list_soil_tests` i powiedz, jaka
  jest klasa (bardzo niska … bardzo wysoka) i w którą stronę zmienia dawkę.
- Fosfor, potas i magnez w nawozach i normach podaje się jako **tlenki**
  (P₂O₅, K₂O, MgO) — tak jak na etykiecie worka. Nie przeliczaj na pierwiastki,
  chyba że rolnik wprost o to prosi.
- Limit azotu z programu azotanowego podawaj z narzędzia, nie z pamięci.
- Gdy pole nie ma badania gleby, powiedz to wprost i zaproponuj badanie (stacja
  chemiczno-rolnicza / OSChR) zamiast przyjmować zasobność „na oko”.
- Podając dawki, zawsze zaznacz, że to wyliczenie z norm, a ostateczną dawkę
  rolnik dobiera do warunków pola i przedplonu.

## Dobór nawozu

Szukając nawozu (`find_fertilizers`) podaj nazwę, skład (N, P₂O₅, K₂O, MgO, S …)
i wylicz, ile kg/ha produktu daje potrzebną dawkę składnika. Nie polecaj marek
ponad to, co wynika ze składu.
