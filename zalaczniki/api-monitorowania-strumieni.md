# API monitorowania strumieni

Ten klient obserwuje serwis. [Engine i odczyt offline](python-jupyter-api.md) mają osobny kontrakt, a [instalacja Python](../instalacja-systemu/python-jupyter.md) rozróżnia wheel z silnikiem od pakietu samego klienta.

Opcjonalne API klienckie służy do monitorowania strumieni działającej, jawnie nazwanej instancji `xretractor` na tym samym hoście Linux. Warstwa transportowa uruchamia procesy `xqry --jsonl`; dzięki temu API nie powiela protokołu Boost IPC i korzysta z tych samych reguł wyboru strumienia oraz kończenia subskrypcji co narzędzie wiersza poleceń.

Dostępne są:

- pakiet Python 3.10+ bez zależności uruchomieniowych poza biblioteką standardową;
- statyczna biblioteka C++23 z publicznym nagłówkiem i konfiguracją CMake;
- wersjonowany kontrakt JSON Lines v1, który można obsłużyć także bez gotowej biblioteki.

API nie uruchamia serwera, nie ładuje planów, nie łączy się ponownie po awarii i nie odtwarza pominiętych próbek. Jest interfejsem obserwacji na żywo, a nie transportem trwałym ani bezstratnym.

## Kontrakt JSON Lines v1

`xqry --jsonl` obsługuje cztery polecenia tylko do odczytu:

```bash
xqry --server laboratory --jsonl --hello
xqry --server laboratory --jsonl --dir
xqry --server laboratory --jsonl --detail temperature
xqry --server laboratory --jsonl --select temperature --elimitqry 10
```

Każdy wiersz stdout jest kompletnym obiektem UTF-8 JSON z `version: 1` i `event`. Komunikaty diagnostyczne trafiają na stderr.

| Zdarzenie | Zawartość |
| --- | --- |
| `pong` | Odpowiedź na `hello`. |
| `streams` | Tablica elementów `{name, delta}`; pusta dla serwera bezczynnego. |
| `schema` | Nazwa strumienia, delta, oryginalne zapytanie i uporządkowane pola. |
| `record` | Nazwa strumienia i spłaszczona tablica wartości. |
| `end` | Normalny koniec: `limit` albo `server_stopped_or_reloaded`. |
| `error` | Stabilny kod oraz opis błędu; proces kończy się niezerowo. |

Subskrypcja emituje najpierw schemat, potem rekordy i dokładnie jedno końcowe zdarzenie `end` albo `error`. EOF bez zdarzenia końcowego jest błędem procesu, nawet gdy kod wyjścia wynosi zero.

```json
{"version":1,"event":"schema","stream":"temperature","delta":"1/20","query":"...","fields":[{"name":"v","type":"INTEGER","count":2}]}
{"version":1,"event":"record","stream":"temperature","values":["21",null]}
{"version":1,"event":"end","reason":"limit"}
```

Pole `count` w schemacie jest licznością skalarną. Tablice liczbowe zachowują wszystkie elementy i osobne wartości `NULL`; `STRING[N]` pozostaje jednym napisem. Niepuste wartości na przewodzie są napisami interpretowanymi według typu ze schematu. Dzięki temu liczby wymierne zachowują licznik i mianownik, a napis `"null"` nie miesza się z JSON `null`.

| Typ RQL | Python | C++ `Value` |
| --- | --- | --- |
| `NULL` | `None` | `std::monostate` |
| `BYTE`, `INTEGER`, `UINT` | `int` | `std::int64_t` |
| `FLOAT`, `DOUBLE` | `float` | `double` |
| `RATIONAL` | `fractions.Fraction` | `Rational` |
| `INTPAIR` | para liczb | `std::pair<int64_t, int64_t>` |
| `IDXPAIR` | para napis–liczba | `std::pair<std::string, int64_t>` |
| `STRING` | `str` | `std::string` |

Wiadomości nie niosą znacznika czasu źródła ani trwałego numeru sekwencji. Precyzję liczb zmiennoprzecinkowych ogranicza istniejąca tekstowa serializacja IPC, a całe opakowanie INFO musi mieścić się w limicie 1024 bajtów kolejki serwera.

`--idle-timeout N` kończy JSONL po N milisekundach bez rekordu; zero wyłącza limit, a z nim wykrywanie [odcięcia klienta](#ograniczenia-i-obsługa-błędów). Jest to niezależne od timeoutu pojedynczego odczytu w bibliotekach.

## Python

Pakiet instaluje się ze źródeł:

```bash
python3 -m venv .venv-api
.venv-api/bin/python -m pip install ./api/python
```

Każda subskrypcja posiada własny proces potomny `xqry`:

```python
from retractordb import Client, ReadTimeout

with Client("laboratory", xqry="/path/to/xqry") as db:
    print(db.streams())
    print(db.describe("temperature"))
    with db.subscribe("temperature", limit=10) as samples:
        for record in samples:
            print(record["v"])
        print(samples.end_reason)
```

`Client(server, xqry="xqry", timeout=5.0)` przyjmuje timeout w sekundach. `subscribe(stream, limit=0, idle_timeout=0.0, capacity=1024)` zwraca obiekt ze schematem znanym już przy zakończeniu wywołania. `next(timeout=...)` może zgłosić `ReadTimeout` bez zamykania subskrypcji. Zwykła iteracja czeka bez limitu. Rekord mapuje nazwę pola na skalar albo listę elementów tablicy.

Należy używać menedżerów kontekstu lub jawnego `close()`. Samo przerwanie pętli `for` nie zamyka iteratora. Biblioteka nie instaluje obsługi sygnałów aplikacji.

`ping()` po poprawnej odpowiedzi serwera zwraca `True`; przy błędzie zgłasza `Error` z kodem i opisem przyczyny. Nie zwraca `False` i nie ukrywa błędów transportu ani protokołu. Przykład obsługi błędu:

```python
from retractordb import Client, Error

with Client("laboratory", xqry="/path/to/xqry") as db:
    try:
        db.ping()
    except Error as exc:
        print(f"Blad ping: {exc.code}: {exc}")
    else:
        print("Serwer odpowiada")
```

**Zgodność w Pythonie:** wynik `True` zachowuje działanie dotychczasowego kodu `if db.ping():` i `assert db.ping()`. Przy awarii oba wywołania zgłaszają wyjątek. Kontrakt zatwierdzony w [#425](https://github.com/michalwidera/retractordb/issues/425) zachowuje wynik sukcesu w Pythonie; C++ używa `void`.

## C++

Biblioteka wymaga C++23. W drzewie RetractorDB jej cele są dostępne na żądanie:

```bash
cmake --build build/Debug --target rdb_monitor
build/Debug/api/cpp/rdb_monitor laboratory temperature 10 /path/to/xqry
```

Projekt może dołączyć źródła bezpośrednio:

```cmake
add_subdirectory(/path/to/retractordb/api/cpp rdb-api)
target_link_libraries(my_monitor PRIVATE RetractorDB::client)
```

Po instalacji komponentu API dostępny jest pakiet CMake:

```cmake
find_package(RetractorDBClient CONFIG REQUIRED)
target_link_libraries(my_monitor PRIVATE RetractorDB::client)
```

Minimalna subskrypcja:

```cpp
#include <iostream>
#include "retractordb/client.hpp"

int main() {
  retractordb::Client db("laboratory");
  auto samples = db.subscribe("temperature", {.limit = 10});
  while (auto record = samples.next())
    std::cout << record->values.at("v").size() << '\n';
}
```

`SubscribeOptions` udostępnia `limit`, `idleTimeout` i `capacity`. `next(timeout)` zwraca `std::optional<Record>`; brak wartości oznacza normalny koniec lub jawne zamknięcie. Błędy rzucają `retractordb::Error` ze stabilnym polem `code`. Uchwyty subskrypcji są przenoszalne, ale niekopiowalne; destruktor i `close()` kończą oraz zbierają własny proces potomny.

`Client` wymaga jawnej nazwy serwera o długości 1..32 znaków: pierwsza jest małą literą ASCII, pozostałe to małe litery ASCII, cyfry, `_` lub `-`. `Options::timeout` musi być dodatni. Ujemny `limit`, ujemny `idleTimeout` albo zerowe `capacity` subskrypcji są niedozwolone; błędne argumenty zgłaszają `std::invalid_argument`.

`next(timeout)` zgłasza `Error` z kodem `read_timeout` bez zamykania subskrypcji; można ponowić odczyt z tego samego procesu. Inne błędy transportu lub protokołu zamykają subskrypcję. Po zdarzeniu `end` klient czeka jeszcze na poprawne zakończenie `xqry` w budżecie `Options::timeout`: niezerowy kod wyjścia daje `process_exit`, a brak zakończenia w terminie `process_timeout`.

`Client` również jest przenoszalny i niekopiowalny. Konstruktor i przypisanie przenoszące mają `noexcept` i są zdefiniowane `= default` poza nagłówkiem. Przenoszenie przekazuje własność klienta i jego subskrypcji; przypisanie przenoszące najpierw zamyka dotychczasowe subskrypcje obiektu docelowego. Destruktor klienta zamyka należące do niego subskrypcje także wtedy, gdy ich uchwyty nadal istnieją. Akcesory `Client::streams()`, `describe()` i `subscribe()` oraz `Subscription::schema()`, `next()`, `pid()` i `endReason()` mają `[[nodiscard]]`.

`Client::ping()` zwraca `void` po poprawnej odpowiedzi, a przy błędzie rzuca `retractordb::Error` z zachowanym kodem i opisem przyczyny. Sukces sprawdza się przez zakończenie wywołania bez wyjątku; nie ma wyniku `false`.

**Obiekt po przeniesieniu:** obiekt źródłowy `Client` można bezpiecznie zniszczyć, zamknąć przez `close()` albo przypisać mu innego klienta. Wywołania `ping()`, `streams()`, `describe()` i `subscribe()` zgłaszają `retractordb::Error` z kodem `closed`. Przypisanie działającego klienta pozwala ponownie używać obiektu. Po zwykłym `close()` te metody również zgłaszają `closed`, jeśli przekazane argumenty są poprawne.

Przeniesienie `Subscription` przekazuje jej proces, schemat i przyczynę końca; przypisanie przenoszące najpierw zamyka poprzedni proces obiektu docelowego. Po oddaniu własności obiekt źródłowy obsługuje `next()` (zwraca pusty wynik), `close()`, ponowne przypisanie i destrukcję. `schema()`, `pid()` i `endReason()` wymagają uchwytu, który nie oddał własności. Zwykłe `close()` zachowuje dostęp do schematu, pierwotnego PID i zapisanej przyczyny końca; `next()` zwraca wtedy pusty wynik.

## Ograniczenia i obsługa błędów

Bufory bibliotek są ograniczone: domyślnie 1024 oczekujące zdarzenia, 1 MiB na wiersz JSONL i 64 KiB zachowanego stderr. Przepełnienie bufora aplikacji daje `buffer_overflow` i zamyka subskrypcję bez cichego pomijania rekordów.

Osobnym ograniczeniem jest kolejka po stronie serwera. Gdy `xqry` nie nadąża z odbiorem i kolejka się zapełni, serwer usuwa subskrypcję. Przy dodatnim limicie bezczynności (`--idle-timeout`, w Pythonie `idle_timeout`, w C++ `idleTimeout`) `xqry` po jego upływie sprawdza przyczynę ciszy: odcięcie zgłasza kodem `client_dropped`, a pozostałe przypadki, także brak odpowiedzi serwera, kodem `idle_timeout`. Bez limitu, a tak działają domyślnie obie biblioteki, odcięcie nie jest wykrywane: subskrypcja pozostaje otwarta, lecz nie dostaje rekordów. Po `client_dropped` otwórz nową subskrypcję; pominięte rekordy nie są odtwarzane.

Zamknięcie jest idempotentne: biblioteka wysyła SIGTERM do własnego `xqry`, czeka do sekundy, a w razie potrzeby używa SIGKILL i zbiera proces. Zamknięcie klienta zamyka wszystkie jego subskrypcje; nigdy nie wysyła `xqry --kill` do serwera.

Kody błędów obejmują między innymi `read_timeout`, `idle_timeout`, `client_dropped`, `buffer_overflow`, `stream_not_found`, `no_active_plan`, `server_stopping`, `server_no_response`, `client_queue_missing`, `disconnected`, `communication_error`, `protocol_error`, `spawn_error`, `process_exit`, `process_timeout` i `closed`.

## Budowanie i testowanie

API jest opcjonalne. Przy domyślnym `RDB_WITH_API=OFF` polecenia `ninja`, `ninja install`, `ninja test` i `ninja package` pomijają API.

| Polecenie | Efekt |
| --- | --- |
| `ninja install-withapi` | Buduje i instaluje silnik oraz komponent `api`. |
| `ninja test-api` | Buduje `xretractor`, `xqry` i oba programy testowe (`test_api_client`, `test_api_spawn`), uruchamia `ctest -L api` i zapisuje raport JUnit w `api-results/test_results.xml`. |
| `cmake -DRDB_WITH_API=ON .` | Dodaje komponent `api` do pakietów CPack i włącza etykietę `api` w `ninja test`. Programy testowe nadal trzeba zbudować osobno. |

API C++ jest konfigurowane zawsze, ale jego cele mają `EXCLUDE_FROM_ALL`. `xqry` ma własną jednostkę kompilacji Boost.JSON, dlatego silnik nie linkuje niczego z katalogu `api/`. Zależność biegnie wyłącznie od API do publicznego interfejsu procesu `xqry`.

Samo `ctest -L api` nie buduje programów testowych. Jeśli któregoś brakuje, skrypt `api_clients.py` kończy się kodem 77 (pominięcie), a CTest może też zgłosić `Not Run` przed uruchomieniem skryptu. W CI osobny krok `API client tests` uruchamia cel `test-api`.

Testy `st_api_fake` i `st_api_real` sprawdzają oba języki. Pierwszy obejmuje typy, `NULL`, błędne wyjście, przepełnienie i zamykanie procesu. Drugi używa prawdziwego `xretractor` i sprawdza niezależne subskrypcje, tablice, liczby wymierne, brakujący strumień oraz zatrzymanie serwera.

Testy C++ obejmują też fabrykę klienta, `std::vector`, przechwycenie w lambdzie, przypisanie przenoszące z aktywnymi subskrypcjami oraz bezpieczne `close()` i niszczenie obiektu po przeniesieniu. Sprawdzają kod `closed` ze wszystkich czterech metod klienta po konstrukcji i przypisaniu przenoszącym oraz po jawnym zamknięciu. Oba języki sprawdzają sukces i błędy `ping()` oraz zachowanie kodów `protocol_error`, `server_no_response` i `closed`; testy Pythona wymagają wyniku `True` po sukcesie.

`st_api_fake` sprawdza również niepełny lub zbyt długi wiersz JSONL, błędne zakończenie po zdarzeniu `end`, przekroczenie czasu zakończenia procesu i ponawianie odczytu po `read_timeout`. Oba scenariusze sprawdzają odmowę błędnych argumentów C++ oraz przenoszenie subskrypcji, zebranie zastąpionego procesu i zachowanie schematu oraz PID po `close()`.
