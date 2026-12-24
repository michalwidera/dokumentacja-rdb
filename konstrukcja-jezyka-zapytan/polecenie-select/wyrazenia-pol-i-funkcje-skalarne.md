# Wyrażenia pól i funkcje skalarne

Wyrażenie pola oblicza jedną wartość rekordu wynikowego. Występuje na liście `SELECT`, w warunku `RULE` oraz jako argument agregatu okna rekordowego. Nie należy go mylić z wyrażeniem strumieniowym klauzuli `FROM`, które buduje i taktuje cały strumień.

## Budowanie wyrażenia

Operandami są literały liczbowe i tekstowe, symbol `$` wewnątrz generatora, odwołania do pól oraz wyniki funkcji. Pole można wskazać nazwą, kwalifikowaną nazwą strumienia albo płaskim indeksem, na przykład `temperature`, `src.temperature` i `src[0]`. Dla liczbowej deklaracji `a T[N]` goła nazwa `a` oznacza cały wpis tablicowy i nie jest operandem skalarnym; należy podać `a[0]`...`a[N-1]`. `STRING[N]` jest jednym polem tekstowym.

Podstawowe operatory arytmetyczne to `+`, `-`, `*`, `/` i `^`. Nawiasy zmieniają grupowanie. Operatory `*` i `/` wiążą mocniej niż `+` i `-`, a potęgowanie `^` wiąże najmocniej i jest prawostronnie łączne:

| Priorytet operatorów dwuargumentowych (od najwyższego) | Operatory | Łączność |
| --- | --- | --- |
| 1 | `^` | Od prawej: `a^b^c` oznacza `a^(b^c)` |
| 2 | `*`, `/` | Wspólny priorytet, od lewej: `a/b*c` oznacza `(a/b)*c` |
| 3 | `+`, `-` | Wspólny priorytet, od lewej: `a-b+c` oznacza `(a-b)+c` |

```rql
DECLARE v INTEGER, w INTEGER STREAM source, 1 TEXTFILE 'source.txt'
SELECT v-w+1, v/w*2 STREAM precedence FROM source
```

Dla wiersza wejściowego `12 3` wynik to `10, 8`.

**Zgodność wstecz:** w wydaniach przed 0.1.12 `+` wiązał mocniej niż `-`, a `*` mocniej niż `/`: powyższe pola dawały `8, 2`. Jeśli stary plan ma zachować tamto grupowanie, trzeba zapisać je jawnie: `v-(w+1)` i `v/(w*2)`.

Przykłady potęgowania:

```rql
SELECT v*w^2, v^w^2, (v*w)^2 STREAM powers FROM source
```

Powyższe pola znaczą odpowiednio `v*(w^2)`, `v^(w^2)` i `(v*w)^2`. Literał ujemny jest jednym atomem gramatyki: `-2^2` oznacza `(-2)^2`, natomiast `-v^2` oznacza `-(v^2)`.

Dla typów całkowitych i wymiernych nieujemna potęga całkowita ma semantykę powtarzanego mnożenia, łącznie z promocją typu i przepełnieniem. Pozostałe przypadki korzystają z obliczenia zmiennoprzecinkowego; wynik nieskończony albo `NaN` staje się `NULL`. Operandy tekstowe są niedozwolone.

Iloczyn dwóch wartości `BYTE` ma typ `INTEGER`; ta sama promocja obowiązuje przy potęgowaniu, także dla wykładnika zero. Dla pól `b` i `e` typu `BYTE` oraz `e = 0` wyrażenie `b^e` daje całkowite `1`, również przy `b = 0`, a `-(b^e)` daje `-1`. Negacja obejmuje tu wynik typu `INTEGER`, więc jest arytmetyczna. Zachowanie sprawdzają przypadki `exact_power_zero_exponent_is_one_of_the_product_type` i `negated_byte_power_with_zero_exponent_is_minus_one` w `ut_expeval`.

Wartość `NULL` jest propagowana przez zwykłą arytmetykę. Dzielenie przez zero daje `NULL` dla każdego typu liczbowego i nie zatrzymuje dalszego przetwarzania strumienia. Reguły porównań i trójwartościowej logiki warunku `RULE` opisuje rozdział [Warunek logiczny](../polecenie-rule-warunek-logiczny.md).

Dodawanie, odejmowanie i mnożenie pól `UINT` są sprawdzane: suma lub iloczyn poza zakresem 32-bitowej liczby bez znaku oraz ujemna różnica dają `NULL` zamiast zawiniętej wartości. Działanie na parze `INTEGER` i `UINT` jest liczone na wartościach dokładnych, a do `UINT` trafia dopiero wynik: `NULL` pojawia się tylko wtedy, gdy wynik się w nim nie mieści. Dla `u = 10` i `i = -2` wyrażenie `u + i` daje `8`, a `u * i` daje `NULL`; porównanie takiej pary, np. `i < u`, też jest dokładne.

Kontrola zakresu obejmuje również arytmetykę `INTEGER` i `RATIONAL` (`src/retractor/lib/expressionEvaluator.cpp`, `checkedArith.hpp`), a każde działanie sprawdza swój wynik pośredni niezależnie przed wykonaniem kolejnego operatora:

- Dla `INTEGER` operatory `+`, `-`, `*`, potęgowanie `^` o nieujemnym wykładniku całkowitym, dzielenie `INT_MIN / -1` oraz jednoargumentowe `-INT_MIN` i `Abs(INT_MIN)` zwracają `NULL`, gdy wynik nie mieści się w 32-bitowym `int` (od −2 147 483 648 do 2 147 483 647). Ponieważ `^` wiąże mocniej niż `/`, wyrażenie `v^2/1000` oznacza `(v^2)/1000` i późniejsze dzielenie nie chroni potęgowania przed przepełnieniem: dla `v = 46340` daje `2147395` (`46340^2 = 2 147 395 600`), natomiast dla `v = 46341` już samo `v^2` przekracza `INT_MAX` (`2 147 488 281`) i zwraca `NULL`, po czym `NULL / 1000` również daje `NULL` (tak samo dla `-46340` i `-46341`).
- Dla `RATIONAL` (`boost::rational<int>`) operatory `+`, `-`, `*` i `/` wyznaczają wynik pośredni w 64-bitowej arytmetyce całkowitej i skracają ułamek przez `gcd` do dodatniego mianownika, a dopiero potem sprawdzają, czy skrócony licznik i mianownik mieszczą się w 32-bitowym `int`. Wyrażenia, których nieskrócone iloczyny krzyżowe przekraczają `int32`, ale postać skrócona mieści się w zakresie, kończą się poprawnie (np. `(2000000000/3) * (3/2000000000) = 1` oraz `1/65536 + 1/65536 = 1/32768`). Jeżeli natomiast skrócony licznik lub mianownik wykracza poza `int32` (np. `1/65536 + 1/65537`, `(9/1000000000) / 7`, `9 * 1000000000` albo jednoargumentowe `-` i `Abs` dla licznika `INT_MIN`), wynik staje się `NULL` i jest propagowany przez dalsze działania (np. `(9 * 1000000000) / 1000000000` daje `NULL`).

Kontrolę przepełnienia obu typów sprawdzają przypadki `int_overflow_returns_null` oraz `rational_overflow_returns_null` w `ut_expeval`.

> **⚠️ Ostrzeżenie** Po przeplocie `A#B` nie wolno odwoływać się do jego składowych przez `A[0]`, `A.pole`, `A[_]` ani `A.*`. Przeplot ma jeden wspólny schemat; należy użyć nazwy strumienia wynikowego albo odzyskać składową operatorem `&` lub `%`. Szczegóły opisuje rozdział [Aliasowanie](../../kompilacja-zapytan/aliasowanie.md).

## Operatory jednoargumentowe

Operatory `+`, `-` i `~` można stosować do pola, wyniku funkcji albo wyrażenia w nawiasach. Każdy element listy `SELECT` nadal tworzy jedno pole wynikowe, a operand w warunku `RULE` pozostaje częścią tego warunku.

| Operator | Typ operandu | Wynik |
| -------- | ------------ | ----- |
| `+a` | Dowolny typ wartości, także `STRING` | Wartość i typ `a` bez zmiany |
| `-a` | `INTEGER`, `RATIONAL`, `FLOAT`, `DOUBLE` | Negacja arytmetyczna, bez zmiany typu |
| `-a` | `BYTE`, `UINT` | Negacja bitowa, bez zmiany typu; taki sam wynik jak `~a` |
| `~a` | `BYTE`, `UINT` | Odwrócenie wszystkich bitów w szerokości typu operandu |

Dla `BYTE` o wartości 0 zarówno `-a`, jak i `~a` dają 255; dla wartości 1 dają 254, a dla 255 dają 0. Dla `UINT` odpowiednie wyniki dla 0 i 1 to 4294967295 i 4294967294. Nie jest to odejmowanie od zera ani negacja logiczna `NOT`. Jeśli potrzebna jest ujemna wartość arytmetyczna pola bez znaku, należy najpierw jawnie zmienić jego typ, na przykład `-to_double(a)`.

Typ dotyczy obliczonego operandu, a nie samego pola źródłowego. Literał `-1` jest ujemną liczbą typu `INTEGER`; nie korzysta z reguły negacji bitowej dla `BYTE` lub `UINT`. `NULL` przechodzi przez dozwolony operator bez zmiany. Negacja arytmetyczna z przepełnieniem `INTEGER` lub `RATIONAL` daje `NULL`; na przykład dla `INTEGER` o wartości -2147483648 wyrażenie `-a` daje `NULL`.

Operand operatora jednoargumentowego obejmuje potęgowanie, mnożenie i dzielenie, ale zatrzymuje się przed dwuargumentowym `+` lub `-`. Dlatego `-a+1` oznacza `(-a)+1`, a `-(a+1)` neguje całą sumę. `-a*b` oznacza `-(a*b)`; aby zanegować wyłącznie `a`, trzeba napisać `(-a)*b`. Ta różnica może zmienić typ operandu, wynik negacji bitowej lub miejsce przepełnienia. Tak samo `~a*b` oznacza `~(a*b)`. Pozostaje różnica przy potęgowaniu: `-2^2` daje 4, natomiast `-a^2` oznacza `-(a^2)`; kwadrat zanegowanego pola zapisuje się jako `(-a)^2`.

```rql
DECLARE b BYTE, u UINT, i INTEGER STREAM src, 1 TEXTFILE 'source.txt'
SELECT -src[0], ~src[0], -src[1], ~src[1], +src[2], -(src[2]+1), -src[2]+1 STREAM unary FROM src
RULE negative ON unary WHEN -unary[4] < 0 DO DUMP -1 TO 0
```

Dla wejścia `0 1 5` wynik ma siedem pól: `255, 255, 4294967294, 4294967294, 5, -6, -4`. Reguła sprawdza negację piątego pola, czyli `-5 < 0`.

`-a` nad `STRING` oraz `~a` nad `INTEGER`, `RATIONAL`, `FLOAT`, `DOUBLE` lub `STRING` są odrzucane podczas kompilacji, zarówno w `SELECT`, jak i w warunku `RULE`. Komunikaty podają przyczynę: `unary '-' is not defined for STRING` albo `unary '~' is defined only for BYTE and UINT, not for ...`. Przy sprawdzaniu pliku przez `xretractor -c` powód pojawia się w `Check result:`. Odmowa takiego zapytania ad hoc (`xqry -a`) pozostawia działający plan i usługę aktywne.

## Dostępne funkcje skalarne

Jedyną listą nazw i arności wspólną dla kompilatora i ewaluatora jest tabela `rqlFunctions.hpp`. Nazwy są dopasowywane bez względu na wielkość liter, a w planie zapisywana jest postać kanoniczna. Nieznana funkcja albo błędna arność zatrzymuje kompilację; błąd nie jest odkładany do wykonania.

| Grupa | Funkcje |
| ----- | ------- |
| Matematyczne | `Sqrt`, `Ceil`, `Floor`, `Abs`, `round`, `trunc`, `sin`, `cos`, `exp`, `tan`, `log`, `log2` |
| Obsługa wartości | `isnull`, `null2zero`, `IsZero`, `IsNonZero`, `Length` |
| Konwersje | `to_integer`, `to_float`, `to_double`, `to_string`; skróty `int`, `float`, `real`, `str` |

Wszystkie funkcje przyjmują jeden argument wyrażeniowy. Jedynym wyjątkiem jest opcjonalna szerokość pola wynikowego w `to_string(wyrażenie : szerokość)`.

### Wynik, który nie jest skończoną liczbą

Funkcja z grupy *Matematyczne* daje `NULL`, gdy jej wynik jest `NaN` albo nieskończonością, niezależnie od typu argumentu. Dla pola `v` typu `DOUBLE` wyrażenie `Sqrt(v)` daje `NULL` dla -1, a `log(v)` dla 0. Tak samo działają `v^0.5` i `exp(1000)`. Reguła obejmuje też argument, który już jest `NaN` albo nieskończonością, np. odczytany ze źródła `BINFILE`, z jednym wyjątkiem: `exp` z minus nieskończoności daje 0. Agregaty pomijają `NULL`, więc jedna ujemna próbka nie psuje średniej z okna.

Reguła nie obejmuje działań `+`, `-`, `*` i `/` nad `FLOAT` i `DOUBLE`: przepełnienie daje w nich nieskończoność. Dzielenie przez zero daje `NULL`.

W wydaniach do 0.1.16 włącznie `Sqrt`, `log`, `log2`, `tan`, `Floor`, `Ceil`, `round`, `trunc` i `Abs` nad `FLOAT` i `DOUBLE` zwracają w tych przypadkach `NaN` albo nieskończoność, a średnia i suma okna z taką wartością też nie są skończone. Operator `^` nad `FLOAT` daje w nich nieskończoność, gdy wynik przekracza zakres tego typu.

### Predykaty i wartości brakujące

- `isnull(x)` zwraca 1 dla `NULL` i 0 dla wartości obecnej;
- `null2zero(x)` zamienia `NULL` na całkowite zero, ale wartość obecną przepuszcza bez zmiany jej typu;
- `IsZero(x)` i `IsNonZero(x)` zwracają całkowite 1 albo 0 dla argumentu liczbowego.

`null2zero` jest konwersją stratną: po jej wykonaniu nie da się odróżnić pierwotnego braku od rzeczywistego zera. Nie zastępuje bitmapy `NULL` przechowywanej w pliku `.meta`.

### Długość napisu

`Length(x)` działa wyłącznie na napisie. Liczy długość rzeczywistej wartości do pierwszego bajtu zerowego, a nie zadeklarowaną szerokość `STRING[N]`. Dla pola `STRING[8]` zawierającego `alpha` wynikiem jest 5. Argument liczbowy jest błędem wykonania.

### Konwersje

Każda konwersja ma skrót: `int` = `to_integer`, `float` = `to_float`, `real` = `to_double`, `str` = `to_string` (np. `str(a[0]:8)`). Skrót istnieje tylko w parserze - plan i jego zrzuty używają pełnej nazwy. Wielkość liter skrótu, jak nazwy funkcji, nie ma znaczenia, z wyjątkiem zapisów zajętych przez nazwy typów: `INT`, `FLOAT` i `Float` są typami, więc `INT(a[0])` i `Float(a[0])` są błędem składni, a `int(a[0])`, `Int(a[0])` i `float(a[0])` - wywołaniami. Typ `INT` opisuje punkt [Typy pól](../polecenie-declare.md#typy-pól).

`to_integer`, `to_float` i `to_double` konwertują wartość liczbową albo tekstową do wskazanego typu. `NULL` przechodzi bez zmiany. `to_integer` obcina część ułamkową w stronę zera, nie podłoguje: `to_integer(-8/3)` daje `-2`. Wartość zmiennoprzecinkowa, której `INTEGER` nie pomieści - także `NaN` i nieskończoność - daje `NULL`, tak samo jak przepełnienie arytmetyki. Ta sama reguła obejmuje funkcje matematyczne nad polem całkowitym, których wynik wraca do typu argumentu: `Sqrt(-4)` i `log(0)` nad polem `INTEGER` dają `NULL`. Zakres jest sprawdzany po obcięciu części ułamkowej: dla argumentu typu `DOUBLE` wartość `2147483647.5` daje `2147483647`, natomiast `2147483648.0` daje `NULL`. Reguła nie kończy się na typach całkowitych: `NaN` i nieskończoność nie mają przybliżenia wymiernego, więc wartość zmiennoprzecinkowa zapisywana do pola `RATIONAL` daje `NULL` tak samo jak w `INTEGER`, a nie zero.

Konwersja wartości całkowitej lub wymiernej do węższego typu całkowitego także daje `NULL`, jeżeli wynik nie mieści się w typie docelowym: dotyczy to liczby ujemnej kierowanej do `UINT`, `UINT` większego od `INT_MAX` kierowanego do `INTEGER` lub `RATIONAL` oraz wartości poza zakresem 0..255 kierowanej do `BYTE`. Przy konwersji `RATIONAL` do typu całkowitego najpierw obcina się część ułamkową w stronę zera, a potem sprawdza zakres. Niepoprawny tekst liczbowy daje `NULL`. Przybliżanie skończonej liczby zmiennoprzecinkowej do `RATIONAL` zatrzymuje się na ostatnim ułamku, którego licznik i mianownik mieszczą się w `int`. Dla skończonego argumentu typu `FLOAT` lub `DOUBLE` najpierw sprawdzana jest część całkowita wartości bezwzględnej: `2147483647.5` i `-2147483647.5` mogą być przybliżone, a `2147483648.0` i `-2147483648.0` dają `NULL`.

Konwersja napisu do `INTEGER`, `FLOAT` albo `DOUBLE` musi zużyć cały tekst. `to_integer('12')` daje `12`, ale `to_integer('12tail')` i `to_double('1.5tail')` dają `NULL`; poprawny początek liczbowy nie wystarcza. Te konwersje nie usuwają białych znaków otaczających napis, więc także końcowa spacja powoduje `NULL`.

Konwersje napisu do `RATIONAL` w bibliotece C++ akceptują pełne postacie `3/4` oraz `3` (czyli `3/1`), także z białymi znakami wokół licznika, separatora i mianownika. Licznik i mianownik muszą mieścić się w `int`; mianownik nie może być zerem ani `INT_MIN`. Ujemny mianownik jest normalizowany: `3/-4` daje `-3/4`, chyba że licznik równy `INT_MIN` uniemożliwia zmianę znaku. To odrębna ścieżka od odczytu binarnego pola `RATIONAL`, który wymaga dodatniego mianownika. Niepełne `3/`, końcówka `3/4tail`, nieliczbowe `bad` i przepełnienie dają `NULL`. Reguła ta nie wprowadza funkcji RQL `to_rational` ani obsługi `RATIONAL` w źródle `TEXTFILE`. Wspólny kontrakt obu interfejsów konwersji C++ sprawdza `ut_convertTypes`, przypadek `cast_contract.string_prefixes_and_pair_parsing_match_both_interfaces`.

`to_string` tworzy pole tekstowe. Bez drugiego członu jego szerokość wynosi 32 bajty; postać `to_string(x : N)` deklaruje N bajtów. Separatorem jest dwukropek, ponieważ przecinek rozdziela pola listy `SELECT`:

`N` musi należeć do zakresu `1..65536`. `to_string(x : 0)` jest błędem parsera (`to_string width 0 must be greater than zero`), a wynikowa konkatenacja napisów również musi zmieścić się w granicy pola. Zobacz [Granice wymiarów planu](../../kompilacja-zapytan/granice-wymiarow-planu.md).

```rql
SELECT to_string(value : 10), Length(label), null2zero(optional) \
STREAM converted FROM source
```

Szerokość wyniku tekstowego jest ustalana po rozwiązaniu referencji do pól, dlatego czyste przepisanie `STRING[N]` i konkatenacja tekstowa zachowują poprawny deskryptor. Typ całego wyrażenia, także liczbowego, wyznacza `compiler::inferFieldShapes()` po rozwiązaniu odwołań do pól; reguły opisuje rozdział [Równanie typów w górę](../../kompilacja-zapytan/rownanie-typow-w-gore.md).

Zadeklarowana szerokość jest własnością **pola**, a nie skutkiem konkretnego przebiegu kompilacji. Obowiązuje także wtedy, gdy cały argument jest stały: `to_string(42 : 16)` daje `STRING[16]`, a nie `STRING[2]`. Upraszczanie wyrażeń zwija argument pod wywołaniem, ale samego `to_string` nie usuwa - inaczej deklaracja znikałaby razem z programem przy **ponownej** kompilacji planu, czyli po zapytaniu ad hoc (`xqry -a`), które kompiluje żywy plan drugi raz.

### `sin`, `cos` i `exp`

Wszystkie trzy funkcje przyjmują argument liczbowy i zwracają `DOUBLE`, niezależnie od typu argumentu. `sin` i `cos` interpretują kąt w **radianach**. Na przykład dla pola `k` typu `INTEGER` wyrażenia `sin(k)`, `cos(k)` i `exp(k)` dają pola typu `DOUBLE`; wynik nie traci części ułamkowej. `NULL` na wejściu daje `NULL`, a wynik niefinitywny (np. `exp(1000)`) również daje `NULL` bez zatrzymania strumienia.

Wyjątkiem jest argument typu `RATIONAL`: kompilator go **odrzuca** i wymaga jawnego `to_double` - tak samo jak dla `Sqrt`, patrz rozdział niżej.

Zmiana typu `sin` i `cos` względem starszego silnika może zmienić deskryptor `.desc` i układ rekordu: `INTEGER` oraz `FLOAT` zajmują 4 bajty, a `DOUBLE` 8 bajtów. Istniejący artefakt o starym schemacie wymaga ponownego utworzenia albo osobnego strumienia wynikowego.

### Funkcje niewymierne nad wartością RATIONAL

`Sqrt`, `sin`, `cos`, `exp`, `tan`, `log` i `log2` **nie przyjmują** argumentu typu `RATIONAL` \- kompilator odrzuca taki zapis kanałem `Check result:` i podaje obejście. Dotyczy to w praktyce reduktorów strumieniowych nad polami `BYTE`, `INTEGER`, `UINT` i `RATIONAL`, bo ich wynik ma typ `RATIONAL`. Reduktory nad `FLOAT` i `DOUBLE` zachowują typ wejścia:

```rql
SELECT * STREAM m FROM AVG(src)
SELECT Sqrt(m[0]) STREAM o FROM m              // odrzucone przy kompilacji
SELECT Sqrt(to_double(m[0])) STREAM o FROM m   // poprawnie
```

Obowiązuje jedna reguła: **funkcja o niewymiernej przeciwdziedzinie nad wartością wymierną wymaga jawnego `to_double`**. Ta sama reguła obejmuje warunek reguły (`RULE ... WHEN`), który kompilator sprawdza osobnym przebiegiem.

Dla `Sqrt`, `tan`, `log` i `log2` powodem bramki jest powrót z obliczenia przez `double` do `RATIONAL`: wynik zostawał przybliżony ułamkiem o dużym mianowniku (dla argumentu wymiernego `2/1` pierwiastek dawał `19601/13860`, a logarytm `2731/3940`). W starszej wersji dwa kolejne mnożenia takiego przybliżenia mogły przepełnić 32-bitowy licznik lub mianownik bez sygnału; `Sqrt(x)*Sqrt(x)*Sqrt(x)` zwracało `-4,247` zamiast `+2,828`. Obecnie arytmetyka wartości pól typu `INTEGER` i `RATIONAL` wykrywa przepełnienie i zapisuje `NULL`, ale nie znosi to wymogu jawnego `to_double` dla tych funkcji.

Dla `sin`, `cos` i `exp` powód jest inny: te trzy kończą na `DOUBLE` i nigdy nie wracają do `RATIONAL`, więc policzyłyby się poprawnie. Ich odrzucenie jest **decyzją o kontrakcie języka**, podjętą po to, żeby nie trzeba było pamiętać listy wyjątków - jedna reguła zamiast siedmiu osobnych zachowań. Ceną jest `to_double` w każdym zapytaniu liczącym np. RMS nad reduktorem.

Ograniczenie nie obejmuje pozostałych funkcji ani innych typów argumentu. Zaokrąglenia `Floor`, `Ceil`, `round` i `trunc` nad `RATIONAL` są bezpieczne, bo ich wynik jest całkowity, czyli ma mianownik 1, a `Abs` liczy się wprost na wartości i mianownika nie rusza w ogóle.

Bramka dotyczy **wyłącznie** pary z `RATIONAL` i nie zmienia typu wyniku żadnej funkcji. `tan`, `log` i `log2` nad `INTEGER` nadal dają `INTEGER`, czyli obcinają część ułamkową - to strata jawna i zamierzona, nie przepełnienie. Ewentualne doprowadzenie ich do `DOUBLE`, tak jak `sin`, `cos` i `exp`, zmieniłoby typ pola w `.desc`, więc jest osobnym zadaniem.

> **_NOTE:_** Funkcje i propagację typów sprawdzają testy integracyjne `fncall_runtime_case`, `string_field_passthrough`, `issue121_isnull`, `issue128_numeric_to_string` i `issue128_string_to_numeric` oraz testy jednostkowe `ut_compiler`, `ut_expeval` i `ut_facctxtsrc`.
