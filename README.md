# Ploryn — plugin dla Claude

Plugin łączy Claude z [Ploryn](https://ploryn.pl) — darmową aplikacją do prowadzenia
gospodarstwa rolnego dla polskich rolników. W rozmowie z Claude możesz sprawdzić ceny
skupu zbóż, zapytać o swoje pola, zabiegi i plony, a także zapisać oprysk, notatkę
z pola czy ważenie przyczepy — bez otwierania aplikacji.

## Co potrafi

| Skill | Przykładowe pytania |
|---|---|
| **ceny-skupu** | „Ile dziś płacą za pszenicę konsumpcyjną w wielkopolskim?”, „Gdzie najlepiej sprzedać rzepak?”, „Daj znać, gdy kukurydza przekroczy 900 zł/t” |
| **zapis-zabiegu** | „Zapisz wczorajszy oprysk fungicydem na Dużym polu”, „Zaplanuj saletrę 150 kg/ha na pszenicę”, „Oprysk na rzepaku wykonany” |
| **notatka-z-pola** | „Na rzepaku za stodołą słodyszek, 3 sztuki na roślinę”, „Zjechała przyczepa 12 ton z pola przy lesie, wilgotność 15%” |
| **przeglad-gospodarstwa** | „Ile mam hektarów pszenicy?”, „Co było pryskane na Dużym polu?”, „Jakie plony w porównaniu z zeszłym rokiem?”, „Co mam w magazynie?” |
| **nawozenie** | „Ile azotu pod pszenicę na 8 t?”, „Które pola mają niski fosfor?”, „Które pola nie mają badań gleby?” |
| **plodozmian** | „Co posiać w przyszłym roku po rzepaku?” |
| **pogoda-do-oprysku** | „Czy mogę teraz pryskać?”, „Ile napadało w ostatnim miesiącu?” |
| **pomoc-ploryn** | „Jak zaimportować działki z eWniosku?”, „Gdzie jest ewidencja zabiegów?” |
| **start** (`/ploryn:start`) | Sprawdzenie połączenia i krótkie podsumowanie gospodarstwa |

Plugin wymaga konta w Ploryn — rejestracja jest darmowa: https://app.ploryn.pl/register

## Instalacja w Claude Code

```text
/plugin marketplace add ePole-farm/plugin
/plugin install ploryn@ploryn
```

Następnie zaloguj się do Ploryn: `/mcp` → **ploryn** → **Authenticate**. W przeglądarce
zaloguj się na swoje konto, wybierz gospodarstwo i zatwierdź „Dostęp asystenta AI”.
Na koniec wpisz `/ploryn:start`, żeby sprawdzić połączenie.

## Bezpieczeństwo i prywatność

- **Jedno gospodarstwo na połączenie.** Claude widzi tylko gospodarstwo wybrane przy
  logowaniu i ma te same uprawnienia co Twoje konto — jeśli w Ploryn masz tylko podgląd
  danego modułu, Claude też niczego w nim nie zapisze.
- **Claude zapisuje tylko to, o co poprosisz.** Jeśli czegoś brakuje albo coś jest
  niejasne (które pole, który środek, jaka dawka), dopytuje i przed zapisem pokazuje,
  co zapisze. Po zapisie podaje link do rekordu w aplikacji.
- **Claude niczego nie usuwa** z Twoich danych gospodarstwa. Zmiany i usuwanie
  zabiegów robisz w aplikacji. Jedyne, co Claude może usunąć na Twoją prośbę, to alert
  cenowy.
- **Odłączenie:** w Ploryn otwórz swój profil → „Połączone aplikacje” i odłącz Claude
  albo w Claude Code wyloguj serwer w `/mcp`.
- Polityka prywatności: https://ploryn.pl/polityka-prywatnosci
- Regulamin: https://ploryn.pl/regulamin

## Ewidencja zabiegów ochrony roślin

Zabieg ze środkiem ochrony roślin to ustawowa ewidencja (rozporządzenie wykonawcze UE
2023/564). Plugin zapisuje zabieg z polami, datą, środkiem z katalogu i dawką na hektar.
Części pola, godziny rozpoczęcia i fazy BBCH przy zabiegu nie da się podać w rozmowie —
Claude powie, co trzeba uzupełnić w aplikacji.

## Bazy danych

Ceny skupu, katalogi środków, nawozów i odmian, metodyki IP oraz instrukcja to bazy
danych prowadzone przez Ploryn. Eksploracja tekstów i danych jest zastrzeżona
([regulamin §13](https://ploryn.pl/regulamin#bazy-danych)): plugin służy do odpowiadania
na Twoje pytania, nie do kopiowania baz.

## Licencja

Pliki tego pluginu (skille, konfiguracja) są na licencji MIT — zob. `LICENSE`.
Licencja nie obejmuje serwera Ploryn ani jego danych: korzystanie z nich reguluje
[regulamin](https://ploryn.pl/regulamin).

## Pomoc

Masz problem albo pomysł? https://ploryn.pl/kontakt

---

Dla twórców: serwer MCP działa pod adresem `https://mcp.ploryn.pl/mcp` (streamable
HTTP, OAuth 2.1 z samorejestracją klienta). Konfiguracja jest w `.mcp.json`, skille
w `skills/<nazwa>/SKILL.md`. Sprawdzenie przed wydaniem:
`claude plugin validate . --strict`; przy każdym wydaniu podbij `version`
w `.claude-plugin/plugin.json`.
