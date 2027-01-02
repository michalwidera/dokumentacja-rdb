# Przebiegi kompilacji

Kompilacja zapytań w RetractorDB przebiega w wielu etapach. Każdy etap transformuje wewnętrzną reprezentację zapytań - drzewo `qTree` - i przekazuje wynik do następnego. Kolejność jest ściśle ustalona: każdy etap zakłada, że poprzedni zakończył się sukcesem.

`qTree` to `std::vector<query>` - centralna struktura danych kompilatora i executora. Każdy element wektora odpowiada jednemu zapytaniu (`SELECT` lub `DECLARE`) i przechowuje jego schemat pól, sekwencję instrukcji stosu, interwał czasowy, ogon startowy oraz referencje do strumieni źródłowych. Nie każdy etap utrzymuje kolejność wektora: rozwiązanie interwałów sortuje go według `rInterval`. Dlatego kompilacja kończy się bezwarunkowym sortowaniem topologicznym, które gwarantuje, że podczas wykonania producent poprzedza konsumenta.

## Przykład śledzący

Przez cały rozdział śledzimy jedno zapytanie - `query.rql` - przez kolejne etapy:

```rql
DECLARE a BYTE, b INTEGER STREAM core0, 0.1 TEXTFILE 'sensor_a.txt'
DECLARE c INTEGER, d FLOAT STREAM core1, 0.2 TEXTFILE 'sensor_b.txt'
DECLARE e INTEGER STREAM core2, 0.3 TEXTFILE 'sensor_c.txt'

SELECT *                    STREAM merged FROM core0 + core1
SELECT merged[0], merged[2] STREAM result FROM merged
```

Po przejściu przez wszystkie etapy `xretractor -c query.rql` drukuje:

```rasm
{{#include ../regen/out/compile-flow.txt}}
```

Plan jest wydrukowany w końcowym porządku topologicznym: deklaracje `core0` i `core1` poprzedzają swojego konsumenta `merged`, a ten - zapytanie `result`. Nieużywana deklaracja `core2` trafia na koniec. `tail=1` to ogon startowy wyznaczony przez `computeStartupLatency`. Odwołania `PUSH_ID` wskazują pozycje w rekordzie wejściowym zapytania, zapisane pod jego własną nazwą: `result[2]` to trzecie pole rekordu `merged`, czyli `core1.c`.

Lista pól `result` odwołuje się wyłącznie do strumienia z własnej klauzuli `FROM`. Zapis `core1[0]` w tym miejscu kończy się błędem kompilacji `Stream 'result' refers to 'core1', which is not in its FROM clause`: `core1` jest źródłem `merged`, a nie `result` - patrz [Aliasowanie](aliasowanie.md).

Podrozdziały o substratach i symbolu `_` używają rozszerzonych wariantów tego samego zestawu deklaracji. Jak interpretować każdy element tego planu - patrz [Debugowanie kompilacji](debugowanie-kompilacji.md).

## Łańcuch etapów

Kolejność przebiegów i kontroli definiuje funkcja `compiler::compile()`:

<div class="timeline compact">

- `checkFunctionCalls` - nazwy i arność funkcji skalarnych
- `checkStreamReducerFieldRefs` - reduktor strumieniowy poza klauzulą `FROM`
- `expandStreamGenerators` - rozwinięcie rodzin strumieni `nazwa[N]`
- `checkStreamReferences` - istnienie producentów w `FROM` i dodatni krok AGSE
- `snapshotNamedSourceRefs` - migawka odwołań zapisanych przez użytkownika
- `extractIntermediateStreams` - wyrażenia `FROM` dwuargumentowe, substraty
- `validateSubstratNameUniqueness` - pierwsza kontrola nazw przed sortowaniem
- `expandSchemaWildcards` - rozwinięcie `*` oraz `[_]`
- `resolveStreamIntervals` - interwały strumieni, wykrywanie pętli
- `checkFieldNameReferences` - jednoznaczność nazw pól
- `resolveFieldReferences` - odwołania do pól jako indeksy płaskie
- `checkInterleaveReferences` - odwołania do składowych przeplotu
- `factorMatchedHashTimeMoves` - uproszczenie przesunięć w przeplocie
- `deduplicateSubstrats` - eliminacja powtórzonych substratów
- `validateSubstratNameUniqueness` - jednoznaczność nazw substratów
- `resolveWindowAggregates` - grupy agregatów okna rekordowego
- `inferFieldShapes` - typ, długość i krotność każdego pola
- `checkRuleConditionShapes` - obliczalność warunków `RULE`
- `simplifyFieldExpressions` - uproszczenie programów pól i reguł
- `shareEquivalentSelectComputations` - współdzielenie równoważnych `SELECT`
- `localizeFieldOffsets` - przesunięcia pól w buforze wejściowym
- `returnRunningPrograms` - przywrócenie programów działających strumieni (ad hoc)
- `computeLogicalOrigin` - początek logiczny strumienia
- `computeStartupLatency` - ogon startowy
- `computeRequiredCapacities` - wymagana historia buforów
- `validateConstraints` - kontrola semantyczna planu
- `applyCapacitiesToStreams` - zastosowanie pojemności
- `checkHistoryMemory` - budżet historii w RAM
- `applyDiskRetention` - domyślna retencja plikowa i dostępność historii
- `topologicalSort` - końcowy porządek producent–konsument

</div>

Etapy `factorMatchedHashTimeMoves`, `deduplicateSubstrats`, `simplifyFieldExpressions` i `shareEquivalentSelectComputations` są optymalizacjami, które przełączniki `RDB_OPT_*` mogą wyłączyć. Wyłączenie nie zmienia wartości wyniku. Przy porównywaniu planów zestawiaj rekordy o tym samym indeksie logicznym. Pozostałe etapy wykonują się zawsze.

#### checkFunctionCalls

Sprawdza nazwy i arność funkcji skalarnych względem jednej tabeli `rqlFunctions.hpp`. Dopasowanie ignoruje wielkość liter, a do tokena trafia postać kanoniczna nazwy. Nieznana funkcja lub niedozwolona szerokość kończy kompilację komunikatem `Check result:` jeszcze przed rozwinięciem generatorów, więc jeden błąd szablonu nie jest powielany N razy.

#### checkStreamReducerFieldRefs

Odrzuca reduktor strumieniowy (`MIN`, `MAX`, `AVG`, `SUMC` bez szerokości okna) użyty w programie pola `SELECT` albo w warunku `RULE`. Gramatyka dopuszcza go w wyrażeniu skalarnym, ale tam żaden mechanizm wykonawczy go nie obliczy: zapytanie `SELECT avg STREAM o FROM AVG(src)` przechodziło kompilację i nie emitowało potem ani jednego rekordu. Miejscem reduktora strumieniowego jest klauzula `FROM`; działające `SELECT * FROM AVG(src)` tej kontroli nie podlega. Etap stoi obok `checkFunctionCalls` z tego samego powodu - przed rozwinięciem generatorów.

#### expandStreamGenerators

Rozwija każdy szablon `SELECT ... STREAM nazwa[N] ...` na `N` zwykłych zapytań o nazwach `nazwa$0`...`nazwa$(N-1)` i podstawia numer instancji pod `$` w polach, wartościach oraz odwołaniach klauzuli `FROM`. Jest pierwszym przebiegiem przepisującym plan (poprzedzają go tylko kontrole `checkFunctionCalls` i `checkStreamReducerFieldRefs`): po nim pozostała część kompilatora otrzymuje plan nieodróżnialny od ręcznie rozpisanych zapytań. Składnię i ograniczenia opisuje [Polecenie SELECT](../konstrukcja-jezyka-zapytan/polecenie-select/#generatory-strumieni).

Przed kopiowaniem szablonu sprawdza też liczbę strumieni po rozwinięciu: najwyżej 148. Pozostałe granice opisuje [Granice wymiarów planu](granice-wymiarow-planu.md).

#### snapshotNamedSourceRefs

Zapamiętuje referencje źródłowe zapisane przez użytkownika przed tworzeniem substratów. Późniejsza lokalizacja pól używa tej migawki, aby odróżnić legalne tokeny syntetyczne od odwołań do składowej przeplotu `#`, której tożsamości wynik już nie zachowuje.

#### extractIntermediateStreams

Sprowadza każde wyrażenie FROM do postaci co najwyżej dwuargumentowej. Złożone wyrażenia jak `(core0#core1)+core2` oraz zapisy łańcuchowe bez nawiasów (`core0+core1+core2`, `core0#core1#core2`) wymagają pośrednich strumieni. Każde zapytanie jest redukowane do punktu stałego, więc etap obsługuje również sąsiadujące podwyrażenia jednoargumentowe, np. `(core0>2)#(core1>1)`. Etap tworzy automatycznie substraty - patrz [Substraty](substraty.md).

#### expandSchemaWildcards

Rozwija symbol `*` w klauzuli SELECT oraz indeks `[_]`. Gwiazdkę zastępuje listą pól wynikających ze schematu strumienia źródłowego. Zapis `X.*` daje tylko pola, które `X` wnosi do rekordu klauzuli `FROM`. Formułę z `x[_]` powiela zgodnie z liczbą slotów, które `x` wnosi do rekordu całej klauzuli `FROM`, a nie według własnej szerokości strumienia `x`. Dzięki temu jednopolowy `x` pod oknem `x@(1,5)` daje pięć elementów. Jeżeli wkład wskazanej nazwy nie tworzy w `FROM` spójnego bloku pól, kompilacja kończy się błędem zamiast przyjąć przypadkową szerokość. Tu zapada też odmowa przeplotu składowych o różnej liczbie pól, niezależnie od postaci listy `SELECT`.

Na tym etapie schematy pochodne rozwijają liczbowy wpis `T[N]` do N pól skalarnych. Deskryptor deklaracji nadal zachowuje jeden wpis tablicowy, a układ bajtów i kolejność płaskich slotów nie zmieniają się. `STRING[N]` pozostaje jednym polem tekstowym. Dzięki temu operatory pochodne, reduktory, AGSE i payload używają tej samej jednostki indeksowania. Patrz [Rozwijanie symbolu \*](rozwijanie-symbolu.md) i [Przetwarzanie symbolu \_](przetwarzanie-symbolu-_.md).

#### resolveStreamIntervals (← tu wykrywane są pętle)

Wyznacza interwał czasowy (delta) każdego strumienia na podstawie operatorów algebraicznych i interwałów strumieni wejściowych. Algorytm iteracyjny - w każdej rundzie rozwiązuje tyle strumieni, ile jest możliwe. Agregat okna rekordowego w liście `SELECT` nie zmienia interwału i wymaga pojedynczego odwołania do strumienia w `FROM`; złożona klauzula jest tutaj odrzucana. Etap wykrywa cykliczne zależności zatrzymując się, gdy liczba nierozwiązanych strumieni przestaje maleć - patrz [Rozwiązywanie interwałów](rozwiazywanie-interwalow.md) i [Wykrywanie pętli](wykrywanie-petli.md).

#### checkFieldNameReferences

Sprawdza odwołania przez nazwę pola na liście `SELECT` i w regułach. Nazwa użyta bez strumienia i obecna w obu źródłach sumy kończy kompilację, a komunikat podaje jednoznaczne zapisy przez indeks. Tu powstaje też ostrzeżenie o nazwach, które w wydaniu 0.1.18 wskazywały inne pole. Zobacz [Rozwijanie symbolu \*](rozwijanie-symbolu.md#nazwy-pól-przy-pojedynczym-źródle).

#### resolveFieldReferences

Przekształca odwołania do pól ze schematów źródłowych na indeksy płaskie w schemacie wynikowym. Obsługuje aliasowanie po sumie - `core0[0]` zamienia na `str1[0]` itp. - oraz zapamiętuje, do którego źródła została rozwiązana goła nazwa pola. Nazwane odwołania zapisane przez użytkownika są śledzone osobno, aby późniejszy przebieg nie pomylił ich z tokenami syntetyzowanymi przez kompilator. Goła nazwa liczbowej tablicy jest odrzucana: `a` nie znaczy `a[0]`; trzeba podać element. Patrz [Aliasowanie](aliasowanie.md).

#### checkInterleaveReferences

Odrzuca napisane przez użytkownika `A[0]`, `A.pole`, `A[_]`, `A.*` i gołe nazwy pól, jeżeli wskazują składową osiąganą przez `#`. Kontrola stoi przed optymalizacjami, więc jej wynik nie zależy od przełączników `RDB_OPT_*` ani od reszty planu. Na przykład `SELECT v STREAM y FROM (src>1)#(src2>1)` jest zawsze odrzucane, a `SELECT *` i `y[0]` nad tym samym `FROM` są zawsze przyjmowane.

Kontrola obejmuje także źródła ukryte w automatycznych substratach. Takie odwołanie w warunku `RULE` odrzuca już `resolveFieldReferences`, bo reguła czyta tylko rekord swojego strumienia. Legalne pozostają odwołania przez nazwę strumienia wynikowego, niekwalifikowane `*` oraz jawne odzyskanie składowej przez `&` lub `%`.

Wydania do 0.1.18 włącznie mogą przyjąć `SELECT v` nad `(src>1)#(src2>1)`. Wynik zawiera wtedy na przemian wartości obu źródeł.

#### factorMatchedHashTimeMoves

Upraszcza przesunięcia w wyrażeniach z przeplotem. Wpływ tego przebiegu na wydruk planu opisuje rozdział [Substraty](substraty.md).

Kompilator pomija ten przebieg w całym planie, jeśli zadeklarowano choć jedną zmienną `VAR`. Uproszczenie może zmienić slot, w którym strumień emituje rekord, a wtedy wyrażenie `?VAR` może odczytać inną wartość zatwierdzoną na końcu poprzedniego slotu. Zmienić może się też slot wykonania `DO SET`. Strażnik działa nawet bez `DO SET` w pliku planu, ponieważ taką regułę można dołączyć ad hoc. Przypadki z `VAR` i bez niej obejmuje `it_issue626_r1_var_guard`.

#### deduplicateSubstrats

Optymalizacja: jeśli dwa zapytania korzystają z tej samej operacji pośredniej (np. `core0#core1`), etap wskazuje drugie zapytanie na substrat utworzony przez pierwsze. Unika powielania obliczeń - patrz przykład w [Substraty](substraty.md).

#### validateSubstratNameUniqueness

Sprawdza, czy dwa substraty o tej samej nazwie opisują ten sam program. Kontrola działa po `extractIntermediateStreams`, przed pierwszym sortowaniem topologicznym w `expandSchemaWildcards`, i ponownie po deduplikacji. Podkreślenia w zwykłych nazwach również mogą powodować kolizję: `A_B + C` i `A + B_C` tworzą nazwę `STREAM_ADD_A_B_C`. Nazwy dłuższe niż 200 bajtów są stabilnie skracane przez `composeStreamName()`, a ten sam warunek chroni także przed kolizją skrótu. Różne programy dają odmowę kompilacji z komunikatem `Substrate name '...' denotes two different programs`; identyczne duplikaty substratów są dozwolone, także przy wyłączonej deduplikacji. Kontrola nie zależy od przełączników optymalizatora. W ad hoc i resecie odmowa wraca do klienta, a serwer nadal działa. Zachowanie sprawdzają `ut_compiler` i `it_plan_error_e4-run`.

Ten sam etap odrzuca strumień użytkownika nazwany tak jak strumień pośredni tego planu: `Stream name 'STREAM_TIMEMOVE_1_src' is also the name of an intermediate stream of this plan; rename the stream`. Dotyczy to także strumienia, który jest kopią tego samego podwyrażenia. Odrzuca też plan, w którym dwa polecenia definiują jedną nazwę: `Stream 'out' is defined more than once in this plan; rename one of the definitions`.

#### resolveWindowAggregates

Wyodrębnia program argumentu każdego agregatu okna - `MIN`, `MAX`, `AVG` albo `SUMC(wyrażenie : W)` - z listy `SELECT` do tabeli `query::windowGroups`. Sprawdza dodatnią szerokość, typ liczbowy, jedno źródło historii, obecność odwołania do pola oraz zakazy zagnieżdżania i użycia w `RULE`. Identyczne trójki źródło–wyrażenie–szerokość współdzielą grupę i jedno przejście po historii. Token agregatu staje się bezargumentowym operandem wskazującym obliczony wynik grupy.

#### inferFieldShapes

Jedyny etap ustalający publiczny kształt pola `SELECT`: typ, długość i krotność. Kształt wynika z całego programu pola - przebieg odtwarza arytmetykę wykonawczą na stosie typów, łącznie z promocją `BYTE`, jawnymi konwersjami w środku wyrażenia, wynikiem agregatu okna oraz szerokością `STRING`. Szczegóły przedstawia [Równanie typów w górę](rownanie-typow-w-gore.md).

Przebieg działa do punktu stałego, bo drzewo jest jeszcze posortowane według interwału i konsument może stać przed producentem. Obejmuje wyłącznie węzły kopiujące schemat operandu; reduktory i okno `@` zachowują schemat zbudowany przez swój operator, a deklaracje `DECLARE` pozostają nietknięte. Etap poprzedza upraszczanie wyrażeń: po zwinięciu stałych szerokość pola zależałaby od przełącznika optymalizacji.

#### checkRuleConditionShapes

Stosuje do warunków `RULE` tę samą kontrolę obliczalności, którą `inferFieldShapes` stosuje do pól. Warunek reguły wykonuje ten sam ewaluator wyrażeń, więc bez tego etapu niepoprawny warunek omijałby kontrolę i dawał po cichu złą wartość. Przebieg niczego nie zapisuje w planie - jedynie odrzuca warunki, których nie da się obliczyć.

#### simplifyFieldExpressions

Upraszcza programy pól `SELECT`, argumenty agregatów okna rekordowego oraz warunki `RULE` po rozwiązaniu referencji, ale przed współdzieleniem równoważnych obliczeń. Przebieg zwija wyrażenia stałe, łączy bezpieczne ogony stałych w arytmetyce całkowitej oraz w konkatenacji STRING oraz usuwa zgodne typowo elementy neutralne (`E+0`, `E-0`, `E*1`, `E/1`). Przy osobnym przełączniku `aggressive_expr_optimization=ON` zapisuje powtórzone dokładne czynniki jako potęgę, np. `E*E*E` jako `E^3`; domyślnie ta reguła jest wyłączona.

Przebieg zachowuje semantykę wartości `NULL` i promocję typów. Dlatego nie upraszcza `E*0`, nie reasocjuje `FLOAT` ani `DOUBLE` i pozostawia bez zmian programy, których typu lub działania nie potrafi bezpiecznie ustalić. Redukcja powtórzonego czynnika dotyczy tylko typów o dokładnym mnożeniu (`BYTE`, `INTEGER`, `UINT`, `RATIONAL`); dla `FLOAT` i `DOUBLE` pojedyncze mnożenie nie jest zastępowane wywołaniem `pow`.

Reasocjacja ogona (reguła B) wymaga ścisłej równości wartości, włącznie z `NULL`, przy włączonej i wyłączonej optymalizacji. Dla bazy `INTEGER`, `UINT` lub `BYTE` i stałych `INTEGER` strażnik wyznacza przedziały wartości bazy, dla których wynik pośredni i wynik po przepisaniu mieszczą się w reprezentacji. Przepisanie jest dozwolone tylko wtedy, gdy dziedzina określoności wyniku po przepisaniu zawiera się w dziedzinie wyniku pośredniego. Dla `BYTE` strażnik przyjmuje cały zakres `INTEGER`, ponieważ złożona baza, np. `b+b`, już daje `INTEGER`. Pozostawia więc m.in. `(i+1)-1` przy `INT_MAX`, `i*-1*-1` przy `INT_MIN` oraz `u*-2*-3` i `u+5-3` nad `UINT` w formie krokowej, zachowując przepełnienie pośrednie jako `NULL`.

Dla `RATIONAL` oraz pozostałych nieudowodnionych promocji reguła B odmawia reasocjacji; nie ogranicza to zwijania wyrażeń stałych ani usuwania zgodnych typowo elementów neutralnych. Konkatenacja `STRING` pozostaje dozwolona. Regresja `it_expr_corpus-value` obejmuje granice `INTEGER`/`UINT`, promocję `BYTE`, przepełnienie `RATIONAL` i kontrolę `u+3-5`; sprawdza wartości i deskryptory także przy all-off.

#### shareEquivalentSelectComputations

Wydziela wspólne obliczenia zapytań `SELECT` do substratu `STREAM_SELECT_*`. Nazwane strumienie odczytują jego pola i zachowują własne deskryptory. Zobacz [Substraty](substraty.md).

#### localizeFieldOffsets

Przelicza odwołania do pól (`b[x]`, `c[y]`) na pozycje w spłaszczonym rekordzie wejściowym zapytania, zapisywane pod jego własną nazwą (`result[z]`). Dla sumy `+` offset wynika z liczby pól wcześniejszych składowych. Dla przeplotu `#` oba argumenty dzielą te same pozycje wspólnego schematu; tożsamość składowej nie jest już dostępna przez jej nazwę.

Pozycję da się wyznaczyć tylko dla strumieni z klauzuli `FROM` i dla źródeł osiąganych przez substraty wygenerowane przez kompilator. Odwołanie do źródła strumienia pośredniego, który jest zapytaniem użytkownika - np. `core1[0]` przy `FROM merged` - kończy kompilację błędem `Stream '…' refers to '…', which is not in its FROM clause`. Taki strumień ma własny interwał i bufor, więc pozycji jego źródeł w rekordzie wejściowym konsumenta nie ma czym wyznaczyć. Takie odwołanie odrzuca już `resolveFieldReferences`, przed optymalizacjami, więc wynik nie zależy od przełączników `RDB_OPT_*` ani od innych zapytań planu.

W wydaniach do 0.1.18 włącznie dwa zapytania z tą samą sumą w `FROM` i tym samym odwołaniem do strumienia spoza niej kończą kompilację komunikatem o wewnętrznym błędzie kompilatora zamiast wskazaniem strumienia.

#### returnRunningPrograms

Działa tylko przy zapytaniu ad hoc, które powtarza podwyrażenie działającego zapytania. Na czas rozwiązywania nazw kompilator odtwarza działającemu substratowi program zapisany w `FROM`. Ten etap przywraca program, który substrat naprawdę wykonuje, zanim powstaną początek logiczny, ogon i pojemność historii. Dzięki temu dołączenie zapytania nie zmienia działających strumieni.

#### computeLogicalOrigin

Ustala `query::logicalOrigin`, czyli indeks logiczny pierwszego rekordu wyniku. Na przykład okno wymagające wcześniejszych próbek może pominąć początkowe indeksy. Wydruk planu oznacza dodatnią wartość jako `origin=`.

Dla AGSE, przesunięcia i okna rekordowego kompilator odrzuca wynik powyżej `INT_MAX`. Komunikat podaje nazwę strumienia, początek w slotach i limit.

#### computeStartupLatency

Wyznacza `query::startupLatency`, czyli opóźnienie emisji w slotach strumienia. Wydruk planu oznacza dodatnią wartość jako `tail=`. Przykład odczytu obu oznaczeń zawiera rozdział [Ogony, początki logiczne i obserwowalność operatorów](../podstawy-matematyczne/ogony-i-obserwowalnosc-operatorow.md).

Jeżeli ogon przekracza `INT_MAX`, kompilator odrzuca plan przed zapisaniem wartości w `query::startupLatency`. Komunikat wskazuje strumień, obliczony ogon i limit.

#### computeRequiredCapacities

Oblicza wymagane pojemności buforów dla każdego strumienia na podstawie odległości między czołem producenta a indeksem czytanym przez konsumenta. Dla przesunięcia `>N` uwzględnia przy tym `N` oraz ogony obu strumieni. Jeśli źródłem jest deklaracja, dochodzą dwa rekordy wyprzedzenia: rekord uzbrojony przy otwarciu storage i zerowy prefetch. Wynik jest ograniczany od dołu do jednego rekordu. Pojemność historii jest wymaganiem wykonawczym, a nie prefiksem wyniku.

Zmiana interwału `-` też czyta historię źródła, także gdy źródłem jest wynik innego zapytania. Na przykład `m-1/2` nad strumieniem `m` o interwale 1/20 s potrzebuje 10 rekordów `m`. W pamięci kompilator powiększa pierścień sam, a za krótką retencję na dysku odrzuca: `Stream 'm' keeps only 3 record(s) on disk under RETENTION 2 2, but the plan reads 10 record(s) back from it`.

W wydaniach do 0.1.18 włącznie `-` nad wynikiem zapytania trzymanym w pamięci albo z krótką retencją na dysku może dostać za małą historię, a silnik kończy się wtedy w trakcie pracy kodem 5. Pomaga podanie historii wprost, np. `SELECT * STREAM m FROM src RETENTION 10 STORAGE MEMORY`.

Agregat okna rekordowego wymaga zachowania co najmniej W kolejnych rekordów wskazanego źródła. Pojemność uwzględnia także jego początek logiczny, ogon i różnicę interwałów tak samo jak pozostałe odczyty historii; nie jest dobierana wyłącznie jako lokalne `W`.

Przeliczenia interwałów dla `#`, `&`, `%`, `+` i `-` używają dokładnej arytmetyki całkowitej z zaokrągleniem w dół lub w górę zależnie od wzoru. Pojemność powyżej `INT_MAX` powoduje odmowę. Komunikat wskazuje źródło, konsumenta i potrzebną liczbę rekordów, zanim kompilator sprawdzi budżet pamięci.

#### validateConstraints

Weryfikuje poprawność semantyczną skompilowanego planu: zgodność typów i płaskich szerokości, rozmiary okien, dostępność źródeł danych oraz ograniczenia operatorów. Przeplot `#` wymaga równych płaskich schematów, niezależnie od tego, czy wejście zapisano jako `T[N]`, czy jako N pól skalarnych.

#### applyCapacitiesToStreams

Aplikuje obliczone pojemności do obiektów strumieni. Magazyn `MEMORY` zachowuje większą z wartości `RETENTION n` i potrzeby planu; dla źródeł zadeklarowanych pojemność wynika z potrzeb konsumentów.

#### checkHistoryMemory

Sumuje koszt historii źródeł `DECLARE` i pierścieni `MEMORY`, po ustaleniu ich pojemności. Jeśli przekracza `[limits] history_memory_mib`, zwraca błąd z liczbą bajtów i strumieniem o największym udziale. Magazyny plikowe nie wchodzą do tej sumy.

#### applyDiskRetention

Stosuje `[storage] default_retention` do strumieni `DEFAULT` i `DIRECT` bez jawnej retencji, także substratów. Dla ograniczonej liczby segmentów sprawdza, czy historia potrzebna planowi mieści się w najkrótszym stanie po rotacji: `(segmenty - 1) * pojemność + 1` rekordów. Jeśli nie, odmawia kompilacji ze wskazaniem strumienia, retencji i potrzebnej głębokości. `segmenty = 0` oznacza historię bez ograniczenia i nie podlega tej kontroli.

#### topologicalSort

Bezwarunkowo przywraca końcowy porządek producent–konsument. Jest to część poprawności wykonania, nie kosmetyka prezentacji planu: interwał wyniku `#` jest mniejszy od interwałów wejść, więc wcześniejsze sortowanie po interwale może przesunąć konsumenta przed producentów.

Kolejność węzłów niezależnych od siebie wynika z wcześniejszego sortowania według interwału i nazwy. Ten sam plan ma więc na każdej platformie ten sam wydruk `xretractor -c` i tę samą kolejność przetwarzania w slocie, a przestawienie zapytań w pliku ich nie zmienia. W wydaniach do 0.1.17 włącznie kolejność węzłów o równym interwale mogła zależeć od kolejności zapytań w pliku, a w większych planach także od biblioteki standardowej, z którą zbudowano silnik.

Przebiegi przepisujące plan są dodatkowo otoczone kontrolą `verifyUserFieldNamesPreserved()`. Optymalizacja może zmieniać i usuwać substraty wewnętrzne, ale nie może zmienić nazw pól żadnego publicznego strumienia, ponieważ trafiają one do obserwowalnego deskryptora `.desc`.


Etapy kontrolne i przepisujące zwracają `"OK"` lub komunikat błędu - wówczas kompilacja się zatrzymuje. Wyniku tego rodzaju nie zwracają `snapshotNamedSourceRefs`, `returnRunningPrograms`, `computeRequiredCapacities` (zwraca mapę pojemności) ani `topologicalSort`. Odwołanie do nieistniejącego strumienia wykrywa `checkStreamReferences` przed przepisywaniem planu; przyczyna wraca jako status kompilacji. `xretractor -c` wypisuje ją w `Check result:` i kończy się kodem 71 na Linuksie. Błędy wewnętrzne kompilatora są oznaczane osobnym prefiksem i nie są przedstawiane jako odmowa planu użytkownika.
