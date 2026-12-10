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
| **start** | „Zacznijmy z Ploryn” — sprawdzenie połączenia i krótkie podsumowanie gospodarstwa |

## Zanim zaczniesz

1. Potrzebujesz konta w Ploryn. Rejestracja jest darmowa:
   [załóż konto](https://app.ploryn.pl/register).
2. Przy pierwszym użyciu Claude poprosi o połączenie z Ploryn. W przeglądarce zaloguj
   się na swoje konto, wybierz gospodarstwo i zatwierdź „Dostęp asystenta AI”.
3. Napisz „Zacznijmy z Ploryn”, żeby sprawdzić połączenie.

Bez logowania nie działa żadna funkcja pluginu — także ceny skupu.

## Co plugin robi, a czego nie

- Plugin to dziewięć skilli (instrukcji dla Claude) i jedno połączenie ze zdalnym
  serwerem Ploryn: [mcp.ploryn.pl](https://mcp.ploryn.pl/mcp). Nic więcej w nim nie ma.
- Plugin nie uruchamia żadnego programu na Twoim komputerze, niczego na nim nie
  zapisuje i nie czyta Twoich plików.
- Do serwera Ploryn trafia tylko to, czego wymaga Twoje pytanie albo polecenie: np.
  nazwa uprawy, wskazane pole, treść notatki lub zabiegu, który każesz zapisać.
  Z serwera wracają dane Twojego gospodarstwa oraz ceny skupu i katalogi Ploryn.
- Logujesz się w przeglądarce, na stronie Ploryn. Plugin nie poznaje Twojego hasła.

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
- **Odłączenie:** w Ploryn otwórz swój profil → „Połączone aplikacje” i odłącz Claude.
- [Polityka prywatności](https://ploryn.pl/polityka-prywatnosci)
- [Regulamin](https://ploryn.pl/regulamin)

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

Pliki tego pluginu są na licencji MIT. Licencja nie obejmuje serwera Ploryn ani jego
danych: korzystanie z nich reguluje [regulamin](https://ploryn.pl/regulamin).

## Pomoc

Masz problem albo pomysł? [Napisz do nas](https://ploryn.pl/kontakt).
