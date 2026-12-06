---
name: pogoda-do-oprysku
description: "Pogoda przy polach rolnika z najbliższych stacji IMGW: czy można teraz pryskać (wiatr, deszcz, przymrozek, upał, suche powietrze), opady i susza w ostatnich tygodniach, suma temperatur efektywnych. Użyj, gdy rolnik pyta „czy mogę teraz pryskać”, „ile napadało w tym miesiącu”, „kiedy ostatnio padało”, „jaki wiatr na polach”, „czy był przymrozek”."
---

# Pogoda do oprysku

Narzędzia pochodzą z serwera MCP `ploryn`; w Claude Code nazywają się
`mcp__plugin_ploryn_ploryn__<nazwa>` (np. `mcp__plugin_ploryn_ploryn__list_lands`).

## Teraz — `get_weather_now`

Zwraca pomiary z najbliższych stacji IMGW (z nazwą stacji, odległością i wiekiem
odczytu) oraz **gotową ocenę, czy można teraz pryskać**, z powodami.

- Zacznij od werdyktu z narzędzia, jednym zdaniem („Można pryskać”, „Ostrożnie”,
  „Nie pryskaj”), potem powody.
- **Wiatr powyżej 4 m/s — oprysk jest niedozwolony.** Do 4 m/s włącznie wolno, ale
  blisko granicy narzędzie ostrzega.
- Podaj, z której stacji jest pomiar i jak stary — stacja może być kilkanaście km
  od pola. Jeśli odczyt ma więcej niż godzinę, zaznacz to.
- Pytanie o konkretne pole → `list_lands`, potem `landIds`.

## Za okres — `get_weather_history`

Domyślnie ostatnie 30 dni (maks. 400): suma opadów, dni z deszczem, najdłuższy okres
bez opadów, dni od ostatniego deszczu, przymrozki i upały, suma temperatur
efektywnych (GDD). Jeśli gospodarstwo ma własny deszczomierz, jego zapisy mają
pierwszeństwo — narzędzie podaje źródła.

## Ważne

- To **pomiary, nie prognoza**. Na pytanie „czy jutro będzie padać” powiedz, że
  Ploryn nie ma prognozy, i odeślij do prognozy IMGW lub innego serwisu.
- Ocena oprysku nie zastępuje etykiety środka (temperatura, pora dnia, odstęp od
  deszczu) — przypomnij o tym przy konkretnym środku.
