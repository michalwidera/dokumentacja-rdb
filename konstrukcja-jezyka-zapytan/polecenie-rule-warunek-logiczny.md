# Warunek logiczny w RULE

Klauzula `WHEN` polecenia `RULE` przyjmuje wyrażenie logiczne, które jest ewaluowane na każdym nowym rekordzie wskazanego strumienia. Jeśli wyrażenie zwraca prawdę - uruchamiany jest proces zdefiniowany w klauzuli `DO`.

## Operatory porównania

| Operator | Znaczenie       |
| -------- | --------------- |
| `=`      | równy           |
| `!=`     | różny           |
| `>`      | większy         |
| `<`      | mniejszy        |
| `>=`     | większy lub równy |
| `<=`     | mniejszy lub równy |

Pojedyncze porównanie ma dwa operandy skalarne. Łańcuchy takie jak `0 < pomiary[0] < 10`, `0 <= pomiary[0] < 10` lub `pomiary[0] = 1 = 1` są błędami składni; parser wskazuje drugi operator porównania. Zakres zapisuje się przez dwa porównania połączone `AND`:

```rql
RULE zakres ON pomiary WHEN 0 < pomiary[0] AND pomiary[0] < 10 DO DUMP -1 TO 0
```

**Zgodność wstecz:** wydania przed 0.1.12 przyjmowały łańcuchy i używały wyniku porównania jako operandu kolejnego porównania, więc nie sprawdzały zakresu. Taki warunek w starym planie trzeba zapisać jako dwa porównania.

## Spójniki logiczne

| Operator | Znaczenie |
| -------- | --------- |
| `AND`    | koniunkcja - oba warunki muszą być spełnione |
| `OR`     | alternatywa - wystarczy jeden warunek        |
| `NOT`    | negacja - warunek musi być niespełniony      |

Priorytety w `WHEN`, od najwyższego do najniższego, to: arytmetyka, porównanie, `NOT`, `AND`, `OR`. `NOT pomiary[0] < 0` neguje wynik całego porównania `pomiary[0] < 0`; dla wartości obecnej warunek jest prawdziwy, gdy pole jest nieujemne. W `NOT pomiary[0] < 0 AND pomiary[0] > 5` negacja dotyczy pierwszego porównania, a oba warunki łączy `AND`. `AND` wiąże mocniej niż `OR`.

`NOT` należy wyłącznie do warunku `WHEN`. Nie można używać go jako operatora pola w `SELECT` ani wewnątrz arytmetyki, np. `pomiary[0] + NOT pomiary[0]`. **Zgodność wstecz:** w wydaniach przed 0.1.12 `NOT pomiary[0] < 0` negowało samo pole, a dopiero potem porównywało wynik z zerem, przez co warunek nigdy nie był prawdziwy.

Gramatyka nie obsługuje nawiasów grupujących warunki logiczne ani porównania. Nawiasy mogą grupować wyrażenia arytmetyczne po obu stronach porównania, np. `(pomiary[0]+1) < 10`. Złożone warunki należy zapisywać z uwzględnieniem powyższych priorytetów.

Warunek z samym polem `STRING` jest prawdziwy, gdy napis nie jest pusty. Porównanie napisów i `NOT` nad napisem zwracają `INTEGER` 1 albo 0. `AND` i `OR` używają typu lewego operandu, a jeśli jest on `NULL` - prawego; wynik oparty na napisie jest `INTEGER`. Dlatego `WHEN NOT status[0]` jest prawdziwe dla pustego napisu, a fałszywe porównanie napisu nie uruchamia reguły przez `OR`. Wartość `NULL` nadal podlega trójwartościowej logice warunku.

## Struktura wyrażenia

Warunek buduje się z pól schematu strumienia wskazanego w klauzuli `ON`. Pola identyfikowane są tak samo jak w `SELECT` - przez nazwę strumienia z indeksem:

```rql
WHEN strumień[indeks] operator wartość
```

Złożone warunki łączymy spójnikami:

```rql
WHEN strumień[0] > 10 AND strumień[1] != 0
WHEN strumień[0] = 5 OR strumień[0] = 7
WHEN NOT strumień[0] < 0
```

## Przykłady

```rql
RULE alarm_wysoki \
ON pomiary \
WHEN pomiary[0] > 100 OR pomiary[0] < -100 \
DO DUMP -10 TO 10 RETENTION 50

RULE sygnalizacja \
ON status \
WHEN status[0] = 1 AND status[1] != 0 \
DO SYSTEM 'systemctl restart sensor-reader'

RULE jednorazowy ON dane WHEN NOT dane[0] = 0 DO DUMP -5 TO 0
```

## Dostęp do pól

Warunek odwołuje się do pól strumienia wskazanego w `ON`. Indeks pola odpowiada pozycji w schemacie tego strumienia - tak samo jak w klauzuli `SELECT`. Warunek czyta rekord wyjściowy strumienia, więc indeks równy liczbie jego pól lub większy jest błędem kompilacji (zob. [Indeks poza zakresem](../kompilacja-zapytan/aliasowanie.md#indeks-poza-zakresem)). Aliasowanie działa identycznie jak opisano w rozdziale [Aliasowanie](../kompilacja-zapytan/aliasowanie.md).

Jeżeli strumień z `ON` powstał przez przeplot `A#B`, warunek musi używać nazwy strumienia wynikowego:

```rql
RULE poprawna ON wynik WHEN wynik[0] > 0 DO DUMP -1 TO 0
```

Odwołanie do nazwanej składowej przeplotu jest niejednoznaczne i kończy kompilację błędem:

```rql
RULE bledna ON wynik WHEN A[0] > 0 DO DUMP -1 TO 0
```

Reguła obowiązuje również wtedy, gdy `#` jest ukryty w substracie złożonego wyrażenia `FROM`.
