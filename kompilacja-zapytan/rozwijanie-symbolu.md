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

W sumie numer w nazwie pola oznacza pozycję w schemacie wyniku. Gdy `*` rozwija pojedyncze źródło, numer jest pozycją pola w rekordzie źródła, liczoną od zera osobno w każdym zapytaniu.

```rql
DECLARE x INTEGER, y INTEGER STREAM src, 0.1 TEXTFILE 'src.txt'

SELECT * STREAM raw  FROM src
SELECT * STREAM copy FROM src
```

Strumienie `raw` i `copy` mają więc pola o tych samych nazwach, `src_0` i `src_1`. Inne zapytania planu i ich kolejność nie wpływają na te nazwy.

Jeśli odbiorca czyta pola po nazwie, możesz wypisać je jawnie. Zapytanie `SELECT src[0], src[1] STREAM raw FROM src` daje pola `raw_0` i `raw_1`, także w starszych wydaniach.

Nazwy pola, która występuje w obu źródłach sumy, nie można użyć bez nazwy strumienia. Kompilator odrzuca `SELECT src_0 STREAM both FROM raw + copy` i podaje zapisy jednoznaczne:

```
Check result:Stream 'both': field 'src_0' exists in both 'raw' and 'copy'; use 'raw[0]' or 'copy[0]'
```

Zapis `copy.src_0` pozostaje poprawny. To samo dotyczy pól zadeklarowanych w `DECLARE`. Wydania do 0.1.18 włącznie biorą w takim przypadku pole pierwszego źródła, bez komunikatu.

### Przejście z wydania 0.1.18 i starszych

Wydania do 0.1.18 włącznie numerują te pola jednym licznikiem, wspólnym dla całego planu. Ta sama nazwa może więc w nich oznaczać inną kolumnę:

```rql
DECLARE x INTEGER, y INTEGER STREAM src, 0.1 TEXTFILE 'src.txt'
DECLARE level INTEGER STREAM aux, 0.1 TEXTFILE 'aux.txt'

SELECT *     STREAM raw    FROM src
SELECT src_1 STREAM second FROM raw
SELECT *     STREAM alarm  FROM aux
```

Zapytanie `second` czyta drugą kolumnę `raw`. Wydanie 0.1.18 czyta w tym planie pierwszą, bo strumień `alarm` rozwija się tam przed `raw` i zajmuje numer 0. Wydanie 0.1.19 ostrzega, gdy nazwa wskazuje w nim inne pole niż w wydaniu 0.1.18:

```
warning: stream 'second': 'src_1' reads raw[1]; release 0.1.18 read raw[0]; write the index to state which field is meant
```

Ostrzeżenie obejmuje też warunki reguł, np. `ON raw WHEN raw.src_1 > 35`. Nazwa, którą znało tylko wydanie 0.1.18, jest odrzucana, a komunikat podaje dawne pole: `names no field; release 0.1.18 read raw[1] under this name`. Zapis przez indeks usuwa ostrzeżenie: `raw[1]` oznacza drugą kolumnę w każdym wydaniu.

Ostrzeżenie pojawia się na stderr, także przy `-c`, przy ad hoc i `--reset` w dzienniku serwera, a w Pythonie jako `DeprecationWarning` z `compile()`. Python domyślnie pokazuje je tylko wtedy, gdy `compile()` wywołuje główny skrypt albo komórka notebooka. Ostrzeżenie porównuje nazwy tylko z wydaniem 0.1.18. W starszych wydaniach numery zależą od kolejności zapytań w pliku, więc przy przejściu wprost z 0.1.17 lub wcześniejszego zamień takie nazwy na indeksy przed aktualizacją.

Po aktualizacji mogą się też zmienić nazwy pól w plikach `.desc` strumieni z `SELECT *`. Układ rekordu i typy pozostają bez zmian, ale sprawdź programy, które czytają pola po nazwie. Pliki zachowane przez `ROTATION` nowy silnik przyjmuje, a ich `.desc` zatrzymuje dawne nazwy.

## Gwiazdka z nazwą strumienia

`X.*` rozwija się tylko do pól strumienia `X`. Nazwa pola łączy `X` z pozycją w rekordzie wyniku, liczoną od zera:

```rql
SELECT core1.* STREAM part FROM core0 + core1
```

Strumień `part` ma dwa pola: `core1_0` typu `INTEGER` i `core1_1` typu `FLOAT`. Samo `*` nad tą sumą nazywa je `core1_2` i `core1_3`. Jeżeli `X` jest jedynym strumieniem w `FROM` albo nazwą samego zapytania, `X.*` znaczy to samo co `*`. Tak jak `*`, zapis `X.*` musi być jedynym elementem listy pól.

Kompilator odrzuca `X.*`, gdy strumień o tej nazwie nie istnieje, gdy nie występuje w `FROM`, gdy jest składową przeplotu `#` oraz gdy jego pola nie tworzą w `FROM` spójnego bloku, np. `core1.*` nad `(core0 + core1)@(1,4)`.

Wydania do 0.1.18 włącznie pomijają nazwę przed `.*` i zwracają cały rekord z `FROM`, bez komunikatu. Użyj w nich `core1[_]` zamiast `core1.*`; pola nazywają się wtedy `part_0` i `part_1`.
