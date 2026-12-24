# Podsumowanie: uzasadnienie przyjętej struktury

Rozdział zbiera wnioski z wszystkich części dokumentacji formatu zapisu danych i wyjaśnia, dlaczego przyjęta struktura plików jest minimalna i wystarczająca dla systemu rejestracji serii czasowych działającego w czasie rzeczywistym.

## Zestaw plików i typy akcesorów

Każdy artefakt lub substrat składa się z maksymalnie pięciu plików - plik danych binarnych, deskryptor `.desc`, indeks `.meta`, plik cienia danych `.shadow` i plik cienia indeksu `.meta.shadow`. Dwa ostatnie tworzą parę: cień danych zachowuje oryginalną zarejestrowaną treść, a cień indeksu - odpowiadające jej wzorce null, dzięki czemu korekta rekordu nie rozspójnia danych z metadanymi. Pole `TYPE` w deskryptorze wybiera implementację `FileInterface`: `DEFAULT` (dane + cień + retencja), `MEMORY` (wyłącznie RAM; wyniki `SELECT` i substraty), `BINFILE` / `TEXTSOURCE` / `DEVICE` (zewnętrzne źródła tylko do odczytu) i warianty pośrednie. Wybór akcesora następuje raz przy inicjalizacji `storage` - logika zapytań RQL nie zna szczegółów składowania.

## Pliki artefaktu

**Deskryptor (`.desc`)** definiuje schemat rekordu w gramatyce ANTLR4: nazwy pól, typy (`BYTE`, `INTEGER`, `FLOAT`, `DOUBLE`, `RATIONAL`, `STRING`), rozmiary tablic, politykę retencji (`RETENTION`, `RETMEMORY`) i typ akcesora (`TYPE`). Rozmiar rekordu `R` to suma bajtów wszystkich pól danych - pola metadeskryptora nie zajmują miejsca w rekordzie. Deskryptor przy danych oznacza samoopisywalność: narzędzie `xtrdb` lub dowolny kod może zinterpretować artefakt bez dostępu do kodu źródłowego.

**Plik danych binarnych** to płaska sekwencja rekordów stałej długości `R` bez nagłówka. Rekord `i` leży zawsze na offsecie `i × R`. Operacja `append` dopisuje na koniec; operacja `update` - przy obecnym `.shadow` - trafia do pliku cienia, nie nadpisuje pliku głównego.

**Plik metadanych (`.meta`)** przechowuje kompresowany RLE indeks wartości null i przerw w transmisji. Każdy wpis RLE opisuje ciąg kolejnych rekordów z identycznym wzorcem null: flagę `isGap`, liczbę rekordów `recordCount`, rozmiar bitset i sam bitset. Przerwa w transmisji (`gap`) istnieje wyłącznie w `.meta` - plik binarny jej nie rejestruje i pozostaje gęsty. Klasą zarządzającą jest `rdb::metaData`: buforuje bieżący segment w `currentEntry_`, zapisuje segment na dysk tylko przy zmianie wzorca, a stan `DiskTailState` (leniwe nadpisanie ostatniego wpisu na dysku) zapewnia, że rozmiar pliku nie rośnie przy ciągłym napływie jednorodnych danych. Po restarcie `loadIndex()` odtwarza stan bez zmiany pliku, a pierwszy dopisany rekord o tym samym wzorcu null wydłuża ostatni segment, co umożliwia kontynuację RLE. Samo I/O pliku realizuje `MetaIndexStore`, a wykrywanie przerw - `GapDetector`.

**Plik cienia (`.shadow`)** gromadzi modyfikacje rekordów jako sekwencję wpisów `(position, data)`. Odczyt rekordu sprawdza `.shadow` od końca (najnowsza modyfikacja wygrywa), przy braku wpisu czyta z pliku głównego. Usunięcie `.shadow` w pełni przywraca stan wyjściowy. Operacja `merge()` przepisuje poprawki do pliku głównego i zeruje plik cienia; jest dostępna wyłącznie przez API - ani silnik, ani `xtrdb` nie wywołują jej samodzielnie, więc w normalnej pracy poprawki pozostają w `.shadow`.

**Plik cienia indeksu (`.meta.shadow`)** jest odpowiednikiem `.shadow` na poziomie wzorców null. Powstaje dla magazynów utrzymujących cień danych: fabryka `makeMetaIndex()` wstrzykuje wtedy do `storage` obiekt `storageShadow` zamiast bazowego `metaData`, a ten kieruje aktualizacje do pola typu `metaShadow`. Bez tego pliku korekta rekordu zmieniałaby jego wzorzec null w `.meta` mimo że oryginalna treść nadal leży nietknięta w pliku głównym - para „dane ↔ metadane" rozjechałaby się przy pierwszym `merge()` lub odrzuceniu cienia.

## Mechanizm rotacji

Dyrektywa `ROTATION 'rdb_counter'` włącza tryb zachowania historii sesji. `PersistentCounter` przechowuje monotonicznie rosnący numer sesji `N` i już przy starcie rezerwuje następny. Archiwizacja następuje przy **zamknięciu** sesji: destruktor `storage` przemianowuje indeks `.meta` i jego cień, a potem destruktor akcesora - plik danych i jego cień. Wszystkie pliki sesji `N` dostają ten sam przyrostek `.oldN`. Pliki, które zostały [po przerwanej sesji](rotacja.md#pliki-po-przerwanej-sesji), archiwizuje następny **start**, zanim otworzy magazyny. `detectStartupState()` niczego nie archiwizuje; zeruje tylko osierocony indeks, który pozostał przy pustym pliku danych. Szczegóły opisuje [Mechanizm rotacji plików](rotacja.md). Bez dyrektywy `ROTATION` pliki artefaktów są usuwane przy każdym starcie.

## Narzędzie inspekcji `xtrdb -s`

Polecenie `xtrdb -s <ścieżka>` jest jedynym narzędziem do inspekcji stanu składowania bez uruchamiania `xretractor`. Raport składa się z mapy poglądowej (kolumny: shadow, binary data, meta index) i sekcji szczegółowych: `DESCRIPTOR`, `DATA` (lub `DATA TOTAL` przy retencji segmentowej), `META` z paskiem RLE, `SHADOW` z liczbą niezatwierdzonych modyfikacji oraz `ROTATED FILES` z historią rotacji. Pasek META używa czterech symboli: `=` (dane bez null), `-` (częściowe null), `~` (nullfill), `X` (gap). Narzędzie jest tylko do odczytu i działa gdy proces `xretractor` nie działa.

---

## Porównanie podejść

| Właściwość  | Surowy plik binarny | Struktura RetractorDB |
| ----------- | ------------------- | --------------------- |
| Samoopisywalność | brak - wymaga zewnętrznej dokumentacji | tak - deskryptor `.desc` przy danych |
| Obsługa przerw w transmisji | brak - przerwy niewidoczne lub fikcyjne rekordy | tak - `.meta` rejestruje przerwy bez rozszerzania pliku danych |
| Wartości null per pole | brak - zero = null nierozróżnialne | tak - bitset null w `.meta` |
| Korekta danych historycznych | destruktywna | niedestruktywna - `.shadow` |
| Przywrócenie oryginału po korekcie | niemożliwe | tak - usunięcie `.shadow` |
| Wielokrotność strategii składowania | brak | tak - pole `TYPE` w deskryptorze |
| Koszt przy danych bez przerw i null | - | minimalny: `.meta` ma 26 B - 8 B nagłówka i jeden wpis RLE (18 B do 8 pól) |
