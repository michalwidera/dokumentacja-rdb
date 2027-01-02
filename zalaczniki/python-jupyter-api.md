# API Python i Jupyter

Ten rozdział opisuje API silnika osadzonego w pakiecie `retractordb` 0.1.18, wraz z kontraktem katalogu magazynu. [Instalację wheel i Jupyter](../instalacja-systemu/python-jupyter.md), [budowanie biblioteki](../instalacja-systemu/python-build.md) oraz [odbiór notebooków](notebook-acceptance.md) opisują osobne strony. [Historia C2/C3](embedded-integration-history.md) nie zastępuje tego kontraktu.

## Role i zakres

| Interfejs | Zastosowanie | Potrzebuje działającego serwera |
| --- | --- | --- |
| `retractordb.Engine` | Kompiluje RQL i liczy plan wewnątrz procesu Pythona | Nie |
| `retractordb.Storage`, `load_descriptor` | Czyta istniejące magazyny offline | Nie; aktywny serwer może wykluczać dostęp |
| `retractordb.client.Client` | Obserwuje strumienie działającej instancji przez `xqry` | Tak |

`Engine` liczy na osi czasu logicznej, bez zegara czasu rzeczywistego, wątku IPC ani terminala. Nie dołącza do magistrali, nie rezerwuje przestrzeni nazw i nie publikuje swoich strumieni dla `xqry`. Czas rzeczywisty zapewnia `xretractor`; strumienie jego serwisu czyta [API monitorowania](api-monitorowania-strumieni.md). Biblioteka osadzona nie deklaruje gwarancji czasu rzeczywistego.

Pakiet importuje `_core` dopiero przy żądaniu API osadzonego. Czysty klient może działać bez rozszerzenia. NumPy jest zależnością biblioteki osadzonej; PyTorch importuje wyłącznie jawnie zaimportowany `retractordb.torch`. Instalacja klienta `pip install ./api/python` zastępuje dystrybucję wheel o tej samej nazwie, włącznie z `_core`; używaj osobnych środowisk.

## Kompletny przykład

Przykład tworzy wejście poza katalogiem należącym do silnika, wykonuje plan, sprawdza wartości oraz współdzielenie tablicy przez DLPack. Część PyTorch jest opcjonalna.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import numpy as np
import retractordb as rdb

with TemporaryDirectory() as directory:
    source = Path(directory) / "input.txt"
    source.write_text("\n".join(str(value) for value in range(10, 81, 10)) + "\n")
    with rdb.Engine() as engine:
        engine.compile(f"""
            DECLARE a INTEGER STREAM src, 1/2 TEXTFILE '{source}'
            SELECT a*2 STREAM dst FROM src
        """)
        assert engine.run() == 8
        assert engine.slots_done == 8 and engine.time == 4
        assert [row[0] for row in engine.rows("dst")] == list(range(20, 161, 20))
        descriptor = engine.schema("dst")
        field = descriptor[0].name
        block = engine.to_numpy("dst", fields=[field], dtype="float64")
        np.testing.assert_array_equal(block[:, 0], np.arange(20, 161, 20))
        window = engine.window("dst", fields=[field], size=4, stride=2)
        assert window.shape == (3, 4, 1)
        try:
            import torch
        except ImportError:
            torch = None
        if torch is not None:
            tensor = torch.from_dlpack(window)
            assert tensor.data_ptr() == window.to_numpy().__array_interface__["data"][0]
    np.testing.assert_array_equal(block[:, 0], np.arange(20, 161, 20))
    assert window.shape == (3, 4, 1)
```

Osiem rekordów daje osiem slotów i czas logiczny 4 przy interwale 1/2. `Record`, tablica i okno są kopiami wyników; pozostają czytelne po `close()` silnika.

## Engine: cykl życia i wykonanie

| Element API | Kontrakt |
| --- | --- |
| `Engine(storage_dir="", lock_dir="", config="")` | Własna instancja i Memory Store; domyślnie prywatny katalog tymczasowy |
| `compile(rql, until_eof=True)` | Zamyka poprzedni plan, parsuje, kompiluje i tworzy nowy model |
| `step()` | Zwraca indeks wykonanego slotu od 0 albo `None` po końcu wejścia |
| `run(slots=None)` | Zwraca liczbę slotów wykonanych w tym wywołaniu; bez budżetu liczy do EOF (gdy `until_eof=True` i plan ma źródło bez `LOOP`) |
| `has_plan`, `failed`, `end_of_input` | Stan planu, zatrzaśnięta awaria slotu oraz koniec wejścia |
| `slots_done`, `time` | Łączna liczba wykonanych slotów i dokładny czas logiczny `Fraction` |
| `storage_dir` | Efektywny katalog planu; bez planu katalog domyślny |
| `streams()`, `schema(stream)`, `is_declared(stream)` | Nazwy strumieni, deskryptor i informacja o deklarowanym źródle |
| `record_count(stream)`, `retained_from(stream)` | Łączny licznik rekordów oraz pierwszy nadal dostępny indeks |
| `record(stream, index)` | Kopia jednego rekordu; ujemny indeks liczy od końca |
| `rows(stream, first=None, count=None)` | Iterator kopii rekordów; domyślnie od najstarszego zachowanego |
| `close()`, `with Engine() as engine` | Zamyka plan i zwalnia jego zasoby; zwykłe zamknięcie jest idempotentne |
| `compile(inputs=)`, `push()`, `close_input()`, `run(feed=)`, `pending_inputs`, `input_dtype()` | Od wydania 0.1.18: [rekordy z Pythona](#rekordy-z-pythona) |

Domyślne `until_eof=True` wymusza `ONESHOT` wyłącznie na deklarowanych źródłach bez `LOOP` i zatrzymuje plan po slocie, w którym pierwsze z nich się wyczerpało (`end_of_input` staje się `True`, a kolejne `step()` zwraca `None`). Deklaracja z [`LOOP`](../konstrukcja-jezyka-zapytan/polecenie-declare-opcje-odczytu.md#loop) zawija się także przy `until_eof=True` i nigdy nie kończy planu; jeśli wszystkie deklarowane źródła planu mają `LOOP`, `until_eof=True` nie ma czego wyczerpać i plan wymaga budżetu, np. `run(slots=8)`, przerwania albo osiągnięcia horyzontu czasu. Przy `until_eof=False` źródła bez `ONESHOT` zawijają się po EOF, a jawne `ONESHOT` nadal działa (po końcu pliku daje rekordy `None`/`NULL`), lecz w obu przypadkach koniec pliku nie ustawia `end_of_input` i nie kończy `run()`. (Źródła `DEVICE` są w `Engine.compile()` odrzucane jako `CompileError`, chyba że strumień dostaje [rekordy z Pythona](#rekordy-z-pythona).) Nie utożsamiaj slotu z liczbą rekordów każdego strumienia: plan może mieć różne interwały i opóźnione początki.

Nieudana rekompilacja również zamyka poprzedni plan; odmowa nie przywraca go. Po K2/K3 można poprawić żądanie i kompilować ponownie. Awaria podczas slotu ustawia `failed`; kolejne `step()` powtarza klasę awarii do rekompilacji. Dotychczasowe wyniki mogą pozostać czytelne po K4. K1 dodatkowo skazuje moduł do restartu interpretera.

`compile`, `step`, `run` i odczyty rekordów zwalniają GIL. `run()` sprawdza sygnały Pythona co około 50 ms pomiędzy slotami i umożliwia `KeyboardInterrupt`; to nie jest gwarantowany maksymalny czas przerwania długiego slotu. Diagnostyka silnika trafia do `logging.getLogger("retractordb")`.

Wyjątek z własnego handlera `logging` jest zgłaszany przez `sys.unraisablehook`; nie zastępuje pierwotnego błędu kompilacji i sam nie skazuje modułu do restartu. Test `test_logging_handler_failure_preserves_the_plan_error_and_next_compile` sprawdza, że po takim zdarzeniu można poprawić plan i uruchomić go ponownie.

## Rekordy z Pythona

Od wydania 0.1.18 plan może dostać rekordy wejściowe z Pythona zamiast z pliku lub urządzenia. `compile(rql, inputs=[...])` wskazuje deklarowane strumienie, które zasila Python. Tekst planu pozostaje taki, jaki uruchamia serwis. Źródła podanego w planie dla takiego strumienia silnik nie otwiera ani nie sprawdza, więc w notebooku można policzyć także plan ze źródłem `DEVICE`.

```python
import numpy as np
import retractordb as rdb

PLAN = """
DECLARE a INTEGER STREAM src, 1/2 DEVICE '/dev/ttyUSB0'
SELECT a*2 STREAM dst FROM src
"""

with rdb.Engine() as engine:
    engine.compile(PLAN, inputs=["src"])
    engine.push("src", [10, 20, 30])
    engine.close_input("src")
    assert engine.run() == 3
    assert [row[0] for row in engine.rows("dst")] == [20, 40, 60]

    samples = np.arange(100_000, dtype="int32")
    engine.compile(PLAN, inputs=["src"])
    assert engine.run(feed={"src": samples}) == 100_000
```

| Wywołanie | Kontrakt |
| --- | --- |
| `compile(rql, until_eof=True, *, inputs=(), input_limit_bytes=...)` | `inputs` przyjmuje tylko strumienie deklarowane, inna nazwa daje `ConfigError`. `LOOP`, `HOLD` i `DISPOSABLE` na takim strumieniu dają `CompileError`. `input_limit_bytes` ogranicza kolejkę każdego wejścia, domyślnie do 64 MiB |
| `push(stream, block, *, nulls=None, nan_as_null=False)` | Kopiuje do kolejki cały blok albo nic; blok, który się nie mieści, daje `InputFull` |
| `close_input(stream)` | Kończy wejście. Rekordy z kolejki zostaną jeszcze policzone, a niepodana reszta danych z `feed` jest porzucana |
| `run(slots=None, *, feed=None)` | `feed` przypisuje wejściom dane: jeden blok, jak w `push()`, albo iterator bloków |
| `pending_inputs` | Wejścia, na których rekordy czeka następny slot |
| `input_dtype(stream)` | Upakowany dtype NumPy jednego rekordu wejścia |

Te same rekordy dają te same wyniki, `slots_done`, `time` i `end_of_input`, gdy podaje je Python i gdy `BINFILE` czyta je z pliku. Podział na bloki nie ma znaczenia. Rekord `k` strumienia o interwale D należy do slotu o czasie `(k+1)*D`, tak jak rekord `k` z pliku. Różnice są dwie. Przy `until_eof=True` wejście z Pythona bez żadnego rekordu nie wykonuje ani jednego slotu, a pusty plik wykonuje jeden, z rekordem NULL. `record_count()` samej deklaracji podaje dla wejścia z Pythona liczbę zużytych rekordów, a dla pliku o jeden większą, bo plik jest czytany z wyprzedzeniem. Deskryptor zasilanej deklaracji ma `TYPE HOST`.

Slot, dla którego brakuje rekordu, nie wykonuje się: `step()` zgłasza `InputPending`, a `run()` wraca z liczbą wykonanych slotów. Czas, wyniki i `failed` się nie zmieniają, a po `push()` wykona się ten sam slot. `None` ze `step()` nadal oznacza wyłącznie koniec wejścia. Przy `until_eof=True` slot czeka, dopóki kolejka któregokolwiek otwartego wejścia jest pusta, także wolniejszego, które w tym slocie nie ma rekordu. Przy `until_eof=False` czeka tylko na rekordy, które sam zużywa, a zamknięte wejście daje dalej rekordy NULL, więc podaj wtedy `slots`.

`run(feed=...)` służy do dużych tablic i generatorów. Blok większy od kolejki trafia do niej w częściach, a po następny blok silnik sięga dopiero wtedy, gdy sloty zużyły poprzednie, więc iterator może nie mieć końca. Koniec danych zamyka wejście. Gdy to zamknięcie kończy plan, silnik nie prosi już żadnego iteratora o blok. Wejścia pyta kolejno, od najmniejszego interwału, a przy równym według nazwy, więc iterator pytany przed wejściem, które się skończyło, może dostać jeszcze jedno wywołanie. Dane, których nie objęło `slots`, zostają przy planie i podaje je następne `run()` lub `step()`; do tego czasu `push()` do tego strumienia daje `ConfigError`. Wyjątek z iteratora albo odrzucony blok trafia do wywołującego i kończy ten `feed`, a wejście pozostaje otwarte.

Wydanie 0.1.18 po końcu planu pobiera jeszcze po bloku z pozostałych iteratorów, a `close_input()` wywołane w iteratorze dla innego wejścia może skończyć się `KeyError`. Pierwszego można uniknąć, podając `until_eof=False` w `compile()` i liczbę slotów w `run(slots=...)`.

Blok to tablica 1D dla strumienia z jednym polem skalarnym, tablica `(rekordy, wartości)` dla pól liczbowych albo tablica strukturalna lub słownik kolumn z dokładnie tymi polami, które ma strumień. Pole całkowite przyjmuje tylko liczby całkowite ze swojego zakresu, a `STRING[N]` tekst do N bajtów. Niepasujący blok daje `ConfigError` i nie zmienia kolejki. NULL podaje się jawnie: maską `numpy.ma` albo, w `push()`, argumentem `nulls`. Zamaskowany element tablicy czyni całe pole NULL. NaN pozostaje wartością NaN, chyba że `push()` dostanie `nan_as_null=True`.

Tę funkcję mają koła od wydania 0.1.18 i każdy lokalny moduł zbudowany ze źródeł od wydania 0.1.19. Źródła 0.1.18 wymagają budowy z `-DRDB_HOST_INPUT=ON` ([budowanie biblioteki](../instalacja-systemu/python-build.md#moduł-z-drzewa-budowy)); bez tej opcji `compile(inputs=...)` zgłasza tam `ConfigError` z jej nazwą. Wariant modułu podaje `retractordb._core.HOST_INPUT`, od wydania 0.1.19 zawsze `True`. Kolejne kroki pokazuje notebook [`j6_push.ipynb`](https://github.com/michalwidera/retractordb/blob/v0.1.18/api/python/notebooks/j6_push.ipynb).

## Katalog magazynu i dostęp offline

`Engine()` tworzy prywatny katalog, który pozostaje po `close()` i znika przy zniszczeniu instancji. Jawny `storage_dir` oraz nadpisująca go dyrektywa RQL `STORAGE` muszą wskazywać katalog pusty przy pierwszym użyciu albo należący do silnika przez poprawny znacznik `.retractordb-embedded`. Obcy katalog jest odrzucany. Znacznik nie jest dowodem, że proces właściciela nadal działa.

Jeśli zapis nowo tworzonego znacznika zawiedzie, `StorageGuard` próbuje usunąć niekompletny znacznik i zwraca `IOError` z przyczyną. Nie traktuje częściowo zapisanego znacznika jako udanej inicjalizacji katalogu.

Blokada katalogu trwa do zamknięcia magazynów planu. Wyklucza drugi `Engine` oraz `Storage` w oznaczonym katalogu, także przez alias ścieżki i z innego procesu. Śmierć procesu zwalnia blokadę. Jawny katalog pozostaje na dysku; rekompilacja może zastąpić jego deskryptory i wyniki. Odmowa preflight zachowuje poprzednie artefakty, lecz zamyka plan; późniejsze błędy I/O nie są transakcyjne.

Wejścia muszą leżeć poza katalogiem wyników; wyjścia pozostają wewnątrz niego. Plan, w którym dwa wyniki używają jednego pliku, `compile()` odrzuca jako `CompileError` (patrz [Klauzula FILE](../konstrukcja-jezyka-zapytan/polecenie-select/klauzula-file.md#jeden-plik-jeden-właściciel)). Brak deklarowanego pliku źródłowego jest odrzucany podczas `compile()` jako `IOError` z `errno=ENOENT` lub `ENOTDIR`, nazwą strumienia i ścieżką w komunikacie; brak prawa odczytu daje `IOError` z `errno=EACCES`. Oba przypadki są błędem środowiska K4 również przy wykonaniu przez `xretractor`: proces kończy się kodem `EIO` (`5` na Linuksie), z `--until-eof` i bez niego. Usunięcie źródła po kompilacji to osobny przypadek. Jawne `DISPOSABLE` nadal upoważnia do usunięcia źródła po użyciu.

Otwieranie `Storage` tworzy pusty indeks `.meta`, jeśli magazyn wynikowy go nie ma; jest to dostęp offline. Dla katalogu używanego przez serwis podaj jego `lock_dir` albo `config` wskazujący TOML z `paths.lock_dir`; argument ma pierwszeństwo. Konfiguracja jest czytana wyłącznie po jawnym wskazaniu pliku. Bez obu parametrów kontrola zgaduje katalog z TMPDIR i zgłasza `UserWarning` oraz wpis INFO w loggerze `retractordb`.

`[embedded] lenient_lock_dirs` określa katalogi, w których tylko trzymana blokada odmawia dostępu. Bez klucza domyślnym katalogiem łagodnym jest systemowy katalog tymczasowy. Klucz zastępuje tę listę; inne katalogi są sprawdzane ściśle. Kontrola przy otwieraniu nie wyklucza późniejszego startu demona ani serwisu używającego innego katalogu blokad. Prywatny katalog `Engine()` pomija kontrolę blokad serwisu.

## Storage, Descriptor i Record

| Element API | Kontrakt |
| --- | --- |
| `load_descriptor(path)` | Odczytuje `.desc`; brak pliku to `NoSuchStream`, uszkodzony deskryptor to `CorruptDescriptor` |
| `Descriptor` | Sekwencja `Field`; `size_bytes` pomija pola konfiguracyjne, `flat_element_count` liczy elementy danych |
| `Field` | Właściwości `name`, `length`, `array_count`, `type` (`FieldType`) |
| Metody deskryptora | `has_field`, `field_index`, `byte_offset`, `field_type_name`, `storage_policy` |
| `Storage(qry_id, file_name, storage_param="", storage_type="DEFAULT", lock_dir="", config="")` | Otwiera istniejący magazyn offline, bez kompilowania planu. W wydaniach po 0.1.16 `file_name` zakończone na `.old<N>` otwiera [archiwum rotacji](../architektura-systemu-przetwarzania-danych/format-zapisu-danych/rotacja.md) bez zmiany jego plików, a `UserWarning` podaje obie liczby, gdy indeks `.meta` opisuje inną liczbę rekordów niż dane; pole `NULL` może wtedy wrócić jako zwykła wartość |
| `Storage.descriptor`, `record_count`, `is_declared`, `closed` | Schemat, licznik, rodzaj źródła i stan uchwytu |
| `Storage.retained_from` | Od wydania 0.1.19: indeks pierwszego rekordu, który nadal można odczytać |
| `Storage.read(i)`, `storage[i]`, `len(storage)` | Kopia rekordu lub liczba rekordów; ujemny indeks od końca |
| `Storage.close()` i context manager | Zamyka magazyn, indeks i blokadę katalogu; odczyt po zamknięciu jest odrzucany |
| `Record.index`, `descriptor`, `record[i]` | Indeks, schemat i spłaszczone elementy własnej kopii payload |

Wartości wychodzą jako `int`, `float`, `str`, `Fraction` dla RATIONAL, krotka dla par i `None` dla NULL. `STRING[N]` stanowi jeden element wartości, a tablica numeryczna N elementów. Pola konfiguracyjne deskryptora nie zajmują pozycji w rekordzie. Bezpośredni `Storage` nie odczytuje źródeł `BINFILE`, `TEXTFILE` ani `DEVICE`; wyniki źródła należącego do planu można czytać przez `Engine` w granicach jego historii.

Retencja może wygasić indeksy. `record_count` jest licznikiem logicznym, nie liczbą wszystkich nadal dostępnych rekordów; użyj `retained_from`. Domyślne `rows()` i `to_numpy()` czytają zachowany ogon. Wygasły indeks jest odrzucany zamiast wskazywać inną pozycję pierścienia. Dla usuniętego rekordu `Engine.record()` zgłasza `IndexError`, a `Storage.read()` - `IOError`. Pętla `for r in storage` zaczyna od rekordu 0, więc po usunięciu segmentu kończy się błędem `IOError`. Czytaj wtedy po indeksach: `for i in range(storage.retained_from, storage.record_count)`.

Wydania do 0.1.18 włącznie podają `retained_from() = 0` dla strumienia na dysku z `RETENTION n s`, także po usunięciu segmentu. Domyślne `rows()` i `to_numpy()`, `window()`, `StreamDataset` i `DeviceWindowLoader` kończą się wtedy błędem `IOError`. W `rows()` i `to_numpy()` podaj początek wprost: na dysku zostaje zawsze co najmniej `(s - 1) * n + 1` najnowszych rekordów, więc dla `RETENTION 10 2` użyj np. `rows("k", first=max(0, engine.record_count("k") - 11))`.

## Błędy i granica fatalna

```text
RetractorDBError
+-- ConfigError (także ValueError)
|   +-- PlanError
|       +-- RQLSyntaxError
|       +-- CompileError
|       +-- CorruptDescriptor
+-- IOError (także OSError)
+-- InternalError
+-- NoSuchStream
+-- StorageError
+-- InputPending
+-- InputFull
```

| Klasa | Wynik w Pythonie | Stan po błędzie |
| --- | --- | --- |
| K1 zwrócone jako `Result` lub nieoczekiwany wyjątek C++ wychodzący z rdzenia | `InternalError` | Moduł skazany; chronione wejścia odmawiają do restartu interpretera; `close()` pozostaje dostępne |
| K2, odmowa planu | `PlanError`: składnia, kompilacja, uszkodzony deskryptor | Można poprawić dane i spróbować ponownie; nieudany `compile()` nie pozostawia starego planu |
| K3, odmowa żądania | `ConfigError`, również `ValueError` | Instancja pozostaje używalna |
| K4, błąd środowiska | `IOError`, również `OSError` | Awaria slotu zatrzymuje plan do rekompilacji; odmowa kompilacji nie tworzy planu |
| K5, niepoprawna wartość danych | `None` lub `NaN` | Plan pracuje dalej; ostrzeżenie silnika jest kompilowane poza Release |
| K6, przestarzała składnia | `DeprecationWarning` z `compile()` | Plan pozostaje używalny |
| K7, abort lub błąd poza obsługiwaną granicą | Zakończenie procesu | Kernel trzeba uruchomić ponownie |

`IOError.errno` zachowuje kod systemowy albo używa EIO bez kodu; `filename` jest ustawiane, gdy wywołanie przyjmowało ścieżkę jako argument. W innych przypadkach ścieżka może być w komunikacie. Błędy nazwy pola/strumienia, indeksu, konwersji tablic i sygnatury mogą dawać standardowe `KeyError`, `IndexError`, `ValueError` lub `TypeError`; nie każdy wyjątek dziedziczy po `RetractorDBError`.

`InputPending` i `InputFull` (od wydania 0.1.18) nie oznaczają awarii. Pierwszy mówi, że slot czeka na [rekord z Pythona](#rekordy-z-pythona), drugi, że blok nie mieści się w kolejce. Plan, kolejka i `failed` pozostają bez zmian.

Rdzeń zwraca obsługiwalne błędy jako `rdb::Result<T>`; binding przekłada kategorię `Error` na powyższe klasy wyjątków Pythona. Błąd I/O przy odczycie deskryptora daje `IOError` z pierwotnym `errno`, a nie `CorruptDescriptor`; ta druga klasa dotyczy błędnej treści. Nieoczekiwany wyjątek C++ z wywołania rdzenia, np. `bad_alloc` lub `length_error`, daje `InternalError` i skaża moduł. Wyjątkiem jest brak pamięci w `push()`: daje `MemoryError`, a moduł pozostaje używalny. Nie przechwytuj `InternalError` z zamiarem dalszego liczenia w tym samym kernelu.

`rdb::fatal()` i `RDB_ASSERT` wywołują osobny, niewracający handler procesu. Domyślnie kończy on hosta przez `abort` (SIGABRT), także kernel Jupyter; binding nie zamienia tej ścieżki na wyjątek Pythona. `xretractor` instaluje własny handler kończący proces z kodem 1 i sprzątaniem IPC. Handler jest polityką całego procesu, a nie pojedynczego Engine. `RDB_NOEXCEPT_CHECK=OFF` nie zmienia tego zachowania. Błędy w funkcji `noexcept` albo podczas destrukcji również nie mają ogólnej gwarancji przeżycia interpretera.

Niepoprawne wejście nie powinno trafiać do ścieżki fatal: kompilator odrzuca m.in. rozplot `&` lub `%` z argumentem równym interwałowi źródła lub od niego krótszym jako `CompileError`. Można poprawić plan i ponownie użyć Engine. Granicę Result, wyjątku C++ oraz SIGABRT sprawdzają testy podprocesów w `test_error_classes.py` i `test_fatal_paths.py`; odmowę rozplotu sprawdzają również regresje `ut_compiler`.

## Własność pamięci, NumPy i DLPack

| Operacja | Kształt i własność |
| --- | --- |
| `to_numpy(stream, fields=None, dtype="float64", first=None, count=None)` | `(rekordy, wartości)`; nowa tablica, kopia wyników silnika |
| `window(stream, fields=..., size=..., stride=1, dtype="float32")` | `(liczba_okien, size, wartości)`; ciągła tablica należąca do `Window` |
| `Window.to_numpy()`, `np.asarray(window)` | Udostępnia tablicę okna bez kolejnej kopii przy zgodnym dtype |
| `torch.from_dlpack(window)` | Współdzieli tę tablicę CPU; nie pamięć silnika |

Kolejność `fields` określa oś wartości; tablice numeryczne są spłaszczane. STRING, INTPAIR i IDXPAIR nie mają gęstej reprezentacji numerycznej. Typy eksportu to `float32`, `float64`, `int32`, `int64`. NULL staje się NaN dla float; dla int NULL, nieskończoność i wynik poza zakresem powodują `ValueError`. Skończone wartości ułamkowe są obcinane w kierunku zera. Projekcja przechodzi przez double, dlatego pełnej dokładności dużych liczb całkowitych szukaj w `Record`, nie w gęstej tablicy.

`size` i `stride` muszą być dodatnie. Dla mniej niż `size` rekordów powstaje `(0, size, wartości)`. Dla N zachowanych rekordów liczba okien wynosi `1 + (N-size)//stride`, gdy N >= size. Okno korzysta z `sliding_window_view`, po czym kopiuje wybrane okna do ciągłej tablicy. Tablice i tensory pozostają ważne po następnych slotach, zamknięciu i zniszczeniu silnika. Zmiana tablicy okna jest widoczna we współdzielącym tensorze, ale nie modyfikuje wyników silnika.

## Urządzenia, PyTorch i wątki

`retractordb.torch.as_tensor(window, device="cpu")` współdzieli pamięć CPU; jawny inny `device` wykonuje transfer i kopię. `StreamDataset(engine, stream, fields=..., window=..., stride=1, dtype=torch.float32, device="cpu")` daje elementy `(size, wartości)`. Każda iteracja odczytuje bieżące wyniki, więc nowe sloty mogą dodać okna do kolejnej epoki.

Dla `StreamDataset` używaj `DataLoader(..., num_workers=0)`. Worker jest odrzucany przed dostępem do silnika; `fork` oraz tworzenie Engine w initializerze workera nie należą do kontraktu tego datasetu. Serializuj wszystkie wywołania jednej instancji, również odczyty, właściwości, `compile()` i `close()` podczas `run()`. GIL nie chroni stanu silnika; równoczesna kompilacja lub wykonanie osobnych instancji nie ma ogólnej gwarancji bezpieczeństwa wątkowego.

CPU/DLPack nie przypina buforów silnika i nie zapewnia przypiętej pamięci hosta dla CUDA. Transfer na CUDA jest osobną operacją. MPS odrzuca float64 przed transferem; wybierz float32. Test CPU tej odmowy nie jest odbiorem sprzętowym MPS. Demonstracja Colab T4 z #448 używa CUDA, fp16 i GradScaler; nie stanowi dowodu dla wszystkich urządzeń.

### Okna składane na urządzeniu

Od wydania 0.1.18 `retractordb.torch.DeviceWindowLoader` przenosi rekordy strumienia na urządzenie raz i dopiero tam składa z nich batche okien. `StreamDataset` w każdej epoce tworzy wszystkie okna w pamięci hosta, więc transfer i pamięć rosną z liczbą i długością okien. Tutaj rosną tylko z liczbą rekordów. Okna są takie same jak w `Engine.window()` dla tych samych rekordów, a przy `shuffle=False` mają też tę samą kolejność.

```python
import numpy as np
import torch
import retractordb as rdb
from retractordb.torch import DeviceWindowLoader

samples = np.sin(np.arange(1500) / 10).astype("float32")

with rdb.Engine() as engine:
    engine.compile("""
        DECLARE x FLOAT STREAM src, 1/100 TEXTFILE 'x.txt'
        SELECT x*2 STREAM dst FROM src
    """, inputs=["src"])
    engine.push("src", samples[:1000])
    engine.run()

    loader = DeviceWindowLoader(engine, "dst", fields=["dst_0"], window=64, batch_size=32)
    model = torch.nn.Linear(63, 1).to(loader.device)
    optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
    for epoch in range(2):
        for batch in loader:  # (do 32 okien, 64 rekordy, 1 wartość) na loader.device
            optimizer.zero_grad()
            loss = torch.nn.functional.mse_loss(model(batch[:, :-1, 0]), batch[:, -1])
            loss.backward()
            optimizer.step()
        if epoch == 0:
            engine.push("src", samples[1000:])
            engine.run()
            assert loader.refresh() == 500
    assert loader.record_count == 1500 and loader.window_count == 1437
```

| Element API | Kontrakt |
| --- | --- |
| `DeviceWindowLoader(engine, stream, *, fields, window, stride=1, batch_size=256, device=None, dtype=torch.float32, shuffle=True, generator=None, drop_last=False, max_records=None)` | Od razu czyta rekordy, które strumień ma w tej chwili. `device=None` wybiera dostępny akcelerator, a bez niego CPU; wymaga torch 2.6 lub nowszego, na starszym podaj urządzenie jawnie |
| `for batch in loader`, `len(loader)` | Batche `(okna, window, wartości)` na urządzeniu i ich liczba. Iteruj po loaderze bezpośrednio, bez `DataLoader` |
| `refresh()` | Dociąga rekordy, które przybyły od ostatniego odczytu, i zwraca ich liczbę. Poza utworzeniem loadera to jedyne wywołanie, które sięga do silnika |
| `first_record`, `record_count`, `window_count` | Indeks najstarszego rekordu na urządzeniu, liczba rekordów i liczba okien |
| `transferred_bytes` | Bajty przesłane z hosta na urządzenie od utworzenia loadera |

Epoka obejmuje rekordy z chwili `iter()`, więc `refresh()` wywołane w jej trakcie widać dopiero w następnej. Batch jest kopią i wolno go zmieniać. Gdy rekordów jest mniej niż `window`, epoka nie ma żadnego batcha i nie jest to błąd. Tasowanie odbywa się na urządzeniu; aby je powtórzyć, podaj `generator` utworzony na tym samym urządzeniu.

Rekordy raz przeczytane zostają na urządzeniu także wtedy, gdy strumień już je usunął. `max_records` zostawia tylko najnowsze i odcina wielokrotność `stride`, dzięki czemu pozostałe okna się nie przesuwają. Blok na urządzeniu może zajmować dwa razy więcej miejsca, niż potrzebują jego rekordy. Jeśli strumień usunął rekordy, których loader nie zdążył przeczytać, `refresh()` zgłasza `RetentionGap` (podklasa `IndexError`) i niczego nie zmienia. Okna nigdy nie przechodzą przez taką lukę; nowy loader zacznie od najstarszego zachowanego rekordu.

Loader należy do jednego planu: po każdym `compile()`, także nieudanym, utwórz nowy. `refresh()` starego loadera zgłasza `IndexError` i niczego w nim nie zmienia.

| Urządzenie | Zachowanie |
| --- | --- |
| CUDA | Rekordy przechodzą przez wielokrotnie używany bufor w przypiętej pamięci hosta i są kopiowane na osobnym strumieniu CUDA, więc kopia nie czeka na trening, który jest już w kolejce |
| MPS | Bez przypinania pamięci. `float64` daje `ValueError`, zanim cokolwiek trafi na urządzenie; użyj `float32`. Gdy model używa operacji, której MPS nie ma, ustaw `PYTORCH_ENABLE_MPS_FALLBACK=1` |
| CPU | Ta sama klasa i te same wyniki, bez akceleratora |

`refresh()` podlega tym samym regułom wątków co inne wywołania silnika: wywołuj je w wątku, który prowadzi `Engine`. W workerze `DataLoader` jest odrzucane jako `ValueError`. Obie ścieżki na swoim urządzeniu porównasz skryptem [`bench_feed.py`](https://github.com/michalwidera/retractordb/blob/master/api/python/benchmarks/bench_feed.py), a próby na CUDA i MPS opisuje [#723](https://github.com/michalwidera/retractordb/pull/723).

## Ograniczenia planu osadzonego

`compile()` odrzuca `DUMP`, `SYSTEM`, dyrektywę `ROTATION` (w komunikacie błędu oznaczaną identyfikatorem planu `:ROTATION`) oraz źródła `DEVICE`, poza strumieniami z [`inputs`](#rekordy-z-pythona), jako `CompileError`: wymagają stanu lub fazy wykonania serwisu, których Engine nie ma. Brak pliku wejścia daje opisany wyżej `IOError`. Cele mobilne nie są dostępne. Pełny serwis oraz jego konfiguracja pozostają domeną `xretractor`.

Osadzony silnik podlega temu samemu [horyzontowi osi czasu](../realizacja-zapytan/algorytm-przegladu-drzewa-zapytan.md#horyzont-osi-czasu). Próba wykonania slotu za horyzontem zgłasza `ConfigError` i ustawia stan `failed`. Opcja automatycznego restartu epoki dotyczy `xretractor`.

## Źródła i testy kontraktu

| Obszar | Źródła w repozytorium silnika | Testy w `api/python/tests` |
| --- | --- | --- |
| Plan, EOF, rekompilacja i katalog | `src/embed/engine.cc`, `storageGuard.cc`, `src/python/module.cpp` | `test_engine.py`, C++ `ut_embedEngine` |
| Rekordy z Pythona | `src/rdb/lib/facchost.cc`, `src/embed/engine.cc`, `retractordb/engine.py`, `retractordb/records.py` | `test_push.py`, C++ `ut_facchost`, `ut_embedEngine` |
| Deskryptory i odczyt offline | `src/python/module.cpp`, `src/rdb/lib/descriptor.cc` | `test_descriptor.py`, `test_storage.py` |
| K1-K7 i powtórne użycie | `src/include/rdb/error.hpp`, `src/rdb/lib/error.cc`, `src/include/fatalError.hpp`, `src/python/module.cpp` | `test_error_classes.py`, `test_fatal_paths.py`, `test_reentry.py` |
| Kopie, okna i urządzenia | `retractordb/engine.py`, `retractordb/torch.py`, `src/python/module.cpp` | `test_window.py`, `test_device_loader.py` |
| Izolacja i zgodność logiczna | `src/embed/engine.cc`, `src/retractor/lib/dataModel.cpp` | `test_isolation.py`, `test_reference.py` |

Ścieżki `retractordb/*.py` są względem `api/python/`. Nazwy testów określają pokrycie, nie deklarują wykonania na wszystkich platformach. `test_reference.py` porównuje wspólny zakres z `xretractor -u`, włącznie ze schematem, NULL, metadanymi i logicznym harmonogramem; nie mierzy czasu rzeczywistego. Odmowę brakującego źródła sprawdzają osobno `test_engine.py`, `ut_embedEngine` i `it_untileof_stop-missing-sources` (#488). Funkcje tylko serwisowe pozostają poza tym porównaniem. Warunki i wyniki konkretnego odbioru należy zapisać osobno.
