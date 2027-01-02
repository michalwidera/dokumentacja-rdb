# xtrdb

Program `xtrdb` to interaktywne narzędzie do analizy artefaktów i substratów zapisanych przez system RetractorDB. Pracuje głównie w trybie interaktywnym (REPL), ale udostępnia także kilka opcji uruchomienia (np. `--help`, `--noprompt`, `--storagemap`).

> **⚠️ Ostrzeżenie**
>
> Tryb interaktywny i wsadowy `xtrdb` odmawiają pracy, gdy w katalogu blokad działa dowolna instancja `xretractor`, także nazwana. Przed ich użyciem zatrzymaj te instancje lub poczekaj na zakończenie. Narzędzie czyta ten sam `paths.lock_dir` z konfiguracji TOML co silnik (domyślnie katalog tymczasowy procesu), przegląda rodzinę `xretractor_service*.lock` i sprawdza, czy blokada jest trzymana. Sam porzucony plik blokady nie powoduje odmowy. Drugim dowodem jest magistrala bieżącej przestrzeni `RDB_NAMESPACE`: żywy slot instancji powoduje odmowę także wtedy, gdy jej plik blokady usunęło czyszczenie katalogu tymczasowego według wieku, gdy w jego miejscu leży nowy, nietrzymany plik albo gdy serwer pracuje w innym `PrivateTmp` ([#573](https://github.com/michalwidera/retractordb/issues/573)). Instancję z innej przestrzeni `RDB_NAMESPACE` rozpoznaje tylko plik blokady; tak samo przy braku segmentu magistrali lub gdy nie da się go podłączyć. Przy niestandardowym katalogu uruchom `xtrdb` z tą samą konfiguracją co serwer. Opcje `--help` i `--storagemap` kończą działanie przed tą kontrolą; `--storagemap` tylko odczytuje stan składowania.


Kontrola plików blokad otwiera je bez podążania za dowiązaniami i w trybie nieblokującym. Pomija zniknięte wpisy, dowiązania i obiekty niebędące zwykłymi plikami, w tym FIFO; sama obecność takiego wpisu nie potwierdza pracy silnika. Inny błąd otwarcia, np. brak prawa odczytu zwykłego pliku, powoduje odmowę z kodem `1` i komunikatem `cannot verify whether xretractor is running`. Narzędzie nie uznaje wtedy, że katalog jest wolny, i nie rozpoczyna edycji magazynu. Niezależna kontrola magistrali nadal obowiązuje.

---

## Uruchomienie

```
$ xtrdb                    # tryb interaktywny (z promptem)
$ xtrdb -n                 # tryb wsadowy (bez promptu i bez "ok")
$ xtrdb --noprompt         # to samo co -n
$ xtrdb noprompt           # zgodność wsteczna (legacy, argument pozycyjny)
$ xtrdb -s plik_danych     # pokaż strukturę storage dla wskazanego pliku
$ xtrdb --storagemap plik  # to samo co -s
$ xtrdb -h                 # help i informacje o buildzie, potem zakończ
```

Tryb `-n/--noprompt` usuwa kolorowanie, prompt `.` i komunikat `ok` - przydatny, gdy wejście pochodzi z pliku lub potoku. Wciąż działa też historyczny wariant pozycyjny `noprompt`.

```
$ xtrdb -n < script.xtrdb
```

Opcja `-s/--storagemap` uruchamia tylko raport struktury pliku danych i kończy działanie programu (bez wejścia do REPL).

Nieznana opcja lub błąd parsowania argumentu daje komunikat na stderr i kod odpowiadający `EINTR` (`4` na Linuksie).

Po uruchomieniu narzędzie wypisuje prompt `.` i czeka na polecenie. Każde polecenie kończy się naciśnięciem Enter.

---

## Przegląd poleceń

Polecenie `help` lub `h` wyświetla listę dostępnych poleceń:

```
$ xtrdb
.help
exit|quit|q                     exit
quitdrop|qd                     exit & drop artifacts (data, .desc, .meta)
storage [path]                  set storage path for database
policy [name]                   set storage policy
echo                            print message on terminal
system                          execute system command
#|rem [text]                    comment line
help|h                          show this help
append                          append payload to database
cap [value]                     set device stream backread capacity
desc|descc                      show schema (descc: compact single-line)
dropfile [file1] [file2] ... }  remove listed file(s), end with } on the same line
dump                            show payload memory
getpos [position]               show payload value, array elements have own positions
hex|dec                         type of input/output of byte/number fields
input [[field][value]]          fill payload, all fields; pairs may continue on next lines
list|rlist [count]              print first records
meta                            show meta index (null patterns) for open db
metaraw                         show internal meta file structure
open file [schema]              open or create database with schema
                                example: open test_db { INTEGER value STRING name[3] }
print|printt                    show payload (printt: single-line tabular)
purge                           remove all records from database
read|rread [n]                  read record from database into payload
rox                             remove on exit flip (data, .desc, .meta)
set [field][value]              set payload field value
setpos [position][value]        set payload value, array elements have own positions
size                            show database size in records
status                          show current payload status
write [n]                       from payload send record to database
```

### Argumenty poleceń

Argumenty stoją w tej samej linii co polecenie. Do następnych linii mogą przejść tylko schemat w `open` i kolejne pary w `input`.

Gdy argumentu brakuje albo jest błędny, `xtrdb` wypisuje komunikat z nazwą polecenia, pomija resztę linii i czyta następną. Rekordy, bufor payload i wynik `status` pozostają bez zmian:

```text
.set b 300
set: '300' is not a valid BYTE value
.write abc
write: 'abc' is not a valid record number
```

Odmowa `open` zamyka też otwarty wcześniej magazyn, więc kolejne polecenia odpowiadają `unconnected`.

> **⚠️ Ostrzeżenie** Po odmowie skrypt działa dalej. `append` lub `write` po odrzuconym `set` lub `input` zapisze poprzednią zawartość bufora, dlatego w skrypcie, który zmienia dane, sprawdź treść wyjścia.

Wydania do 0.1.16 włącznie nie sprawdzają argumentów. Słowo podane zamiast liczby kończy w nich sesję bez komunikatu i z kodem `0`, a `write abc` nadpisuje przedtem rekord 0. Zbyt duża liczba dla pola `BYTE` jest obcinana (`300` daje `44`), brakujący argument jest brany z następnej linii, a `dropfile` bez `}` usuwa także pliki nazwane w kolejnych poleceniach.

Wydania do 0.1.18 włącznie przyjmują w `input` to samo pole dwa razy. Pominięte pole zachowuje wtedy wartość z poprzedniego rekordu, a `append` ją zapisuje. W tych wydaniach sprawdź bufor poleceniem `printt` przed `append`.

---

## Zarządzanie sesją

| Polecenie           | Opis                                                             |
| ------------------- | ---------------------------------------------------------------- |
| `exit`, `quit`, `q` | Zakończ narzędzie. Zapisane rekordy pozostają na dysku, o ile nie włączono usuwania przez `rox`; zmiany wyłącznie w buforze payload nie są automatycznie zapisywane. |
| `quitdrop`, `qd`    | Zakończ i usuń wszystkie pliki otwartego artefaktu: dane, `.desc`, `.meta`, pliki cienia i segmenty `RETENTION`. Plik danych wskazany przez `REF` z `.desc` poza katalogiem magazynu i `storage.ref_dirs` zostaje - usuwany jest tylko `.desc`. Archiwum rotacji zostaje bez zmian, razem z `.desc`. |

---

## Konfiguracja środowiska

| Polecenie           | Opis                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------- |
| `storage [ścieżka]` | Ustaw katalog roboczy. Kolejne polecenia `open` i `dropfile` szukają plików w tej ścieżce.     |
| `policy [nazwa]`    | Ustaw politykę przechowywania (`DEFAULT`, `DIRECT`, `POSIX`, `MEMORY`, …). Musi poprzedzać `open`. |

Konfiguracja TOML jest wczytywana ze standardowych lokalizacji: `/etc/retractor/retractor.toml` (na macOS także z [dwóch dalszych warstw systemowych](xretractor.md#plik-konfiguracyjny-toml)), następnie `$XDG_CONFIG_HOME/retractor/retractor.toml` lub `~/.config/retractor/retractor.toml`. `xtrdb` nie ma opcji `--config`; przy niestandardowym katalogu blokad lub ustawieniu `storage.ref_dirs` należy umieścić te klucze w jednej z tych warstw.

---

## Otwieranie artefaktu

```
open nazwa_pliku
open nazwa_pliku { TYP pole TYP pole ... }
```

Jeśli plik `.desc` istnieje - schemat jest z niego odczytany. Jeśli nie istnieje - schemat należy podać w nawiasach `{}`.

Jeśli otwarcie pliku danych nie powiedzie się, `open` wypisuje przyczynę (np. `cannot open output file`) i pozostawia magazyn nieotwarty, zamiast kończyć proces. Gdy próba utworzyła nowy `.desc`, a otwarcie danych zawiodło, plik deskryptora jest usuwany. Po usunięciu przyczyny można ponowić `open`.

Pole `REF` w istniejącym `.desc` wskazuje plik danych i może prowadzić poza katalog ustawiony poleceniem `storage` - tak silnik opisuje zewnętrzne źródła `BINFILE`, `TEXTFILE` i `DEVICE`, które `xtrdb` czyta bez ograniczeń. Magazynu zapisywalnego (`DEFAULT`, `DIRECT`, `POSIX` i pozostałe) z `REF` poza tym katalogiem `open` nie otwiera: kończy się odmową z nazwą `.desc` i pliku, zanim plik zostanie utworzony. Taki zapis dopuszcza klucz `storage.ref_dirs` konfiguracji TOML - lista bezwzględnych ścieżek katalogów, w których `REF` z `.desc` może umieścić plik danych (patrz [opcje xretractor](xretractor.md#plik-konfiguracyjny-toml)). Niepoprawny wpis tej listy zatrzymuje start `xtrdb` błędem `Configuration error: storage.ref_dirs …`. `REF` podany w schemacie `open nazwa { … }` jest decyzją operatora i nie podlega temu ograniczeniu.

Nazwa zakończona na `.old<N>`, np. `open pomiar.old1`, otwiera [archiwum rotacji](../../architektura-systemu-przetwarzania-danych/format-zapisu-danych/rotacja.md#otwieranie-pliku-rotowanego-w-xtrdb) razem z jego indeksem i plikami cienia. Archiwum służy tylko do odczytu: `write`, `append`, `purge`, `rox` i `quitdrop` odmawiają, a `xtrdb` nie tworzy ani nie zmienia przy nim żadnego pliku.

Tablicowe typy pól: `STRING name[8]` oznacza pole tekstowe o długości 8 bajtów (array multiplicity = 8).

Przykłady:

```
.open str1                          # schemat z pliku str1.desc
.open dump.tmp { INTEGER wartosc }  # schemat podany ręcznie
.open wyniki { INTEGER a FLOAT b STRING name[8] }
```

---

## Odczyt i zapis rekordów

| Polecenie | Opis                                                       |
| --------- | ---------------------------------------------------------- |
| `read N`  | Odczytaj rekord N (0-based) z pliku do bufora payload.     |
| `rread N` | Jak `read`, ale odczytuje od końca pliku (reverse read).   |
| `write N` | Zapisz bieżący payload do rekordu N w pliku.               |
| `append`  | Dołącz bieżący payload jako nowy rekord na końcu pliku.    |
| `purge`   | Usuń wszystkie rekordy z pliku (skróć plik do 0 rekordów). |

Indeks ujemny albo poza zakresem magazynu wynikowego, także pustego, jest odrzucany przed odczytem: `read` i `rread` wypisują `record out of range - read command`, pozostawiając payload i jego poprzedni stan bez zmian. Gdy rekordów jest mniej niż `N`, `list` i `rlist` wypisują wszystkie, a po nich raz `record out of range - list command`. Jeżeli sprawdzenie zakresu przepuści żądanie, ale sam odczyt zwróci brak rekordu lub błąd, stan payloadu zmienia się na `error`; `list` i `rlist` wypisują wtedy `fetch error`. Źródła deklarowane (`BINFILE`, `TEXTFILE`, `DEVICE`) czyta się wyłącznie kolejno: każde `rread 0` pobiera następny rekord, a `read` i `list` odmawiają odczytu wskazanej pozycji i ustawiają stan `error`. Stan można sprawdzić poleceniem `status`.

Na źródle deklarowanym `rread N` dla `N` większego od zera odczytuje rekord o `N` wcześniejszy od ostatnio pobranego. Nie pobiera nowego rekordu i nie zmienia historii. Historia obejmuje tyle rekordów, ile ustawia `cap`, domyślnie jeden, więc `N` musi być mniejsze od tej liczby. W wydaniach do 0.1.16 włącznie każde takie polecenie odczytuje ostatnio pobrany rekord zamiast wcześniejszego.

Udane `write N` lub `append` ustawia stan payloadu na `stored`. Próba `append` do zadeklarowanego źródła `BINFILE`, `TEXTFILE` albo `DEVICE`, które obsługuje tylko odczyt, ustawia stan `error`: dane źródła i liczba jego rekordów pozostają bez zmian, a `xtrdb` nadal przyjmuje polecenia. Stan payloadu raportowany przez `status` jest oddzielny od kodu zakończenia procesu; taka odmowa nie wymusza zakończenia z błędem.

Błędy zapisu zwracane przez warstwę magazynu, w tym błędy wejścia/wyjścia, również ustawiają stan `error`: `write` wypisuje `write: ...`, a `append` - `append: ...`; terminal nadal przyjmuje kolejne polecenia. Skrypt wsadowy powinien sprawdzać diagnostykę i stan payloadu, ponieważ kod zakończenia procesu 0 nie potwierdza powodzenia każdej komendy.

Kontrakt stanu zapisu i odmowy dopisania sprawdza test integracyjny `it_xtrdb_write_status-run`.

### Indeks `.meta` niezgodny z danymi

Przy otwarciu `xtrdb` porównuje liczbę rekordów w pliku danych z liczbą rekordów opisanych w `.meta`. Różnica pojawia się, gdy `.meta` usunięto, ucięto albo nie skopiowano razem z danymi. Zostawia ją też proces zabity między zapisem rekordu a wpisem w indeksie; brakuje wtedy opisu jednego rekordu. `xtrdb` wypisuje na `stderr` ostrzeżenie z obiema liczbami:

```text
warning: 'pomiar' holds 40 record(s), but its index 'pomiar.meta' describes 30; NULL markers may be missing or misplaced, and writes are refused until purge
```

Odczyt działa dalej, a kod wyjścia pozostaje równy `0`. Rekord, którego indeks nie opisuje, jest pokazywany bez znaczników `NULL`, więc zero może być wtedy polem `NULL`. `write` i `append` odmawiają, bo dopisany rekord dostałby znaczniki innego rekordu. Zapis przywraca `purge`, które usuwa wszystkie rekordy, albo odtworzenie właściwego `.meta` z kopii.

Dla strumienia w pamięci (`VOLATILE`, `STORAGE MEMORY`) ostrzeżenia nie ma, bo na dysku zostaje po nim tylko `.desc`. `size` podaje wtedy zero rekordów, a `meta` wypisuje `meta file not found`. Wydania do 0.1.17 włącznie zostawiają także `.meta`, który można obejrzeć poleceniem `meta`; w 0.1.17 dopisywanie do takiego magazynu wymaga `purge`.

Wydania do 0.1.16 włącznie nie porównują tych liczb: bez ostrzeżenia pokazują `NULL` jako zero i przyjmują zapis.

---

## Przeglądanie zawartości

| Polecenie | Opis                                                                     |
| --------- | ------------------------------------------------------------------------ |
| `list N`  | Wypisz N pierwszych rekordów (od początku), jeden wiersz = jeden rekord. |
| `rlist N` | Jak `list`, ale odczytuje od końca pliku.                                |
| `print`   | Wypisz bieżący payload w formacie wieloliniowym.                         |
| `printt`  | Wypisz bieżący payload w jednym wierszu.                                 |
| `size`    | Wypisz liczbę rekordów i rozmiar jednego rekordu w bajtach.              |
| `dump`    | Wypisz surowe bajty bieżącego payload w formacie hex.                    |
| `desc`    | Wypisz schemat pól otwartego artefaktu (wieloliniowy).                   |
| `descc`   | Wypisz schemat w jednym wierszu (compact).                               |

---

## Edycja payload

| Polecenie          | Opis                                                                               |
| ------------------ | ---------------------------------------------------------------------------------- |
| `set pole wartość` | Ustaw pole o podanej nazwie w buforze payload. Pole tablicowe wymaga wartości wszystkich elementów, np. `set v 8 9 10`. |
| `setpos N wartość` | Ustaw element o pozycji N w buforze payload.                                       |
| `getpos N`         | Wypisz wartość elementu o pozycji N z bieżącego payload, zawsze dziesiętnie.       |
| `input`            | Ustaw wszystkie pola naraz: `input pole wartość pole wartość ...`. Każde pole podaj dokładnie raz, w dowolnej kolejności; tablica z kompletem wartości to jedno pole. Kolejne pary mogą stać w następnych liniach. Bufor zmienia się dopiero wtedy, gdy wszystkie są poprawne. |
| `status`           | Wypisz stan payload: `clean`, `fetched`, `changed`, `stored`, `error`.                      |
| `hex` / `dec`      | Przełącz format wejścia/wyjścia pól `BYTE`, `INTEGER`, `UINT` i `RATIONAL` między szesnastkowym a dziesiętnym. Numery rekordów i pozycje są zawsze dziesiętne. |

Pozycja to numer elementu w rekordzie, liczony od 0. Pole tablicowe zajmuje tyle pozycji, ile ma elementów, a `STRING` jedną. W schemacie `{ INTEGER a INTEGER v[3] STRING s[8] INTEGER z }` pole `a` ma pozycję 0, elementy `v` pozycje 1-3, `s` pozycję 4, a `z` pozycję 5.

### Zapis wartości

Wartość jest jednym słowem w zapisie typu pola i musi mieścić się w jego zakresie. Reguła jest wspólna dla `set`, `setpos` i `input`.

| Typ pola | Poprawny zapis | Przykłady odrzucane |
| --- | --- | --- |
| `BYTE`, `INTEGER`, `UINT` | Liczba całkowita, np. `-7`. Po `hex` szesnastkowa, także z przedrostkiem, np. `0x1F`. | `1.5`, `12abc`, `256` dla `BYTE`, `-1` dla `UINT` |
| `RATIONAL` | `licznik/mianownik`, np. `-3/4`. Po `hex` obie liczby są szesnastkowe. | `5`, `1/0` |
| `FLOAT`, `DOUBLE` | Liczba dziesiętna z kropką lub wykładnikiem, np. `1.5` albo `2e-3`. | `1,5`, `nan`, `inf`, `1e39` dla `FLOAT` |
| `STRING` | Słowo bez spacji. Znaki ponad długość pola są pomijane. | brak |

W wydaniach do 0.1.16 włącznie `setpos` ustawia tylko pola `BYTE`, `INTEGER`, `DOUBLE` i `STRING`, a `getpos` nie wypisuje pól `UINT` i `RATIONAL`. Pozycja spoza rekordu albo stojąca za polem tablicowym może tam zakończyć program komunikatem `FATAL: descriptor: no field named ''`.

---

## Metadane null (`.meta`)

| Polecenie | Opis                                                                                                             |
| --------- | ---------------------------------------------------------------------------------------------------------------- |
| `meta`    | Wypisz indeks null i przerw w transmisji z pliku `.meta` - opisowo (segmenty z liczbą rekordów i wzorcem null).  |
| `metaraw` | Wypisz surową strukturę binarną pliku `.meta` - każdy wpis RLE z polami `count`, `gap`, `bitsetHex`.             |

`meta` wyświetli segmenty z informacją o brakach (`null`) i przerwach w transmisji (`gap`). `metaraw` pokaże surową strukturę binarną pliku `.meta`.

---

## Pozostałe polecenia

| Polecenie            | Opis                                                                                     |
| -------------------- | ---------------------------------------------------------------------------------------- |
| `rox`                | Przełącz usuwanie przy wyjściu: pierwsze `rox` po `open` je włącza, drugie wyłącza. Usuwane i zachowywane są te same pliki co przy `quitdrop`. |
| `cap N`              | Ustaw pojemność bufora cofania (backread) dla urządzeń strumiennych, od 0 do 65536.      |
| `dropfile f1 f2 … }` | Usuń wymienione pliki. Listę kończy `}` w tej samej linii, oddzielone spacją; bez niego `dropfile` niczego nie usuwa. |
| `echo tekst`         | Wypisz tekst na terminal (przydatne w skryptach).                                        |
| `system polecenie`   | Wywołaj polecenie powłoki.                                                               |
| `#` lub `rem`        | Linia komentarza (ignorowana). `#` nie wypisuje nawet promptu.                           |

Po `storage db` nazwa względna w `dropfile` oznacza plik w magazynie: `dropfile inputdb }` usuwa `db/inputdb`. Jeżeli nazwa zaczyna się od katalogu magazynu, katalog nie jest dodawany drugi raz, więc `dropfile db/x }` usuwa `db/x`. Polecenie `open` tak nie działa: `open db/x` otwiera `db/db/x`. Ścieżka bezwzględna oznacza dokładnie wskazany plik.

Wydania do 0.1.18 włącznie usuwają plik z katalogu bieżącego, gdy jego nazwa zawiera nazwę magazynu: przy `storage db` polecenie `dropfile inputdb }` kasuje tam `./inputdb`. Podawaj w nich nazwę z katalogiem magazynu, np. `dropfile db/inputdb }`.

W wydaniach do 0.1.16 włącznie pierwsze `rox` w sesji nie włącza usuwania, a `rox` i `quitdrop` zostawiają plik `.shadow` i segmenty `RETENTION`. Nowy artefakt o tej samej nazwie odczytuje wtedy stare wartości. Przed ponownym użyciem nazwy usuń te pliki ręcznie.

---

## Komunikaty i kody wyjścia

Kod wyjścia mówi tylko, czy sesja się rozpoczęła. Wartości podano dla Linuksa.

| Komunikat | Kod | Przyczyna i działanie |
| --- | --- | --- |
| `xretractor is running (...) - stop it before using xtrdb.` | `1` | Działa instancja silnika. Zatrzymaj ją lub poczekaj na jej zakończenie; nawias podaje plik blokady albo PID i nazwę. |
| `cannot verify whether xretractor is running (lock ...: ...) - refusing to use xtrdb.` | `1` | Pliku blokady nie da się sprawdzić, np. z braku prawa odczytu. Uruchom narzędzie z konta, które ma do niego dostęp. |
| `ERROR: ...`, `Configuration error: ...` | `1` | Uszkodzony plik TOML albo niepoprawny wpis `storage.ref_dirs`. |
| `unrecognised option '...'` | `EINTR` (`4`) | Nieznana opcja wywołania. |
| `Descriptor not found: ...`, `Descriptor does not parse: ...` | `0` | `--storagemap` nie znalazło pliku `.desc` albo nie potrafi go odczytać. |

Po rozpoczęciu sesji błąd polecenia nie kończy programu ani nie zmienia kodu wyjścia, który pozostaje równy `0`. Skrypt musi więc sprawdzać treść wyjścia i wynik `status`. Komunikaty trafiają na stdout, poza ostrzeżeniem o niezgodnym indeksie, które trafia na `stderr`.

| Komunikat polecenia | Przyczyna | Co zrobić |
| --- | --- | --- |
| `unconnected` | Polecenie wymaga otwartego magazynu, a żaden nie jest otwarty. | Wykonaj `open`. W skrypcie szukaj wcześniejszej odmowy `open: ...`, bo po niej każde kolejne polecenie odpowiada w ten sposób. |
| `?` | Nieznane polecenie. Pojawia się też, gdy schemat podano dla magazynu, który ma już `.desc`: słowa schematu są wtedy traktowane jak polecenia. | Sprawdź pisownię; dla istniejącego magazynu użyj samego `open nazwa`. |
| `<polecenie>: missing ...` | W linii polecenia zabrakło argumentu, np. `set: missing BYTE value` albo `read: missing record number`. | Dopisz argument w tej samej linii. |
| `<polecenie>: '...' is not a valid ...` | Słowo nie jest liczbą dziesiętną (`record number`, `number of records`, `capacity`, `position`) albo wartością typu pola (`BYTE value`). | Popraw argument; reguły opisuje [zapis wartości](#zapis-wartości). |
| `set: unknown field '...'`, `input: unknown field '...'` | Schemat nie ma pola o tej nazwie. | Sprawdź nazwy poleceniem `desc`. |
| `input: field '...' given twice` | To samo pole podano w jednym `input` drugi raz. | Podaj każde pole raz. Jeśli schemat ma dwa pola o tej samej nazwie, użyj `setpos`. |
| `setpos: position N is out of range - the record has M element(s), counted from 0` | Pozycja wykracza poza rekord. To samo dotyczy `getpos: ...`. | Policz elementy pól według `desc`; ostatni ma pozycję o jeden mniejszą od `M`. |
| `cap: capacity N is out of range 0..65536` | Pojemność bufora cofania spoza zakresu. | Podaj wartość z zakresu. |
| `dropfile: the list has to end with '}' on the same line - nothing removed` | W linii `dropfile` brakuje klamry zamykającej listę. | Dopisz `}` oddzielone spacją. |
| `dropfile: cannot remove '...': ...` | Pliku nie udało się usunąć, np. nazwa wskazuje niepusty katalog. Pozostałe pliki z listy zostały usunięte. | Sprawdź nazwę i prawa do katalogu. |
| `unrecognized or missing file:...` | W linii `open` zabrakło nazwy pliku. | Podaj nazwę przed klamrą schematu, w tej samej linii co `open`. |
| `open: no descriptor file for '...' and no schema - use: open ... { <schema> }` | Nie ma pliku `.desc` i nie podano schematu. | Sprawdź nazwę i katalog `storage`. Dla zrzutu DUMP podaj schemat w klamrach. |
| `open: schema for '...' is not closed with '}'` | Wejście skończyło się przed końcem schematu. | Dopisz `}` oddzielone spacją. |
| `invalid schema:...` | Schemat zawiera błąd; wcześniejszy komunikat `Syntax error @Descriptor` wskazuje miejsce. | Popraw typ lub nazwę pola, np. `INTEGER a`. |
| `open: descriptor parse failed in '...': ...`, `open: storage: empty descriptor file: ...` | Plik `.desc` jest uszkodzony, pusty albo nie zawiera pól. | Przywróć go z kopii. Schemat w klamrach nie zastąpi istniejącego `.desc`. |
| `open: storage: unsupported storage type '...' - expected one of ...` | Nazwa podana w `policy` albo w polu `TYPE` nie jest znanym profilem. | Użyj jednej z nazw wymienionych w komunikacie. |
| `open: cannot open output file '...': ...` | Magazyn wynikowy jest otwierany do zapisu, także gdy chcesz go tylko przejrzeć. `Permission denied` oznacza brak prawa zapisu, a `Too many levels of symbolic links` dowiązanie w miejscu pliku danych. | Pracuj na kopii plików, do której masz prawo zapisu. Dowiązanie zastąp zwykłym plikiem. |
| `open: Bitset size ... exceeds remaining buffer (... bytes) in ...` | Plik `.meta` zawiera uszkodzony wpis. | Przywróć `.meta` z kopii. Nie usuwaj go: `open` utworzy pusty indeks, a informacja o wartościach `NULL` i przerwach przepadnie. |
| `warning: '...' holds N record(s), but its index '...' describes M; ...` | Plik `.meta` opisuje inną liczbę rekordów niż plik danych. | Odczyt jest możliwy, ale znaczniki `NULL` mogą być błędne. Przywróć `.meta` z kopii; patrz [indeks niezgodny z danymi](#indeks-meta-niezgodny-z-danymi). |
| `append: storage: '...' holds N record(s), ...; purge the storage to write again` | Zapis do magazynu z niezgodnym indeksem. To samo dotyczy `write: ...`. | Przywróć `.meta` z kopii albo wykonaj `purge`, jeśli rekordy nie są już potrzebne. |
| `append: storage: '...' is a rotation archive, which is read-only`, `rox: a rotation archive is read-only` | Zmiana archiwum `.old<N>`. To samo dotyczy `write: ...`, `purge: ...` i `quitdrop`. | Aby zmienić dane, skopiuj pliki archiwum pod nazwy bez `.old<N>`. |
| `open: cannot open output file '....old<N>': No such file or directory`, `open: groupFile: no retention segments of archive '...'` | Nie ma archiwum o tym numerze. | Listę archiwów pokazuje `xtrdb -s nazwa`. |
| `open: storage: '...' cannot be opened - a ... stream has no rotation archives` | Strumienie `VOLATILE` i źródła deklarowane nie podlegają rotacji. | Otwórz strumień pod jego nazwą, bez `.old<N>`. |
| `meta file not found: ...` | Magazyn nie ma pliku `.meta`. Dla źródła deklarowanego i strumienia w pamięci to stan poprawny. | Dla magazynu wynikowego sprawdź katalog `storage` i kompletność skopiowanych plików. |
| `warning: unexpected meta payload alignment`, `truncated entry at index: ...` | `metaraw` znalazło na końcu pliku `.meta` niepełny wpis, zwykle po przerwanym zapisie. | Wcześniejsze wpisy są poprawne i nadal używane. Porównaj liczbę rekordów z `meta` i `size`. |
| `record out of range - read command`, `record out of range - list command`, `record out of range - Check append command.` | Indeks jest ujemny albo wykracza poza liczbę rekordów. | Sprawdź `size`. Nowy rekord dopisuje `append`, nie `write`. |
| `read: storage::read: cannot read directly from a declared (DEVICE/TEXTSOURCE) storage` | Źródła deklarowanego nie można czytać od wskazanej pozycji. | Powtarzaj `rread 0`. |
| `read: ... (result=34: Numerical result out of range)` | Pierścień `MEMORY` nie przechowuje już tego rekordu. To samo dotyczy `write: ...`. | Wybierz nowszy indeks albo większe `RETMEMORY` w schemacie. |
| `append: read-only storage`, `purge: ... (result=95: Operation not supported)` | Źródło deklarowane jest tylko do odczytu. | Zmień dane po stronie producenta lub pracuj na osobnym magazynie. |
| `system command error: ...` | Polecenie powłoki zakończyło się niepowodzeniem. Liczba jest statusem funkcji `system(3)`: kod wyjścia `1` jest pokazywany jako `256`. | Uruchom polecenie bezpośrednio w powłoce. |

---

## Przykłady użycia

### Podgląd artefaktu

```
$ xtrdb
.storage temp
.open str1
.size
.list 10
.quit
```

### Odczyt pliku DUMP bez deskryptora

Pliki zrzutu tworzone przez `DO DUMP` nie mają pliku `.desc` - schemat należy podać ręcznie:

```
$ xtrdb
.open wyniki_alarm_dump.tmp { INTEGER wartosc }
.size
.list 6
.quit
```

Zrzut nie ma też pliku `.meta`, więc polecenia `meta` i `metaraw` nie mają w nim czego pokazać, a `open` wypisuje [ostrzeżenie o niezgodnym indeksie](#indeks-meta-niezgodny-z-danymi). Znaczy to, że wypisane wartości są wszystkim, co plik niesie: zero w zrzucie może być prawdziwym zerem, polem `NULL` albo rekordem, którego silnik nie miał, a przerwa w transmisji nie ma tam żadnego znacznika. Kontrakt zrzutu opisuje [Realizacja alarmowania](../../realizacja-zapytan/realizacja-alarowania.md#kontrakt-zrzutu-same-wartości-bez-null-i-bez-przerw).

### Skrypt wsadowy

```bash
xtrdb noprompt << 'EOF'
storage /var/retractor
open sensor_dump.tmp { INTEGER a FLOAT b }
list 20
quit
EOF
```

### Inspekcja metadanych null

```
.open str1
.meta
.metaraw
```
