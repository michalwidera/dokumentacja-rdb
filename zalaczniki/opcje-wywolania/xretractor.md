# xretractor

Program `xretractor` jest podstawowym procesem systemu RetractorDB. Kompiluje pliki z zapytaniami RQL i realizuje plan przetwarzania danych. Przygotowany jest do uruchomienia autonomicznego jako proces demona systemd.

## Tryby pracy

`xretractor` uruchamia się w jednym z dwóch trybów:

| Tryb                     | Opis                                                                  |
| ------------------------ | --------------------------------------------------------------------- |
| **Przetwarzania**        | Domyślny - kompiluje zapytania i uruchamia pętlę realizacji zapytań   |
| **Tylko kompilacja** `-c` | Kompiluje zapytania bez uruchamiania pętli; umożliwia wizualizację planu |

Wywołanie `-h` pokazuje inną listę opcji w zależności od trybu - skróty opcji się nakładają, dlatego należy zwrócić uwagę, w którym trybie dana opcja funkcjonuje.

---

## Tryb przetwarzania (domyślny)

```
$ xretractor -h
xretractor - compiler & data processing tool.

Usage: xretractor queryfile [option]

Available options:
  -h [ --help ]               Show program options
  -b [ --build-info ]         show optimizer build configuration
  -c [ --onlycompile ]        compile only mode
  -q [ --queryfile ] arg      query set file
  -r [ --quiet ]              no output on screen, skip presenter
  -s [ --status ]             check service status
  -o [ --cleanup ]            remove leftovers of dead instances and exit
  -v [ --verbose ]            verbose mode (show stream params)
  -x [ --xqrywait ]           wait with processing for first query
  -n [ --name ] arg           instance name; own IPC area and lock
  -a [ --autoname ]           generate a docker-style instance name
  -k [ --noanykey ]           do not wait for any key to terminate
  -j [ --service ]            service mode: log to stderr (journald)
  -t [ --realtime ]           enable real-time scheduling
  -f [ --no-clock ]           offline mode: compute slots without waiting
  -u [ --until-eof ]          forces one-shot all sources
  -g [ --config ] arg         config file (TOML); overrides search
  -m [ --llimitqry ] arg (=0) loop iteration limit, 0 - no limit
```

### Opcje trybu przetwarzania

| Opcja | Znaczenie |
| ----- | --------- |
| `help` | Wyświetlenie tekstu podpowiedzi. Lista różni się w zależności od trybu (z `-c` lub bez). |
| `build-info` | Wypisuje konfigurację optymalizatora, z jaką zbudowano binarkę (flagi `RDB_OPT_*` oraz `RDB_BENCH_PROBE`), i kończy działanie bez uruchamiania silnika. Obsługiwana przed wczytaniem i walidacją pliku konfiguracyjnego, więc działa także na hoście z niepoprawnym `storage.dir`. Wynik jest stabilny i przeznaczony do przetwarzania automatycznego - korzystają z niego `scripts/buildrdb.sh` oraz test `it_optimizer_ablation-build-info`. Szczegóły w załączniku o budowaniu produkcyjnym i wariantach diagnostycznych. |
| `onlycompile` | Przełączenie narzędzia w tryb „tylko kompilacja". Pętla realizacji zapytań nie jest uruchamiana. |
| `queryfile` | Nazwa pliku z zapytaniami do kompilacji i uruchomienia. |
| `quiet` | Pominięcie wyświetlania wyników na ekranie. Przetwarzanie działa normalnie, ale prezenter wyników nie jest uruchamiany. |
| `status` | Sprawdzenie blokady instancji wskazanej przez `--name`, `RDB_NAMESPACE` albo historyczną pustą nazwę. Wynik `Running` oznacza, że inny proces utrzymuje tę samą tożsamość. |
| `cleanup` | Usuwa rozpoznane pozostałości martwych instancji i kończy działanie bez uruchamiania planu. Dostępny także jako `-o`. Chroni zasoby żywych właścicieli; zakres i ograniczenia opisano poniżej. |
| `verbose` | Wyświetla parametry strumieni oraz dodaje na `stderr` komunikat o strumieniach rosnących bez ograniczenia na dysku i ostrzeżenia o deklaracjach w przestarzałej formie `DECLARE ... FILE` (jedno na deklarację, z wierszem planu i wybranym słowem `BINFILE`, `TEXTFILE` albo `DEVICE`). Bez tej opcji ostrzeżeń o formie przestarzałej nie ma. Osobny wpis w dzienniku zależy od poziomu logowania. |
| `xqrywait` | Kompiluje zapytania i wstrzymuje pętlę przetwarzania do zakończenia obsługi pierwszego polecenia klienta. Przy odbiorze przez `xqry` i ograniczonym przebiegu `-m N` zapobiega przetworzeniu całego budżetu przed podłączeniem klienta. `xqry --select` najpierw rejestruje subskrypcję, więc jej kolejka istnieje przed odblokowaniem pętli. Bramkę zwalnia jednak każde obsłużone polecenie, także `--hello` albo `--dir` innego klienta; nie oznacza to gotowości wszystkich odbiorców. Sygnał zatrzymania przerywa czekanie bez wykonania kroku zerowego. Przy analizie plików po zakończeniu przebiegu `-x` nie jest potrzebne. |
| `name arg` | Nadaje instancji stałą nazwę. Nazwa wybiera osobny plik blokady i obszar IPC oraz pozwala kierować polecenia przez `xqry --server`. Dopuszczalne są najwyżej 32 znaki: małe litery, cyfry, `_` i `-`, przy czym pierwszy znak musi być literą. |
| `autoname` | Generuje nazwę instancji w stylu nazw kontenerów i wypisuje ją przy starcie. Wzajemnie wyklucza się z `--name`. |
| `noanykey` | Wyłącza przerywanie pętli przetwarzania dowolnym klawiszem. Dodatni limit `--llimitqry N` również wyłącza to przerywanie, nawet bez `--noanykey`. Klawisz zatrzymuje przebieg bez limitu, jeśli nie podano tej opcji. Ctrl+C nadal zatrzymuje proces. |
| `service` | Tryb usługowy: dziennik trafia na `stderr` (przechwytywany przez journald), bez pliku dziennika w katalogu tymczasowym, bez własnego znacznika czasu i bez kodów ANSI. Tryb można włączyć również zmienną środowiskową `XRETRACTOR_SERVICE` o dowolnej wartości poza pustą i `0` - wygodne w jednostce systemd przez `Environment=`. |
| `realtime` | Włącza szeregowanie czasu rzeczywistego wątku przetwarzającego: `SCHED_FIFO`, `mlockall` oraz przeniesienie wątku komunikacyjnego poza rdzenie przypisane wątkowi przetwarzającemu. Harmonogramu slotów nie zmienia: sen do terminu liczonego od stałej kotwicy obowiązuje w każdym trybie taktowanym (patrz [Harmonogram slotów](../../realizacja-zapytan/algorytm-przegladu-drzewa-zapytan.md#harmonogram-slotów)). Wymaga uprawnień `CAP_SYS_NICE` i `CAP_IPC_LOCK` (lub root); bez nich wypisuje raport zgodności i pracuje bez tych ustawień. Zalecane w środowisku produkcyjnym przy wymogu deterministycznego czasu reakcji. |
| `no-clock` | Tryb offline: zachowuje racjonalną oś czasu, indeksy logiczne, początki i ogony planu, ale pomija oczekiwanie na zegar ścienny. Termin `TIMEOUT` każdego źródła `DEVICE` wynosi wtedy 0. Nie może być łączony z `--realtime`. |
| `until-eof` | Mimo skrótowego opisu w `-h` (`forces one-shot all sources`), wymusza tryb `ONESHOT` wyłącznie na deklarowanych źródłach bez [`LOOP`](../../konstrukcja-jezyka-zapytan/polecenie-declare-opcje-odczytu.md#loop) (zarówno w planie startowym, jak i w deklaracjach ad hoc) i kończy przebieg, gdy pierwsze z nich wyczerpie dane. Deklaracje z `LOOP` nadal zawijają plik i nie kończą przebiegu; gdy wszystkie źródła planu mają `LOOP`, `-u` nie ma czego wyczerpać i przebieg trwa do limitu `-m`, zatrzymania procesu albo horyzontu osi czasu. Bez `-u` nadal działa jawne `ONESHOT` w RQL (po wyczerpaniu emituje rekordy `NULL` bez kończenia procesu). Dla źródła `DEVICE` (które nie przyjmuje `LOOP`) wyczerpaniem jest pierwszy koniec danych po otrzymaniu co najmniej jednego bajtu, czyli odejście pisarza po wysłaniu danych; przy `-u` wyczerpanie jest sprawdzane przed slotem, więc rekord `NULL` zza końca danych nie trafia do żadnego strumienia. |
| `config` | Ścieżka do pliku konfiguracyjnego w formacie TOML. Pomija standardową kolejność wyszukiwania (`/etc/retractor/retractor.toml`, następnie `$XDG_CONFIG_HOME/retractor/retractor.toml` lub `~/.config/retractor/retractor.toml`). Brak plików w tych lokalizacjach pozwala użyć ustawień domyślnych; brak pliku wskazanego jawnie przez `--config` jest błędem. |
| `llimitqry` | Ogranicza liczbę iteracji w pętli realizacji zapytań. Wartość `0` oznacza brak limitu. |

### Wiele instancji

Różne nazwane instancje mogą działać równocześnie:

```bash
xretractor pomiary.rql --name pomiary --noanykey &
xretractor diagnostyka.rql --name diagnostyka --noanykey &
xqry --bus
```

Każda otrzymuje własną blokadę i zestaw obiektów IPC. Wspólna magistrala odrzuca jednak plan, który koliduje z żywą instancją nazwą strumienia, zapisywanym plikiem magazynu albo plikiem licznika dyrektywy `ROTATION`. Kontrola odbywa się przed usuwaniem artefaktów. Brak `--name` zachowuje historyczną instancję bezimienną. Po sprawdzeniu wyłączności trybu usługowego instancja o tej samej nazwie co żywy wpis magistrali, w tym druga bezimienna, jest odrzucana kodem `ENOLCK` (`37` na Linuksie) również wtedy, gdy jej plik blokady usunięto z katalogu tymczasowego.

Tryb usługowy stanowi osobną gwarancję: w każdej przestrzeni `RDB_NAMESPACE` może działać dokładnie jedna instancja usługowa, w domyślnej przestrzeni nazwana `service`. Szczegóły zawiera rozdział [Wiele instancji i magistrala](../../architektura-systemu-przetwarzania-danych/wiele-instancji-i-magistrala.md).

Plik blokady instancji musi być zwykłym plikiem z jedną nazwą, należącym do konta, które uruchamia instancję. Dowiązanie symboliczne (także wiszące), drugie twarde dowiązanie, katalog albo FIFO pod tą ścieżką oraz plik innego konta - również przy instancji uruchomionej jako root - zatrzymują start bez zmiany zawartości wskazanego pliku. Komunikat na `stderr`, widoczny także w Release, podaje ścieżkę i przyczynę, a kod wyjścia `5` (`EIO`) odróżnia tę odmowę od zajętej tożsamości (`ENOLCK`, `37` na Linuksie, komunikat `is already running`). Pozostałości innego konta po awarii instancja nie przejmuje, a `--cleanup` jej nie usuwa; usuwa ją ręcznie operator z uprawnieniami do katalogu blokad. Odczyt blokad obecności i tożsamości IPC innych kont pozostaje dozwolony.

### Sprzątanie pozostałości

```bash
xretractor --cleanup
```

Polecenie nie uruchamia planu. Próbuje zająć blokady rozpoznanych zasobów i usuwa wyłącznie te, których nie utrzymuje żywy właściciel. Ten sam mechanizm działa przy wyjściu instancji.

| Zakres | Działanie |
| --- | --- |
| Pliki blokad instancji | Przegląd katalogu `paths.lock_dir` wybranego konfiguracją, domyślnie katalogu tymczasowego procesu. |
| Tożsamości IPC | Przegląd wspólnego `/tmp`; usunięcie porzuconej blokady oraz odpowiadającej jej kolejki poleceń i segmentu odpowiedzi. Obiekty instancji z żywym slotem w magistrali bieżącej przestrzeni pozostają. |
| Magistrala | Usunięcie segmentów bieżącej wersji `xrdbbus_v7`, których nikt nie trzyma blokadą obecności i w których żaden slot nie należy do żywej instancji. |

Zakres nie jest ograniczony do jednej instancji wskazanej przez `--name` ani jednej przestrzeni `RDB_NAMESPACE`. Dostęp do zasobów nadal podlega uprawnieniom systemu plików. Polecenie nie wylicza i nie usuwa kolejek odpowiedzi klientów; nie usuwa też segmentów v5 i starszych, które nie uczestniczą w protokole blokady obecności.

Wynik zawiera liczniki usuniętych blokad instancji, zestawów tożsamości IPC i segmentów, np.:

```text
Removed leftovers of dead instances: 1 instance lock(s), 1 IPC identity set(s), 1 bus segment(s).
```

Licznik zestawów IPC nie jest liczbą pojedynczych kolejek. Zakończenie polecenia nie dowodzi usunięcia zasobów spoza jego zakresu. Przy niestandardowym katalogu blokad należy wskazać właściwy TOML przez `--config`.

### Przetwarzanie wsadowe bez zegara

Najprostszy przebieg całego pliku bez ręcznego dobierania liczby iteracji ma postać:

```bash
xretractor query.rql --no-clock --until-eof --noanykey --quiet
```

`--no-clock` usuwa wyłącznie uśpienia. Nie zmienia kolejności slotów ani zawartości artefaktów, dlatego nadaje się do szybkiej weryfikacji po zakończeniu procesu. Może jednak wyprzedzić klienta `xqry`, więc nie jest właściwym trybem do obserwacji na żywo.

`--until-eof` (`-u`) wymusza tryb `ONESHOT` wyłącznie na deklarowanych źródłach bez [`LOOP`](../../konstrukcja-jezyka-zapytan/polecenie-declare-opcje-odczytu.md#loop) (w planie startowym i w deklaracjach ad hoc), dzięki czemu źródło plikowe (`BINFILE`, `TEXTFILE`) bez `LOOP` nie wraca na początek pliku. Koniec takiego pliku jest sprawdzany po przetworzeniu slotu, dokładnie przed rekordem, który musiałby już powstać ze syntetycznego `NULL` za końcem danych. Źródła plikowe z `LOOP` nadal się zawijają i nie są liczone jako wyczerpane (np. jednorekordowe pliki współczynników filtru); jeśli wszystkie deklarowane źródła planu mają `LOOP`, `-u` nie ma czego wyczerpać i przebieg trwa do limitu `-m`, zatrzymania przez operatora (klawisz bez `-k` albo sygnał) lub do horyzontu osi czasu. Źródło `DEVICE` nie przyjmuje `LOOP` i jest czytane na początku slotu, więc jego wyczerpanie (pierwszy koniec danych po otrzymaniu co najmniej jednego bajtu) jest sprawdzane przed slotem - z tym samym skutkiem (rekord `NULL` zza końca danych nie trafia do żadnego strumienia). Przy wielu źródłach kończy pierwsze wyczerpane źródło bez `LOOP`, aby plan nie kontynuował obliczeń z brakującym wejściem. Bez `-u` pliki bez `ONESHOT` zawijają się po końcu danych, natomiast jawne `ONESHOT` nadal obowiązuje (emituje rekordy `NULL` po wyczerpaniu bez kończenia procesu). Opcję `-u` można łączyć z `-m N`; działa warunek, który wystąpi wcześniej.

Brak deklarowanego źródła, brak prawa odczytu lub nieudane otwarcie kończy wykonanie błędem środowiska K4 i kodem `EIO` (`5` na Linuksie). Dotyczy to `TEXTFILE`, `BINFILE` i `DEVICE`, także bez `-u`. Komunikat wskazuje strumień, ścieżkę i przyczynę. Kontrola przed startem pozostawia poprzednie wyniki bez zmian; tryb `-c` nie wymaga dostępnego wejścia. Szczegóły: [kontrola źródeł](../../konstrukcja-jezyka-zapytan/polecenie-declare.md#kontrola-rodzaju-pliku).

> **⚠️ Ostrzeżenie** Skróty zależą od trybu. W wykonaniu `-f` oznacza `--no-clock`, a `-u` oznacza `--until-eof`. Przy `-c` te same litery oznaczają odpowiednio `--fields` i `--rules` oraz nie uruchamiają przetwarzania.

> **_NOTE:_** Równoważność wykonania taktowanego i offline sprawdza `noclock_offline`, a zatrzymanie na pierwszym końcu danych, kontrolę zawijania i wyjątek `LOOP` sprawdza `untileof_stop`.

---

## Tryb tylko kompilacja (`-c`)

```
$ xretractor -h -c
xretractor - compiler & data processing tool.

Usage: xretractor -c queryfile [option]

Available options:
  -h [ --help ]          show help options
  -b [ --build-info ]    show optimizer build configuration
  -c [ --onlycompile ]   compile only mode
  -q [ --queryfile ] arg query set file
  -r [ --quiet ]         no output on screen, skip presenter
  -v [ --verbose ]       verbose mode (show stream params)
  -d [ --dot ]           create dot output
  -m [ --csv ]           create csv output
  -f [ --fields ]        show fields in dot file
  -t [ --tags ]          show tags in dot file
  -s [ --streamprogs ]   show stream programs in dot file
  -u [ --rules ]         show rules in dot file
  -i [ --hideruleprog ]  hide rule program in rules (-u) output
  -p [ --transparent ]   make dot background transparent
  -w [ --diagram ] arg   create diagram output
  -z [ --shmbudget ]     show shared memory budget of the compiled plan
  -H [ --horizon ]       show the time horizon of the compiled plan
  -g [ --config ] arg    config file (TOML); overrides search
```

W tym trybie dostępne są opcje tworzenia diagramów i zrzutów diagnostycznych opisywanych szerzej w opracowaniu. `-v` jest dostępne również przy kompilacji bez uruchamiania planu.

### Opcje wizualizacji i diagnostyki

| Opcja | Znaczenie    |
| ----- | ------------ |
| `help` | Wyświetlenie tekstu podpowiedzi (identycznie jak w trybie przetwarzania, lista różni się w zależności od trybu). |
| `build-info` | Znaczenie identyczne jak w trybie przetwarzania - wypisuje konfigurację optymalizatora i kończy działanie. Flaga `-c` nie ma na wynik wpływu; opcja jest dostępna w obu trybach, aby zrzut konfiguracji dał się pobrać niezależnie od sposobu wywołania. |
| `onlycompile` | Włączony - w tej tabeli opisano opcje obowiązujące przy aktywnej fladze `-c`. |
| `queryfile` | Nazwa pliku z zapytaniami do kompilacji. |
| `quiet` | Testowanie samego procesu kompilacji bez prezentowania wyników. Pozostałe opcje prezentacji nie są uruchamiane. Opcja dołączona na potrzeby rozwojowe. |
| `dot` | Tworzy plik tekstowy w formacie DOT opisujący hierarchiczne struktury wytworzone przez kompilator. Plik można przekazać do narzędzia Graphviz w celu wygenerowania graficznego opisu zależności. |
| `csv` | Eksportuje hierarchiczne struktury danych do pliku CSV (wartości oddzielone przecinkami). |
| `fields` | Dołącza do wykresu DOT pola i ich typy dla każdego strumienia danych. |
| `tags` | Dołącza do wykresu DOT programy wewnętrznego języka systemu, które tworzą pola poszczególnych zapytań. Musi być wywołana razem z `fields` - wizualnie łączy pola z ich programami. |
| `streamprogs` | Dołącza do wykresu DOT programy algebry strumieniowej tworzące poszczególne strumienie zapytań. |
| `rules` | Dołącza reguły alarmowania do wykresu. |
| `hideruleprog` | Ukrywa programy opisujące warunki alarmowania (używane razem z `rules`). |
| `transparent` | Generuje wykres z przezroczystym tłem. |
| `diagram` | Generuje diagramy kulkowe. Argument `typ[:ilość_cykli]`: `0` wyłącza siatkę czasu, `1` ją włącza; dodatnia całkowita liczba cykli domyślnie wynosi `1`. Cały argument musi być poprawną liczbą lub parą liczb; błędny typ, pusta część po dwukropku i niedodatnia liczba cykli dają błąd argumentu. Pusty plan i liczba cykli powodująca przepełnienie siatki również są odrzucane. |
| `shmbudget` | Raportuje stałą rezerwację IPC, pojemność i wolne miejsce systemu plików `shm_open` (zwykle `/dev/shm`) oraz koszt jednej kolejki klienta dla każdej delty planu. Pozwala oszacować liczbę równoczesnych subskrypcji przed uruchomieniem serwera. |
| `horizon` | `-H` dopisuje na stdout horyzont w sekundach, czas w formacie czytelnym dla człowieka oraz nazwę i interwał najszybszego strumienia. Działa także z `-r`, wtedy bez wydruku planu. Połączenia z `-d`, `-m` i `-w` są odrzucane. Brak reprezentowalnej wspólnej podstawy czasu daje błąd. |
| `config` | Wskazuje jawny plik TOML także w trybie `-c`; ustawienia retencji i budżetu historii obowiązują podczas kompilacji. |

---

## Odmowy argumentów wywołania

Poniższe odmowy zapadają przed startem przetwarzania: nie zmieniają plików magazynu ani działających instancji. Komunikaty oznaczone „stdout” trafiają na standardowe wyjście, pozostałe na `stderr`. Wartości kodów dotyczą Linuksa.

| Komunikat | Kod | Przyczyna i poprawka |
| --- | --- | --- |
| `fatal error: --realtime and --no-clock are mutually exclusive` (stdout) | `EPERM` (`1`) | Tryb czasu rzeczywistego wymaga zegara, a `--no-clock` go wyłącza. Wybierz jedną opcję. |
| `--autoname and --name are mutually exclusive` | `EINVAL` (`22`) | Nazwa jest albo podana, albo losowana. Usuń jedną z opcji. |
| `invalid instance name '...': expected [a-z][a-z0-9_-]{0,31}` | `EINVAL` (`22`) | Nazwa z `--name` musi zaczynać się małą literą i mieć najwyżej 32 znaki: małe litery, cyfry, `_` i `-`. |
| `invalid RDB_NAMESPACE value '...': expected [a-z][a-z0-9_-]{0,31}` | `EINVAL` (`22`) | Zmienna środowiskowa podlega tym samym regułom co nazwa. Popraw ją albo usuń; `xqry` odmawia tak samo. |
| `fatal error: no input file` (stdout) | `EPERM` (`1`) | `-c` nie dostało pliku zapytań. Bez `-c` taki start jest poprawny i daje instancję bezczynną. |
| `fatal error: file ... does not exist.` (stdout) | `EPERM` (`1`) | Podany plik zapytań nie istnieje. Ścieżka względna zależy od katalogu roboczego procesu. |
| `fatal error: no queries to process` (stdout) | `EPERM` (`1`) | Plik podany z `-c` nie zawiera żadnej instrukcji. |
| `Conflicting parameters.` i `Tags are referencing fields - when you set tags, leave field in dots` | `EINVAL` (`22`) | `--tags` wymaga `--fields`. Dopisz `-f`. |
| `fatal error: --horizon cannot be combined with -d, -m or -w` | `EPERM` (`1`) | Raport horyzontu nie łączy się z wydrukiem DOT, CSV ani diagramem. Uruchom program osobno. |
| `Diagram grid type not specified.`, `Diagram grid type is invalid.`, `Diagram cycle count is invalid.` | `EINVAL` (`22`) | Argument `--diagram` ma postać `typ[:liczba_cykli]`: typ `0` albo `1`, liczba cykli dodatnia. |
| `unrecognised option '...'`, `the required argument for option '...' is missing` | `EINTR` (`4`) | Nieznana opcja lub brak jej wartości. Zestaw opcji zależy od trybu: porównaj `xretractor -h` i `xretractor -h -c`. |

---

## Plik konfiguracyjny (TOML)

Opcja `--config` (skrót `-g`) wskazuje plik konfiguracyjny także przy `-c`; bez niej program przeszukuje warstwowo poniższe lokalizacje, w podanej kolejności, a każda kolejna warstwa nadpisuje klucze poprzedniej:

1. `/etc/retractor/retractor.toml` - warstwa systemowa,
2. tylko na macOS: `/usr/local/etc/retractor/retractor.toml`, a potem `/opt/homebrew/etc/retractor/retractor.toml` - warstwy systemowe w prefiksach instalacji,
3. `$XDG_CONFIG_HOME/retractor/retractor.toml` (lub `~/.config/retractor/retractor.toml`) - warstwa użytkownika.

Brak wykrytych plików jest **stanem poprawnym** - program startuje z wartościami domyślnymi. Istniejący plik z błędną składnią TOML zatrzymuje start: program zwraca niezerowy kod wyjścia i raportuje błąd na poziomie ERROR z nazwą pliku oraz przyczyną, także w kompilacji Release. Każda wczytywana warstwa musi być poprawna, nawet jeśli kolejna nadpisałaby jej klucze. Przy jawnie podanej ścieżce (`--config`) błędem pozostaje również brak pliku. Ten sam loader konfiguracji jest używany przez `xqry` (opcja `--config` pod skrótem `-e`) i `xtrdb`; te programy również odmawiają pracy przy uszkodzonym pliku. Opcja `--help` działa w każdym z trzech programów niezależnie od konfiguracji; `xretractor` pokazuje wtedy błąd w linii `Config:` pomocy. Sekcje `[ipc]` i `[timing]` dotyczą silnika i klienta `xqry`.

| Klucz | Domyślnie | Znaczenie |
| ----- | --------- | --------- |
| `storage.dir` | _(brak)_ | Domyślny katalog artefaktów. Stosowany **tylko** gdy zestaw RQL nie zawiera dyrektywy `STORAGE` - RQL ma pierwszeństwo. Katalog musi istnieć i być zapisywalny, inaczej program kończy się błędem `Configuration error: storage.dir …`. |
| `storage.default_retention` | _(brak)_ | Para `[pojemność, segmenty]`, obie liczby całkowite z zakresu 1..2147483647. Nadaje ograniczoną retencję strumieniom plikowym `DEFAULT` i `DIRECT` bez własnego `RETENTION`, także substratom. Nie zmienia źródeł `DECLARE`, innych profili magazynu ani jawnej retencji. Niepoprawna wartość pozostawia retencję domyślną nieustawioną. |
| `storage.ref_dirs` | _(brak)_ | Czyta `xtrdb`. Lista bezwzględnych ścieżek istniejących katalogów, do których pole `REF` zachowanego `.desc` może przenieść zapisywalny plik danych. Bez klucza `REF` wzięty z `.desc` zapisuje i usuwa tylko w katalogu magazynu; odczyt źródeł `BINFILE`, `TEXTFILE` i `DEVICE` oraz `REF` z planu nie podlegają ograniczeniu. W `xretractor` `REF` zachowanego `.desc` musi być równy `REF` planu, więc klucz nie zmienia działania silnika. Niepoprawny wpis zatrzymuje start `xtrdb` błędem `Configuration error: storage.ref_dirs …`. |
| `sources.timeout_s` | _(brak, czyli 0)_ | Termin odczytu w sekundach dla źródeł `DEVICE` bez klauzuli `TIMEOUT` (→ [Odczyt źródła DEVICE i TIMEOUT](../../konstrukcja-jezyka-zapytan/polecenie-declare.md#odczyt-źródła-device-i-timeout)). Jawna klauzula w RQL wygrywa, także `TIMEOUT 0`. W trybie `--no-clock` termin wynosi 0. Nie zmienia `BINFILE`, `TEXTFILE` ani `timing.query_no_data_timeout_ms`. Wartość ujemna, nieliczbowa albo większa od 86400 kończy start błędem `Configuration error: sources.timeout_s …`. |
| `ipc.queue_buffer_seconds` | `10` | Głębokość kolejki IPC wyrażona w sekundach strumienia. Pojemność to `sekundy / interwał` zaokrąglone w górę do liczby całkowitej, co najmniej `ipc.min_queue_elements`. |
| `ipc.min_queue_elements` | `100` | Dolna granica pojemności kolejki, niezależna od interwału strumienia. |
| `ipc.client_response_max_fails` | `300` | Mnożnik budżetu czasu dla odpowiedzi `xqry`. Termin jest wyznaczany zegarem monotonicznym jako ta wartość razy interwał odpytywania (10 ms) i obejmuje zarówno oczekiwanie na miejsce w kolejce poleceń, jak i na odpowiedź. |
| `timing.horizon` | `"stop"` | Po osiągnięciu horyzontu `"stop"` kończy proces błędem, a `"restart"` rozpoczyna nową epokę planu. Inne wartości przywracają `"stop"` z ostrzeżeniem. Zobacz [Horyzont osi czasu](../../realizacja-zapytan/algorytm-przegladu-drzewa-zapytan.md#horyzont-osi-czasu). |
| `timing.server_startup_wait_s` | `30` | Maksymalny czas oczekiwania `xqry --wait-server` na gotowość serwera. |
| `timing.server_startup_poll_ms` | `100` | Interwał odpytywania podczas oczekiwania na start serwera. |
| `timing.query_no_data_timeout_ms` | `10000` | Czas bez nowego rekordu, po którym `xqry --select` kończy odbiór. Klient pyta wtedy serwer i rozróżnia brak jego odpowiedzi, odcięcie klienta oraz ciszę strumienia (→ [kody wyjścia xqry](xqry.md#kody-wyjścia)). Nie dotyczy `--jsonl`, które ma własny limit `--idle-timeout`. |
| `scheduling.rt_priority` | `50` | Priorytet `SCHED_FIFO` w trybie `--realtime`; dopuszczalny zakres 1–99. |
| `paths.lock_dir` | _(katalog tymczasowy systemu)_ | Katalog na pliki blokad instancji. Dla usług systemd zalecane `/var/run/retractor` lub `$XDG_RUNTIME_DIR`. Niepusta ścieżka musi być bezwzględna w każdej wczytywanej warstwie; względna zatrzymuje start z błędem ERROR zawierającym nazwę pliku i przyczynę, także w Release. Pusta wartość zachowuje domyślny katalog tymczasowy. Nie zmienia stałego katalogu `/tmp` blokad tożsamości IPC. |
| `embedded.lenient_lock_dirs` | _(brak)_ | Czyta go tylko silnik osadzony ([API Python](../python-jupyter-api.md)), i tylko z jawnie wskazanego pliku konfiguracji. Lista bezwzględnych ścieżek katalogów blokad, w których dostępu odmawia wyłącznie trzymana blokada; inne katalogi są sprawdzane ściśle. Bez klucza taki łagodny tryb ma tylko systemowy katalog tymczasowy. Niepoprawny wpis daje `ConfigError`. `xretractor`, `xqry` i `xtrdb` nie używają tego klucza. |
| `server.autoname` | `false` | Generuje nazwę, gdy nie podano `--name` ani `--autoname`. Jawne `--name` wygrywa. Wartość `false` zachowuje historyczną instancję bezimienną. |
| `service.query_file` | _(wartość z konfiguracji budowania)_ | Plik zapytań nadpisywany przy przekazaniu zestawu działającej usłudze. Używany wyłącznie jako zapasowy, gdy usługa nie zaraportowała własnego `QUERYFILE` w pliku blokady. Musi być zgodny z argumentem `ExecStart` jednostki systemd - konfiguracja nie zmienia `ExecStart`. |
| `service.unrestricted` | `false` | Dopuszcza regułę `DO SYSTEM` w planie przyjmowanym kanałem `xqry --reset`. Wartość domyślna odrzuca taki plan w całości (→ [xqry](xqry.md#reguła-do-system-nie-przechodzi-tym-kanałem)). Przy `true` instancja zostawia ostrzeżenie w dzienniku przy każdym starcie, a każdy, kto potrafi otworzyć jej obiekty IPC, wykona polecenie powłoki na jej koncie. Klucz czytany jest przy starcie procesu, więc ustawia go ten sam autorytet, który pisze plik planu usługi; kanału ad hoc nie otwiera w żadnym wypadku. |
| `limits.history_memory_mib` | `1024` | Łączny budżet historii źródeł `DECLARE` i magazynów `MEMORY` w MiB. Przekroczenie odrzuca plan przy starcie, w `-c`, ad hoc i przy `--reset`. Wartość musi być dodatnia; niepoprawna daje ostrzeżenie i wartość domyślną. Szczegóły: [Granice wymiarów planu](../../kompilacja-zapytan/granice-wymiarow-planu.md#budżet-historii-w-ram). |

Obiekty IPC tworzone przez serwer - segment odpowiedzi, kolejka komend, kolejki subskrypcji i segment magistrali - dostają jawny tryb `0600`. Tworzenie kolejek i segmentu odpowiedzi używa `create_only`; otwarcie istniejącego obiektu wymaga właściciela zgodnego z efektywnym UID procesu oraz trybu `0600`. `xqry` musi zatem działać z tym samym efektywnym UID co serwer, także gdy wywołuje go administrator, na przykład przez `sudo -u retractor xqry --server service --dir`. Obce obiekty są odrzucane i nie są usuwane podczas sprzątania. Szczegóły kolizji, restartu i magistrali opisuje [granica dostępu IPC](../../architektura-systemu-przetwarzania-danych/wiele-instancji-i-magistrala.md#zasoby-prywatne-i-wspólne).

Niedodatnie wartości liczbowe `[ipc]`, `[timing]` i `limits.history_memory_mib` oraz `scheduling.rt_priority` spoza 1..99 są zastępowane domyślnymi. Niepoprawne `storage.default_retention` pozostaje nieustawione. Te przypadki wywołują `SPDLOG_WARN`, wycięte ze standardowego Release; brak ostrzeżenia nie potwierdza poprawności konfiguracji. Nie jest to ogólna polityka tolerowania błędów: wadliwy lub nieczytelny TOML oraz względny `paths.lock_dir` zatrzymują start wszystkich trzech programów. Błędne `storage.dir` i `sources.timeout_s` zatrzymują `xretractor`, a błędne `storage.ref_dirs` - `xtrdb`. `xqry` nie sprawdza `sources.timeout_s`.

Przykładowy plik:

```toml
[storage]
dir = "/var/lib/retractor"
default_retention = [1000, 4]

[sources]
timeout_s = 0.01

[limits]
history_memory_mib = 1024

[ipc]
queue_buffer_seconds = 30

[scheduling]
rt_priority = 60

[paths]
lock_dir = "/var/run/retractor"

[server]
autoname = false
```

> **_NOTE:_** Wczytywanie warstw i walidację pokrywa test jednostkowy `ut_appConfig`; twarde odrzucenie niepoprawnego `storage.dir`, uszkodzonego pliku TOML i względnego `paths.lock_dir` - test integracyjny `config_storage_validation`, a pierwszeństwo i odrzucenie `sources.timeout_s` - test integracyjny `device_timeout`.

---

## Usługa i wymiana planu

Start bez pliku `.rql` albo z pustym plikiem tworzy bezczynną instancję z działającym IPC. Pierwszy lub kolejny pełny plan można załadować bez restartu:

```bash
xqry --server service --reset plan.rql
```

Serwer parsuje i kompiluje całą treść, sprawdza zachowane pliki `.desc`, zgodność magazynów przy dyrektywie `ROTATION` oraz kolizje zasobów, rezerwuje nowy zestaw, a następnie przełącza plan na granicy slotu. Błędny składniowo, pusty albo niezgodny z planem deskryptor powoduje odmowę z przyczyną; poprzedni plan i plik startowy usługi pozostają bez zmian. Pusty plik resetu przywraca stan bezczynny. W instancji usługowej serwer próbuje również zapisać zaakceptowaną treść w pliku startowym usługi. Niepowodzenie zapisu jest logowane i nie zatrzymuje nowego planu, lecz po restarcie usługa może wrócić do poprzedniej treści. Odpowiedź `OK` na reset nie gwarantuje trwałości planu.

Alternatywna ścieżka `xretractor nowy-plan.rql` wykrywa działającą jednostkę systemd, weryfikuje zestaw, magazyny, deskryptory i licznik rotacji **przed** atomowym nadpisaniem jej pliku startowego i zleceniem restartu. Odmowa z powodu planu kończy się kodem `EPROTO` (na Linuksie `71`), a z powodu środowiska kodem `EIO` (`5`); komunikat zawiera `nothing was changed`. Działająca usługa zachowuje plan i nie jest restartowana. Inaczej jest, gdy zapis się powiedzie, a zawiedzie dopiero restart: plik startowy zawiera już nowy plan. Komunikaty i dalsze kroki opisuje [Dostarczenie planu do działającej usługi](../../realizacja-zapytan/bledy-wykonania.md#dostarczenie-planu-do-działającej-usługi). Jawne wskazanie innej tożsamości przez `--name` albo `--autoname` oznacza zamiast tego start osobnej instancji.

Start, dostarczenie planu, reset i import ad hoc używają wspólnej kontroli magazynów przed zmianą planu. Sprawdzane są katalog `STORAGE` (musi istnieć także dla planu używającego wyłącznie `MEMORY`), [rozłączność plików wyniku, źródeł i licznika](../../konstrukcja-jezyka-zapytan/polecenie-select/klauzula-file.md#jeden-plik-jeden-właściciel) w obrębie planu, zachowane profile i deskryptory, istnienie, rodzaje i prawa odczytu źródeł oraz możliwość otwarcia wyjściowych plików danych i odpowiednich `.shadow`. Kontrola otwarcia nie tworzy nowych plików. Niepoprawny `.desc` daje diagnostykę ze ścieżką, a błąd składni również z wierszem i kolumną. Deskryptory źródeł `DECLARE` są sprawdzane zawsze; przy starcie i resecie deskryptory wyników i substratów są sprawdzane, gdy dyrektywa `ROTATION` zachowuje ich pliki. Import ad hoc sprawdza deskryptory nowych strumieni także bez rotacji i dla `MEMORY`, ponieważ ich wcześniej nie usuwa.

### Odmowa planu a awaria środowiska

| Przyczyna | Reakcja `xretractor` | Plik planu w jednostce systemd |
| --- | --- | --- |
| Błąd planu: składnia, kompilacja, brak katalogu `STORAGE`, niezgodny zachowany `.desc` lub wadliwa zawartość licznika | odmowa, `EPROTO` (`71` na Linuksie) | opróżniany przy odmowie startu; kolejny start jest bezczynny |
| Błąd środowiska K4: brak źródła `DECLARE`, odmowa dostępu, awaria I/O, nieczytelny licznik lub dowiązanie zamiast pliku wyjścia (`ELOOP`) | `EIO` (`5`); podczas pracy komunikat `FATAL (environment):` | zachowany do ponownego startu po naprawie |
| Naruszenie niezmiennika silnika, `rdb::fatal()` lub granica `FatalError` | `EXIT_FAILURE` (`1`), komunikat `FATAL:` | opróżniany przez procedurę wyjścia |

Rdzeń przekazuje błędy wykonania przez `Result`. Granica xretractor rozróżnia `Errc::IO` od błędu wewnętrznego i wykonuje odpowiednią procedurę zakończenia; `rdb::fatal()` korzysta z handlera zainstalowanego przez launcher. Jednostka systemd używa także `ExecStopPost`: po SIGABRT lub OOM kill opróżnia plik planu, ponieważ te zakończenia nie uruchamiają `atexit`. Zwykła awaria I/O pozostawia plan. Ta polityka wymaga aktualnej jednostki i pomocnika `xretractor-stop-post`, a nie samej wymiany binarki. Sprawdza ją `it_service_abort-run`.

Kod `EIO` oznacza kategorię błędu procesu; przyczyny takie jak `EACCES` lub `ENOSPC` są podawane w diagnostyce. Poza jednostką plik `.rql` operatora pozostaje nietknięty. Tryb `-c` nie wykonuje kontroli źródeł deklarowanych, plików magazynu ani licznika i nie opróżnia pliku zapytań, także w jednostce. Odmowa żądania resetu lub ad hoc przed jego przyjęciem wraca do klienta, a działający serwer zachowuje plan.

Pomyślna kontrola nie gwarantuje późniejszego otwarcia plików, które mogą w międzyczasie zmienić się na dysku. Odmowa podczas budowy modelu zachowuje klasę przyczyny: błąd planu daje `EPROTO`, błąd środowiska `EIO`, a częściowy model nie jest publikowany. Przy resecie zmiana po odpowiedzi `OK`, lecz przed budową modelu, może zakończyć proces tym samym kodem; poprzedni model jest już wtedy rozebrany. Reset nie zapewnia wycofania tej późnej awarii. Kontrole opisują testy `it_storage_refusal-*`, `it_plan_error_e4-run`, `it_env_error_exit-run`, `it_untileof_stop-missing-sources` i `ut_fatalError`.

Dostarczany szablon jednostki systemd ma `Restart=on-failure`, `RestartSec=5`, `RestartSteps=5` i `RestartMaxDelaySec=5min`. W wersjach obsługujących te klucze odstęp ponowień rośnie od 5 sekund do 5 minut w pięciu krokach. Szablon nie ustawia `StartLimit*`, więc nadal obowiązują limity administratora; nie gwarantuje nieograniczonego ponawiania. Zachowanie starszych wersji systemd trzeba sprawdzić na hoście docelowym. Zachowanie planu po awarii środowiska nie jest checkpointem: restart nie gwarantuje odtworzenia stanu ani braku utraty lub powtórzenia danych.

---

## Informacje o wersji

Na końcu każdego komunikatu pomocy wyświetlana jest linia z informacjami o buildzie:

```
Branch: issue_31-doc:2707ce0,
Code compiler: GNU Ver. 13.3.0,
Build time: 2512211449,
Type: Debug
```

| Pole             | Znaczenie                                                                              |
| ---------------- | -------------------------------------------------------------------------------------- |
| `Branch`         | Nazwa odnogi repozytorium i skrót commita (hash), z którego zbudowano program          |
| `Code compiler`  | Wersja kompilatora GCC użytego do budowy                                               |
| `Build time`     | Data i godzina kompilacji w formacie `YYMMDDHHMM` (tu: 21 grudnia 2025, godz. 14:49)  |
| `Type`           | Typ buildu: `Debug` lub `Release`                                                      |

Kolejna linia wskazuje lokalizację pliku dziennika:

```
Log: /tmp/xretractor.log
```

Plik `/tmp/xretractor.log` rejestruje historię wywołań i zdarzeń wewnętrznych systemu. W środowisku produkcyjnym należy zadbać o regularne czyszczenie lub rotację tego pliku.

Linia `Config: Defaults` oznacza brak wczytanych plików TOML. Jeżeli konfiguracja została wczytana, `Config:` wypisuje ścieżki plików w kolejności ładowania. Przy błędzie składni planu ładowanego z pliku wpis parsera w dzienniku podaje także ścieżkę tego pliku.

Ostatnia linia zawiera informację o licencji MIT, która umożliwia bezpieczne użycie kodu w zastosowaniach korporacyjnych.
