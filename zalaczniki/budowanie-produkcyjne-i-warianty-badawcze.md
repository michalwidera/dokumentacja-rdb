# Budowanie produkcyjne i warianty diagnostyczne

Skrypt `scripts/buildrdb.sh` udostępnia produkcyjne budowanie `release` oraz tryby diagnostyczne. Warianty `release-ablation` i `probe` mają osobne konfiguracje CMake, katalogi wynikowe i generatory Conan. Kontrola gotowej binarki potwierdza użyte przełączniki. Przygotowanie narzędzi i instalację opisuje [Instalacja systemu](../instalacja-systemu/).

> **⚠️ Ostrzeżenie**
>
> Binarki z `release-dirty`, `release-ablation` i `probe` są wariantami diagnostycznymi. Nie należy ich instalować ani pakować jako wydania produkcyjne.

## Tryby budowania

| Polecenie | Przeznaczenie | Katalog binarny |
| --- | --- | --- |
| `scripts/buildrdb.sh release` | zweryfikowane wydanie produkcyjne | `build/Release` |
| `scripts/buildrdb.sh release-dirty` | diagnostyka lokalnych zmian, bez kwalifikacji produkcyjnej | `build/Release` |
| `scripts/buildrdb.sh release-ablation` | wybrana konfiguracja optymalizatora i sondy | `build/Release-Ablation/<konfiguracja>` |
| `scripts/buildrdb.sh probe` | diagnostyka z włączoną sondą | `build/Release-Probe` |

Tryby `release-ablation` i `probe` korzystają również z osobnych katalogów generatorów Conan:

- `build/Conan-Release-Ablation/<konfiguracja>`,
- `build/Conan-Release-Probe`.

Dzięki temu ich cache CMake, definicje kompilatora i binaria nie są zapisywane w produkcyjnym `build/Release`.

`release-dirty` dopuszcza niezatwierdzone zmiany i przebudowuje ten sam katalog `build/Release`, którego używa `release`. Nadal jawnie ustawia przełączniki optymalizatora i sprawdza `--build-info`, ale wynik służy do diagnostyki zmian przed commitem. Nie jest izolowanym wariantem ani wydaniem produkcyjnym; przed przygotowaniem wydania należy ponownie wykonać `release` z czystego drzewa.

## Kontrakt produkcyjnego `release`

Polecenie:

```bash
scripts/buildrdb.sh release
```

działa w trybie *fail closed*: każda niespełniona kontrola przerywa budowanie. Skrypt:

1. wymaga repozytorium Git oraz całkowicie czystego drzewa roboczego;
2. odrzuca zmiany śledzone, staged i pliki nieśledzone;
3. usuwa poprzedni katalog `build/Release`;
4. usuwa z procesu konfiguracji typowe zmienne pozwalające wstrzyknąć flagi kompilatora, linkera lub CMake;
5. jawnie przekazuje pełną konfigurację produkcyjną;
6. buduje binarkę w świeżym katalogu;
7. odczytuje konfigurację z gotowego `xretractor`;
8. ponownie sprawdza czystość drzewa źródeł.

Zmienne usuwane ze środowiska procesu budowania to między innymi `CFLAGS`, `CPPFLAGS`, `CXXFLAGS`, `LDFLAGS`, `CMAKE_ARGS`, `CMAKE_GENERATOR` oraz `CMAKE_TOOLCHAIN_FILE`. Zmienne uruchomieniowe sondy `RDB_BENCH_CSV` i `RDB_BENCH_PLAN` również nie są przekazywane.

Konfiguracja produkcyjna jest zawsze następująca:

```text
RDB_OPT_DEDUP_SUBSTRATES=ON
RDB_OPT_SHARE_EQUIVALENT_SELECTS=ON
RDB_OPT_COMMUTATIVE_ADD=ON
RDB_OPT_FACTOR_MATCHED_HASH_TIMEMOVES=ON
RDB_BENCH_PROBE=OFF
RDB_OPT_SIMPLIFY_EXPRESSIONS=ON
```

Po kompilacji skrypt wykonuje:

```bash
build/Release/src/retractor/xretractor --build-info
```

i porównuje wynik z powyższym zestawem. Brak binarki albo choć jedna inna wartość kończy `release` błędem.

> **ℹ️ Info**
>
> Kontrola czystości Git dowodzi, że budowanie nie korzysta z lokalnych, niezatwierdzonych zmian. Nie dowodzi poprawności zawartości zatwierdzonego commitu. Za tę część odpowiadają przegląd zmian, testy i CI.

## Warianty z wyłączanymi optymalizacjami

Polecenie:

```bash
scripts/buildrdb.sh release-ablation
```

otwiera podmenu pozwalające niezależnie przełączać:

```text
RDB_OPT_DEDUP_SUBSTRATES
RDB_OPT_SHARE_EQUIVALENT_SELECTS
RDB_OPT_COMMUTATIVE_ADD
RDB_OPT_FACTOR_MATCHED_HASH_TIMEMOVES
RDB_BENCH_PROBE
RDB_OPT_SIMPLIFY_EXPRESSIONS
```

Każdy wariant otrzymuje katalog opisujący pełną konfigurację, na przykład:

```text
build/Release-Ablation/dedup-OFF_share-ON_comm-ON_factor-ON_probe-OFF_simplify-ON
```

Wartości wszystkich sześciu przełączników są przekazywane jawnie. Zapobiega to dziedziczeniu wartości zapisanych przez wcześniejszą konfigurację w `CMakeCache.txt`.

Konfiguracja:

```text
RDB_OPT_SHARE_EQUIVALENT_SELECTS=OFF
RDB_OPT_COMMUTATIVE_ADD=ON
```

jest niedozwolona. Kanonizacja przemiennego dodawania jest częścią współdzielenia równoważnych obliczeń `SELECT`, dlatego podmenu i CMake odrzucają takie połączenie.

Po zbudowaniu wariantu skrypt porównuje `--build-info` z wartościami wybranymi w podmenu. Niezgodność jest błędem konfiguracji.

## Sonda pomiarowa

`RDB_BENCH_PROBE` jest opcjonalną instrumentacją, a nie optymalizacją planu. Polecenie:

```bash
scripts/buildrdb.sh probe
```

buduje wariant ze wszystkimi optymalizacjami włączonymi oraz:

```text
RDB_BENCH_PROBE=ON
```

Binarka trafia do `build/Release-Probe`. Jest zbudowana na zoptymalizowanym kodzie `Release`, ale nie jest binarką produkcyjną.

W `release-ablation` sondę można włączyć albo wyłączyć niezależnie od konfiguracji optymalizatora.

Sonda nie uczestniczy w wyborze ani kolejności przebiegów optymalizatora. Nie jest jednak instrumentacją o zerowym koszcie: `RDB_BENCH_PLAN` dodatkowo przegląda plan i zapisuje statystyki, a `RDB_BENCH_CSV` wykonuje pomiary zegara i operacje plikowe. Sonda jest więc semantycznie nieinwazyjna, ale jej narzut może wpływać na mierzone czasy.

Jeżeli binarka ma `RDB_BENCH_PROBE=ON`, a podczas kompilacji ustawiona jest zmienna `RDB_BENCH_PLAN`, kompilator zapisuje na standardowe wyjście błędów stabilny wiersz:

```text
REWRITE_APPLIED r1=<liczba> r2=<liczba> r3=<liczba>
```

Liczniki są zerowane przed każdym wywołaniem kompilatora. `r1` zlicza zastosowane uproszczenia przesunięć w przeplocie. `r2` zlicza unikalne węzły `STREAM_ADD`, w których kompilator zamienił kolejność argumentów przy porównywaniu planów. `r3` oznacza liczbę uproszczeń programów pól i warunków `RULE`: zwinięć stałych, połączeń ogonów stałych i usuniętych elementów neutralnych, a także zastąpień powtórzonego dokładnego czynnika potęgą (`E*E*E -> E^3`). Ostatnia reguła obejmuje tylko typy `BYTE`, `INTEGER`, `UINT` i `RATIONAL`; nie przepisuje mnożenia `FLOAT` ani `DOUBLE`. Liczniki opisują zastosowane przepisania, a nie przyspieszenie. Przy `RDB_BENCH_PROBE=OFF` kod liczników nie trafia do binarki i wiersz `REWRITE_APPLIED` nie jest emitowany.

## Strumienie w pamięci bez pliku `.meta`

Dane strumieni w pamięci (`VOLATILE` i `STORAGE MEMORY`) nie trafiają na dysk, ale silnik domyślnie zapisuje tam ich indeks `NULL`: przy każdym rekordzie otwiera i zapisuje plik `.meta`. Zgłoszenie [#711](https://github.com/michalwidera/retractordb/issues/711) opisuje silnik, który tego pliku nie tworzy. Kod źródłowy od wydania 0.1.17 już to umożliwia: silnik zbudowany z opcją CMake `RDB_MEMORY_INDEX_IN_RAM=ON` działa tak, jak opisuje zgłoszenie.

Opcja jest domyślnie wyłączona (`OFF`), także w `scripts/buildrdb.sh release` i w gotowych paczkach, więc wariant trzeba zbudować samodzielnie. W katalogu repozytorium `retractordb`:

```bash
scripts/buildrdb.sh release
B=$PWD/build/Release-MemoryIndex
cmake -S . -B "$B" -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE="$PWD/build/Release/generators/conan_toolchain.cmake" \
  -DCMAKE_INSTALL_PREFIX="$B/installed" -DRDB_MEMORY_INDEX_IN_RAM=ON
cmake --build "$B"
```

Pierwsze polecenie przygotowuje między innymi toolchain Conan, z którego korzysta konfiguracja wariantu. Programy powstają w `build/Release-MemoryIndex/src` i nie zastępują produkcyjnego `build/Release`.

| Zachowanie | `OFF` (domyślnie) | `ON` |
| --- | --- | --- |
| Indeks `NULL` strumienia w pamięci | w pliku `.meta` | tylko w pamięci procesu |
| Pliki strumienia w pamięci | `.desc` i `.meta` | `.desc` |
| Polecenie `meta` w `xtrdb` po zakończeniu silnika | pokazuje zachowany indeks | `meta file not found` |
| Wartości i `NULL` u czytelników strumienia | bez różnic | bez różnic |
| Strumienie zapisywane na dysku | bez różnic | bez różnic |

Zysk to krótsza obsługa każdego rekordu strumienia w pamięci. Plik `.meta` pozostawiony przez silnik z `OFF` znika przy starcie planu.

`xretractor --build-info` nie pokazuje tej opcji. Wartość użytą w danym katalogu budowania podaje polecenie `grep RDB_MEMORY_INDEX_IN_RAM build/Release-MemoryIndex/CMakeCache.txt`. Testy wariantu korzystają z programów znalezionych w `PATH`, dlatego przed ich uruchomieniem trzeba wskazać właściwy katalog:

```bash
export PATH="$B/src/retractor:$B/src/rdb:$B/src/qry:$PATH"
ctest --test-dir "$B/test" -LE 'valgrind|api' --output-on-failure
```

Opcja jest tymczasowa: docelowo zachowanie `ON` zastąpi domyślne, a przełącznik zniknie.

## Ręczna kontrola wariantu

Każdy `xretractor` udostępnia:

```bash
ścieżka/do/xretractor --build-info
```

Polecenie wypisuje konfigurację i kończy działanie bez uruchamiania silnika (równoważny skrót: `-b`). Jest obsługiwane przed wczytaniem i walidacją pliku konfiguracyjnego, więc daje poprawny wynik także wtedy, gdy konfiguracja hosta uniemożliwiłaby normalny start programu. Przykładowy wynik wariantu produkcyjnego:

```text
RDB_OPT_DEDUP_SUBSTRATES=ON
RDB_OPT_SHARE_EQUIVALENT_SELECTS=ON
RDB_OPT_COMMUTATIVE_ADD=ON
RDB_OPT_FACTOR_MATCHED_HASH_TIMEMOVES=ON
RDB_BENCH_PROBE=OFF
RDB_OPT_SIMPLIFY_EXPRESSIONS=ON
```

Nazwa katalogu jest pomocnicza; informacja z binarki jest ostatecznym potwierdzeniem użytych definicji kompilatora.

## Testy wariantów

Wyłączenie optymalizacji może zmienić strukturę planu i dostępność testów wymagających konkretnego kształtu. Porównaj wyniki zapytań w obu wariantach.

CTest przypisuje testom wymagającym konkretnej optymalizacji etykiety `requires_*` i może je wyłączyć dla niezgodnej konfiguracji. Etykieta `expected_ablation_failure` opisuje wtedy oczekiwaną niedostępność testu kształtu planu, a nie przyzwolenie na różnicę semantyczną.

Procedura oceny błędu powinna być następująca:

1. uruchomić ten sam test w konfiguracji produkcyjnej;
2. potwierdzić, że przechodzi z wymaganymi optymalizacjami;
3. uruchomić go w badanym wariancie;
4. wykazać związek błędu z wyłączonym przełącznikiem;
5. jeżeli test wymaga wyłączonego przebiegu, wyłączyć go dla tego wariantu;
6. każdy inny błąd traktować jako regresję.

Test `it_optimizer_ablation-build-info` kontroluje zgodność informacji raportowanej przez binarkę z konfiguracją CMake. Pozostałe testy `it_optimizer_ablation-*` sprawdzają strukturę planów i porównania semantyczne między wariantami.

Jeśli plany zaczynają emitować rekordy w różnych slotach, porównaj dane według indeksu logicznego. Zmianę wartości, mapy `NULL`, deskryptora publicznego, początku logicznego lub polityki materializacji traktuj jako regresję.

## Pakowanie

Pakiety produkcyjne należy przygotowywać dopiero po poprawnym, zweryfikowanym `release`:

```bash
scripts/buildrdb.sh release package
```

Opcja `package` ponownie ustawia produkcyjne wartości przełączników i przebudowuje wybrany katalog przed uruchomieniem CPack. Nie należy uruchamiać pakowania na katalogach `Release-Ablation` ani `Release-Probe`.

Domyślnie pakiety CLI zawierają `xretractor`, `xqry`, `xtrdb` i [`rql2svg`](opcje-wywolania/rql2svg.md). W katalogu `share/doc/retractordb/` względem prefiksu instalacji znajdują się `LICENSE`, wspólny plik `THIRD-PARTY-NOTICES.md` z notami licencyjnymi zależności silnika i `rql2svg` oraz instrukcja `rql2svg/README.md`. [Zestawienie licencji](https://github.com/michalwidera/retractordb/blob/v0.1.17/MATRIX_LICENSE_PL.md) opisuje składniki wydania 0.1.17.

| Wariant | Zawartość domyślna i ścieżki |
| --- | --- |
| Linux: `package` (DEB/TGZ) | Programy w `/usr/bin`, dokumentacja w `/usr/share/doc/retractordb/`, jednostka systemd, skrypt `xretractor-stop-post`, domyślny TOML i przykłady konfiguracji. |
| Linux: `package-portable` | Ścieżki względne `bin/`, `share/doc/retractordb/` i `share/retractordb/retractor.toml`. Jednostkę systemd może utworzyć instalator webowy. |
| Rozwojowy port Apple: `package` (TGZ) | Prefiks `/usr/local`, bez komponentu usługowego systemd; brak dostarczonej konfiguracji launchd. |

CPack nie generuje pakietu źródłowego. Test `it_packaging` sprawdza dokładną zawartość DEB, jeśli dostępne jest `dpkg-deb`, oraz archiwum portable. Skrypty przygotowania linuxowych zasobów wydania znajdują się w `scripts/release_package/`; ich wykonanie i publikacja są odrębne od lokalnej instalacji.

## Możliwości platformy i sanitizery

Konfiguracja CMake sprawdza dostępne funkcje platformy i zapisuje wyniki `RDB_HAS_*` w `generated/platformConfig.h`. Lista `RDB_PLATFORM_FALLBACKS` określa świadomie dopuszczone ścieżki zastępcze. Na Linuksie domyślnie jest pusta. Jeśli kontrolowana próba wybiera niezadeklarowaną ścieżkę, konfiguracja kończy się błędem; najpierw należy sprawdzić `CMakeFiles/CMakeConfigureLog.yaml`, zamiast automatycznie dopisywać brakującą funkcję do listy.

Opcja CMake `-DRDB_SANITIZE=address,undefined` włącza AddressSanitizer i UndefinedBehaviorSanitizer. Gdy lista zawiera `undefined`, konfiguracja dopisuje `float-cast-overflow`: kontrolę konwersji liczby zmiennoprzecinkowej poza zakres typu całkowitego. Clang ma ją w grupie `undefined`, a GCC nie. Wykrycie niezdefiniowanego zachowania przerywa wykonanie (`-fno-sanitize-recover=undefined,float-cast-overflow`). W wydaniach do 0.1.17 włącznie build GCC nie wykrywa takiej konwersji. `RDB_SANITIZE` jest argumentem konfiguracji CMake, a nie dodatkową opcją `buildrdb.sh`. Sanitizery wymagają przebudowania testowanych binariów.

Na Linuksie okresowy przebieg CI (`manual-nightly-full`, zadanie `build-debug-sanitize-mydocker` w `.circleci/config.yml`) oraz jego lokalny odpowiednik `scripts/test-ci.sh --profile nightly-sanitize` konfigurują `build/Debug` z `-DRDB_SANITIZE=address,undefined`, budują i instalują binaria z równoległością 4, ustawiają `ASAN_OPTIONS=log_path=<katalog_roboczy>/build/sanitizer-logs/asan` oraz `UBSAN_OPTIONS=print_stacktrace=1`, a następnie uruchamiają:

```bash
ctest -j 4 -V -LE 'valgrind|api' -E '^it_packaging$'
```

Po głównym przebiegu `ctest` wykonywane są zawsze testy API (`cmake --build build/Debug --target test-api`) oraz kontrola `Sanitizer reports (ASan/LSan)`, która kończy zadanie błędem, gdy w `build/sanitizer-logs/` powstał jakikolwiek raport ASan lub LSan (także jeśli skrypt testu nie przekazał błędu do CTest). Raporty UBSan trafiają na `stderr` i przerywają proces kodem `1`.

Filtr `-E` wyłącza z `nightly-sanitize` tylko `it_packaging`: CPack kompresujący binaria `Debug` z instrumentacją ASan przekracza limit czasu 60 s, a sam test sprawdza układ pakietów zamiast wykonywać kod silnika. Scenariusz nadal biegnie w zwykłych przebiegach `Debug` i `Release`.

Na rozwojowym porcie Apple gotowym wejściem jest `scripts/macos-build.sh --sanitize`. Zwykły przebieg testów bez Valgrinda nie włącza sanitizerów automatycznie. `scripts/macos-build.sh release` wybiera konfigurację Release, ale nie realizuje produkcyjnego kontraktu `buildrdb.sh release`. Pełny przebieg i ograniczenia opisuje [środowisko rozwojowe Apple](../instalacja-systemu/source-build.md#środowisko-rozwojowe-apple).

## Opcjonalne API klienckie

Katalog `api/` jest rozwijany i testowany razem z silnikiem, ale nie należy do domyślnego produktu. Zwykłe cele `ninja`, `ninja install`, `ninja test` oraz `ninja package` pozostawiają biblioteki i testy API poza wynikiem.

Jawne wejścia są rozdzielone:

| Polecenie | Znaczenie |
| --- | --- |
| `ninja install-withapi` | Buduje i instaluje silnik oraz komponent `api`. |
| `ninja test-api` | Buduje testowego klienta C++ i uruchamia testy z etykietą `api`. |
| `cmake -DRDB_WITH_API=ON .` | Dołącza komponent `api` do pakietów CPack; zwykły cel `test` przestaje wtedy odfiltrowywać etykietę `api`. |

Przełącznik pakowania musi być ustawiony podczas konfiguracji, ponieważ CPack ustala listę komponentów właśnie wtedy. Bez `RDB_WITH_API=ON` pakiety nie zawierają bibliotek API; pozostała zawartość zależy od wariantu pakietu opisanego wyżej. Test `it_packaging` chroni domyślny zestaw Linux DEB i portable.

Cele C++ API są zawsze znane CMake, ale mają `EXCLUDE_FROM_ALL`. Reguły instalacji należą do osobnego komponentu `api`, więc samo `ninja install` ich nie wykonuje. Szczegóły użycia bibliotek i kontraktu JSONL zawiera rozdział [API monitorowania strumieni](api-monitorowania-strumieni.md).
