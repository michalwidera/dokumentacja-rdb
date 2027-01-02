# Format zapisu danych

W systemie przetwarzane są serie czasowe w trzech postaciach: **artefaktów**, **efemerydów** i **substratów**. Każdy typ ma inne przeznaczenie i inną strategię przechowywania.

Efemerydy powstają przez `DECLARE`, a artefakty przez `SELECT`. Substraty to strumienie pośrednie tworzone przez kompilator. Dla artefaktów i substratów dostępne są te same profile magazynu.

### Typy akcesorów składowania

Pole `TYPE` w deskryptorze określa akcesor `FileInterface`. Dla wyniku `SELECT` profil wybiera klauzula `STORAGE`, dla substratów dyrektywa `SUBSTRAT`. Osobna dyrektywa `STORAGE` z nazwą katalogu określa miejsce zapisu.

| Typ (`TYPE_PROFILE`) | Klasa implementacji                    | Zastosowanie                                                      |
| -------------------- | ------------------------------------------------------- | -------------------------------------------- |
| `DEFAULT`            | `groupFile<posixBinaryFileWithShadow>` | Artefakty domyślne - plik danych + plik cienia, z retencją        |
| `DIRECT`             | `groupFile<posixBinaryFile>`           | Zapis bezpośredni bez cienia, z retencją                          |
| `POSIX`              | `posixBinaryFile`                      | Surowy zapis POSIX bez cienia                                     |
| `POSIXSHD`           | `posixBinaryFileWithShadow`            | POSIX z plikiem cienia                                            |
| `MEMORY`             | `memoryFile`                           | Składowanie wyłącznie w RAM (wyniki `SELECT` i substraty)         |
| `GENERIC`            | `genericBinaryFile`                    | Ogólny akcesor binarny                                            |
| `BINFILE`            | `binaryDeviceRO`                       | Zwykły plik binarny danych wejściowych, `DECLARE ... BINFILE` (tylko odczyt) |
| `DEVICE`             | `binaryDeviceRO`                       | Urządzenie znakowe albo FIFO, `DECLARE ... DEVICE` (tylko odczyt) |
| `TEXTSOURCE`         | `textSourceRO`                         | Tekstowe źródło danych wejściowych, `DECLARE ... TEXTFILE` (tylko odczyt) |

W silniku osadzonym strumień wskazany w [`Engine.compile(inputs=...)`](../../zalaczniki/python-jupyter-api.md#rekordy-z-pythona) pobiera rekordy z kolejki `hostQueueRO`. Wewnętrzny typ `HOST` nadaje silnik. W RQL pozostaje zwykła deklaracja źródła.

***

## Zestaw plików artefaktu i substratu

Tabela pokazuje pięć rodzajów plików. Przy retencji segmentowej każdy segment ma osobny plik danych i może mieć własny cień. Deskryptor, indeks i cień indeksu są wspólne dla całego strumienia.

| Plik                  | Rozszerzenie         | Cel                                                       |
| --------------------- | -------------------- | --------------------------------------------------------- |
| Plik danych binarnych | Nazwa strumienia lub ścieżka z `FILE`, przy segmentacji z przyrostkiem `_segment_N` | Rekordy o stałej długości |
| Plik deskryptora      | `.desc`              | Schemat rekordu (pola, typy, rozmiary, typ składowania)   |
| Plik metadanych       | `.meta`              | Indeks wartości null i przerw w transmisji (RLE)          |
| Plik cienia danych    | `.shadow`            | Modyfikacje rekordów bez nadpisywania danych oryginalnych |
| Plik cienia indeksu   | `.meta.shadow`       | Nadpisania wzorców null towarzyszące `.shadow`            |

```mermaid
%% pdf-width: 50%
%% pdf-height: 70%
graph TD
  D[".desc: deskryptor (schemat rekordu)"]
  B["Plik danych binarnych (rekordy N×R bajtów)"]
  M[".meta: metadane (indeks null i przerw)"]
  S[".shadow: plik cienia danych (modyfikacje rekordów)"]
  MS[".meta.shadow: cień indeksu (nadpisania null)"]

    D -->|"opisuje strukturę"| B
    B -->|"towarzyszący indeks"| M
    B -->|"opcjonalne nadpisania"| S
    S -.->|"para spójności"| MS
    M -->|"nadpisania wzorców"| MS

    style S fill:#f9c,color:#000
    style MS fill:#f9c,color:#000
    style M fill:#cdf,color:#000
```

_Rys. 15. Zestaw plików artefaktu i ich powiązania_

Na rys. 15 deskryptor `.desc` określa układ rekordu, a indeks `.meta` przechowuje wzorce `NULL` i przerwy. Przy korekcie rekordu w magazynie z cieniem nowe bajty trafiają do `.shadow`, a odpowiadający im wzorzec `NULL` do `.meta.shadow`.

Silnik tworzy `.meta` dla wyników na dysku także wtedy, gdy wszystkie pola mają wartości i nie ma przerw. W takim przebiegu wystarcza jeden wpis RLE. W profilach `DEFAULT` i `POSIXSHD` plik `.shadow` może być pusty, a `.meta.shadow` powstaje przy pierwszej korekcie rekordu.

Dla źródła `DECLARE` silnik tworzy deskryptor `.desc`. Czyta plik wejściowy lub urządzenie bez tworzenia kopii danych i bez zapisywania indeksu `.meta`. Domyślnie plik wejściowy zostaje na dysku. **[`DISPOSABLE`](../../konstrukcja-jezyka-zapytan/polecenie-declare-opcje-odczytu.md#disposable) usuwa plik wejściowy i deskryptor przy zamknięciu magazynu**, również przy wymianie planu.

Strumienie w pamięci (`VOLATILE`, `STORAGE MEMORY`) zostawiają na dysku tylko deskryptor `.desc`. Ich rekordy i [indeks `NULL`](pliki.md#plik-metadanych-meta) są wyłącznie w pamięci silnika.

Plik zrzutu tworzony przez regułę `DO DUMP` do tego zestawu **nie należy**, choć rekordy ma w tym samym układzie. Nie towarzyszy mu ani `.desc`, ani `.meta`, ani żaden nagłówek, więc niesie same wartości: informacja o `NULL` i o przerwie w transmisji zostaje wewnątrz silnika i do zrzutu nie dociera. Kontrakt zrzutu opisuje [Realizacja alarmowania](../../realizacja-zapytan/realizacja-alarowania.md#kontrakt-zrzutu-same-wartości-bez-null-i-bez-przerw).

***

## Rozdziały

* [Pliki artefaktu](pliki.md) - deskryptor, dane binarne, metadane, plik cienia i relacje między nimi
* [Mechanizm rotacji plików](rotacja.md) - dyrektywa `ROTATION`, cykl życia plików, przykłady sesji
* [Narzędzie inspekcji `xtrdb -s`](narzedzie-inspekcji.md) - mapa składowania, sekcje raportu, przykłady
* [Podsumowanie](podsumowanie.md) - uzasadnienie przyjętej struktury, porównanie podejść
