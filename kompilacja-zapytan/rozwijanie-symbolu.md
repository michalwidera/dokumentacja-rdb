# Rozwijanie symbolu \*

W SQL zapis `SELECT *` rozwija listę pól na podstawie schematu wyniku. Podobnie działa `*` w RQL. Pokażę to na przykładzie sumy dwóch strumieni.

Zapiszmy w `query.rql` przykład z deklaracjami używanymi w całym rozdziale.

```rql
DECLARE a BYTE, b INTEGER STREAM core0, 0.1 TEXTFILE 'sensor_a.txt'
DECLARE c INTEGER, d FLOAT STREAM core1, 0.2 TEXTFILE 'sensor_b.txt'

SELECT *         STREAM merged FROM core0 + core1
SELECT merged[2] STREAM result FROM merged
```

Skompilujmy zapytanie i porównajmy schematy wejść ze schematem wyniku.

```bash
$ xretractor -c query.rql
```

```rasm
{{#include ../regen/out/wildcard.txt}}
```

Dla `core0 + core1` kompilator rozwija `*` do czterech pól w kolejności argumentów sumy. Najpierw kopiuje pola `core0` (`BYTE` i `INTEGER`), potem pola `core1` (`INTEGER` i `FLOAT`). Nazwa łączy nazwę źródła z pozycją w schemacie wynikowym, liczoną od zera. Powstają więc `core0_0`, `core0_1`, `core1_2` i `core1_3`. Zapytanie `result` odczytuje przez `merged[2]` pierwsze pole `core1` typu `INTEGER`.

Zmieńmy wyłącznie kolejność argumentów na `core1 + core0`. Teraz `merged[2]` odczytuje pierwsze pole `core0` typu `BYTE`. Typ pola wynika z jego położenia w scalonym schemacie.

## Nazwy pól przy pojedynczym źródle

W sumie numer w nazwie pola oznacza pozycję w schemacie wyniku. Gdy `*` rozwija pojedyncze źródło, numery pochodzą z jednego licznika, wspólnego dla całego planu.

```rql
DECLARE x INTEGER, y INTEGER STREAM src, 0.1 TEXTFILE 'src.txt'

SELECT * STREAM raw  FROM src
SELECT * STREAM copy FROM src
```

Kompilator przegląda strumienie wynikowe według nazwy, a producenta rozwija zawsze przed jego konsumentem. Pierwszy jest więc `copy` z polami `src_0` i `src_1`, a po nim `raw` z polami `src_2` i `src_3`, choć w pliku stoi wcześniej. Interwały nie są jeszcze wtedy wyznaczone, dlatego przy różnych interwałach numery mogą iść w innej kolejności niż węzły na wydruku `-c`. Kolejne zapytanie z `*` może przesunąć te numery: po dopisaniu `SELECT * STREAM both FROM src` pola `raw` nazywają się `src_4` i `src_5`. Wartości, typy i układ rekordu `raw` się nie zmieniają.

Jeśli odbiorca czyta pola po nazwie, wypisz je jawnie. Zapytanie `SELECT src[0], src[1] STREAM raw FROM src` daje pola `raw_0` i `raw_1` bez względu na resztę planu.

> **⚠️ Ostrzeżenie**
>
> W wydaniach do 0.1.17 włącznie numeracja zależy od kolejności zapytań w pliku: w powyższym przykładzie `raw` ma tam pola `src_0` i `src_1`, a `copy` pola `src_2` i `src_3`. Po aktualizacji silnika takie nazwy mogą się zmienić, a zapytanie, które używa ich w tym samym planie, może bez błędu odczytać inną kolumnę. Przed aktualizacją zamień takie odwołania na indeksy. Pliki zachowane przez `ROTATION` nowy silnik przyjmuje, a ich `.desc` zatrzymuje dawne nazwy.

Przesunięcie numerów dotyczy także zapytań w tym samym planie. Poniższe `second` odczytuje drugą kolumnę `raw`, bo jej nazwą jest `src_1`.

```rql
DECLARE x INTEGER, y INTEGER STREAM src, 0.1 TEXTFILE 'src.txt'
DECLARE level INTEGER STREAM aux, 0.1 TEXTFILE 'aux.txt'

SELECT *     STREAM raw    FROM src
SELECT src_1 STREAM second FROM raw
```

> **⚠️ Ostrzeżenie**
>
> Po dopisaniu do tego planu `SELECT * STREAM alarm FROM aux` zapytanie `second` odczytuje pierwszą kolumnę `raw` zamiast drugiej. Strumień `alarm` rozwija się przed `raw` i zajmuje numer 0, więc nazwa `src_1` przechodzi na pierwszą kolumnę. Dotyczy to także warunków reguł: `RULE` z zapisem `ON raw WHEN raw.src_1 > 35` sprawdza wtedy pierwszą kolumnę zamiast drugiej. Kompilator nie zgłasza błędu ani ostrzeżenia: odrzuca plan dopiero wtedy, gdy podanej nazwy nie ma w schemacie. Tak samo może zadziałać zmiana nazwy strumienia. Do pól powstałych z `*` odwołuj się przez indeks: `raw[1]` zawsze oznacza drugą kolumnę.
