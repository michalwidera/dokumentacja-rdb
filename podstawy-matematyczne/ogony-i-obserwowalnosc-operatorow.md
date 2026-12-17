# Ogony, początki logiczne i obserwowalność operatorów

W wydruku `xretractor -c` obok nazwy strumienia i interwału mogą pojawić się dwa oznaczenia. `origin` podaje indeks logiczny pierwszego rekordu. `tail` mówi, o ile slotów tego strumienia opóźnia się emisja rekordu względem slotu odpowiadającego jego indeksowi. Kompilator pomija oznaczenia o wartości zero.

## Jak odczytać początek strumienia

Porównajmy dwa strumienie o interwale 1/10 s. Poniżej widać ich nagłówki z wydruku planu.

```text
merged(1/10)    tail=1    origin=2
shifted(1/10)   origin=2
```

Oba strumienie zaczynają się od indeksu 2. Dla `shifted` pierwsze dwa sloty są puste, a pierwszy rekord pojawia się na końcu trzeciego slotu, po 0,3 s czasu logicznego. Dla `merged` trzeba poczekać jeszcze jeden slot, czyli do 0,4 s. W obu przypadkach pierwszy zapisany rekord ma pozycję 0 w buforze.

Liczba początkowych slotów bez emisji to `origin + tail`. Silnik nie wstawia w ich miejsce zer ani rekordów `NULL`. Rekord z wartością `NULL` w danych zajmuje swoją pozycję w strumieniu.

Mapy odczytu przeplotu, rozplotów, różnicy i sumy liczą indeksy bez zaokrągleń zmiennoprzecinkowych, używając pośrednich wartości `__int128`. Indeks źródłowy pozostaje szeroki w warstwie odczytu. Jeżeli sięga poza rekordy dostępne w epoce i historii strumienia, silnik traktuje taki rekord jako niedostępny.

## Ogony operatorów fazowych

Przeplot `#`, rozploty `&` i `%` oraz różnica `-` mogą mieć inne interwały niż ich źródła. Odczytuj `tail` w slotach wyniku. Dla interwału 1/4 s jeden slot oznacza 0,25 s, a dla interwału 1/2 s oznacza 0,5 s. [Implementacja modelu](implementacja-programowa.md) pokazuje na trzech przykładach, kiedy rozplot zwraca pierwszy rekord każdej składowej.

## Okna i historia

[Okno AGSE](../realizacja-zapytan/ruchome-okno-danych-agse/) pojawia się w wyniku dopiero wtedy, gdy jest pełne. Jeśli okno sięga przed początek źródła, pomiń je przy liczeniu rekordów. Pole `origin` pozwala ustalić, od którego indeksu zacząć. Przy porównywaniu dwóch planów zestawiaj rekordy o tym samym indeksie logicznym.

Pojemność historii mówi, ile rekordów producenta trzeba przechować dla konsumentów. Kompilator oblicza ją osobno w przebiegu [`computeRequiredCapacities`](../kompilacja-zapytan/przebiegi-kompilacji.md#computerequiredcapacities).

Odczyt poza dostępną historią zwraca wewnętrznie rekord all-null jako bezpiecznik. Poprawnie skompilowany plan nigdy go nie materializuje: `logicalOrigin` pomija sloty bez definicji, `startupLatency` - sloty jeszcze nieokreślone, a pojemność historii zachowuje każdy wymagany indeks. Test `it_k19_boundaries` rozróżnia ten przypadek od prawdziwego `NULL` znajdującego się wewnątrz pełnego okna. Funkcje `storage::read()` i `storage::revRead()` zgłaszają brak rekordu osobnym statusem i również ustawiają wzorzec all-null, więc reduktor taki rekord pochłania, a nie składa z niego zera (→ [Pliki](../architektura-systemu-przetwarzania-danych/format-zapisu-danych/pliki.md#odczyt-rekordu-którego-nie-ma)).

Test `it_k24_capacity` sprawdza głębokość historii. Test `ut_h10aGate` porównuje początki i ogony pojedynczych operatorów oraz ich złożeń z wynikami modelu odniesienia.
