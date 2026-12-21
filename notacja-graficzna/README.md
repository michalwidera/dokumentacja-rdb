# Notacja graficzna planów zapytań

Plan zapytania można odczytać z wydruku `xretractor -c`, ale już przy kilku strumieniach trudno w nim zobaczyć, co z czym się łączy. Notacja graficzna pokazuje ten sam plan jako rysunek: węzeł jest operatorem algebry regularnych serii czasowych, a linia - strumieniem. Rysunki w tym rozdziale wygenerowało narzędzie [`rql2svg`](../zalaczniki/opcje-wywolania/rql2svg.md). Narzędzie samo wywołuje `xretractor -c`, więc rysuje to, co kompilator naprawdę zbudował, łącznie ze strumieniami pośrednimi. Rozdział wyjaśnia, co znaczą poszczególne znaki i jak od siebie zależą.

## Trzy zasady

* **Kształt oznacza rolę.** Błękitny pierścień to operator strumieniowy. Zielona kropka to źródło danych, czyli efemeryda. Czarny pierścień to strumień nazwany w zapytaniu.
* **Linią jest tylko strumień.** Każda linia, nazywana dalej torem, zaczyna się i kończy w węźle. Dwa strumienie spotykają się wyłącznie w pierścieniu operatora. Liczbowy argument operatorów `&`, `%`, `-`, `>` i `@` nie jest strumieniem, więc nie dochodzi do węzła linią, tylko wisi pod nim w plakietce.
* **Błękit należy do algebry strumieni.** Błękitny jest wyłącznie pierścień operatora strumieniowego. Wyrażenia pól, parametry i stan planu należą do domeny skalarnej i są czarne.

## Pierwszy przykład

Zapytanie poniżej przeplata strumienie `B` i `D`, dokleja do wyniku pola strumienia `A` i przesuwa całość o dwie próbki.

```rql
{{#include ../regen/notacja-plan.rql}}
```

<figure><a href="../assets/notacja-plan.svg"><img src="../assets/notacja-plan.svg" alt="Plan F = ((B#D)+A)>2: źródła B, D i A, przeplot #, suma +, przesunięcie > z plakietką m = 2, strumień F i czerwony grot ujścia"></a><figcaption><p>Plan zapytania <code>F = ((B#D)+A)>2</code> narysowany przez <code>rql2svg</code></p></figcaption></figure>

Rysunek czyta się od lewej do prawej:

1. Trzy zielone kropki w pierwszej kolumnie to źródła `B`, `D` i `A`. Owalny stempel za każdym źródłem podaje interwał, a liczba przy ukośniku - liczbę pól.
2. `B` wchodzi do pierścienia `#` od góry (port `a`), a `D` od dołu (port `b`). Przeplot zmienia interwał, więc za węzłem stoi nowy stempel `Δ = 1/3`.
3. Pasy na torze z napisem `W = 2` oznaczają ogon: kompilator podaje dla tego strumienia `tail=2`.
4. Pierścień `+` dokleja dwa pola strumienia `A`, więc ukośnik za nim pokazuje `3`.
5. Pod pierścieniem `>` wisi plakietka `m = 2`. Za nim kropkowany kontur `O = +2` oznacza początek logiczny (`origin=2`), a etykieta `W = 0` mówi, że strumień wynikowy nie ma ogona.
6. Czarny pierścień to strumień `F` nazwany w zapytaniu. Czerwony grot oznacza ujście, w którym wynik opuszcza plan.

Te same wartości podaje wydruk kompilatora. Strumienie pośrednie `STREAM_HASH_B_D` i `STREAM_ADD_STREAM_HASH_B_D_A` są na rysunku samymi pierścieniami operatorów, bez podpisu, bo zapytanie ich nie nazywa.

```rasm
{{#include ../regen/out/notacja-plan.txt}}
```

Notacja pokazuje strukturę planu, a nie definicje operatorów. Te znajdziesz w rozdziale [Algebra regularnych serii czasowych](../podstawy-matematyczne/algebra-regularnych-serii-czasowych.md). Zależności między operatorami, np. to, że rozploty odwracają przeplot, przedstawia osobny schemat w rozdziale [Reprezentacja graficzna](../podstawy-matematyczne/zaleznosci-pomiedzy-operatorami-algebry.md).

## Zawartość rozdziału

* [Znaki węzłów](znaki-wezlow.md) - operatory, źródła, strumienie nazwane, rozgałęzienia i ujścia.
* [Znaki krawędzi i kolory](znaki-krawedzi-i-kolory.md) - interwał, liczba pól, początek logiczny i ogon, porty oraz znaczenie kolorów.
* [Stan i reguły](stan-i-reguly.md) - karty pól, stałe `LET`, zmienne `VAR`, reguły `RULE` i ich akcje.
* [Reguły poprawnego rysunku](reguly-poprawnosci.md) - sprawdzenia wykonywane przez `rql2svg`, widok uproszczony i znane ograniczenia.
