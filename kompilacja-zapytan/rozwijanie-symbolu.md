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

> **ℹ️ Info**
>
> Scenariusz `Pattern3` sprawdza rozwinięcie `SELECT *` dla jednego źródła z plikiem wynikowym i retencją. Zobacz [Testy integracyjne](../zalaczniki/testy-integracyjne.md).
