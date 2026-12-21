# Reguły poprawnego rysunku

Notacja jest użyteczna tylko wtedy, gdy niepoprawny rysunek od razu wygląda niepoprawnie. Dwanaście reguł poniżej opisuje rysunek poprawny. `rql2svg` sprawdza je dla każdego planu i wypisuje naruszenia na standardowe wyjście błędów z numerem reguły w nawiasie kwadratowym, np. `[02]`. Rysunek mimo to powstaje, a program kończy się kodem `1` (zobacz [Diagnostyka](../zalaczniki/opcje-wywolania/rql2svg.md#diagnostyka)).

| Reguła | Treść |
| --- | --- |
| 01 Droga | Każdy węzeł leży na drodze od źródła do ujścia. Wolny koniec toru jest błędem. |
| 02 Rozgałęzienie | Tor rozdziela się wyłącznie na kropce. Dwa tory przecinające się bez kropki tylko krzyżują się na rysunku i nie wymieniają danych. |
| 03 Porty dwuargumentowe | `#` i `+` mają dokładnie dwa wloty pionowe: `a` u góry i `b` u dołu. |
| 04 Zgodność schematów | Przy `#` oba wejścia mają tę samą liczbę pól. |
| 05 Określony interwał | Każdy odcinek ma interwał: własny stempel albo odziedziczony. Stempel stoi tylko na prostym odcinku. |
| 06 Parametr pod węzłem | Wartość skalarna wisi w plakietce pod pierścieniem, nigdy jako druga linia wejściowa. |
| 07 Kierunek | Przepływ biegnie w prawo, źródła stoją w jednej kolumnie po lewej, ujścia po prawej. Żaden tor nie wraca w lewo. |
| 08 Test czerni | Rysunek bez kolorów pozostaje poprawny i czytelny. |
| 09 Linia sterowania | Cienka linia sterowania może biec w lewo, ale nigdy nie przecina toru i prowadzi przez szynę stanu. |
| 10 Odczyt przez nazwę | Każda ścięta plakietka ma komórkę na szynie stanu, a każda nazwana plakietka prostokątna - wiersz w tabliczce `LET`. |
| 11 Reguła nie zmienia toru | Usunięcie rombu nie zmienia żadnego strumienia, chyba że jego `DO SET` zapisuje zmienną czytaną w planie. Wtedy linia sterowania musi być narysowana. |
| 12 Kolejność w tekście | Gdy kilka reguł zapisuje tę samą zmienną w jednym slocie, wygrywa późniejsza w tekście. Romby mają numery porządkowe. |

Przy gęstych planach, np. gdy jedno źródło ma wielu odbiorców, układ może nie uniknąć zbędnych skrzyżowań torów. Narzędzie zgłasza wtedy ostrzeżenia reguł 02 i 09, ale rysunek nadal wiernie przedstawia plan.

## Widok uproszczony

Opcja `--alphabet` rysuje zwarty schemat przepływu, wygodny na slajd albo do szybkiego przeglądu. Rysunek poniżej przedstawia ten sam plan co [pierwszy przykład](README.md#pierwszy-przykład).

<figure><a href="../assets/notacja-alfabet.svg"><img src="../assets/notacja-alfabet.svg" alt="Ten sam plan F = ((B#D)+A)>2 w widoku uproszczonym: bez stempli przy źródłach, bez O i W, bez liter portów, z ujściem skierowanym skosem i podpisanym out"></a><figcaption><p>Plan z pierwszego przykładu narysowany poleceniem <code>rql2svg --alphabet</code></p></figcaption></figure>

Widok uproszczony pomija część informacji pełnego rysunku i łagodzi regułę 07:

* nie ma warstwy stanu, kart, znaków O i W ani liter portów;
* źródła nie mają stempli; stempel stoi tylko tam, gdzie operator wylicza nowy interwał, którego nie pokazuje już inny znak, więc nie ma go np. za różnicą, której plakietka podaje interwał;
* ukośnik stoi przy źródle o wielu polach i tam, gdzie liczba pól się zmienia, ale nie przy przeplocie `#`;
* plakietki są krótsze (`m=2`);
* źródło stoi tuż przed swoim pierwszym odbiorcą, więc źródła nie muszą leżeć w jednej kolumnie;
* ujście stoi zaraz za końcem swojej gałęzi, zwykle skręca pod kątem 45° i ma podpis `out`.

Dokładne interwały, liczby pól oraz wartości O i W odczytuj z pełnego rysunku albo z wydruku `xretractor -c`. Opcji `--alphabet` nie można łączyć z `--cards`.

## Czego notacja nie pokazuje

* **Konstrukcje bez znaku.** Typ przechowywania `MEMORY` i `VOLATILE`, okna rekordowe listy `SELECT` oraz zapytania ad hoc dołączane do działającego planu nie mają jeszcze własnego znaku. Zapytanie z oknem rekordowym wygląda na rysunku jak zwykłe zapytanie bez operatora w `FROM`.
* **Relacje między operatorami.** To, że rozploty `&` i `%` odwracają przeplot `#`, a różnica odwraca sumę, jest własnością algebry, a nie przepływem danych w planie. Te relacje przedstawia osobny schemat w rozdziale [Reprezentacja graficzna](../podstawy-matematyczne/zaleznosci-pomiedzy-operatorami-algebry.md).
* **Wejście spoza planu.** Notacja przewiduje znak strumienia wchodzącego z zewnątrz: czerwoną kropkę z białym środkiem. RQL nie ma jeszcze takiej konstrukcji, więc `rql2svg` tego znaku nie rysuje.
* **Krój pisma w wydruku.** Napisy na rysunku pozostają tekstem i nie są zamieniane na krzywe. Jeśli w systemie nie ma kroju wskazanego w pliku SVG, przeglądarka podstawi inny krój o stałej szerokości znaków.
