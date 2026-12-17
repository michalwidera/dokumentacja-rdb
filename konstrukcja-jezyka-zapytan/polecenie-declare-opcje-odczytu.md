# Opcje odczytu w DECLARE

Polecenie `DECLARE` przyjmuje cztery opcjonalne dyrektywy wpływające na sposób odczytu i cykl życia zadeklarowanego źródła plikowego:

```rql
DECLARE pole typ STREAM nazwa, szybkość BINFILE | TEXTFILE źródło
    [DISPOSABLE]
    [ONESHOT]
    [LOOP]
    [HOLD]
```

Dyrektywy są niezależne i można je łączyć w pokazanej wyżej kolejności, z jednym wyjątkiem: `LOOP` i `ONESHOT` wykluczają się. Dotyczą plików odtwarzanych (`BINFILE`, `TEXTFILE`). Źródło żywe `DEVICE` przyjmuje z nich tylko `ONESHOT`, w znaczeniu opisanym niżej - patrz [macierz](#macierz-opcji-i-rodzajów-źródeł) na końcu rozdziału. Termin odczytu `DEVICE` ustala osobna klauzula `TIMEOUT`, opisana w rozdziale [Polecenie DECLARE](polecenie-declare.md#odczyt-źródła-device-i-timeout).

## ONESHOT

Bez `ONESHOT` (i bez `--until-eof`) plik czytany jest w nieskończonej pętli - po osiągnięciu końca pliku pozycja odczytu wraca na początek. `ONESHOT` wyłącza pętlę: plik czytany jest dokładnie raz, a po jego wyczerpaniu strumień zwraca rekordy ze wszystkimi polami `NULL`. Bajty takiego rekordu są wyzerowane, ale znaczniki null odróżniają brak danych od wartości zero. Bez `--until-eof` wyczerpanie pliku nie kończy procesu ani nie usuwa pliku.

Pusty `TEXTFILE` w trybie zapętlonym nie dostarcza rekordu także po przewinięciu. Akcesor już przy pierwszym odczycie zwraca `EIO` z wyzerowanymi bajtami i wszystkimi polami `NULL`; nie oznacza źródła jako wyczerpanego. Serwis traktuje ten brak danych jako rekord `NULL`, a nie koniec pliku `ONESHOT`. Z `ONESHOT` (także z `--until-eof` bez `LOOP`) pusty `TEXTFILE` już przy pierwszym odczycie ustawia wyczerpanie z rekordem `NULL` i zwraca `EXIT_SUCCESS` (z `-u` kończy przebieg po pierwszym slocie). Przy odczycie bez zapętlania brakujące tokeny ostatniego rekordu stają się `NULL`, a odczytane pola zachowują wartości. Te przypadki sprawdza `ut_facctxtsrc`.

Przy błędzie odczytu obsługiwanym rekordem `NULL` bufor `SourceBuffer` zapisuje ostrzeżenie `Read failure from declared source` tylko przy pierwszym takim błędzie danego źródła. Kolejne takty nie powtarzają wpisu. Ostrzeżenie ma poziom `WARN`, wyłączony podczas kompilacji `Release`; regułę sprawdza `ut_sourceBuffer`.

```rql
DECLARE pomiar INTEGER STREAM burst, 0.1 BINFILE 'dane.dat' ONESHOT
```

Zastosowanie: jednorazowe załadowanie danych historycznych do systemu.

Przy źródle `DEVICE` nie ma pliku do przewinięcia, więc `ONESHOT` zmienia wyłącznie znaczenie końca danych. Bez `ONESHOT` koniec danych oznacza brak pisarza: takt dostaje rekord `NULL`, a ponowne podłączenie pisarza wznawia dane. Z `ONESHOT` wyczerpaniem jest pierwszy koniec danych po otrzymaniu co najmniej jednego bajtu; później źródło zwraca już tylko rekordy `NULL`, także gdy podłączy się kolejny pisarz.

```rql
DECLARE probka INTEGER STREAM nagranie, 1/100 DEVICE '/tmp/nagranie.fifo' ONESHOT
```

Opcja `--until-eof` (`-u`) programu `xretractor` czyta wszystkie źródła poza deklaracjami z [`LOOP`](#loop) tak, jakby każda deklaracja niosła `ONESHOT`, i zatrzymuje przetwarzanie po wyczerpaniu pierwszego z nich. Przy źródle `DEVICE` wyczerpanie jest sprawdzane przed slotem, który dostałby rekord `NULL` zza końca danych, więc taki rekord nie trafia do żadnego strumienia.

Źródło musi przejść [kontrolę dostępności](polecenie-declare.md#kontrola-rodzaju-pliku) przed wykonaniem. Brak pliku lub nieudane otwarcie kończy przebieg błędem środowiska K4 i kodem `EIO`, także z `--until-eof`. Poprawnie otwarte FIFO bez pisarza podlega opisanej wyżej regule oczekiwania na pierwsze dane.

## LOOP

`LOOP` wymusza czytanie pliku w pętli także wtedy, gdy przebieg działa w trybie `--until-eof` (`-u`). Bez `-u` nie zmienia niczego, bo plik i tak wraca na początek po końcu danych. Z `-u` deklaracja z `LOOP` nie dostaje `ONESHOT`, nigdy nie jest liczona jako wyczerpana i nie kończy przebiegu - koniec wyznacza pierwsze wyczerpane źródło bez `LOOP`.

```rql
DECLARE MLII INT, V1 INT STREAM ecg, 1/360 BFILE 'rec205'
DECLARE bp_coef INT[25] STREAM bpf, 1 TFILE 'bp_coef.txt' LOOP
```

Zastosowanie: stałe zapisane w pliku, np. jednorekordowe współczynniki filtru. Bez `LOOP` przebieg `xretractor -u` takiego planu kończy się po pierwszym okresie strumienia współczynników (tu po 1 s), a nie na końcu sygnału. Z `LOOP` współczynniki są odczytywane od nowa, a przebieg kończy się po wyczerpaniu nagrania `rec205`. Gdy wszystkie deklaracje planu mają `LOOP`, `-u` nie ma czego wyczerpać i przebieg trwa do limitu `-m`, zatrzymania przez operatora (klawisz bez `-k` lub sygnał) albo do horyzontu osi czasu.

Ta sama reguła obowiązuje w deklaracji dodanej zapytaniem Ad Hoc do serwisu uruchomionego z `--until-eof` oraz w silniku osadzonym w Pythonie, gdy plan skompilowano z `until_eof=True` (wartość domyślna `compile()`, patrz [API Python i Jupyter](../zalaczniki/python-jupyter-api.md)).

`LOOP` razem z `ONESHOT` jest błędem kompilacji (`DECLARE s: LOOP and ONESHOT exclude each other`). `DEVICE` nie przyjmuje `LOOP`, bo źródła żywego nie da się przewinąć (`DECLARE s: DEVICE does not take LOOP; a live source never rewinds`). Regułę zakończenia sprawdza test `untileof_stop`.

## DISPOSABLE

Przy zamknięciu magazynu źródła - przy końcu pracy procesu albo przy wymianie planu - system usuwa sam plik wejściowy wskazany w deklaracji, deskryptor strumienia (`.desc`) oraz pliki metadanych (`.meta`, `.meta.shadow`), jeśli istnieją. Usunięcie nie zależy od końca danych ani od `ONESHOT`: również plik czytany w pętli zostanie usunięty przy zamknięciu, nawet jeśli nie został przeczytany do końca.

```rql
DECLARE temp INTEGER STREAM jednorazowy, 0.1 BINFILE 'temp.dat' DISPOSABLE ONESHOT
```

Połączenie `DISPOSABLE ONESHOT` jest przydatne dla tymczasowego wejścia jednorazowego, ale nie jest wymagane.

## HOLD

Plik jest otwierany przy starcie planu, ale fizyczny odczyt danych jest wstrzymany do pierwszego zapytania o dane tego strumienia - pobrania danych przez zapytanie albo przygotowania rekordu dla klienta (np. zapytanie Ad Hoc). Samo wyświetlenie planu nie zwalnia wstrzymania. Dopóki strumień nie zostanie odpytany, w systemie widoczne są wartości zerowe; pierwszy rekord pliku zostaje przeczytany w kolejnym kroku po zwolnieniu. Wstrzymanie jest jednorazowe - nie wraca, gdy odbiorcy znikną.

```rql
DECLARE rzadkie INTEGER STREAM opcjonalny, 1.0 BINFILE 'rzadkie.dat' HOLD
```

Zastosowanie: zachowanie początku nagrania do chwili pierwszego zapotrzebowania, np. na żądanie użytkownika przez `xqry`. Połączenie `ONESHOT HOLD` odtwarza plik raz, od chwili pierwszego zapytania.

## Tabela porównawcza

| Dyrektywa    | Pętla odczytu | Usuwa pliki przy zamknięciu | Opóźniony start odczytu |
| ------------ | :-----------: | :-------------------------: | :---------------------: |
| _(domyślnie)_| tak           | nie                         | nie                     |
| `ONESHOT`    | nie           | nie                         | nie                     |
| `LOOP`       | tak, także z `-u` | nie                     | nie                     |
| `DISPOSABLE` | tak           | tak                         | nie                     |
| `HOLD`       | tak           | nie                         | tak                     |

## Macierz opcji i rodzajów źródeł

| Opcja        | `BINFILE` | `TEXTFILE` | `DEVICE` |
| ------------ | :-------: | :--------: | :------: |
| `ONESHOT`    | tak       | tak        | tak      |
| `LOOP`       | tak       | tak        | nie      |
| `DISPOSABLE` | tak       | tak        | nie      |
| `HOLD`       | tak       | tak        | nie      |

`DEVICE` z `DISPOSABLE` albo `HOLD` jest błędem kompilacji z nazwą strumienia i opcji, np. `DECLARE s: DEVICE does not take HOLD`; `LOOP` ma własny komunikat, podany w punkcie [LOOP](#loop). Powody: wstrzymanie odczytu nie zatrzymuje producenta, tylko gromadzi zaległość, a `DISPOSABLE` usuwałby ścieżkę urządzenia albo FIFO, której cykl życia nie należy do czytnika. `ONESHOT` przy `DEVICE` nie przewija pliku, tylko wyznacza koniec danych - patrz [ONESHOT](#oneshot).

Przestarzała forma `FILE` rozstrzygnięta jako `DEVICE` (ścieżka `/dev/...`) zachowuje się tak samo: odrzuca `DISPOSABLE`, `LOOP` i `HOLD`, a `ONESHOT` przyjmuje - patrz [Forma przestarzała FILE](polecenie-declare.md#forma-przestarzała-file).
