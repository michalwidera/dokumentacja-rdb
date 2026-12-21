# Znaki węzłów

Każdy operator klauzuli `FROM` jest na rysunku błękitnym pierścieniem z symbolem w środku. Operatory różnią się symbolem, liczbą wejść i tym, co wisi pod pierścieniem. Rysunek poniżej zawiera wszystkie operatory oprócz przesunięcia `>`, które pokazuje [pierwszy przykład](README.md#pierwszy-przykład).

```rql
{{#include ../regen/notacja-operatory.rql}}
```

<figure><a href="../assets/notacja-operatory.svg"><img src="../assets/notacja-operatory.svg" alt="Plan z operatorami +, -, @, min, Σ, # oraz rozplotami & i %: plakietki parametrów pod pierścieniami, stemple interwałów i ukośniki z liczbą pól na torach"></a><figcaption><p>Operatory algebry w planie narysowanym przez <code>rql2svg</code></p></figcaption></figure>

## Operatory

| Znak | Operator | Wejścia | Pod pierścieniem | Interwał wyniku | Liczba pól wyniku | Instrukcja w `-c` |
| --- | --- | --- | --- | --- | --- | --- |
| `#` | przeplot `A # B` | dwa: `a` od góry, `b` od dołu | - | nowy stempel, Δa·Δb/(Δa+Δb) | taka jak na każdym wejściu | `STREAM_HASH` |
| `+` | suma `A + B` | dwa: `a` od góry, `b` od dołu | - | nowy stempel, min(Δa, Δb) | suma pól obu wejść | `STREAM_ADD` |
| `&` | rozplot lewy `C & r` | jedno | plakietka `Δb = r` | nowy stempel, interwał składowej A | bez zmian | `STREAM_DEHASH_DIV` |
| `%` | rozplot prawy `C % r` | jedno | plakietka `Δa = r` | nowy stempel, interwał składowej B | bez zmian | `STREAM_DEHASH_MOD` |
| `−` | różnica (zmiana interwału) `A - r` | jedno | plakietka `Δ = r` | nowy stempel równy `r` | bez zmian, więc bez ukośnika | `STREAM_SUBTRACT(r)` |
| `>` | przesunięcie `A > m` | jedno | plakietka `m = 2` | bez zmian, więc bez stempla | bez zmian | `STREAM_TIMEMOVE(m)` |
| `@` | okno AGSE `A @ (k, w)` | jedno | plakietka `k = 1, L = 4` | nowy stempel | `\|w\|` | `STREAM_AGSE(k,w)` |
| `min`, `max`, `Σ`, `avg` | redukcje `MIN(A)`, `MAX(A)`, `SUMC(A)`, `AVG(A)` | jedno | - | bez zmian, więc bez stempla | 1 | `STREAM_MIN`, `STREAM_MAX`, `STREAM_SUM`, `STREAM_AVG` |

Kilka znaków wymaga dodatkowego komentarza:

* Przy `#` i `+` kolejność argumentów ma znaczenie, dlatego lewy argument wchodzi zawsze górnym portem `a`, a prawy dolnym portem `b`. Wlot poziomy w te węzły byłby błędem rysunku.
* Rozplot `&` odtwarza lewą składową przeplotu, a `%` prawą. Plakietka podaje interwał drugiej składowej, tak jak argument w zapytaniu. Wzory i warunki znajdziesz w [definicjach operatorów](../podstawy-matematyczne/algebra-regularnych-serii-czasowych.md).
* Różnica nie zmienia schematu, tylko interwał. Za jej pierścieniem nie ma ukośnika, a stempel powtarza wartość z plakietki.
* Przesunięcie nie zmienia interwału ani liczby pól. Zmienia początek logiczny strumienia, który rysunek pokazuje odcinkiem `O = +m` (zobacz [Znaki krawędzi i kolory](znaki-krawedzi-i-kolory.md#początek-logiczny-o-i-ogon-w)).
* Plakietka okna AGSE nazywa rozmiar okna literą `L`. Odpowiada on parametrowi `w` z rozdziału [Ruchome okno danych AGSE](../realizacja-zapytan/ruchome-okno-danych-agse/README.md). Ujemny rozmiar plakietka pokazuje ze znakiem minus.
* Redukcja zwija wszystkie pola rekordu do jednej wartości. Symbol w pierścieniu odpowiada słowu kluczowemu, przy czym `SUMC` ma symbol `Σ`. Trzyliterowe symbole są pisane mniejszą czcionką, żeby zmieściły się w pierścieniu.
* Gdy parametr jest stałą `LET`, plakietka pokazuje jej nazwę, np. `m = lag` (zobacz [Stan i reguły](stan-i-reguly.md)). Zmienna `VAR` nie może być parametrem operatora, bo parametr ustala kształt planu już podczas kompilacji.

Na rysunku węzeł pośredni utworzony przez kompilator, np. `STREAM_HASH_B_D`, jest samym pierścieniem operatora. Dopiero strumień nazwany w zapytaniu dostaje za pierścieniem operatora czarny pierścień z podpisem.

## Zaczepy toru

Cztery znaki nie są operatorami. Oznaczają miejsce, w którym tor się zaczyna, rozgałęzia, przechodzi przez nazwę albo kończy.

| Znak | Znaczenie | Konstrukcja RQL |
| --- | --- | --- |
| zielona kropka w czarnej obwódce na początku toru | źródło danych (efemeryda) zawsze w pierwszej kolumnie | `DECLARE ... STREAM x, Δ ...` |
| ta sama kropka w środku toru | rozgałęzienie: strumień ma kilku odbiorców (w `-c` kilka instrukcji `PUSH_STREAM(x)`); tor może się rozdzielić tylko na kropce | odwołanie do tego samego strumienia w kilku zapytaniach |
| czarny pierścień bez symbolu, z podpisem | strumień nazwany w zapytaniu; zapytanie bez operatora w `FROM` (np. `SELECT a*2 STREAM x FROM y`) to sam czarny pierścień | `SELECT ... STREAM x` |
| czerwony grot | ujście: strumienia nie czyta żaden inny strumień planu, więc wynik opuszcza plan; wszystkie ujścia stoją w ostatniej kolumnie | strumień bez odbiorców w planie |

Rodzina strumieni `SELECT ... STREAM x[N]` daje N osobnych torów z czarnymi pierścieniami `x[0]`, `x[1]` itd. Tor `x[0]` leży najwyżej. Kompilator zapisuje członków rodziny jako `x$0`, `x$1` itd.
