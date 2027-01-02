# xqry

Program `xqry` komunikuje się z działającym procesem `xretractor` przez Boost IPC. Odczytuje bieżące rekordy, pokazuje plan i schematy, dołącza pojedyncze polecenia RQL, wymienia cały plan oraz zatrzymuje wskazaną instancję. Wiele procesów `xqry` może działać równocześnie, także wobec różnych serwerów.

## Uruchomienie

```text
$ xqry -h
xqry - data query tool.

Usage: xqry [option]

Allowed options:
  -s [ --select ] arg            show this stream
  -t [ --detail ] arg            show details of this stream
  -a [ --adhoc ] arg             adhoc query mode
  -q [ --reset ] arg             replace the whole plan of the target instance
                                 with this RQL file
  -m [ --elimitqry ] arg (=0)    limit of elements, 0 - no limit
  -n [ --null ]                  if null row appear - skip it in output
  -l [ --hello ]                 diagnostic - hello db world
  -k [ --kill ]                  kill xretractor server
  -d [ --dir ]                   list of queries
  -v [ --vars ]                  list plan variables (VAR) with their current
                                 values
  -H [ --horizon ]               show the time left to the time horizon of the
                                 plan and the stream that sets it
  -y [ --yaml ]                  yaml output format for --dir, --detail, --vars
                                 and --bus
  -j [ --jsonl ]                 versioned JSON Lines API output
  -i [ --idle-timeout ] arg (=0) JSONL idle timeout in ms; 0 disables
  -r [ --raw ]                   raw output mode (default)
  -g [ --graphite ]              graphite output mode
  -f [ --influxdb ]              influxDB output mode
  -p [ --gnuplot ] arg           x,y - gnuplot output mode
  -z [ --gnuplot-rtl ]           gnuplot output: newest samples on the right
                                 (right-to-left scroll)
  -o [ --gnuplot-ohlc ]          gnuplot output: row = open, high, low, close,
                                 then the samples of that candle
  -e [ --config ] arg            config file (TOML); overrides search
  -h [ --help ]                  produce help message
  -c [ --needctrlc ]             force ctl+c for stop this tool
  -w [ --wait-server ]           poll until xretractor server is available
                                 before executing command
  -x [ --server ] arg            target xretractor instance name (default:
                                 resolved from the bus)
  -b [ --bus ]                   list live xretractor instances and their
                                 streams
```

## Wybór instancji

Jawne `--server nazwa` wybiera instancję bez korzystania z automatycznego routingu:

```bash
xqry --server pomiary --dir
xqry --server pomiary --select temperatura
xqry --server pomiary --kill
```

Bez tej opcji klient czyta magistralę bieżącej przestrzeni nazw: domyślną `xrdbbus_v7` albo `xrdbbus_v7_<namespace>` przy ustawionym `RDB_NAMESPACE`. Przy jednej żywej instancji wybiera ją automatycznie. Przy kilku instancjach `--select` i `--detail` trafiają do właściciela podanego strumienia. Polecenia dotyczące całej instancji (`--hello`, `--dir`, `--vars`, `--horizon`, `--kill`, `--reset`) są niejednoznaczne i wymagają `--server`. Zbiorcza lista `--bus` opisana niżej nie zmienia tego routingu.

Routing ad hoc analizuje źródła z `FROM`, a dla `RULE` strumień z `ON`. Zapis `ch[1]` w `FROM` oznacza rodzinę `ch`, a samo `ch` - strumień o tej nazwie. Wszystkie muszą należeć do jednego serwera. `DECLARE` nie zawiera adresata, więc przy wielu instancjach również wymaga `--server`. Literówka w nazwie i zapytanie przecinające granicę serwerów są odrzucane przed wysłaniem polecenia.

## Lista instancji: `--bus`

`xqry --bus` bez ustawiania `RDB_NAMESPACE` wykrywa dostępne magistrale bieżącej wersji i wypisuje osobną sekcję `NAMESPACE:` dla każdej z co najmniej jedną żywą instancją. Działa tak samo przy ustawionym `RDB_NAMESPACE`: lista obejmuje wszystkie dostępne przestrzenie nazw, podczas gdy pozostałe polecenia nadal używają bieżącej przestrzeni. `(default)` oznacza magistralę bez przestrzeni nazw, a `(unnamed)` - zgodną wstecz instancję uruchomioną bez nazwy. Sekcje są uporządkowane według nazwy magistrali, domyślna jest pierwsza, a instancje w sekcji są sortowane po nazwie.

Klient odczytuje rejestry w pamięci dzielonej bez kontaktowania się z serwerami. Pomija segmenty bez żywych instancji. Uprawnienia obiektów pamięci dzielonej ograniczają wykrywanie do magistral dostępnych dla bieżącego konta.

```text
$ xqry --bus
NAMESPACE: (default)
SERVER | PID    | MODE | QUERY              | STREAMS
-------+--------+------+--------------------+--------
alfa   | 249247 | N    | .../plans/alfa.rql | srca
       |        |      |                    | dsta
MODE: N=normal, R=realtime, F=no-clock, U=until-eof, M=llimitqry, X=xqrywait, S=service

NAMESPACE: bus_probe
SERVER | PID    | MODE | QUERY | STREAMS
-------+--------+------+-------+--------
probe  | 249249 | N    | -     | -
MODE: N=normal, R=realtime, F=no-clock, U=until-eof, M=llimitqry, X=xqrywait, S=service
```

Ścieżka w tabeli jest skracana dla czytelności. `--bus --yaml` zachowuje pełną ścieżkę i jedną listę `servers`, w której pole `namespace` wskazuje magistralę każdej instancji. `null` oznacza magistralę domyślną, a nazwa przestrzeni jest cytowanym napisem:

```yaml
---
apiVersion: xqry/v1
servers:
  - name: alfa
    namespace: null
    pid: 249247
    modes: N
    query: "/home/user/plans/alfa.rql"
    streams:
      - srca
      - dsta
  - name: probe
    namespace: "bus_probe"
    pid: 249249
    modes: N
    streams: []
```

Gdy żadna dostępna magistrala nie ma żywej instancji, wynik tabelaryczny na `stdout` jest pusty, a YAML zawiera `servers: []`. Komunikat `xqry: no live xretractor instance` trafia na `stderr`.

## Lista i szczegóły strumieni

`--dir` wypisuje wyrównaną tabelę:

```text
$ xqry --server alfa --dir
name  | duration | size | count | location      | cap
------+----------+------+-------+---------------+----
core0 | 1/10     | -1   | 0     | datafile2.dat | 4
str1  | 1/30     | 0    | 0     |               | 0
```

`duration` jest dokładnym interwałem strumienia, `size` rozmiarem zapisanych danych, `count` liczbą rekordów, `location` plikiem źródła, a `cap` pojemnością historii wyliczoną przez kompilator. Dla deklarowanego źródła `size` ma wartość `-1`.

`--detail strumień` pokazuje oryginalne zapytanie i pola. Modyfikator `--yaml` przełącza `--dir`, `--detail`, `--vars` i `--bus` na dokument `apiVersion: xqry/v1`; nie jest samodzielnym poleceniem. Nieznany strumień kończy działanie kodem `2`.

Odpowiedzi na polecenia są dopasowywane do konkretnego żądania klienta. Budżet czasu `ipc.client_response_max_fails` obejmuje wysłanie polecenia i odebranie odpowiedzi; kolejka poleceń pełna lub zablokowana przez zatrzymany proces kończy się odmową po upływie tego terminu. Odpowiedź porzucona przez zabitego klienta może zostać odzyskana bez blokowania kolejnych klientów.

Oczekiwanie na miejsce w kolejce komend używa nieblokujących prób wysłania i wspólnego terminu liczonego zegarem monotonicznym. Chwilowo pełna kolejka może więc przyjąć komendę, jeśli miejsce zwolni się przed terminem; nie jest odrzucana natychmiast. Przypadki obu wyników sprawdza `ut_ipcClient`.

Serwer zatrzymany (`Ctrl+Z`, `SIGSTOP`, debugger) może trzymać muteks kolejki poleceń. Jedna próba wysłania czeka na niego najwyżej 200 ms, a klient ponawia próby do wspólnego terminu, domyślnie 3 s; ostatnia może go przekroczyć o te 200 ms. Potem polecenie kończy się jak przy braku odpowiedzi serwera, np. `xqry --dir` kodem `110`, a dziennik klienta zawiera wpis `command queue '...' stayed locked by a stopped process until the deadline`. Jeżeli muteks trzyma inny klient, serwer tworzy kolejkę od nowa i ponowiona próba trafia już do niej.

Podczas `--select` zajęty muteks kolejki odpowiedzi znaczy dla klienta to samo co pusta kolejka, więc o końcu odbioru decyduje zwykły limit ciszy. Wydania do 0.1.17 włącznie czekają na oba muteksy bez limitu: `xqry` zawiesza się do czasu wznowienia lub zabicia serwera. Zmianę limitu 200 ms opisuje [Limit czasu muteksu kolejek IPC](../budowanie-produkcyjne-i-warianty-badawcze.md#limit-czasu-muteksu-kolejek-ipc).

Dopasowanie odpowiedzi obejmuje PID klienta, znacznik startu jego procesu i numer żądania. Znacznik klient przesyła w `db.start`; serwer odczytuje go sam tylko dla starszych klientów, które nie podają niezerowej wartości. Ograniczenie widoczności wpisu procesu klienta, np. przez `hidepid`, nie zmienia więc adresata odpowiedzi nowego klienta. Równoczesne żądania z kilku wątków jednego procesu zachowują własne odpowiedzi: odbiór jednego nie zwalnia odpowiedzi na inne, nadal oczekujące żądanie. Pokrycie stanowią `ut_ipcResponses` i `ut_ipcServer`.

Własny klient IPC nie może przesyłać dyrektyw formatu INFO, takich jak linia `#include`. Serwer odrzuca wiadomość z linią zaczynającą się od `#` po opcjonalnych białych znakach, zanim parser mógłby odczytać wskazany plik; nie wykonuje polecenia ani nie wysyła odpowiedzi. Znak `#` wewnątrz wartości, np. operator przeplotu w zapytaniu ad hoc, pozostaje dozwolony.

## Zmienne planu: `--vars`

`xqry --server pomiary --vars` (krótko `-v`) wypisuje zmienne `VAR` w kolejności deklaracji:

```text
name  | type     | value
------+----------+------
COUNT | INTEGER  | 42
GAIN  | FLOAT    | 0.5
RATIO | RATIONAL | 1/3
```

`type` to typ z deklaracji, a `value` to wartość zatwierdzona na końcu ostatniego slotu; NULL jest drukowane jako `null`. Odczyt odbywa się między slotami i pokazuje spójny stan wszystkich zmiennych. Przed pierwszym slotem są to wartości z deklaracji. Stałe `LET` nie są listowane.

Z `--yaml` odpowiedź ma postać:

```yaml
---
apiVersion: xqry/v1
variables:
  - name: COUNT
    type: INTEGER
    value: 42
  - name: GAIN
    type: FLOAT
    value: 0.5
  - name: RATIO
    type: RATIONAL
    value: 1/3
```

Plan bez VAR daje sam nagłówek tabeli i separator, a bezczynna instancja `no active plan`; oba przypadki mają kod 0. W YAML oba zwracają `variables: []`. Brak działającego serwera pozostaje błędem IPC. Przy kilku instancjach podaj `--server`, ponieważ polecenie dotyczy całego planu. `--vars --jsonl` jest odrzucane kodem `22`.

Polecenie tylko czyta; nie ma bezpośredniego przypisania wartości przez `xqry`. Zmiany zleca reguła `DO SET`, także dołączona ad hoc. Przyjęty `--reset` przywraca wartości z deklaracji. Szczegóły opisuje [VAR i DO SET](../../konstrukcja-jezyka-zapytan/polecenie-var.md). Pokrycie: `it_var_xqry-run`.

## Horyzont planu: `--horizon`

`xqry --server pomiary --horizon` (skrót `-H`) odpytuje o [horyzont osi czasu](../../realizacja-zapytan/algorytm-przegladu-drzewa-zapytan.md#horyzont-osi-czasu). Raport pokazuje `remaining` jako czas do granicy w pełnych sekundach, z dniami, godzinami i minutami w razie potrzeby. `horizon` i `time` to granica i bieżąca chwila logiczna w sekundach, a `stream` podaje nazwę i interwał najszybszego strumienia. Przy bramce startowej `--xqrywait`, przed zbudowaniem osi, raport podaje czas `0`. Instancja bez planu zwraca `no active plan` z kodem `0`.

Przy kilku instancjach wybierz `--server`. Raport ma format tekstowy. Połączenie z `--jsonl` kończy się kodem `22`.

## Odbiór danych

| Opcja | Znaczenie |
| --- | --- |
| `-s` / `--select strumień` | Subskrybuje bieżące rekordy strumienia. |
| `-m` / `--elimitqry N` | Kończy po odebraniu N rekordów, o ile serwer nie zakończy strumienia wcześniej; `0` oznacza brak limitu. Przy dodatnim limicie dowolny klawisz nie przerywa odbioru, także bez `--needctrlc`. |
| `-n` / `--null` | W formacie raw pomija wypisywanie rekordów, w których wszystkie wartości są `NULL`; te rekordy nadal zużywają budżet `--elimitqry`. |
| `-c` / `--needctrlc` | Wymaga Ctrl+C zamiast zakończenia dowolnym klawiszem. |

Każda subskrypcja otrzymuje własną kolejkę odpowiedzi, nową albo opróżnioną z puli serwera. Po zatrzymaniu lub wymianie planu serwer próbuje wysłać znacznik końca, po czym usuwa nazwę kolejki także wtedy, gdy wysyłanie zawiedzie. Pełna kolejka może nie przyjąć znacznika; blokada kolejki porzucona po śmierci klienta lub trzymana przez zatrzymanego klienta również nie zatrzymuje sprzątania. Odebrany znacznik kończy odbiór; brak znacznika, także po nagłej awarii, jest wykrywany przez timeout `timing.query_no_data_timeout_ms`. Zachowanie końcowego wysyłania i sprzątania sprawdza `ut_ipcServer`.

Przyczyny przepełnienia i porzucenia kolejki, limity pamięci, błędy zmiany nazwy oraz reakcje i działania naprawcze opisują [Błędy wykonania](../../realizacja-zapytan/bledy-wykonania.md).

### Subskrypcja na granicy epok planu

Subskrypcja jest związana z jedną epoką planu. Jeśli serwer zamknie tę epokę między odczytaniem parametrów strumienia a rejestracją klienta, np. podczas `--reset` lub zatrzymywania instancji, odmawia rejestracji i usuwa przygotowaną kolejkę odpowiedzi. Nie przenosi spóźnionej subskrypcji do nowego planu, nawet gdy zawiera on strumień o tej samej nazwie.

Jeżeli po wymianie planu strumień nadal istnieje, w formatach prezentacyjnych `xqry` zgłasza odmowę polecenia `show` i zapisuje w dzienniku klienta powód, np. `plan epoch ended while subscribing to stream 'dst'; repeat the command`. W formatach prezentacyjnych wynik to `clientQueueMissing`, a kod zakończenia odpowiada `ENOSR` (`no_stream_resources`). W trybie `--jsonl` klient emituje zdarzenie `error` z kodem `client_queue_missing` i powodem w polu `message`. Jeśli strumień zniknął z nowego planu, pierwszeństwo ma diagnostyka braku strumienia.

Klient nie ponawia subskrypcji automatycznie. Po zakończeniu wymiany planu należy ponownie wywołać `xqry --select strumień`, sprawdzając, czy nazwa i schemat strumienia w nowym planie odpowiadają oczekiwaniom.

Odmowę na granicy epok i poprawne działanie ponowionej subskrypcji sprawdza test integracyjny `it_subscribe_epoch_race-run`.

### Błąd odbioru lub renderowania

Wyjątek w pętli odbioru i renderowania danych w formatach prezentacyjnych kończy subskrypcję błędem klienta, także wtedy, gdy część rekordów została już wypisana. Klient zatrzymuje odbiór, czeka na zakończenie wątku odbierającego i zwraca wynik `renderFailed`. Na standardowym wyjściu błędów pojawia się komunikat `select loop failed in the client; reason in the client log`, a dziennik klienta zawiera nazwę strumienia i przyczynę wyjątku. Kod zakończenia odpowiada `EINTR` (`interrupted`). Otrzymane przed błędem rekordy są wynikiem częściowym i nie oznaczają udanego zakończenia subskrypcji. W wydaniach do 0.1.17 włącznie wyjątek w wątku odbierającym, który wystąpił po części rekordów, kończył `xqry` kodem `0`.

Diagnostykę i kod zakończenia tej ścieżki sprawdza test integracyjny `it_select_loop_failure-run`.

### Formaty prezentacyjne

| Opcja | Format |
| --- | --- |
| `-r` / `--raw` | Domyślny tekst bez dekoracji. |
| `-g` / `--graphite` | Wiersze zgodne z Graphite. Zapis wartości opisuje sekcja [Zapis Graphite](#zapis-graphite). |
| `-f` / `--influxdb` | Line protocol InfluxDB. Zapis wartości opisuje sekcja [Zapis InfluxDB](#zapis-influxdb). |
| `-p` / `--gnuplot x,y` albo `x,ymin,ymax` | Dane i polecenia do bezpośredniego zasilenia gnuplot. `x` to liczba próbek w oknie. Oś Y obejmuje zakres od 0 do `y` albo od `ymin` do `ymax`. Wymagane są `x > 0` i `ymin < ymax`. |
| `-z` / `--gnuplot-rtl` | Modyfikator gnuplot umieszczający najnowsze próbki po prawej. |
| `-o` / `--gnuplot-ohlc` | Modyfikator gnuplot rysujący wykres świecowy: rekord to otwarcie, maksimum, minimum, zamknięcie i dalej próbki tej świecy. |

Można wybrać tylko jeden format. `--gnuplot-rtl` i `-o` / `--gnuplot-ohlc` wymagają `--gnuplot` i można je łączyć. W trybie `--gnuplot-ohlc` pierwszy parametr `-p` liczy próbki, a nie świece; układ rekordu i reguły rysowania opisuje przykład [Wykres świecowy (OHLC)](../../przyklady-zastosowan/wykres-swiecowy-ohlc.md). Surowy format przesyła wszystkie elementy pól tablicowych; mapa `NULL` jest zachowywana per element.

W wyjściu OHLC rekordy bez poprawnych wartości świecy nie tworzą świec, ale nadal mogą tworzyć linię próbek. Gdy w całym aktualnym oknie nie ma poprawnych świec, `xqry` wysyła tylko serię próbek; gdy nie ma poprawnych próbek, tylko serię świec. Okno bez żadnego poprawnego punktu nie wysyła pustego polecenia `plot` do gnuplota.

### Zapis Graphite

`--graphite` wypisuje osobny wiersz dla każdej wartości: `strumień.pole wartość czas`, z czasem odbioru w sekundach. Elementy tablicy mają nazwy `pole.0`, `pole.1` i dalsze.

```text
r.avg 1.5 1798072543
```

Graphite przyjmuje tylko liczby. `RATIONAL` jest więc podawany jako iloraz, np. `3/2` jako `1.5`, a `NULL`, NaN, nieskończoność i napis niebędący liczbą nie dają wiersza.

Wydania do 0.1.16 włącznie wypisują `RATIONAL` jako `3/2`, a NaN, nieskończoność i napisy bez zmian. Wierszy z ułamkiem, NaN i takim napisem Graphite nie przyjmuje.

### Zapis InfluxDB

`--influxdb` wypisuje jeden wiersz [line protocol](https://docs.influxdata.com/influxdb/v1/write_protocols/line_protocol_reference/) na rekord: nazwę strumienia, pola i czas odbioru w nanosekundach. Elementy tablicy mają klucze `pole_0`, `pole_1` i dalsze.

```text
pomiar stan="wlot, lewy",temp=21.5,srednia=1.5 1798069549445447297
```

| Wartość | Zapis |
| --- | --- |
| `STRING` | W cudzysłowie. Znaki `"` i `\` są poprzedzone znakiem `\`, a nowa linia to dwa znaki `\n`. |
| `BYTE`, `INTEGER`, `UINT`, `FLOAT`, `DOUBLE` | Liczba bez przyrostka `i`, więc baza przyjmuje ją jako zmiennoprzecinkową. |
| `RATIONAL` | Iloraz, np. `3/2` jako `1.5`. Dokładny ułamek pokazuje format `--raw`. |
| `NULL`, NaN i nieskończoność | Pole jest pomijane, bo format nie ma dla nich zapisu. Rekord bez żadnego pola nie daje wiersza. |

Wydania do 0.1.16 włącznie nie dają poprawnego line protocol dla napisów, `RATIONAL`, NaN i nieskończoności: wypisują je jako `x,y`, `3/2`, `-nan` i `-inf`.

## Polecenia ad hoc

`--adhoc` dołącza dokładnie jedno `SELECT`, `DECLARE` albo `RULE` do aktywnego planu:

```bash
xqry --server pomiary --adhoc \
  "SELECT AVG(value : 10) STREAM avg10 FROM sensor"
```

Dyrektywy kompilatora i kilka poleceń w jednym żądaniu są odrzucane. Szczegóły początku logicznego, deklaracji źródeł, reguł i roszczeń zasobów opisano w rozdziale [Zapytania Ad hoc](../../realizacja-zapytan/zapytania-ad-hoc.md).

## Wymiana całego planu: `--reset`

`--reset plik.rql` przesyła zawartość pliku i zastępuje cały plan wybranej instancji. To inna operacja niż ad hoc: pełny zestaw może zawierać wiele poleceń, reguły i dyrektywy `STORAGE`, `SUBSTRAT`, `ROTATION` oraz `DEFAULT VOLATILE`.

```bash
xqry --server service --reset plan.rql
```

Serwer przed zmianą aktywnego modelu parsuje i kompiluje zestaw, odrzuca plan, w którym [wynik trafia w plik innego strumienia, źródła lub licznika](../../konstrukcja-jezyka-zapytan/polecenie-select/klauzula-file.md#jeden-plik-jeden-właściciel), sprawdza zachowane pliki `.desc` (dla źródeł `DECLARE` zawsze, dla wyników `SELECT` i substratów przy dyrektywie `ROTATION`), istnienie, rodzaj i prawo odczytu źródeł `DECLARE`, zgodność zachowanych magazynów, możliwość otwarcia plików wyjściowych na dysku oraz rezerwuje jego nazwy strumieni, pliki magazynu i licznik rotacji. Kontrola plików nie tworzy ich podczas walidacji; odmowa, np. `descriptor parse failed` ze ścieżką i miejscem błędu albo `cannot open output file`, nie zatrzymuje starego planu ani nie zmienia pliku startowego usługi. Przyjęty plan jest aktywowany na końcu bieżącego slotu, serwer próbuje zakończyć stare subskrypcje znacznikiem końca na zasadach opisanych w sekcji odbioru danych, a artefakty poprzedniej epoki są sprzątane zgodnie z zasadami startu i rotacji. Pusty plik przełącza serwer w stan bezczynny.

Kontrola plików jest wstępna: między odpowiedzią `OK` na `--reset` a rzeczywistym otwarciem magazynu ścieżka może się zmienić. Późny błąd otwarcia podczas wymiany planu nie jest obecnie odsyłany klientowi jako odmowa i może zatrzymać serwer; odpowiedź `OK` nie gwarantuje powodzenia tej późniejszej operacji.

Jeżeli celem jest instancja usługowa, serwer próbuje także zapisać zaakceptowaną treść do jej pliku startowego. Niepowodzenie zapisu jest logowane i nie zatrzymuje nowego planu, lecz po restarcie usługa może wrócić do poprzedniej treści. Odpowiedź `OK` nie gwarantuje trwałości planu; szczegóły opisuje [kontrakt usługi i wymiany planu](xretractor.md#usługa-i-wymiana-planu).

### Brak potwierdzenia przyjęcia planu

Serwer odpowiada na `--reset` dopiero po sprawdzeniu całego planu. Klient czeka na tę odpowiedź najwyżej `ipc.client_response_max_fails` razy 10 ms, domyślnie 3 s. Gdy jej nie dostanie, kończy się kodem `71` i komunikatem:

```
xqry: plan reload not confirmed at reset-commit: server not found; the server may still have accepted the plan, check it with 'xqry -d'
```

To nie jest odmowa: serwer mógł przyjąć plan już po upływie tego czasu. Zanim ponowisz polecenie, sprawdź przez `xqry -d`, czy działają strumienie starego, czy nowego planu. Jeżeli sprawdzanie planu trwa dłużej, np. na wolnej maszynie, zwiększ `ipc.client_response_max_fails` w konfiguracji klienta.

Komunikat `plan reload not confirmed` z etapem `reset-begin` albo `reset-chunk` oznacza, że plan nie dotarł do serwera w całości. Takie polecenie nie zmienia działającego planu.

Wydania do 0.1.17 włącznie zgłaszają brak odpowiedzi jak odmowę z pustym powodem: `plan reload refused at reset-commit:`.

### Reguła `DO SYSTEM` nie przechodzi tym kanałem

Plan zawierający regułę `DO SYSTEM` jest odrzucany **w całości**, z podaniem nazwy reguły i powodu:

```
$ xqry --reset z-regula-systemowa.rql --server service
xqry: plan reload refused at reset-commit: Rejected: rule 'evil' on stream 'alpha' uses DO SYSTEM; ...
```

Powód jest ten sam, dla którego odmawia kanał ad hoc: `DO SYSTEM` wykonuje dowolne polecenie powłoki na koncie instancji, a kanał IPC nie niesie autorstwa, więc nadawcy resetu nie czyni operatorem usługi. Regułę taką wolno zamówić wyłącznie w pliku planu, z którego instancja startuje. Odmowa obejmuje cały zestaw, a nie samą regułę, ponieważ przyjęty tekst jest zapisywany do pliku startowego usługi, którego start już żadnego sprawdzenia nie przechodzi - reguła wycięta w locie wróciłaby uzbrojona po najbliższym restarcie.

Operator, który świadomie oddaje ten kanał, ustawia `service.unrestricted = true` w konfiguracji TOML (→ [xretractor](xretractor.md#plik-konfiguracyjny-toml)). Instancja zostawia wtedy ostrzeżenie w dzienniku przy każdym starcie, a kanał ad hoc pozostaje zamknięty niezależnie od tej wartości.

## JSON Lines dla aplikacji

`--jsonl` udostępnia wersjonowane wyjście maszynowe dla `--hello`, `--dir`, `--detail` i `--select`. Wymaga jednoznacznego serwera; aplikacje powinny zawsze podawać go jawnie.

```bash
xqry --server laboratory --jsonl --hello
xqry --server laboratory --jsonl --dir
xqry --server laboratory --jsonl --detail temperature
xqry --server laboratory --jsonl --select temperature --elimitqry 10
```

Każdy wiersz stdout jest kompletnym obiektem JSON z `version: 1` i polem `event`. Obsługiwane zdarzenia to `pong`, `streams`, `schema`, `record`, `end` i `error`. Diagnostyka trafia na `stderr`. `--idle-timeout N` podaje w milisekundach dopuszczalny czas bez rekordu dla subskrypcji; zero wyłącza limit. Bez limitu klient nie wykrywa, że serwer go odciął albo nagle zakończył pracę, i czeka dalej.

Polecenia modyfikujące, `--bus`, YAML, pozostałe formaty wyjścia, `--null` i `--wait-server` nie łączą się z JSONL. Pełny kontrakt oraz gotowe klienty Python i C++ opisuje [API monitorowania strumieni](../api-monitorowania-strumieni.md).

## Jedno polecenie naraz

`--select`, `--detail`, `--adhoc`, `--reset`, `--dir`, `--vars`, `--horizon`, `--bus` i `--hello` są różnymi poleceniami; podanie kilku naraz kończy się kodem `22`.

`--kill` podaj samo albo z `--select -m N`, aby zatrzymać serwer po odebraniu `N` rekordów. Z innym poleceniem, z `--select` bez dodatniego `-m` oraz z samym `-m N` klient odmawia kodem `22` i niczego nie wysyła do serwera. Aby wykonać inne polecenie i zatrzymać serwer, wywołaj `xqry` dwa razy.

W wydaniach do 0.1.16 włącznie `--kill` podane z innym poleceniem wykonuje tylko jedno z nich. Na przykład `--kill --adhoc` zatrzymuje serwer bez dołączenia zapytania i zwraca kod `0`.

## Czekanie na serwer

`--wait-server` odpytuje dostępność IPC zgodnie z `timing.server_startup_wait_s` i `timing.server_startup_poll_ms`. Przy jawnej nazwie czeka na nią. Bez nazwy ponawia routing: historycznie czeka na instancję bezimienną, a po pojawieniu się jednej nazwanej instancji wybiera ją automatycznie. Niejednoznaczność przy wielu serwerach jest zgłaszana od razu. `--bus` nie wymaga serwera i ignoruje czekanie.

Gotowość wymaga otwieralnych obiektów IPC i żywej instancji w magistrali. Gdy magistrala jest niedostępna, sprawdzana jest utrzymywana blokada tożsamości IPC. Blokada musi być zajęta bez przerwy przez 500 ms, więc taki serwer jest uznawany za gotowy o około pół sekundy później. Same obiekty pozostawione po awarii nie oznaczają gotowego serwera.

Wydania od 0.1.12 do 0.1.18 mogą przy niedostępnej magistrali uznać za gotowy serwer właśnie zabity, po którym sprząta inny serwer. Polecenie kończy się wtedy błędem; wystarczy je powtórzyć.

Typowy wzorzec testowy:

```bash
xretractor query.rql --name test --llimitqry 100 --noanykey --xqrywait &
xqry --server test --wait-server --select strumien --elimitqry 10
```

## Kody wyjścia

Skrypt powinien rozróżniać przyczyny po kodzie, a szczegóły czytać ze `stderr`. Wartości podano dla Linuksa; w innym systemie nazwa błędu może mieć inny numer.

| Kod | Wartość | Kiedy występuje |
| --- | --- | --- |
| - | `0` | Polecenie wykonane. Także `--bus` bez żadnej instancji, `--dir`, `--vars` i `--horizon` dla instancji bez planu oraz `--select -m N --kill`, gdy rekordy doszły, a serwer zdążył zakończyć pracę. |
| `EPERM` | `1` | Nie podano polecenia (`no argument.`). W trybie `--jsonl` tym kodem kończy się każde zdarzenie `error`. |
| `ENOENT` | `2` | Nieznany strumień, instancja bez planu przy `--select` lub `--detail`, odmowa `--adhoc` albo brak pliku podanego w `--reset` (`cannot open plan file: ...`). |
| `EINTR` | `4` | Błąd po stronie klienta: nieznana opcja lub odrzucony obiekt IPC (`Std: ...`), wadliwa konfiguracja, wyjątek odbioru lub renderowania. |
| `ECHILD` | `10` | Nie ma serwera o tej nazwie (`IPC: No such file or directory`) albo nie pojawił się w czasie `--wait-server` (`server not available after ... seconds`). |
| `EINVAL` | `22` | Odmowa argumentów, niejednoznaczny wybór instancji lub niepoprawne `RDB_NAMESPACE`. |
| `ENOMSG` | `42` | `no data in stream`: subskrypcja skończyła się bez ani jednego rekordu. |
| `ENOSR` | `63` | `server did not create the client response queue`: serwer odmówił subskrypcji lub nie utworzył kolejki. |
| `EPROTO` | `71` | Odmowa `--reset` (`plan reload refused at ...`), [brak potwierdzenia](#brak-potwierdzenia-przyjęcia-planu) przyjęcia planu (`plan reload not confirmed at ...`) albo brak poprawnej odpowiedzi na `--hello`. |
| `ECONNABORTED` | `103` | `server dropped this client: it did not keep up with the stream`: serwer działa, ale odciął odbiorcę zbyt wolnego lub zatrzymanego. |
| `ETIMEDOUT` | `110` | Serwer nie odpowiedział w terminie, także na `--kill`, albo działa, lecz strumień zamilkł. Przyczynę podaje komunikat. |
| `ECANCELED` | `125` | `server is shutting down`: polecenie trafiło w zamykanie instancji. |

Trzy przyczyny ciszy, czyli brak serwera, odcięcie klienta i milczący strumień, są rozróżniane dopiero wtedy, gdy klient odebrał co najmniej jeden rekord. Jeżeli nie dostał żadnego, wynikiem jest `ENOMSG`. Przyczyny i działania naprawcze dla poszczególnych werdyktów zawierają [Błędy wykonania](../../realizacja-zapytan/bledy-wykonania.md#błędy-klienta-xqry-i-zdarzenia-jsonl).

### Kod po `--kill`

Kod `0` oznacza, że serwer przyjął polecenie i kończy pracę. Kod `110` oznacza tylko brak potwierdzenia: serwer mógł zawiesić się, zostać zabity albo być w trakcie zamykania. Zawieszony wykona zaległe polecenie, gdy wróci do pracy, dlatego przed ponownym startem sprawdź, czy proces jeszcze działa. Jeżeli serwera nie było już w chwili wywołania, kodem jest `10`.

`--select -m N --kill` zwraca `0` także wtedy, gdy serwer zakończył pracę po dostarczeniu rekordów. Po zabiciu sygnałem `SIGKILL` zostają obiekty IPC serwera, więc klient czeka na odpowiedź i zwraca `110`.

Wydania do 0.1.16 włącznie zwracają po `--kill` kod `0` także bez odpowiedzi, a na `stderr` wypisują tylko `server not found`. `--select -m N --kill` kończy się w nich kodem `4`, gdy serwer zakończył pracę po dostarczeniu rekordów.

### Odmowy argumentów

Klient sprawdza argumenty przed wysłaniem czegokolwiek do serwera. Wszystkie poniższe odmowy kończą się kodem `EINVAL` (`22`). Komunikaty oznaczone „stdout” trafiają na standardowe wyjście, pozostałe na `stderr`.

| Komunikat | Poprawka |
| --- | --- |
| `Only one output format could be selected.` (stdout) | Zostaw jedną z opcji `--raw`, `--graphite`, `--influxdb`, `--gnuplot`, `--jsonl`. |
| `gnuplot mode need {x,y} or {x,ymin,ymax} parameters.` | Podaj dwie lub trzy liczby całkowite rozdzielone przecinkiem albo dwukropkiem, np. `-p 200,10`. |
| `gnuplot mode need x > 0.` (stdout) | Liczba próbek w oknie musi być dodatnia. |
| `gnuplot mode need ymin < ymax.` (stdout) | Zamień granice osi Y. W postaci `x,y` dolną granicą jest zero, więc `y` musi być dodatnie. |
| `--gnuplot-rtl requires --gnuplot/-p mode.`, `--gnuplot-ohlc requires --gnuplot/-p mode.` | Modyfikator działa tylko z `--gnuplot`; dopisz `-p`. |
| `only one command at a time (...)` | Rozdziel polecenia na osobne wywołania. Uważaj na opcje z jednym myślnikiem: `-yaml` oznacza `-y -a ml`, czyli zapytanie ad hoc. |
| `--kill works alone or with --select and --elimitqry` | Wykonaj drugie polecenie osobnym wywołaniem, a potem `--kill`. Przy `--select` dopisz `-m N`. |
| `--yaml/-y requires --dir/-d, --detail/-t, --vars/-v or --bus/-b` | `--yaml` zmienia tylko format i wymaga jednego z tych poleceń. |
| `--jsonl requires a command` | Dodaj `--hello`, `--dir`, `--detail` albo `--select`. |
| `--jsonl supports --hello, --dir, --detail or --select with nonnegative limits` | Usuń polecenie lub opcję, której JSONL nie obsługuje, albo ujemny limit. |
| `--idle-timeout applies only to --jsonl` | Dodaj `--jsonl`; w pozostałych formatach limit ciszy ustawia `timing.query_no_data_timeout_ms`. |
| `... live instances (...); use --server <name>` | Działa kilka instancji, a polecenie nie wskazuje żadnej. Wybierz nazwę z listy w komunikacie. |

## Informacje o wersji

Informacje pod listą pomocy zawierają nazwę odnogi, skrót commita, wersję kompilatora, czas i typ budowania oraz ścieżkę dziennika. Opis formatu znajduje się w rozdziale [xretractor - Informacje o wersji](xretractor.md#informacje-o-wersji).
