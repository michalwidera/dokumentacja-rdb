# Pliki

Magazyn może zawierać pięć rodzajów plików. Deskryptor `.desc` określa schemat, pliki danych przechowują rekordy, a `.meta` opisuje wartości `NULL` i przerwy. Pliki `.shadow` i `.meta.shadow` przechowują korekty danych i odpowiadających im wzorców `NULL`. Rozdział opisuje ich format, zapis, odczyt i odtwarzanie stanu po restarcie.

Zakres rozdziału **nie obejmuje** mechanizmu rotacji plików między sesjami (→ [Rotacja](rotacja.md)) ani narzędzia inspekcji `xtrdb -s` (→ [Narzędzie inspekcji](narzedzie-inspekcji.md)).

## Otwieranie plików i dowiązania

Pliki magazynu - dane, `.shadow`, `.meta`, `.meta.shadow` i `.desc` - są otwierane z `O_NOFOLLOW`: dowiązanie symboliczne pod końcową nazwą pliku powoduje odmowę otwarcia zamiast zapisu lub obcięcia jego celu. W profilu `GENERIC` odmowa może nastąpić dopiero przy pierwszym zapisie. Niedostępny indeks metadanych może wyłączyć jego persystencję bez zatrzymania strumienia; odmowa otwarcia dowiązania nie oznacza więc zawsze odmowy całego planu.

Wyjątek dotyczy głównego pliku danych wskazanego przez jawny `REF` przekazany przez wywołującego (plan lub schemat w `xtrdb`). Taki wybór operatora może zezwolić na końcowe dowiązanie danych. Sam `REF` odczytany z istniejącego `.desc` nie daje tego uprawnienia, podobnie jak dopuszczenie katalogu przez `storage.ref_dirs`. Wyjątek nie obejmuje plików pomocniczych ani nazw segmentów retencji tworzonych przez silnik.

`O_NOFOLLOW` sprawdza tylko ostatni komponent ścieżki. Katalog magazynu i jego przodkowie nadal mogą być dowiązaniami; podmiana katalogu nadrzędnego w trakcie rozwiązywania ścieżki pozostaje poza tą gwarancją. `ut_rdb` sprawdza odmowy i dozwolone przypadki kontrolne. Pliki DUMP mają odrębną politykę usunięcia końcowego wpisu i utworzenia nowego pliku na wyłączność - zobacz [Realizacja alarmowania](../../realizacja-zapytan/realizacja-alarowania.md#retencja-retention-n).

---

## Plik deskryptora (.desc)

Plik `.desc` opisuje strukturę rekordu. Jest parsowany przez gramatykę ANTLR4 (`DESC.g4`) i może zawierać pola danych, metainformację o typie składowania oraz politykę retencji.

### Składnia

```desc
{ <polecenie>* }
```

Każde polecenie to jedno z poniższych:

```desc
BYTE     nazwa [N]          # tablica N bajtów (domyślnie N=1)
INTEGER  nazwa [N]          # 32-bitowe liczby całkowite ze znakiem
UINT     nazwa [N]          # 32-bitowe bez znaku
FLOAT    nazwa [N]          # 32-bitowe zmiennoprzecinkowe (IEEE 754)
DOUBLE   nazwa [N]          # 64-bitowe zmiennoprzecinkowe
RATIONAL nazwa [N]          # para int32: licznik i mianownik
STRING   nazwa [rozmiar]    # ciąg znaków o stałej długości
REF      "ścieżka/plik"     # plik danych (ścieżki względne liczone od katalogu procesu)
TYPE     identyfikator      # typ składowania (DEFAULT, MEMORY, POSIXSHD, …)
RETENTION pojemność segment # retencja cykliczna na dysku
RETMEMORY pojemność         # retencja cykliczna w pamięci
```

### Przykłady plików `.desc`

**Artefakt domyślny** - dwa pola numeryczne, składowanie `DEFAULT` (plik danych + plik cienia):

```desc
{
  INTEGER  ts
  FLOAT    value
  TYPE     DEFAULT
}
```

**Wynik `SELECT` lub substrat w RAM** z pierścieniem o pojemności jednego rekordu w profilu `MEMORY`

```desc
{
  DOUBLE   x
  DOUBLE   y
  TYPE     MEMORY
  RETMEMORY 1
}
```

**Substrat z retencją** - do 1000 rekordów na dysku (10 segmentów po 100):

```desc
{
  INTEGER  ts
  FLOAT    a
  FLOAT    b
  TYPE     DEFAULT
  RETENTION 100 10
}
```

**Deklaracja źródła binarnego** (`DECLARE` w RQL generuje ten schemat):

```desc
{
  INTEGER  a
  FLOAT    b
  TYPE     BINFILE
  REF      "sensor/data.bin"
}
```

### Rozmiary typów pól

| Typ        | Rozmiar pojedynczej wartości |
| ---------- | ---------------------------- |
| `BYTE`     | 1 B                          |
| `INTEGER`  | 4 B                          |
| `UINT`     | 4 B                          |
| `FLOAT`    | 4 B                          |
| `DOUBLE`   | 8 B                          |
| `RATIONAL` | 8 B (dwa int32)              |
| `STRING`   | N B (deklarowany rozmiar)    |

Dla pól tablicowych `nazwa[N]` całkowity rozmiar = rozmiar_typu × N. Pola `TYPE`, `REF`, `RETENTION` i `RETMEMORY` nie zajmują miejsca w rekordzie - są metadanymi deskryptora.

Rozmiar rekordu `R` = suma rozmiarów wszystkich pól danych.

### Układ pola RATIONAL

Pole `RATIONAL` przechowuje liczbę wymierną jako parę liczb całkowitych ze znakiem, zapisaną w rekordzie wprost, bez nagłówka i bez znacznika typu:

```
offset +0   int32   licznik
offset +4   int32   mianownik
```

Kolejność bajtów jest natywna dla maszyny - na x86-64 i ARM64 little-endian, tak samo jak dla pól `INTEGER` i `UINT`. Pole zajmuje 8 bajtów; dla pola tablicowego `RATIONAL nazwa[N]` pary leżą jedna za drugą, `8 × N` bajtów.

Wartość jest zawsze zapisana w **postaci nieskracalnej**, a mianownik jest zawsze **dodatni** - znak liczby niesie wyłącznie licznik. Wynika to z arytmetyki `boost::rational`, która normalizuje wynik przy każdym przypisaniu, a nie z konwencji zapisu. W szczególności:

* zero zapisuje się jako `0/1`, nigdy jako `0/0` ani `0/5`;
* liczba całkowita zapisuje się jako `n/1` - pole `RATIONAL` o mianowniku 1 to dokładnie liczba całkowita, bez zaokrągleń (na tym niezmienniku opiera się też test podzielności slotu w [algorytmie przeglądu drzewa zapytań](../../realizacja-zapytan/algorytm-przegladu-drzewa-zapytan.md));
* mianownik nigdy nie jest zerem - żadna droga zapisu w systemie takiej pary nie produkuje.

Niezmiennik opisuje jednak zapis, a nie każdy plik, który silnikowi można podstawić. Odczyt sprawdza go na granicy bajty–wartość: para, której mianownik jest mniejszy lub równy zeru, daje `NULL`, a nie liczbę wymierną. Obejmuje to wyzerowany rekord (`0/0`), mianownik równy `INT_MIN` i parę `INT_MIN/-1`. Para z dodatnim mianownikiem przechodzi też przez normalizację, więc zapis skracalny wraca skrócony (`2/4` jako `1/2`). Para `1/-2` daje `NULL`, ponieważ jej mianownik jest ujemny. Dla pliku zapisanego przez system nie zmienia to nic - takich par nie ma w nim żadna.

Pola typu `RATIONAL` produkują reduktory `MIN`, `MAX`, `AVG` i `SUMC`, gdy wartość wejściowa ma typ `BYTE`, `INTEGER`, `UINT` albo `RATIONAL`. Dotyczy to reduktorów bieżącego rekordu w `FROM`, wygaszanej notacji `.min`/`.max`/`.avg`/`.sumc` oraz agregatów historii `AGG(wyrażenie : W)` w liście `SELECT`. Wejście `FLOAT` lub `DOUBLE` zachowuje własny typ (→ [Operatory agregujące](../../konstrukcja-jezyka-zapytan/polecenie-select/operatory-agregujace.md)). Reduktor nad wejściem całkowitym lub wymiernym jest w praktyce głównym źródłem typu `RATIONAL` w artefakcie.

#### Przykład zmierzony

Plan liczący średnią z okna trzech próbek:

```rql
DECLARE v INTEGER STREAM src, 1 TEXTFILE 'data.txt'

SELECT * STREAM ravg FROM AVG(src@(1,3))
```

dla wejścia `-3, -3, -2, 7, 7, 7, …` daje deskryptor `{ RATIONAL avg }` i plik danych, w którym pierwszy rekord ma osiem bajtów:

```
f8 ff ff ff   03 00 00 00
└─ licznik ─┘ └ mianownik ┘
   -8            3            →  -8/3
```

Czwarty rekord to `07 00 00 00 01 00 00 00`, czyli `7/1` - średnia z trzech siódemek zapisana jako liczba wymierna o mianowniku 1, a nie jako `INTEGER`.

#### Odczyt bez rozbierania bajtów

Układ pary trzeba znać tylko przy czytaniu pliku binarnego wprost. Sam fakt, że pole jest typu `RATIONAL` i zajmuje 8 bajtów, wypisuje `xtrdb -s nazwa` z deskryptora (→ [Narzędzie inspekcji](narzedzie-inspekcji.md)) - narzędzie pokazuje strukturę, nie wartości. Wartość odczytuje się natomiast, przepuszczając pole przez konwersję już w zapytaniu; trzy funkcje dają trzy różne kompromisy:

| Zapis w SELECT | Wynik dla `-8/3` | Uwaga |
| -------------- | ---------------- | ----- |
| `to_string(pole : N)` | napis `-8/3` w polu `STRING[N]` | postać dokładna; liczba całkowita wychodzi jako `7/1`, nie `7` |
| `to_double(pole)` | pole `DOUBLE` o wartości `-2.6666…` | przybliżenie, ale bez utraty znaku i rzędu wielkości |
| `to_integer(pole)` | pole `INTEGER` o wartości `-2` | **obcięcie w stronę zera**, nie podłoga - → [Wyrażenia pól i funkcje skalarne](../../konstrukcja-jezyka-zapytan/polecenie-select/wyrazenia-pol-i-funkcje-skalarne.md) |

Do eksportu do systemów tekstowych właściwe jest `to_string`, bo zachowuje wartość dokładnie; `to_integer` jest wygodne, ale gubi część ułamkową i robi to inaczej, niż podłoguje Python - opis zaokrąglenia jest przy funkcjach wyrażeń.

### Pole TYPE a strategia składowania

Pole `TYPE` w deskryptorze bezpośrednio wyznacza, który akcesor (`FileInterface`) zostanie użyty przez `storage::initializeAccessor()`. Brak pola `TYPE` jest równoznaczny z `DEFAULT`. Wartość jest nieczuła na wielkość liter (`MEMORY` = `memory`).

---

## Plik danych binarnych

Plik danych to sekwencja rekordów o stałej długości, zapisywanych jeden po drugim bez żadnego nagłówka. Rozmiar pojedynczego rekordu `R` wyznaczany jest przez deskryptor jako suma bajtów wszystkich pól.

| Offset w pliku | Zawartość  | Rozmiar  |
| -------------- | ---------- | -------- |
| 0              | Rekord 0   | R bajtów |
| R              | Rekord 1   | R bajtów |
| 2R             | Rekord 2   | R bajtów |
| ...            | ...        | ...      |
| (N-1) × R      | Rekord N-1 | R bajtów |

Przy `RETENTION C S` tabela dotyczy pojedynczego segmentu. Dla zachowanego rekordu o indeksie `i` numer segmentu to `floor(i / C)`, a przesunięcie w nim to `(i % C) × R`. Na przykład przy `RETENTION 100 4` i `R = 8` rekord 235 zaczyna się na pozycji 280 w pliku z przyrostkiem `_segment_2`. Usunięcie starszych segmentów nie zmienia tej numeracji.

Każdy rekord zawiera upakowane wartości pól w kolejności zdefiniowanej przez deskryptor:

| Offset w rekordzie             | Pole    | Rozmiar       |
| ------------------------------ | ------- | ------------- |
| 0                              | pole\_0 | len\_0 bajtów |
| len\_0                         | pole\_1 | len\_1 bajtów |
| len\_0 + len\_1                | ...     | ...           |
| len\_0 + len\_1 + ... + len\_(n-1) | pole\_n | len\_n bajtów |

Operacja **append** (dodanie nowego rekordu) dopisuje dane na koniec pliku. Operacja **update** (modyfikacja istniejącego rekordu) - jeśli istnieje plik cienia - trafia do pliku cienia, a nie do pliku głównego.

### Przykład

```rql
DECLARE a INTEGER, b FLOAT STREAM src, 0.1 BINFILE 'data.dat'
SELECT * STREAM str1 FROM src
```

Rozmiar rekordu: INTEGER (4 B) + FLOAT (4 B) = **8 bajtów**. Plik wynikowy `str1` po zapisaniu 50 rekordów zajmuje 50 × 8 = **400 bajtów**. Przy interwale 0.1 s jest to 5 sekund danych. `data.dat` jest istniejącym źródłem tylko do odczytu; `DECLARE` go nie powiększa.

### Odczyt rekordu, którego nie ma

Żądanie indeksu leżącego za ostatnim rekordem - albo odczyt z pustego magazynu - nie jest odczytem udanym. `storage::read()` i `storage::revRead()` oddają w takim razie osobny status `NoSuchRecord`, zerują bufor docelowy i ustawiają **cały wzorzec null na jedynki**: rekord, którego nie ma, jest wartością nieokreśloną, nie rekordem zerowym. Jest to ta sama konwencja, którą `dataModel::fetchBack()` i `fetchForward()` stosują dla odczytu poza zgromadzoną historią.

Ma to znaczenie dla wyniku, nie tylko dla diagnostyki. Dzięki temu reduktory `MIN`, `MAX`, `SUMC` i `AVG` pomijają brakujący rekord, zamiast dołożyć do wyniku fałszywe zero (→ [Operatory agregujące](../../konstrukcja-jezyka-zapytan/polecenie-select/operatory-agregujace.md)). Narzędzie `xtrdb` rozróżnia wstępną odmowę indeksu poza zakresem (`record out of range`, bez zmiany payloadu) od nieudanego odczytu dopuszczonego indeksu (`error` i, dla listy, `fetch error`). Szczegóły opisuje [xtrdb](../../zalaczniki/opcje-wywolania/xtrdb.md#odczyt-i-zapis-rekordów).

Wzorzec null żyje w payloadzie i w indeksie `.meta`, czyli wewnątrz silnika. Zrzut `DO DUMP` go nie niesie - rekord nieistniejący zapisuje się w nim jako zera nieodróżnialne od danych (→ [Realizacja alarmowania](../../realizacja-zapytan/realizacja-alarowania.md#kontrakt-zrzutu-same-wartości-bez-null-i-bez-przerw)).

---

## Plik metadanych (.meta)

Plik `.meta` to indeks wartości null i przerw w transmisji. Przechowuje informację o tym, które pola rekordów mają wartość null i gdzie wystąpiły przerwy - bez duplikowania samych danych.

Strumienie w pamięci (`VOLATILE`, `STORAGE MEMORY` i substraty z `SUBSTRAT 'memory'`) nie mają pliku `.meta`. Ich indeks działa tak samo, ale istnieje tylko w pamięci silnika i znika razem ze strumieniem. Na dysku zostaje po nich sam deskryptor `.desc`.

Wydania do 0.1.17 włącznie zapisują także indeks strumieni w pamięci, przy każdym rekordzie. Plik `.meta` pozostawiony przez takie wydanie znika przy starcie planu, po `xqry --reset` i przy dołączeniu strumienia o tej nazwie zapytaniem ad hoc.

### Format pliku

| Pozycja    | Zawartość                                  | Rozmiar  |
| ---------- | ------------------------------------------ | -------- |
| Nagłówek | 8 zarezerwowanych bajtów, zerowanych w nowych plikach | 8 bajtów |
| Wpis RLE 0 | `gapFlag \| count \| bitsetSize \| bitset` | zmienny  |
| Wpis RLE 1 | `gapFlag \| count \| bitsetSize \| bitset` | zmienny  |
| ...        | ...                                        | ...      |
| Wpis RLE k | `gapFlag \| count \| bitsetSize \| bitset` | zmienny  |

### Format wpisu RLE

Wpis może opisywać serię kolejnych rekordów o jednakowym wzorcu `NULL` albo przerwę.

| Pole          | Rozmiar       | Opis                             |
| ------------- | ------------- | -------------------------------- |
| `gapFlag`     | 1 B           | 0 = normalny rekord, 1 = przerwa |
| `recordCount` | 8 B (size\_t) | liczba rekordów w ciągu          |
| `bitsetSize`  | 8 B (size\_t) | liczba pozycji deskryptora (N)                   |
| `bitset`      | ⌈N/8⌉ B       | bit i = pole i ma wartość null   |

`bitsetSize` uwzględnia też pozycje takie jak `RETENTION` i `TYPE`, mimo że nie zajmują miejsca w rekordzie danych. Na przykład osiem pól typu `INTEGER` i jedna pozycja `RETENTION 100 4` dają rekord o rozmiarze 32 B i maskę o długości 9 bitów. Na platformie z 8-bajtowym `size_t` jeden wpis RLE zajmuje wtedy 19 B, a plik `.meta` z nagłówkiem i jednym wpisem zajmuje 27 B.

Wzorzec null dotyczy konkretnego rekordu: bit ustawiony dla jednego pola nie zmienia pozostałych pól ani innych rekordów opisanych tym samym deskryptorem. Liczbowe pole tablicowe `T[N]` jest jednym wpisem deskryptora i ma jeden wspólny bit null dla wszystkich N elementów; ustawiony bit oznacza null całego pola. Przy przekształceniu N pól skalarnych w jedno `T[N]` null w dowolnym z nich ustawia ten wspólny bit.

### Kompresja RLE

Przy dopisywaniu rekordów ten sam wzorzec `NULL` wydłuża serię przez zwiększenie `recordCount`. Zmiana wzorca lub przerwa kończy serię. Po korekcie wcześniejszego rekordu sąsiednie wpisy mogą mieć identyczny wzorzec.

**10 rekordów, 2 pola, bez null:**

| Wpis   | isGap | count | bitset |
| ------ | ----- | ----- | ------ |
| wpis 0 | F     | 10    | \[F,F] |

**Null w polu 1 od rekordu 5:**

| Wpis   | isGap | count | bitset |
| ------ | ----- | ----- | ------ |
| wpis 0 | F     | 5     | \[F,F] |
| wpis 1 | F     | 5     | \[F,T] |

**Przerwa po trzech rekordach**

| Wpis   | isGap | count | bitset |
| ------ | ----- | ----- | ------ |
| wpis 0 | F     | 3     | \[F,F] |
| wpis 1 | T     | 7     | \[T,T] |
| wpis 2 | F     | ...   | \[F,F] |

### Marker przerwy w transmisji (gap)

Znacznik przerwy ma `isGap=true` i wszystkie bity `NULL` ustawione na `true`. Pole `recordCount` podaje czas trwania przerwy w jednostkach interwału strumienia. Znacznik nie zajmuje pozycji w pliku danych.

Sam ciąg wyników `NULL` w zwykłym strumieniu `SELECT` pozostaje ciągiem rekordów. W planie RQL `streamInstance` włącza wykrywanie przerw dla deklarowanych źródeł z dodatnim interwałem. Ich indeks jest nieaktywny. Poniższe przykłady zapisu znacznika pokazują bezpośrednie użycie interfejsu `metaData`.

---

### Klasa metaData

Plikiem `.meta` zarządza klasa `rdb::metaData`. Jest ona koordynatorem: sama utrzymuje politykę RLE (leniwe nadpisanie ostatniego wpisu, numeracja rekordów), a wyspecjalizowane fragmenty deleguje do osobnych jednostek:

| Jednostka | Nagłówek | Rola |
| --------- | -------- | ---- |
| `IndexRecord` | `indexRecord.hpp` | format pojedynczego wpisu i jego (de)serializacja |
| `MetaIndexStore` | `metaIndexStore.hpp` | wpisy w pamięci, wyszukiwanie po numerze rekordu i zapis do `.meta` dla magazynów dyskowych |
| `EntryTail` | `entryTail.hpp` | śledzenie pełnych wpisów w pliku i ponawianie nieudanych zapisów indeksu lub jego cienia |
| `GapDetector` | `gapDetector.hpp` | maszyna stanów wykrywania przerw (nullfill, absorpcja, przerwa oczekująca) |
| `splitSegment()`, `sumNonGapRecords()` | `rleSegment.hpp` | operacje na segmentach RLE |
| `storageShadow` | `storageShadow.hpp` | wariant kierujący aktualizacje do cienia indeksu (`.meta.shadow`) |

Sama `metaData` hermetyzuje trzy obszary odpowiedzialności:

1. **Agregację RLE** - kolejne rekordy z tym samym wzorcem `NULL` tworzą jedną serię.
2. **Aktualizację indeksu** - `flushCurrentEntry()` dopisuje nowy wpis lub zastępuje ostatni, gdy seria trwa.
3. **Indeks zapytań** - udostępnia interfejs do odpytywania wzorca null dla dowolnego rekordu oraz wykrywania przerw w transmisji.

Klasa przechowuje dwa stany:

| Stan | Lokalizacja | Opis |
| ---- | ----------- | ---- |
| Zatwierdzone wpisy | `MetaIndexStore` | Wpisy w pamięci, a dla magazynu dyskowego także w `.meta`. Po błędzie zapisu plik może zawierać starszą wersję indeksu. |
| Segment bieżący (`currentEntry_`) | pamięć operacyjna | aktualnie akumulowany przebieg (jeszcze niezapisany lub do nadpisania) |

### Cykl życia obiektu

Diagram stanów (Rys. 16) przedstawia przejścia między fazami obiektu `metaData`:

```mermaid
%% pdf-width: 30%
stateDiagram-v2
    [*] --> Budowa : konstruktor
    Budowa --> Aktywny : loadIndex()
    Aktywny --> Aktywny : onRecordAppended()
    Aktywny --> Aktywny : onRecordModified()
    Aktywny --> Aktywny : onTransmissionGap()
    Aktywny --> Aktywny : flushCurrentEntry()
    Aktywny --> [*] : destruktor (auto flush)
```

_Rys. 16. Cykl życia obiektu metaData_

**Konstruktor** (`metaData(descriptor, path)`):
- Inicjalizuje pusty `currentEntry_` na podstawie liczby pól deskryptora.
- Wywołuje `loadIndex()`, które wczytuje pełne wpisy bez zmiany pliku i oblicza `committedRecordCount_`. Jeśli ostatni wpis opisuje serię rekordów, można ją wydłużyć. Znacznik przerwy kończy serię.
- Przy otwarciu do zapisu tworzy brakujący plik indeksu z ośmiobajtowym nagłówkiem wypełnionym zerami.

**Destruktor** po udanej inicjalizacji wywołuje `flushPendingEntry()`, a następnie `store_.settle()`. To ostatnia próba uzupełnienia pliku po błędzie zapisu. Jeśli zapis nadal się nie udaje, część zmian pozostanie tylko w pamięci do końca życia obiektu.

### Interfejs aktualizacji

Klasa wyróżnia trzy scenariusze zmiany stanu metadanych:

#### `onRecordAppended(nullBitset)`

Wywoływany przez `storage` po każdym dołączeniu nowego rekordu do pliku danych.

```
Czy można wydłużyć bieżącą lub ostatnią zapisaną serię?
├─ TAK → w razie potrzeby przywróć licznik z tail_.committedCount i zwiększ go o 1
└─ NIE → flushCurrentEntry() dla oczekującej serii
          ustaw currentEntry_ = {nullBitset, count=1}
```

Po powrocie z `onRecordAppended()` metoda `storage::write()` wywołuje `flushCurrentEntry()` także przy niezmienionym wzorcu. W magazynie dyskowym oznacza to zapis po każdym udanym dopisaniu rekordu. RLE ogranicza liczbę wpisów w pliku. W magazynie `MEMORY` oba kroki odbywają się w RAM.

#### `onRecordModified(index, nullBitset)`

Wywoływany przez `storage` przy aktualizacji istniejącego rekordu. Zachowanie zależy od trybu pracy:

**Tryb normalny** (brak pliku cienia danych): lokalizuje rekord w segmentach RLE i rozbija segment na maksymalnie trzy części: przed modyfikowanym rekordem, sam rekord, za nim.

```
rekord w currentEntry_ (pamięć)?
├─ TAK → splitSegment(), zapisz wcześniejsze części, ostatnią zostaw w currentEntry_
└─ NIE → podziel wpis z pamięci przez splitSegment(), wywołaj store_.rewrite()
```

Przykład rozbicia segmentu `[allNull × 5]` przy modyfikacji rekordu 2:

```
Przed:  [allNull × 5]
Po:     [allNull × 2] [allPresent × 1] [allNull × 2]
```

**Wariant z cieniem** (`storageShadow`, wstrzykiwany zamiast bazowego `metaData` dla magazynów utrzymujących plik `.shadow`): zamiast modyfikować główny indeks, dopisuje jedno nadpisanie wzorca null do pliku `.meta.shadow`. Główny indeks `.meta` pozostaje nienaruszony i spójny z głównym plikiem danych.

```
obiekt indeksu to storageShadow?
├─ TAK → metaShadow::appendOverride(index, nullBitset) → wpis w .meta.shadow
└─ NIE → modyfikacja głównego indeksu → splitSegment()
```

#### `onTransmissionGap(duration)`

Rejestruje przerwę w transmisji o podanej długości (w jednostkach interwału strumienia). Najpierw zatwierdza bieżący segment (`flushCurrentEntry()`), następnie dołącza do pliku wpis z `isGap=true` (Rys. 17).

```mermaid
sequenceDiagram
    participant S as storage
    participant M as metaData
    participant F as plik .meta

    S->>M: onTransmissionGap(5)
    M->>F: flushCurrentEntry() - zapisz [normalny, count=N]
    M->>F: appendEntry(isGap=true, count=5)
    Note over F: plik zawiera teraz marker przerwy
```

_Rys. 17. Sekwencja rejestracji przerwy - onTransmissionGap_

### Mechanizm bezpieczeństwa: `flushCurrentEntry()` i nadpisywanie (tail_.dirty)

Klasa `storage` wywołuje `flushCurrentEntry()` po **udanym fizycznym dopisaniu rekordu**, po aktualizacji metadanych przez `onRecordAppended()`. Rekord pochłonięty przez mechanizm przerwy transmisji oraz odmowa dopisania do źródła tylko do odczytu kończą `write()` wcześniej. Nadpisanie istniejącego rekordu wywołuje `onRecordModified()`, które aktualizuje indeks główny albo jego cień, zależnie od rodzaju magazynu.

W magazynie dyskowym `flushCurrentEntry()` zapisuje bieżący wpis indeksu do pliku, ograniczając ilość metadanych pozostających wyłącznie w pamięci procesu. Ten zapis nie obejmuje `fsync` po każdym rekordzie ani transakcyjnego zatwierdzenia danych wraz z indeksem, więc sam w sobie nie gwarantuje spójności po awarii procesu lub utracie zasilania. Test `ut_metaData_usage` sprawdza sekwencję dopisania i jawnego flushu; nie symuluje awarii procesu.

Przepisanie indeksu przez `MetaIndexStore::rewrite()` zwraca `Result` z błędem `Errc::IO` i `errno`, jeśli nie uda się otworzyć lub zapisać pliku tymczasowego albo podmienić `.meta`. `onRecordModified()` przekazuje ten błąd przed zmianą stanu indeksu w pamięci; nie zapewnia to transakcji z wcześniejszym zapisem danych. `loadIndex()` tylko czyta plik; uszkodzony wpis jest błędem inicjalizacji, a magazyn odmawia otwarcia. Osobne ścieżki `appendEntry`, `overwriteLast` i `saveHeader` nadal nie mają takiej propagacji błędów; port #511 nie daje ogólnej gwarancji wykrycia każdej awarii zapisu metadanych. Regresje odmowy podmiany sprawdza `ut_metaData`.

Naiwna implementacja dopisywałaby nowy wpis do pliku przy każdym flushu - powodując wzrost pliku proporcjonalny do liczby rekordów, nawet bez zmian wzorca null.

Rozwiązanie: mechanizm **lazy overwrite** oznaczany flagą `tail_.dirty`.

```
flushCurrentEntry() → zapis [wzorzec, count=2] na dysk
onRecordAppended(ten sam wzorzec):
    currentEntry_.recordCount = tail_.committedCount  (= 2)
    tail_.markDirty()        ← następny flush nadpisze, nie doda
    currentEntry_.recordCount++    → 3
flushCurrentEntry() → overwriteLast([count=3])
    (rozmiar pliku bez zmian)
```

Diagram sekwencji dla typowego wzorca `storage` (append + flush po każdym rekordzie) ilustruje Rys. 18:

```mermaid
%% pdf-height: 55%
sequenceDiagram
    participant S as storage
    participant M as metaData
    participant F as plik .meta

    S->>M: onRecordAppended([F,F])
    S->>M: flushCurrentEntry()
    M->>F: appendEntry([F,F], count=1)

    S->>M: onRecordAppended([F,F])
    S->>M: flushCurrentEntry()
    Note over M: tail_.dirty=true, overwrite last entry
    M->>F: overwrite last entry: [F,F] count=2

    S->>M: onRecordAppended([F,F])
    S->>M: flushCurrentEntry()
    M->>F: overwrite last entry: [F,F] count=3

    S->>M: onRecordAppended([T,F])
    Note over M: inny wzorzec → nowy wpis
    S->>M: flushCurrentEntry()
    M->>F: appendEntry([T,F], count=1)
```

_Rys. 18. Mechanizm lazy overwrite - nadpisywanie ostatniego wpisu .meta_

W tym przykładzie trzy pierwsze rekordy zajmują jeden wpis w `.meta`. Zmiana wzorca `NULL` rozpoczyna nową serię. Znacznik przerwy również zajmuje osobny wpis.

W pierścieniu pamięciowym lub przy ograniczonej liczbie segmentów silnik okresowo zastępuje wpisy usuniętych rekordów jednym wpisem z ich łączną liczbą i wzorcem samych `NULL`. Numeracja rekordów pozostaje bez zmian. Starsze znaczniki przerw znikają, ale przerwa tuż przed pierwszym zachowanym rekordem zostaje. Przy `RETENTION C 0` liczba segmentów jest nieograniczona, więc ten mechanizm nie ogranicza wzrostu indeksu. Wydania do 0.1.16 włącznie nie scalają wpisów.

Na dysku scalony indeks powstaje w pliku tymczasowym `<indeks>.tmp.<pid>.<n>`, który dopiero gotowy zastępuje `.meta`. Przy tworzeniu silnik pomija zajęte nazwy i próbuje najwyżej 16 wariantów. Przy otwieraniu indeksu do zapisu `removeLeftovers()` usuwa zwykłe pliki o takim wzorcu nazwy, jeśli są puste lub mają same zera w pierwszych maksymalnie 8 bajtach. Zarezerwuj te nazwy dla silnika. Jeżeli nazwa w `FILE` ma ponad 236 znaków, plik tymczasowy może nie powstać: dziennik zawiera wtedy `ERROR`, dane pozostają poprawne, a indeks rośnie. Wydania do 0.1.18 włącznie używają stałej nazwy `<strumień>.meta.tmp` w katalogu `STORAGE` i niszczą plik użytkownika o tej nazwie, także gdy jest on źródłem tego samego planu.

### Persystencja i odtwarzanie stanu

Po restarcie procesu nowy obiekt `metaData` wczytuje plik przez `loadIndex()` (sekwencja na Rys. 19):

1. Pomija nagłówek - 8 bajtów zarezerwowanych; nic z nich nie jest interpretowane.
2. Wczytuje wszystkie zatwierdzone wpisy z pliku.
3. Jeżeli ostatni wpis **nie jest gap-em** - zostawia go w pliku i oznacza jako możliwy do wydłużenia. Pierwszy dopisany rekord o tym samym wzorcu null przenosi ten wpis do `currentEntry_`, a następny zapis nadpisuje go w miejscu (kontynuacja RLE po restarcie bez duplikacji).
4. Wyznacza `committedRecordCount_` jako sumę `recordCount` wszystkich niegapowych wpisów w pliku.

Samo wczytanie istniejącego indeksu przez `loadIndex()` i zamknięcie go bez zapisu pozostawia plik bez zmian. Niepełny wpis na końcu pliku, ślad przerwanego zapisu, jest pomijany przy odczycie i znika z pliku przy pierwszym zapisie.

Gdy nie uda się dopisać wpisu lub nadpisać ostatniego, silnik zachowuje pełny indeks w pamięci i zgłasza w dzienniku ERROR `misses its latest entry after a failed write`. Przy kolejnym zapisie, a także przy zamknięciu magazynu z zaległymi wpisami, `EntryTail` ponawia zapis od pierwszego niepotwierdzonego wpisu. Jeśli błąd utrzymuje się do zamknięcia, na dysku może zabraknąć ostatnich zmian. Ten sam mechanizm obsługuje `.meta.shadow`. Błąd podmiany całego indeksu przez `rewrite()` jest obsługiwany osobno.

```mermaid
sequenceDiagram
    participant Proc1 as Pierwsza sesja
    participant F as plik .meta
    participant Proc2 as Druga sesja

    Proc1->>F: zapisuje segmenty [A×500][B×200]
    Note over Proc1: destruktor → flushPendingEntry() + settle()
    Proc1->>F: ostatni segment zatwierdzony

    Proc2->>F: loadIndex()
    F-->>Proc2: odczyt wszystkich segmentów
    Note over Proc2: ostatni segment zostaje w pliku
    Note over Proc2: gotowość do kontynuacji RLE
    Proc2->>Proc2: totalRecords() = 700
```

_Rys. 19. Persystencja i odtwarzanie stanu po restarcie_

### Interfejs zapytań

| Metoda | Opis         |
| -------- | ----------------- |
| `getNullBitset(i)` | Zwraca wzorzec null dla rekordu `i`. Metoda wirtualna: w wariancie `storageShadow` najpierw sprawdza nadpisania w `metaShadow` (od końca - ostatnie wygrywa), a dopiero przy braku wpisu sięga do głównego indeksu. |
| `nullBitsetFor(i)` | Jak wyżej, ale dla rekordu spoza zakresu indeksu zwraca wzorzec „nic nie jest null" bez zgłoszenia błędu. Bezpośrednie `getNullBitset(i)` wymaga indeksu w zakresie; naruszenie tego warunku jest błędem niezmiennika, nie obsługiwalnym wyjątkiem. Pozwala `storage::read()` nałożyć metadane null na rekord, który w pliku danych jest, a w indeksie jeszcze go nie ma. Rekordu, którego nie ma w samym pliku danych, ten wzorzec nie dotyczy - `storage::read()` zgłasza wtedy brak rekordu i sam ustawia wzorzec all-null (→ [Odczyt rekordu, którego nie ma](#odczyt-rekordu-którego-nie-ma)). |
| `isGapBefore(i)` | Zwraca `true`, jeżeli bezpośrednio przed rekordem `i` w indeksie RLE znajduje się wpis `isGap=true`. Rekord 0 nigdy nie ma przerwy przed sobą. |
| `segments()` | Zwraca wpisy RLE z pamięci, z uwzględnieniem bieżącej serii i bez nadpisań z `.meta.shadow`. |
| `totalRecords()` | Suma rekordów we wszystkich segmentach (committed + pending). |
| `isEmpty()` | Skrót: `totalRecords() == 0`. |
| `rotate(percounter, reopen)` | Rotuje plik indeksu: zapisuje oczekujący wpis i przemianowuje bieżący plik `.meta` na `.meta.old<N>`. Wywoływana przez destruktor `storage` przy zamknięciu sesji z `reopen=false`: odłącza wtedy indeks od pliku i nie tworzy nowego. Przy `reopen=true` zakłada pusty indeks do dalszego zapisu. Gdy `percounter < 0`, plik nie jest przemianowywany. |
| `reset()` | Zeruje liczniki i czyści indeks. W pliku `.meta` pozostaje sam nagłówek. Wariant `storageShadow::reset()` usuwa również nadpisania z cienia indeksu. |

### Interfejs cienia indeksu

Metody klasy `storageShadow` - wariantu indeksu wstrzykiwanego przez `makeMetaIndex()` dla magazynów utrzymujących plik cienia danych. Bazowy `metaData` ich nie ma; nie ma też przełącznika trybu, bo o obecności cienia decyduje wybór klasy przy inicjalizacji magazynu.

| Metoda | Opis         |
| -------- | ----------------- |
| konstruktor | Wczytuje istniejące nadpisania z pliku `.meta.shadow` (`metaShadow::load()`), przywracając stan cienia po restarcie procesu. |
| `mergeShadow()` | Scala nadpisania z cienia do głównego indeksu (aplikuje każde nadpisanie w kolejności zapisu - ostatnie wygrywa), a następnie usuwa plik `.meta.shadow`. Odpowiednik `merge()` dla pliku cienia danych. |
| `discardShadow()` | Usuwa nadpisania z pamięci i plik `.meta.shadow`. Pozostawia główny indeks i pliki danych bez zmian. |
| `metaShadowFilePath(p)` | Statyczna: zwraca ścieżkę pliku cienia indeksu odpowiadającą danemu plikowi `.meta`, bez tworzenia obiektu. Używana przez `storage` przy porządkowaniu zasobów. |

### Przykład użycia - typowy scenariusz produkcyjny

```
storage.write(rec0)           → onRecordAppended([F,F,F]) + flushCurrentEntry()
storage.write(rec1)           → onRecordAppended([F,F,F]) + flushCurrentEntry()
storage.write(rec2_val_null)  → onRecordAppended([T,F,F]) + flushCurrentEntry()
storage.write(rec3)           → onRecordAppended([F,F,F]) + flushCurrentEntry()

Plik .meta po powyższych operacjach (4 flushe, 3 segmenty):
  [isGap=F, count=2, bitset=[F,F,F]]   ← wpis 0
  [isGap=F, count=1, bitset=[T,F,F]]   ← wpis 1  (rec2)
  [isGap=F, count=1, bitset=[F,F,F]]   ← wpis 2  (rec3, po zapisie)

getNullBitset(2) → [T,F,F]   (pole 0 rekordu 2 jest null)
isGapBefore(2)  → false
totalRecords()  → 4
```

---

## Plik cienia (.shadow)

Plik cienia przechowuje poprawki bez zmiany oryginalnych bajtów. Samo usunięcie `.shadow` może pozostawić w `.meta.shadow` wzorce `NULL` z korekt. Przy wycofywaniu zmian trzeba uwzględnić oba cienie.

### Format wpisu

| Pole       | Rozmiar       | Opis                           |
| ---------- | ------------- | ------------------------------ |
| `position` | 8 B (size\_t) | przesunięcie w bajtach w pliku danych danego segmentu lub w pojedynczym pliku danych |
| `data`     | R bajtów      | nowe wartości rekordu          |

Każda modyfikacja dopisuje nowy wpis na koniec pliku cienia. Przy wielu modyfikacjach tego samego rekordu plik może zawierać wiele wpisów dla tej samej pozycji - aktualny jest ostatni.

### Priorytety odczytu

Priorytety odczytu to reguła rozstrzygania, z którego źródła system ma zwrócić wartość rekordu, gdy ten sam indeks może występować jednocześnie w pliku głównym i w pliku cienia. W RetractorDB priorytet definiowany jest deterministycznie: najpierw sprawdzany jest `.shadow` (od końca, aby wybrać najnowszą modyfikację), a dopiero przy braku wpisu wykonywany jest odczyt z pliku głównego. Pojęcie to dotyczy aspektu **spójności i wersjonowania odczytu** danych po modyfikacjach, a nie samego fizycznego formatu zapisu rekordu w pliku binarnym.


```mermaid
%% pdf-width: 100%
flowchart LR
    Q["Odczyt rekordu na pozycji P"]
    Q --> SH{"Szukaj pozycji P×R w .shadow\n(od końca)"}
    SH -->|znaleziono| RET1["Zwróć dane z .shadow\n(najnowsza modyfikacja)"]
    SH -->|nie znaleziono| MAIN["Odczyt z pliku głównego\npread(fd, pos=P×R)"]
    MAIN --> RET2["Zwróć dane oryginalne"]
```

_Rys. 20. Priorytety odczytu rekordu z pliku cienia_

Rys. 20 przedstawia logikę odczytu rekordu: system najpierw sprawdza wpis w `.shadow`, a dopiero przy jego braku odczytuje rekord z pliku głównego.

### Scalanie (merge)

Metoda `posixBinaryFileWithShadow::merge()` przenosi poprawki z pełnych, odczytanych wpisów do pliku głównego, po czym skraca cień danych do zera. Pomija wpisy, których nie udało się odczytać w całości. Wywołujący musi osobno scalić wzorce `NULL` metodą `storageShadow::mergeShadow()`. Klasa `storage` nie udostępnia wspólnej operacji `merge()`.

```mermaid
sequenceDiagram
    participant App
    participant Shadow as .shadow
    participant Main as plik główny

    App->>Shadow: odczyt wszystkich wpisów (position, data_i)
    loop dla każdego wpisu
        Shadow-->>App: (position=i×R, data=data_i)
        App->>Main: pwrite(data_i, offset=position)
    end
    App->>Shadow: ftruncate(0) - wyczyść plik cienia
```

_Rys. 21. Scalanie pliku cienia z plikiem głównym_

Rys. 21 przedstawia przebieg `merge()`: kolejne wpisy `(position, data)` z `.shadow` są zapisywane do pliku głównego, a po zakończeniu plik cienia jest czyszczony.

### Przykład: modyfikacja rekordu

```
# Strumień str1: 2 pola INTEGER (4B każde), recordSize = 8B
# Rekord 2 (oryginał): [100, 200]
# Modyfikacja: pole 0 → 999

# Plik .shadow po modyfikacji:
# offset 0: [position=16 (8B)][999, 200 (8B)]   (16 = 2 × 8B)
```

Odczyt rekordu 2 zwróci `[999, 200]`. Odczyt rekordu 0 i 1 zwróci dane z pliku głównego (nie ma ich w shadow).

---

## Plik cienia indeksu (.meta.shadow)

Plik `.meta.shadow` jest odpowiednikiem `.shadow` na poziomie indeksu null. Rejestruje nadpisania wzorców null dla poszczególnych rekordów bez modyfikowania głównego pliku `.meta`, zachowując spójność pary: `plik główny ↔ .meta` oraz `plik cienia ↔ .meta.shadow`.

### Kiedy powstaje

Plik `.meta.shadow` jest tworzony automatycznie, gdy spełnione są dwa warunki:

1. Magazyn jest typu `DEFAULT` lub `POSIXSHD` - czyli taki, który trzyma modyfikacje rekordów w pliku `.shadow` (nie w pliku głównym).
2. Zapis dotyczy istniejącego rekordu, czyli indeksu mniejszego od liczby zapisanych rekordów.

Warunek 1 nie jest przełącznikiem trybu, lecz **wyborem klasy**. Przy inicjalizacji magazynu fabryka `makeMetaIndex()` (`accessorFactory.hpp`) pyta akcesor o `hasShadow()` i zwraca:

| Warunek | Zwracany obiekt | Zachowanie |
| ------- | --------------- | ---------- |
| źródło deklarowane (`DECLARE`) | `metaData` z pustą ścieżką | indeks nieaktywny, bez odczytu i zapisu pliku |
| magazyn `MEMORY` | `metaData` z `kInMemoryIndex` | aktywny indeks RLE wyłącznie w RAM |
| akcesor ma plik cienia danych | `storageShadow` | `onRecordModified()` kieruje nadpisania do `metaShadow` (`.meta.shadow`) |
| pozostałe | `metaData` | modyfikacje przepisują główny indeks `.meta` |

`storageShadow` dziedziczy po `metaData` i nadpisuje wirtualne `onRecordModified()`, `getNullBitset()` oraz `reset()`; samym plikiem `.meta.shadow` zarządza jego pole typu `metaShadow`. Dzięki temu `storage` nie zawiera żadnego rozgałęzienia na tryb cienia.

### Format pliku

Plik `.meta.shadow` nie ma nagłówka. Jest sekwencją wpisów w tym samym formacie binarnym co wpisy w pliku `.meta`, z tą różnicą, że pole `recordCount` przechowuje **bezwzględny indeks rekordu** (nie liczbę rekordów w serii RLE):

| Pole         | Rozmiar       | Znaczenie w `.meta.shadow`            |
| ------------ | ------------- | ------------------------------------- |
| `gapFlag`    | 1 B           | zawsze 0 (nadpisania nie są przerwami) |
| `recordCount`| 8 B (size\_t) | bezwzględny indeks nadpisywanego rekordu |
| `bitsetSize` | 8 B (size\_t) | liczba pól deskryptora (N)            |
| `bitset`     | ⌈N/8⌉ B       | nowy wzorzec null dla tego rekordu    |

Każde wywołanie `onRecordModified()` w trybie cienia dopisuje jeden wpis na koniec pliku. Wiele wpisów dla tej samej pozycji jest dozwolone - obowiązuje **ostatni** wpis (semantyka „last-write-wins", zgodna z plikiem `.shadow`).

### Priorytety odczytu

`storageShadow::getNullBitset(i)` skanuje listę nadpisań od końca. Jeżeli znajdzie wpis dla indeksu `i`, zwraca jego wzorzec null bez sięgania do głównego indeksu (Rys. 22):

```mermaid
flowchart TD
    Q["getNullBitset(i)"]
    Q --> SM{"obiekt to storageShadow?"}
    SM -->|tak| SCAN{"metaShadow::lookup(i)\n(od końca): wpis dla i?"}
    SCAN -->|znaleziono| RET1["Zwróć nullBitset z nadpisania\n(najnowsze wygrywa)"]
    SCAN -->|nie znaleziono| MAIN["Wyszukaj w głównym indeksie\n(segmenty RLE na dysku)"]
    SM -->|nie| MAIN
    MAIN --> RET2["Zwróć wzorzec z .meta"]
```

_Rys. 22. Priorytety odczytu wzorca null - główny indeks vs. cień indeksu_

### Cykl życia

Tabela zestawia odpowiadające sobie operacje na obu cieniach. Przy scalaniu to wywołujący koordynuje oba kroki.

| Zdarzenie na pliku `.shadow` | Akcja na `.meta.shadow` |
| ---------------------------- | ----------------------- |
| Pierwsza modyfikacja rekordu | Tworzenie pliku; dołączenie pierwszego wpisu |
| Kolejne modyfikacje | Dołączanie kolejnych wpisów |
| `merge()` - scalenie cienia z plikiem głównym | `mergeShadow()` - nadpisania aplikowane do `.meta`; plik usuwany |
| `storage::purge()` usuwa **wszystkie rekordy** i czyści cień danych | `storageShadow::reset()` czyści indeks główny i usuwa cień indeksu |
| Restart procesu | konstruktor `storageShadow` → `metaShadow::load()` - plik odczytywany; nadpisania przywrócone w pamięci |
| Usunięcie tymczasowego magazynu (destruktor) | Plik `.meta.shadow` usuwany razem z `.meta` |

### Persystencja po restarcie

Po restarcie procesu nowy obiekt `storageShadow` przywraca stan cienia już w konstruktorze, przez `metaShadow::load()` (Rys. 23):

1. Odczytuje pełne wpisy z `.meta.shadow` bez pomijania nagłówka, bo ten plik go nie ma.
2. Ładuje je do listy nadpisań w kolejności zapisu.
3. `getNullBitset()` i kolejne `onRecordModified()` działają tak samo jak przed restartem.

```mermaid
%% pdf-width: 100%
sequenceDiagram
    participant Proc1 as Pierwsza sesja
    participant MS as .meta.shadow
    participant Meta as .meta

    Proc1->>Meta: (onRecordAppended([F,F,F]) + flushCurrentEntry()) × 5
    Proc1->>MS: onRecordModified(2, [T,T,T]) → dołącz wpis (index=2)
    Note over Meta: .meta bez zmian [allPresent×5]
    Note over MS: .meta.shadow: [(index=2, [T,T,T])]

    Note over Proc1: restart

    participant Proc2 as Druga sesja
    Proc2->>MS: konstruktor storageShadow → metaShadow::load()
    MS-->>Proc2: [(index=2, [T,T,T])]
    Note over Proc2: getNullBitset(2) → [T,T,T]
    Proc2->>Meta: mergeShadow() → metaData::onRecordModified(2, [T,T,T])
    Proc2->>MS: usuń plik .meta.shadow
```

_Rys. 23. Cień indeksu - odtwarzanie wzorców null po restarcie_

### Przykład użycia - korekta rekordu z zachowaniem spójności

```
# 5 rekordów w strumieniu str1, 3 pola FLOAT
# Rekord 2 ma wartość null w polu 0: nullBitset=[T,F,F]
# Operator koryguje pole 0 rekordu 2 → zmiana wzorca na [F,F,F]

# Operacje:
storage.write(rec2_corrected, pos=2)
  → .shadow: dołącz (position=2×R, data_corrected)
  → storageShadow.onRecordModified(2, [F,F,F])
    → .meta.shadow: dołącz (index=2, [F,F,F])

# Stan plików:
# .meta        - bez zmian: [isGap=F, count=2, [F,F,F]],
# >> [isGap=F, count=1, [T,F,F]], [isGap=F, count=2, [F,F,F]]
# .meta.shadow - nowy wpis: [gapFlag=0, recordCount=2, bitset=[F,F,F]]

# Odczyt:
getNullBitset(2) → [F,F,F]  (z .meta.shadow)
getNullBitset(1) → [F,F,F]  (z .meta)

# Po scaleniu:
posixBinaryFileWithShadow::merge() → .shadow wchłonięty do pliku głównego
storageShadow::mergeShadow() → .meta przebudowany, .meta.shadow usunięty
# .meta po scaleniu: trzy wpisy o licznościach 2, 1 i 2, każdy z [F,F,F]
```

> **_NOTE:_** Mechanizm `.meta.shadow` jest testowany w testach jednostkowych `ut_metaShadow_usage` (format i cykl życia pliku cienia) oraz `ut_storageShadow_usage` (integracja z `metaData` i akcesorem).

---

## Relacja pomiędzy plikami

W tej części relacje między plikami są pokazane na dwóch poziomach. Poziom strukturalny opisuje, że plik danych jest nośnikiem rekordów, deskryptor `.desc` definiuje ich format, plik `.meta` przechowuje informację o wartościach null i przerwach transmisji, `.shadow` gromadzi modyfikacje danych bez niszczenia oryginału, a `.meta.shadow` gromadzi analogicznie nadpisania wzorców null. Poziom operacyjny (Rys. 24) pokazuje przebieg odczytu i zapisu: odczyt najpierw sprawdza `.shadow` i `.meta.shadow`, a dopiero przy braku wpisu sięga do pliku głównego i `.meta`. Operacje `append`, `update` i `read` utrzymują w ten sposób spójność danych i metadanych w całym cyklu życia artefaktu. Scalenie `merge()` / `mergeShadow()` nie należy do tego przebiegu: to osobna operacja API, której silnik nie wywołuje samodzielnie (Rys. 21).

```mermaid
%% pdf-width: 100%
graph LR
    UP["update<br/>write(N), N < count"] -->|dopisz| CIEN
    AP["append<br/>write(N), N ≥ count"] -->|dopisz na koniec| GL

    subgraph CIEN["warstwa cienia"]
        direction TB
        S[".shadow<br/>(N·size, data)"]
        MS[".meta.shadow<br/>(N, nullBitset)"]
    end

    subgraph GL["warstwa główna"]
        direction TB
        D["plik główny<br/>data"]
        M[".meta<br/>nullBitset"]
    end

    CIEN ==>|"1. jest wpis N"| RD["read(pos=N)<br/>data + nullBitset"]
    GL -->|"2. brak wpisu N"| RD
```

_Rys. 24. Relacja pomiędzy operacjami zapisu, modyfikacji i odczytu artefaktu (typy `DEFAULT` i `POSIXSHD`)_

Na rys. 24 zapis z indeksem `N` mniejszym od liczby rekordów jest korektą, pozostałe zapisy są próbami dopisania rekordu. W `.shadow` kluczem jest przesunięcie w bajtach w danym pliku, a w `.meta.shadow` indeks rekordu w całym strumieniu. Przy włączonym wykrywaniu przerw silnik może pochłonąć dopisywany rekord złożony z samych `NULL` i uwzględnić go w długości przerwy. Cienie mają tylko profile `DEFAULT` i `POSIXSHD`. W profilach `POSIX`, `DIRECT` i `GENERIC` korekta trafia do pliku danych i głównego indeksu. W `MEMORY` zmienia rekord w pierścieniu i indeks w RAM.

## Punkt wyjścia - plik binarny bez metadanych

Najprostszy możliwy zapis serii czasowej to sekwencja surowych wartości w pliku binarnym: stały rozmiar rekordu, brak nagłówka, brak opisu struktury. Takie podejście ma jedną zaletę - minimalny narzut - i szereg istotnych ograniczeń:

- Interpretacja danych wymaga wiedzy zewnętrznej wobec pliku (nazwy pól, typy, kolejność).
- Brak informacji o przerwach w transmisji - ciągłość danych jest pozorna.
- Każda modyfikacja historycznego rekordu niszczy dane oryginalne nieodwracalnie.
- Zmiana struktury rekordu unieważnia cały plik.

W rejestracji pomiarów trzeba uwzględnić przerwy zasilania, zaniki sygnału i późniejsze korekty. Każdy rodzaj pliku ma w tym osobne zadanie.

## Co wnosi każdy plik

**Deskryptor (`.desc`) - samoopisywalność i niezależność od kodu**

Plik danych binarnych jest bezużyteczny bez znajomości struktury rekordu. Deskryptor przechowuje tę wiedzę obok danych, co oznacza:

- Deskryptor wystarcza do ustalenia układu bajtów w rekordzie. Wzorce `NULL` i przerwy odczytuje się z indeksu.
- Zmiana struktury strumienia (dodanie pola, zmiana typu) jest jawna i wersjonowalna.
- Pole `TYPE` w deskryptorze decyduje o strategii składowania, co pozwala temu samemu silnikowi obsługiwać trwałe artefakty, ulotne efemerydy i zewnętrzne źródła danych bez zmiany logiki zapytań.

**Plik metadanych (`.meta`) - wiarygodność serii czasowej**

Seria czasowa z dziurami, traktowana jako ciągła, prowadzi do błędnych obliczeń okien czasowych, błędnych agregacji i fałszywych korelacji. Plik `.meta` zapewnia:

- Odróżnienie rekordu z wartością zero od rekordu nieobecnego (null) - semantycznie zupełnie różnych stanów.
- Rejestrację przerw w transmisji bez wstawiania fikcyjnych rekordów do pliku danych - plik binarny pozostaje gęsty i adresowalny pozycyjnie.
- Kompresję RLE - typowe serie czasowe mają długie okresy bez null, więc koszt metadanych jest bliski zeru dla danych dobrej jakości.
- Odczyt długości zachowanych przerw w jednostkach interwału strumienia.

**Plik cienia (`.shadow`) - niedestruktywna korekta danych**

W systemach pomiarowych korekta błędnych próbek po fakcie jest standardową procedurą. Nadpisanie pliku binarnego jest nieodwracalne i usuwa dowód oryginalnego pomiaru. Plik cienia:

- Pozwala skorygować zachowany rekord bez modyfikacji pliku głównego.
- Przechowuje nowszą wersję danych, którą odczyt wybiera przed oryginałem.
- Umożliwia scalenie (`merge`) korekt do pliku głównego wtedy, gdy jest to świadoma decyzja operatora, nie skutek uboczny zapisu.
- Separuje dane certyfikowane (plik główny) od danych roboczych (plik cienia), co ma znaczenie w zastosowaniach wymagających audytowalności.

**Plik cienia indeksu (`.meta.shadow`) - spójność metadanych przy korekcie**

Korekta rekordu w pliku cienia danych musi znaleźć odzwierciedlenie w indeksie null - inaczej `getNullBitset()` zwróciłoby przestarzały wzorzec z głównego `.meta`. Plik `.meta.shadow`:

- Utrzymuje spójność między parami: `plik główny ↔ .meta` oraz `.shadow ↔ .meta.shadow`.
- Pozwala `getNullBitset()` zwrócić aktualny wzorzec null dla skorygowanego rekordu bez modyfikowania głównego indeksu.
- Pozwala osobno scalić lub odrzucić poprawki do wzorców `NULL`.
- Po ponownym otwarciu udostępnia pełne wpisy nadpisań z `.meta.shadow` bez skanowania cienia danych.
