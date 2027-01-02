# Mechanizm rotacji plików

Przez rotację plików rozumiemy kontrolowane zamykanie bieżącego zestawu plików danych i metadanych oraz przeniesienie ich do wersji historycznych (`.old<N>`), tak aby nowa sesja mogła rozpocząć zapis od czystego stanu bez utraty wcześniejszych pomiarów. Stosuje się to po to, aby oddzielić kolejne sesje akwizycji, zachować pełną ścieżkę audytu i ułatwić diagnostykę problemów w czasie. Celem rotacji jest jednocześnie utrzymanie porządku operacyjnego (aktualny zestaw roboczy + archiwum sesji) oraz zapewnienie możliwości odtworzenia i porównania danych historycznych.

## Domyślne zachowanie (bez dyrektywy `ROTATION`)

Bez dyrektywy `ROTATION` w skrypcie RQL, `xretractor` przy każdym starcie **usuwa** pliki artefaktów (dane binarne, `.desc`, `.meta`) i zaczyna rejestrację od nowa.

Rotacja i usuwanie nie dotyczą efemerydów (`DECLARE`). Nie znaczy to, że efemeryda nie ma żadnego pliku: jej źródło danych (plik tekstowy, urządzenie) jest zewnętrzne wobec systemu i nietykalne, a obok niego powstaje deskryptor `.desc` opisujący schemat odczytu - `storage::attachDescriptor()` zapisuje go dla każdego strumienia, także deklarowanego. Efemeryda nie dostaje natomiast indeksu `.meta`: fabryka `makeMetaIndex()` wstrzykuje dla źródeł deklarowanych wariant **inertny** (`metaData` z pustą ścieżką pliku), który utrzymuje wzorce null w pamięci i nie wykonuje żadnego I/O. Jest to więc brak persystencji metadanych, nie brak samego obiektu indeksu.

## Dyrektywa `ROTATION` i licznik sesji

Dyrektywa `ROTATION` włącza tryb zachowania historii. Przyjmuje ścieżkę do pliku przechowującego trwały licznik sesji:

```rql
ROTATION 'rdb_counter'
```

Fabryka `PersistentCounter::create()` wczytuje wartość `N` z pliku i zapisuje `N+1`, rezerwując numer następnej sesji przed zwróceniem gotowego obiektu i rozpoczęciem archiwizacji. `getCount()` nadal zwraca `N`, używane w przyrostkach bieżącej sesji. Brak pliku oznacza pierwsze użycie i numer 0; istniejący plik pusty, nieczytelny lub niezawierający poprawnej nieujemnej liczby zatrzymuje start. Awaria procesu może zużyć numer bez utworzenia kompletu archiwów, dlatego luki w numeracji są dopuszczalne. Wartość licznika nie dowodzi zakończenia poprzedniej rotacji.

Przed startem, dostarczeniem planu do działającej usługi i przy `xqry --reset` licznik jest odczytywany bez rezerwacji numeru. Potwierdzony brak pliku jest poprawny; odczytana wadliwa zawartość (np. pusty plik, `-1` lub tekst) jest odmową planu. Błąd sprawdzenia, otwarcia albo odczytu, w tym katalog zamiast pliku licznika, jest błędem środowiska. Start i dostarczenie rozróżniają je kodami `EPROTO` i `EIO` (na Linuksie `71` i `5`). Przy resecie obie przyczyny dają `Rejected:` przed zmianą planu; dotychczasowy plan nadal działa. Tryb `-c` nie czyta licznika.

W jednostce systemd odmowa planu przy starcie opróżnia plik zapytań usługi, natomiast błąd środowiska pozostawia go do ponownego uruchomienia po naprawie. Poza jednostką plik operatora pozostaje nietknięty.

Po skasowaniu licznika istniejące archiwa `.old<N>` zostają, a numeracja rusza od pierwszego numeru wolnego dla wszystkich plików planu. Jeżeli numer zostanie zajęty dopiero w trakcie sesji, cała sesja dostaje przy zamknięciu jeden następny wolny numer. Gdy licznika nie da się wtedy zapisać, pliki zostają pod nazwami roboczymi i archiwizuje je następny start. Wydania do 0.1.18 włącznie po skasowaniu licznika zaczynają od 0 i nadpisują archiwa o zajętych numerach.

Zapis licznika przechodzi przez plik tymczasowy: jego treść jest synchronizowana przez `fsync`, a następnie `rename` zastępuje plik docelowy. Błąd przed zakończeniem tej podmiany wraca z fabryki jako `Result` z kategorią `Errc::IO`; xretractor zatrzymuje start kodem `EIO`, bez opróżnienia planu usługi. Tak samo traktowany jest błąd odczytu lub wadliwa zawartość wykryta dopiero przy tworzeniu obiektu, po wcześniejszej kontroli. Po podmianie silnik próbuje wykonać `fsync` katalogu; błąd tej operacji jest raportowany na poziomie ERROR, lecz nie cofa rezerwacji ani nie zatrzymuje startu. Test `ut_persistentCounter::PersistentCounterTest.construction_reserves_next_value` sprawdza wartość zapisaną jeszcze za życia obiektu; klasy odmowy sprawdzają `ut_persistentCounter` i `it_env_error_exit-run`.

## Zmiana typów pól przy zachowanych plikach

Plik `.desc` nie dostaje przyrostka `.old<N>`: jeden opisuje magazyn roboczy i wszystkie archiwa strumienia. Dlatego przy `ROTATION` strumień `SELECT` musi mieć te same typy, rozmiary i kolejność pól co w zachowanym `.desc`. Zmienić wolno tylko nazwy pól. Inna różnica daje przy starcie odmowę `descriptor schema mismatch` z kodem `71`, a pliki pozostają bez zmian. Tak samo odmawia zapytanie ad hoc; `xqry` zwraca wtedy kod `2`.

Odmowa obejmuje też `.desc` strumienia `SELECT` z liczbowym polem tablicowym, np. `INTEGER a[3]`, zapisany przez wydania do 0.1.8 włącznie. Nowsze wydania zapisują osobne pole dla każdego elementu.

Aby zmienić typ pola, nadaj strumieniowi nową nazwę albo przenieś jego `.desc` razem z archiwami do innego katalogu.

Wydania do 0.1.16 włącznie nie odmawiają, gdy nowy typ jest szerszy. Po zmianie np. `INTEGER` na `DOUBLE` silnik kończy pracę na pierwszym rekordzie błędem `program field type does not match descriptor type`, a dłuższy napis ucina bez ostrzeżenia do długości z `.desc`.

## Przepływ sterowania w procesie rotacji

Przy poprawnym zamknięciu sesji N plik danych, indeks metadanych i istniejące pliki cienia otrzymują ten sam przyrostek `.oldN`. Diagram przedstawia kolejność archiwizacji magazynu dyskowego; magazyny `MEMORY` i źródła `DECLARE` nie uczestniczą w tej rotacji.

```mermaid
%% pdf-width: 100%
sequenceDiagram
    participant RQL as xretractor
    participant D as plik danych
    participant M as plik .meta
    participant Old as pliki .oldN

    Note over RQL: start sesji N, percounter = N
    Note over RQL: PersistentCounter zapisuje N+1 przed archiwizacją
    RQL->>D: otwarcie magazynu
    RQL->>M: przygotowanie indeksu
    Note over RQL: praca - zapis rekordów
    RQL->>D: dopisuje rekordy
    RQL->>M: aktualizuje indeks RLE
    Note over RQL: poprawne zamknięcie sesji
    RQL->>Old: archiwizacja .meta.shadow, jeśli istnieje
    RQL->>M: flushCurrentEntry()
    RQL->>Old: rename .meta na .meta.oldN
    RQL->>Old: destruktor akcesora - dane i cień pod .oldN
```

_Rys. 25. Sekwencja rotacji plików - start i stop sesji_

`storage::~storage()` wywołuje `metaData::rotate(N, false)`: zapisuje oczekujący wpis RLE, archiwizuje indeks i odłącza go od pliku, bez tworzenia nowego roboczego `.meta`. Wariant `storageShadow` wcześniej archiwizuje istniejący `.meta.shadow`. Następnie destruktor akcesora rotuje dane oraz ich cień. Pliki z tym samym numerem odpowiadają tej samej sesji i pozwalają odtworzyć jej wartości oraz bity `NULL`.

Jeżeli przy starcie dane są puste, ale pozostał niepusty indeks po starszej wersji silnika, `detectStartupState()` resetuje osierocony indeks. Nie nadaje mu numeru bieżącej sesji. Dzieje się to także przy wyłączonej detekcji przerw. Archiwizacja przy zamknięciu nie jest transakcją obejmującą całą rodzinę plików; przerwanie procesu w trakcie przemianowań może pozostawić zestaw niekompletny.

## Pliki po przerwanej sesji

Zwykłe zakończenie samo oddaje pliki sesji do archiwum. Po `kill -9`, zaniku zasilania albo dopisaniu `ROTATION` do planu, który dotąd działał bez niej, pliki zostają pod nazwami roboczymi. Następny start archiwizuje je przed otwarciem magazynów, więc nowa sesja zaczyna od pustych plików, a archiwum nie miesza danych dwóch sesji.

* Archiwum dostaje numer przerwanej sesji, czyli o jeden mniejszy od zapisanego w pliku licznika.
* Gdy licznik nie nadał jeszcze numeru albo archiwum któregoś z tych plików już go nosi, silnik rezerwuje pierwszy wolny numer. Istniejących archiwów nie nadpisuje.
* Do archiwum trafiają dane, `.meta`, ich pliki `.shadow` i segmenty retencji. `.desc` zostaje.
* Pliki strumieni w pamięci (`VOLATILE` i `STORAGE MEMORY`) są kasowane.

Ta sama reguła obowiązuje przy `xqry --reset` i dla strumienia [dołączanego ad hoc](../../realizacja-zapytan/zapytania-ad-hoc.md#ponowne-dołączenie-strumienia).

Wydania do 0.1.16 włącznie dopisują nowe rekordy do zastanych plików. Archiwum zawiera wtedy dane dwóch sesji, a strumień sięgający w historię, np. `src>2`, daje same `NULL`.

## Błędy rotacji i trwałość archiwów

Przemianowania danych, cienia danych, metadanych i cienia metadanych korzystają z `rotateStorageFile`. Po udanym `rename` silnik wykonuje `fsync` katalogu zawierającego plik; jeśli katalogi źródłowy i docelowy są różne, próbuje zsynchronizować oba. Błąd sprawdzenia ścieżki, przemianowania, otwarcia katalogu, `fsync` lub zamknięcia deskryptora jest raportowany na poziomie ERROR, także w Release, ze ścieżką i przyczyną. Istniejące archiwum nie jest nadpisywane: silnik zgłasza ERROR i zostawia oba pliki. Wydania do 0.1.18 włącznie nadpisują je, a poprzednia treść zostaje utracona.

Synchronizacja katalogu utrwala wpisy nazw plików. Nie zastępuje `fsync` treści archiwizowanego pliku i nie zapewnia transakcji obejmującej cały zestaw danych oraz metadanych. Jeśli przemianowanie się udało, a późniejsza synchronizacja katalogu zawiodła, silnik nie cofa przemianowania. Po awarii należy sprawdzić kompletność archiwów i diagnostykę rotacji, niezależnie od wartości licznika.

Nieudana rotacja metadanych nie resetuje niezarchiwizowanego indeksu. Przy `reopen=true`, czyli przygotowaniu do dalszego zapisu, zwraca `Result` z błędem `Errc::IO` zamiast utworzyć pozornie poprawny pusty indeks. Zamykanie magazynu używa `reopen=false`: odłącza persystencję i zwraca sukces, a diagnostyka rotacji pozostaje w logu. Jeżeli cień metadanych pozostał pod aktywną nazwą po nieudanej rotacji, główny indeks również pozostaje pod aktywną nazwą; jeśli cień został przemianowany, a zawiodła tylko synchronizacja katalogu, główny indeks może zostać zarchiwizowany. Błędy w destruktorach nie zmieniają same przez się kodu wyjścia procesu, więc poprawny kod zakończenia nie potwierdza kompletnej rotacji. Kolejność operacji, diagnostykę i ścieżki błędów sprawdza `ut_storageRotation`.

## Co trafia do plików `.old<N>`

| Plik | Kiedy powstaje |
| ---- | -------------- |
| `<name>.oldN` | Zamknięcie sesji N - akcesor przemianowuje plik danych |
| `<name>.shadow.oldN` | Zamknięcie sesji N - akcesor z cieniem przemianowuje istniejący plik cienia danych |
| `<name>.meta.oldN` | Zamknięcie sesji N - indeks zapisuje oczekujący wpis i przemianowuje plik metadanych |
| `<name>.meta.shadow.oldN` | Zamknięcie sesji N - `storageShadow` archiwizuje istniejący cień metadanych |

Sekcja `ROTATED FILES` narzędzia `xtrdb -s` grupuje pliki według numeru przyrostka. Dla archiwów utworzonych po poprawce #322 para `.oldN` i `.meta.oldN` należy do tej samej sesji. Starsze archiwa nie są automatycznie przenumerowywane: mogą zachowywać dawną rozbieżność o jedną sesję i wymagają sprawdzenia pochodzenia przed analizą.

## Przykład sekwencji trzech sesji

Po trzech zakończonych sesjach (0, 1, 2) i po rozpoczęciu zapisu w czwartej (3), przykładowy zestaw bez plików cienia wygląda tak:

```text
pomiar.old0         - dane z sesji 0
pomiar.meta.old0    - metadane z sesji 0
pomiar.old1         - dane z sesji 1
pomiar.meta.old1    - metadane z sesji 1
pomiar.old2         - dane z sesji 2
pomiar.meta.old2    - metadane z sesji 2
pomiar             - dane bieżące (sesja 3)
pomiar.meta        - metadane bieżące (sesja 3)
```

`xtrdb -s pomiar` grupuje archiwa w grupach `[0]`, `[1]` i `[2]`. Grupa `[3]` powstanie dopiero przy zamknięciu bieżącej sesji. Przykład pokazuje nazwy i ich znaczenie, bez zakładania stałych rozmiarów plików.

## Otwieranie pliku rotowanego w `xtrdb`

Pliki rotowane można analizować poleceniem `open` w trybie interaktywnym `xtrdb`. Polecenie `open` automatycznie wyciąga nazwę bazową (usuwa `.old<N>`) i szuka deskryptora `<nazwa_bazowa>.desc`:

```
$ xtrdb
. open pomiar.old1
ok
. print
...
```

Do nazwy bazowej `xtrdb` dobiera pozostałe pliki tej samej sesji: `pomiar.meta.old1` oraz, jeśli istnieją, `pomiar.shadow.old1` i `pomiar.meta.shadow.old1`. Dla strumienia z `RETENTION` są to segmenty `pomiar_segment_<n>.old1`. Archiwum pokazuje więc te same rekordy, znaczniki `NULL` i nadpisania co magazyn przed rotacją.

Archiwum jest otwierane tylko do odczytu, a `xtrdb` nie tworzy, nie zmienia i nie usuwa przy nim żadnego pliku. Numer bez plików archiwum kończy `open` odmową. Gdy brakuje `pomiar.meta.old1` albo opisuje on inną liczbę rekordów niż dane, `xtrdb` wypisuje [ostrzeżenie](../../zalaczniki/opcje-wywolania/xtrdb.md#indeks-meta-niezgodny-z-danymi).

Wydania do 0.1.16 włącznie szukają indeksu pod nazwą `pomiar.old1.meta`. Wszystkie pola `NULL` archiwum czytają się w nich jako zero, segmenty `RETENTION` jako pusty magazyn, a w katalogu zostają zbędne pliki, np. `pomiar.old1.meta` i `pomiar.old1.shadow`. Można je usunąć, jeśli w tych wydaniach nic do archiwum nie zapisano.
