# Podsumowanie: uzasadnienie przyjętej struktury

Rozdział zbiera wnioski z wszystkich części dokumentacji formatu zapisu danych i wyjaśnia, dlaczego przyjęta struktura plików jest minimalna i wystarczająca dla systemu rejestracji serii czasowych działającego w czasie rzeczywistym.

## Zestaw plików i typy akcesorów

Na dysku występuje pięć rodzajów plików. Liczba plików zależy od profilu i retencji. Na przykład w profilu `DEFAULT` każdy segment danych ma własny cień, a wszystkie segmenty korzystają z jednego indeksu. Po strumieniu `MEMORY` na dysku zostaje tylko deskryptor. Zestawienie profili podaje [Format zapisu danych](./).

## Pliki artefaktu

**Deskryptor (`.desc`)** definiuje schemat rekordu w gramatyce ANTLR4: nazwy pól, typy (`BYTE`, `INTEGER`, `UINT`, `FLOAT`, `DOUBLE`, `RATIONAL`, `STRING`), rozmiary tablic, politykę retencji (`RETENTION`, `RETMEMORY`) i typ akcesora (`TYPE`). Rozmiar rekordu `R` to suma bajtów wszystkich pól danych - pola metadeskryptora nie zajmują miejsca w rekordzie. Deskryptor przy danych oznacza samoopisywalność: narzędzie `xtrdb` lub dowolny kod może zinterpretować artefakt bez dostępu do kodu źródłowego.

**Plik danych binarnych** zawiera rekordy o stałej długości `R` bez nagłówka. W pojedynczym pliku rekord `i` zaczyna się na pozycji `i × R`. Przy pojemności segmentu `C` rekord leży w segmencie `floor(i / C)` na pozycji `(i % C) × R`.

**Plik metadanych (`.meta`)** przechowuje wzorce `NULL` i znaczniki przerw w transmisji. Po każdym udanym dopisaniu rekordu na dysk `storage::write()` zleca zapis wpisu RLE. Jeśli wzorzec pozostał taki sam i nie było przerwy, silnik zwiększa licznik w ostatnim wpisie. Rozmiar pliku pozostaje wtedy stały. Po ponownym otwarciu magazynu silnik może kontynuować tę samą serię. Przerwa ma własny wpis w indeksie i nie zajmuje miejsca w pliku danych.

**Plik cienia (`.shadow`)** przechowuje korekty rekordów jako pary przesunięcia w bajtach i nowych danych. Przy odczycie wygrywa ostatnia korekta danej pozycji. Oryginalne bajty pozostają w pliku głównym do jawnego scalenia przez `posixBinaryFileWithShadow::merge()`.

**Cień indeksu (`.meta.shadow`)** zawiera wzorce `NULL` skorygowanych rekordów. Usunięcie samego cienia danych może pozostawić nowy wzorzec przy starych bajtach. Kod, który scala lub odrzuca poprawki, musi obsłużyć oba cienie. Dla indeksu służą do tego metody `storageShadow::mergeShadow()` i `storageShadow::discardShadow()`.

## Mechanizm rotacji

Dyrektywa `ROTATION 'rdb_counter'` włącza archiwizację wyników dyskowych. Przy starcie silnik wybiera wolny numer sesji `N` i zapisuje w liczniku następną wartość. Przy zamknięciu pliki danych, indeks i ich cienie dostają ten sam przyrostek `.oldN`. Deskryptor pozostaje pod dotychczasową nazwą. Pliki [po przerwanej sesji](rotacja.md#pliki-po-przerwanej-sesji) archiwizuje kolejny start przed otwarciem magazynów. Bez `ROTATION` silnik usuwa poprzednie wyniki uruchamianego planu. Pliki wejściowe `DECLARE` są poza tą procedurą. Szczegóły opisuje [Mechanizm rotacji plików](rotacja.md).

## Narzędzie inspekcji `xtrdb -s`

Polecenie `xtrdb -s <ścieżka>` pozwala sprawdzić stan magazynu bez uruchamiania `xretractor`. Raport składa się z mapy poglądowej (kolumny: shadow, binary data, meta index) i sekcji szczegółowych: `DESCRIPTOR`, `DATA` (lub `DATA TOTAL` przy retencji segmentowej), `META` z paskiem RLE, `SHADOW` z liczbą niezatwierdzonych modyfikacji oraz `ROTATED FILES` z historią rotacji. Pasek META używa czterech symboli: `=` (dane bez null), `-` (częściowe null), `~` (nullfill), `X` (gap). Tryb `-s` tylko czyta pliki i omija kontrolę działającego silnika. Jeśli `xretractor` w tym czasie zapisuje dane, poszczególne sekcje raportu mogą opisywać różne chwile.

---

## Porównanie podejść

| Właściwość  | Surowy plik binarny | Struktura RetractorDB |
| ----------- | ------------------- | --------------------- |
| Samoopisywalność | brak - wymaga zewnętrznej dokumentacji | tak - deskryptor `.desc` przy danych |
| Obsługa przerw w transmisji | brak - przerwy niewidoczne lub fikcyjne rekordy | tak - `.meta` rejestruje przerwy bez rozszerzania pliku danych |
| Wartości null per pole | brak - zero = null nierozróżnialne | tak - bitset null w `.meta` |
| Korekta danych historycznych | nadpisanie | w profilach `DEFAULT` i `POSIXSHD` zapis do cieni |
| Przywrócenie oryginału po korekcie | niemożliwe bez kopii | przed scaleniem można odrzucić poprawki z obu cieni |
| Wielokrotność strategii składowania | brak | tak - pole `TYPE` w deskryptorze |
| Indeks po dopisaniu danych bez przerw i wartości `NULL` | brak | przy 1-8 pozycjach deskryptora i jednej serii plik `.meta` zajmuje 26 B (8 B nagłówka i 18 B wpisu RLE) |
