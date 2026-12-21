# Stan i reguły

Pierścienie i tory pokazują algebrę strumieni z klauzuli `FROM`. Plan zawiera jednak także drugą domenę, skalarną: wyrażenia pól na liście `SELECT`, stałe `LET`, zmienne `VAR` i reguły `RULE`. Notacja nie dodaje dla nich nowego koloru. Używa czarnych kształtów i cienkiej linii o grubości 3 px, która w domenie skalarnej wiąże element z jego miejscem w planie. Karty pól i reguł rysuje się po podaniu opcji `--cards`.

```rql
{{#include ../regen/notacja-stan.rql}}
```

<figure><a href="../assets/notacja-stan.svg"><img src="../assets/notacja-stan.svg" alt="Plan ze stanem: źródło core0, przesunięcie > z plakietką m = lag, strumień str1 z kartą pól, dwie reguły raise i alarm w rombach na listwie, szyna VAR z komórką lim = 2 i tabliczka LET z wierszami prog i lag"></a><figcaption><p>Plan ze stałymi, zmienną i regułami narysowany poleceniem <code>rql2svg --cards</code></p></figcaption></figure>

## Karta pól

Pod czarnym pierścieniem strumienia nazwanego wisi na cienkiej linii karta pól. Nagłówek zawiera nazwę strumienia i jego interwał, a każdy wiersz jedną pozycję listy `SELECT`, zapisaną tak jak w zapytaniu. Karta pokazuje tekst źródłowy, a nie program stosowy, który kompilator wylicza dla pola i wypisuje w `-c` pod jego nazwą.

Obie domeny pozostają rozdzielone: operator skalarny, np. `+` w `core0[0] + 1`, nigdy nie leży na torze, a operator strumieniowy z błękitnym pierścieniem nigdy nie trafia do karty. Rodzina strumieni `x[N]` ma jedną wspólną kartę z nagłówkiem `x[0..N-1]`. Gdy między kartą a pierścieniem nie ma wolnego miejsca na linię, kartę z pierścieniem wiąże tylko nazwa w nagłówku. Długie pozycje nie są łamane, karta staje się szersza.

## Stałe LET

Stała ma wartość ustaloną podczas kompilacji, dlatego rysuje się ją jako zwykły prostokąt, taki sam jak plakietka parametru. Wszystkie stałe planu wypisuje tabliczka `LET` po prawej stronie rysunku, w kolejności z zapytania i z wartościami w zapisie źródłowym. Na rysunku przykładu są to `prog = 100` i `lag = 2`.

Wartość stałej w wydruku `-c` jest już podstawiona, np. `STREAM_TIMEMOVE(2)`. `rql2svg` odtwarza nazwę z tekstu zapytania, więc plakietka pokazuje `m = lag`, a karta reguły prostokątną plakietkę `?prog`. Jeśli dwie stałe o tej samej wartości występują w tym samym fragmencie zapytania i nie da się ich rozróżnić, plakietka pokazuje liczbę, a narzędzie wypisuje ostrzeżenie. Stała nie ma żadnej linii, bo nic jej nie zmienia.

## Zmienne VAR

Zmienna może zmienić wartość podczas pracy planu, dlatego jej znakiem jest prostokąt ze ściętym rogiem. Definicje zmiennych leżą na szynie stanu, czyli prostokącie z kreskowanym obrysem i nagłówkiem `VAR`. Każda zmienna ma na szynie komórkę z wartością początkową, np. `lim = 2`. Szyna istnieje tylko w planie, który ma zmienne.

Plan czyta zmienną przez nazwę `?NAZWA` tylko na liście `SELECT`, w warunku `WHEN` i po prawej stronie `DO SET`. Dlatego ścięta plakietka `?lim` pojawia się w karcie pól albo w karcie reguły. Od komórki na szynie do plakietki nie prowadzi żadna linia: odczyt wiąże wyłącznie nazwa. [Zmienna nie może być parametrem operatora](../konstrukcja-jezyka-zapytan/polecenie-var.md), bo parametr ustala kształt planu już podczas kompilacji.

## Reguły

Reguła nie tworzy strumienia, więc nie jest pierścieniem i nie ma toru. Jest rombem na cienkiej listwie wychodzącej z pierścienia strumienia podanego w `ON`. Pod rombem stoi nazwa reguły, a w rombie jej numer w kolejności tekstu zapytania. Gdy plan ma tylko jedną regułę, w rombie stoi znak `?`.

Reguła ma dokładnie jedną akcję. Dwie akcje przy tym samym warunku to więc dwie reguły i dwa romby, jak `raise` (1) i `alarm` (2) w przykładzie. Na listwie stoją najpierw reguły z `DO SET`, a potem reguły z akcjami zewnętrznymi. Z opcją `--cards` pod nazwą reguły wisi karta reguły: warunek `WHEN` łamany przed każdym `AND` i `OR` najwyższego poziomu, a w ostatnim wierszu akcja `DO`.

## Akcje

| Akcja | Znak |
| --- | --- |
| `DO SET ?V = ...` | cienka linia z otwartym grotem od rombu do komórki `V` na szynie stanu: zapis do stanu planu |
| `DO DUMP a TO b` | czerwony pełny grot z napisem `DUMP a TO b`: akcja wychodzi poza plan, tak jak ujście |
| `DO SYSTEM '...'` | czerwony pełny grot z napisem `SYSTEM` |

Linia sterowania może biec w lewo, wbrew kierunkowi przepływu, ale nigdy nie przecina toru, bo prowadzi przez szynę stanu. Kiedy kilka reguł zapisuje tę samą zmienną w jednym slocie, wygrywa reguła późniejsza w tekście zapytania. Do jednej komórki dochodzi wtedy kilka grotów, a numery w rombach pokazują, która reguła wygrywa.

## Pętla przez stan

Przykład zamyka pętlę: reguła `raise` zapisuje `lim = 4`, a karta pól `str1` czyta `?lim`. Na torze nie ma linii wstecz, a zależność widać dzięki nazwie: ta sama ścięta plakietka występuje w karcie i na szynie. Zapis jest [widoczny od następnego slotu](../konstrukcja-jezyka-zapytan/polecenie-var.md#zapis-widoczny-od-następnego-slotu), więc rekord `str1` z bieżącego slotu niesie jeszcze poprzednią wartość.

Usunięcie rombu nie zmienia żadnego strumienia, chyba że reguła zapisuje zmienną czytaną w planie. Wtedy linia `DO SET` jest jedynym zapisem tej zależności na rysunku i musi zostać narysowana.

## Plan z kilkoma blokami

Strumienie, które nie łączą się żadnym torem, tworzą osobne bloki planu. Gdy plan ma zmienne, szyna stanu staje się osią rysunku. Bloki leżą na przemian pod nią i nad nią, zaczynając od pierwszego bloku pod szyną. Romby zawsze wiszą po stronie szyny, a karty pól po stronie przeciwnej, dzięki czemu żadna linia sterowania nie przecina toru. Szyna może w ten sposób łączyć strumienie o różnych interwałach bez żadnego operatora strumieniowego.
