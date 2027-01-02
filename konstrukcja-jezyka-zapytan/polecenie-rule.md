# Polecenie RULE

To polecenie to jedno z ostatnich opracowanych przeze mnie rozszerzeń systemu. Rozszerza ono funkcjonalność systemu o mechanizm alarmowania.

Składnia polecenia RULE przedstawia się następująco:

```rql
RULE nazwa_reguły
ON nazwa_strumienia_danych
WHEN warunek_logiczny
DO DUMP kroki_wstecz TO kroki_w_przód [RETENTION segmenty]
```

Lub w taki sposób:

```rql
RULE nazwa_reguły
ON nazwa_strumienia_danych
WHEN warunek_logiczny
DO SYSTEM polecenie_systemu
```

![Diagram składni polecenia RULE](../assets/railroad-rule.svg)

_Rys. 8. Diagram składni polecenia RULE_

Diagram składni (railroad) przedstawiony na Rys. 8 został wygenerowany z reguły `rule_statement` gramatyki ANTLR4 (`RQL.g4`). Za `DO` są trzy warianty: `DUMP` zapisuje zakres rekordów, `SYSTEM` wykonuje polecenie systemowe, a `SET ?NAZWA = wyrażenie` zleca zmianę zmiennej planu. Zaokrąglone pola oznaczają symbole dosłowne, prostokąty wartości użytkownika, a tory omijające element jego opcjonalność.

Tak zdefiniowane zdarzenia podpinają się do zdefiniowanych strumieni danych. Nazwa reguły musi być unikalna w obrębie strumienia wskazanego przez `ON`; różne strumienie mogą mieć reguły o tej samej nazwie. Strumień danych powinien zostać zdefiniowany przed pojawieniem się polecenia stworzenia reguły w pliku rql.

W każdej postaci polecenia RULE tworzona jest nazwa reguły, warunek logiczny oraz nazwa strumienia do którego proces uruchamiany poleceniem DO jest podłączany. Warunek może korzystać z pól strumienia wskazanego przez `ON`, stałych `LET` i bieżących wartości `VAR`.

W pierwszej wersji polecenia w której występuje klauzula DO DUMP definiujemy proces, który umożliwia zebranie danych, które napłyną w przyszłości. Jeśli pominiemy klauzulę RETENTION, zrzut nastąpi bezpośrednio do pliku z nazwą reguły poprzedzonej nazwą strumienia. Jeśli dołączymy klauzulę RETENTION, pliki będą podlegały retencji w zakresie zdefiniowanej w parametrze ‘segmenty’. Będą dołączane sekwencyjne numery na końcu każdego zrzutu. Zrzuty są binarne i zachowują schemat wszystkich pól źródłowego strumienia danych. Tutaj na uwagę powinno zasługiwać to, że polecenie tworzy proces w systemie, który po pojawieniu się warunku logicznego którego wartość powinna być prawdą – pobiera dane z przeszłości oraz zakłada ich napływ i rejestrację w przyszłości. Nic nie stoi na przeszkodzie aby jednak zebrać dane tylko z przeszłości lub tylko z przyszłości. Jeśli wartości kroki\_\* przyjmą wartości ujemne to odnosimy się do przeszłości (tzn. do danych historycznych w stosunku do momentu wystąpienia zdarzenia opisanego warunkiem logicznym)

Klauzula DO SYSTEM umożliwia wywołanie zdarzenia systemowego po zajściu w warunku logicznego opartego na zarejestrowanych danych. W ten sposób dowolne polecenie systemowe może zostać wywołane.

Przykłady deklaracji reguł w języku RQL:

```rql
RULE testrule1 ON str1 WHEN str1[0] > 11 DO DUMP -5 TO 5 RETENTION 100

RULE testrule2 \
ON str1 \
WHEN str1[0] = 13 OR str1[0] = 11 \
DO SYSTEM 'echo "systemcall"'
```

Zakładamy, że zdefiniowano uprzednio strumień str1 którego dane w postaci liczb o typie całkowitym pojawiają się co sekundę. W takim przypadku pierwsza reguła podpinając się do tego strumienia oczekuje aż dane, których wartość przekracza wartość 11. Jeśli takie zdarzenie zajdzie dokona się zrzut danych obejmujących obszar 5 sekund wstecz i 5 sekund po zajściu zdarzenia opisanego w warunku logicznym.

Druga reguła z trochę innym warunkiem logicznym wyświetli na ekranie w którym został uruchomiony proces systemu RetractorDB tekst o treści „systemcall”.

## Składnia polecenia RULE

Pełna składnia polecenia RULE ma postać:

```rql
RULE <nazwa>
ON <strumień>
WHEN <warunek>
DO <akcja>
```

Gdzie `<akcja>` jest dokładnie jedną z trzech form:

```text
SYSTEM '<polecenie_systemowe>'
DUMP [-]<krok_wstecz> TO [-]<krok_w_przód> [RETENTION <n>]
SET ?NAZWA = <wyrażenie_skalarne>
```

### Ograniczenie

Reguła może być podpięta wyłącznie pod strumień zadeklarowany poleceniem `SELECT` (artefakt lub substrat). Podpięcie pod strumień wejściowy `DECLARE` jest błędem kompilacji:

```rql
# NIEPRAWIDŁOWE - core0 jest deklaracją, nie można podpiąć reguły
RULE r1 ON core0 WHEN core0[0] > 10 DO SYSTEM 'echo alarm'
```

### Reguła na rodzinie strumieni

Reguła może wskazywać całą rodzinę z [generatora](polecenie-select/#generatory-strumieni) albo jedną jej instancję:

```rql
SELECT w[$] STREAM ch[2] FROM w
RULE high ON ch WHEN ch[0] > 5 DO DUMP 0 TO 1
RULE low ON ch$1 WHEN ch$1[0] < 2 DO DUMP 0 TO 1
```

Regułę `high` dostaje każda instancja i ocenia w niej własny rekord. Reguła `low` działa tylko na `ch$1`. `DO SET` jest dozwolone na jednej instancji, ale nie na całej rodzinie, a `$` nie ma w regule wartości. Jeżeli plan ma też zwykły strumień `ch`, `ON ch` wskazuje ten strumień.

Przez `xqry -a` podaj instancję, bo nazwa całej rodziny jest tam odrzucana. Polecenie ujmij w apostrofy; w cudzysłowie powłoka wstawi w miejsce `$1` własny parametr:

```bash
xqry -a 'RULE low ON ch$1 WHEN ch$1[0] < 2 DO DUMP 0 TO 1'
```

Dwie reguły `DO DUMP` nie mogą pisać do jednego pliku. Kompilator odrzuca np. regułę `a_b` na rodzinie `ch` obok reguły `b` na strumieniu `ch$1_a`: `would write the same dump file`.

W wydaniach do 0.1.18 włącznie `ON ch$1` działa tylko przez `xqry -a`, a reguła na rodzinie nie może czytać rekordu instancji.

### Warunek WHEN

Warunek to wyrażenie logiczne ewaluowane do wartości prawda/fałsz po każdej nowej próbce strumienia.

Operatory porównania: `=`, `!=`, `<`, `>`, `<=`, `>=`. Operatory logiczne: `OR`, `AND`, `NOT`. Przykłady:

```rql
WHEN str1[0] > 100
WHEN str1[0] = 0 OR str1[0] = 255
WHEN str1[0] >= 10 AND str1[0] <= 90
WHEN NOT str1[0] = 0
```

## Akcja DO SYSTEM

Akcja `DO SYSTEM` wykonuje podane polecenie powłoki (przez wywołanie `system(3)`) w momencie spełnienia warunku. RetractorDB loguje kod wyjścia polecenia - niezerowy kod jest raportowany jako błąd w logu.

```rql
RULE alert1 \
ON wyniki \
WHEN wyniki[0] > 1000 \
DO SYSTEM 'curl -s http://monitoring/alert'
```

W poleceniu można użyć dowolnego programu dostępnego w `PATH`: skryptów powłoki, programów Pythona, wywołań REST, wysyłki powiadomień, etc.

Regułę `DO SYSTEM` wolno zamówić **tylko w pliku planu**, z którego instancja startuje - autorem tego pliku jest ten, kto uruchamia usługę. Oba kanały IPC odmawiają: `xqry --adhoc` przyjmuje reguły `DO DUMP` i `DO SET`, a `xqry --reset` odrzuca cały plan zawierający `DO SYSTEM`, bo kanał ten nie niesie autorstwa (→ [xqry](../zalaczniki/opcje-wywolania/xqry.md#reguła-do-system-nie-przechodzi-tym-kanałem)). Operator, który świadomie oddaje kanał reset, ustawia `service.unrestricted = true` w konfiguracji TOML (→ [xretractor](../zalaczniki/opcje-wywolania/xretractor.md#plik-konfiguracyjny-toml)).

## Akcja DO SET

`DO SET ?NAZWA = wyrażenie` zapisuje zmienną zadeklarowaną przez `VAR`. Prawa strona jest wyrażeniem skalarnym nad bieżącym rekordem `ON`, stałymi `LET` i zmiennymi planu; jej typ musi być typem zmiennej. Stała `LET` nie może być celem. NULL zastępuje poprzednią wartość.

```rql
VAR COUNT = 0
DECLARE x INTEGER STREAM src, 1 TEXTFILE 'signal.txt'
SELECT src[0], ?COUNT STREAM counted FROM src
RULE tick ON counted WHEN 1 = 1 DO SET ?COUNT = ?COUNT + 1
```

Rekord `counted` pokazuje stan licznika sprzed slotu. Zapis jest buforowany i widoczny od następnego slotu. Przy kilku zapisach tej samej zmiennej wygrywa ostatnia wyzwolona reguła w kolejności tekstowej. Jedna reguła wykonuje jedną akcję; do połączenia `SET` i `DUMP` potrzebne są dwie reguły z tym samym warunkiem.

Reguła `SET` na całej rodzinie generatora jest odrzucana. Szczegóły kontekstów, typów, ad hoc i resetu oraz przykłady histerezy i uc10 zawiera rozdział [VAR i DO SET](polecenie-var.md).

## Akcja DO DUMP

Akcja `DO DUMP` zapisuje okno próbek strumienia do pliku binarnego w momencie spełnienia warunku. Pozwala zachować kontekst zdarzenia: dane przed jego wystąpieniem i dane po nim.

```rql
RULE zdarzenie ON wyniki WHEN wyniki[0] > 500 DO DUMP -10 TO 5
```

Parametry zakresu:

| Parametr                       | Znaczenie                                           |
| ------------------------------ | --------------------------------------------------- |
| ujemny `step_back` (np. `-10`) | dołącz 10 próbek **historycznych** sprzed zdarzenia |
| `0` jako `step_back`           | zacznij zrzut od chwili zdarzenia                   |
| dodatni `step_back` (np. `2`)  | opóźnij start zrzutu o 2 próbki po zdarzeniu        |
| `step_forward` (np. `5`)       | zbierz łącznie `step_forward - step_back` próbek    |

Całkowita liczba zrzucanych rekordów: `abs(step_forward - step_back)`. Przykład: `DUMP -5 TO 5` → 10 rekordów (5 historycznych + 5 kolejnych). `DUMP 0 TO 1` → 1 rekord (bieżąca próbka).

Granica `step_back` musi być ściśle mniejsza od `step_forward`. Równe lub odwrócone granice są odrzucane przez parser, także przy dołączaniu reguły ad hoc. Wartość `step_back` może być ujemna (historia) lub nieujemna (opóźnienie). Obie granice mogą być ujemne: `DUMP -5 TO -2` zapisuje trzy rekordy o pozycjach `t-5`, `t-4` i `t-3` względem rekordu wyzwalającego `t`. Prawa granica jest wyłączona; ten zakres nie obejmuje rekordu bieżącego ani przyszłych.

### Pliki zrzutu

Pliki są tworzone w katalogu konfigurowanym przez dyrektywę `STORAGE`. Konwencja nazewnictwa:

```
<strumień>_<nazwa_reguły>_dump.tmp          # bez RETENTION
<strumień>_<nazwa_reguły>_dump_<n>.tmp      # z RETENTION (n = 0..N-1)
```

Format pliku to surowe dane binarne zgodne z deskryptorem strumienia (bez nagłówka). Do odczytu pliku można użyć narzędzia `xtrdb`.

Zrzut niesie **wyłącznie wartości**. Nie towarzyszy mu ani `.desc`, ani `.meta`, więc schemat trzeba podać z zewnątrz, a mapa `NULL` i przerwy w transmisji nie mają w nim żadnej reprezentacji: pole `NULL` zapisuje się wartością zastępczą swojego typu, a rekord, którego silnik nie miał, zerami. Informacje o braku i o przerwie są pojęciami wnętrza silnika i na zewnątrz nie wychodzą - pełny kontrakt wraz z drogami, które wierność zachowują, opisuje [Realizacja alarmowania](../realizacja-zapytan/realizacja-alarowania.md#kontrakt-zrzutu-same-wartości-bez-null-i-bez-przerw).

### Opcja RETENTION

Parametr `RETENTION <n>` ogranicza liczbę przechowywanych zrzutów - stary plik jest nadpisywany przez nowy (bufor cykliczny). Bez `RETENTION` każde wyzwolenie nadpisuje jeden plik `_dump.tmp`.

```rql
RULE zdarzenie ON wyniki WHEN wyniki[0] > 500 DO DUMP -10 TO 5 RETENTION 20
```

Powyższy przykład przechowuje 20 ostatnich zrzutów w plikach `wyniki_zdarzenie_dump_0.tmp` … `wyniki_zdarzenie_dump_19.tmp`.

## Wiele reguł dla jednego strumienia

Do jednego strumienia można przypiąć dowolną liczbę reguł różnych typów:

```rql
RULE alert_wysoki \
ON pomiary \
WHEN pomiary[0] > 900 \
DO SYSTEM 'notify-send "Przekroczono prog"'

RULE alert_niski \
ON pomiary \
WHEN pomiary[0] < 10 \
DO SYSTEM 'notify-send "Zbyt niska wartosc"'

RULE zapis_anomalii \
ON pomiary \
WHEN pomiary[0] > 900 \
DO DUMP -20 TO 10 RETENTION 5
```

Wszystkie reguły danego strumienia są ewaluowane przy każdej nowej próbce.
