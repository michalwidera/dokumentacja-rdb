# Format zapisu danych

W systemie przetwarzane są serie czasowe w trzech postaciach: **artefaktów**, **efemerydów** i **substratów**. Każdy typ ma inne przeznaczenie i inną strategię przechowywania.

Substraty i Artefakty - formalnie niczym nie różnią się w systemie. Jedyna różnica to fakt, że substraty zostały wygenerowane w oparciu o równiania algebry strumieni danych i nie zostały zapisane bezpośrednio w ciągu poleceń dla kompilatora. Jeśli zadeklarujemy strumień Artefaktu, który pokryje postać substratu - substrat zostanie zredukowany. Efemerydy to strumienie, które powstały za pomocą polecenia Declare - zawierają wartości które istnieją tylko przez chwilkę.

### Typy akcesorów składowania

Pole `TYPE` w deskryptorze (lub dyrektywa `STORAGE` w RQL) wybiera implementację `FileInterface`:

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

***

## Zestaw plików artefaktu i substratu

Artefakty i substraty zapisywane na dysk mogą być skojarzone z maksymalnie pięcioma plikami:

| Plik                  | Rozszerzenie         | Cel                                                       |
| --------------------- | -------------------- | --------------------------------------------------------- |
| Plik danych binarnych | _(nazwa strumienia)_ | Główny strumień rekordów - append-only                    |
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

Diagram na Rys. 15 przedstawia statyczną relację między plikami artefaktu: `.desc` definiuje strukturę rekordu, `.meta` indeksuje null i przerwy, `.shadow` przechowuje opcjonalne nadpisania rekordów, a `.meta.shadow` - odpowiadające im nadpisania wzorców null. Dwa pliki cienia zawsze idą w parze.

Pliki cienia i plik metadanych są opcjonalne. Przy ciągłym napływie danych bez przerw i bez modyfikacji wystarczy sam plik danych binarnych i deskryptor.

Efemerydy **nie mają własnego pliku danych** - ich źródłem jest obiekt zewnętrzny (plik tekstowy, urządzenie), którego system nie tworzy ani nie usuwa. Powstaje dla nich natomiast deskryptor `.desc` opisujący schemat odczytu. Indeks `.meta` nie powstaje: dla źródeł deklarowanych wstrzykiwany jest inertny wariant indeksu metadanych, działający wyłącznie w pamięci.

Strumienie w pamięci (`VOLATILE`, `STORAGE MEMORY`) zostawiają na dysku tylko deskryptor `.desc`. Ich rekordy i [indeks `NULL`](pliki.md#plik-metadanych-meta) są wyłącznie w pamięci silnika.

Plik zrzutu tworzony przez regułę `DO DUMP` do tego zestawu **nie należy**, choć rekordy ma w tym samym układzie. Nie towarzyszy mu ani `.desc`, ani `.meta`, ani żaden nagłówek, więc niesie same wartości: informacja o `NULL` i o przerwie w transmisji zostaje wewnątrz silnika i do zrzutu nie dociera. Kontrakt zrzutu opisuje [Realizacja alarmowania](../../realizacja-zapytan/realizacja-alarowania.md#kontrakt-zrzutu-same-wartości-bez-null-i-bez-przerw).

***

## Rozdziały

* [Pliki artefaktu](pliki.md) - deskryptor, dane binarne, metadane, plik cienia i relacje między nimi
* [Mechanizm rotacji plików](rotacja.md) - dyrektywa `ROTATION`, cykl życia plików, przykłady sesji
* [Narzędzie inspekcji `xtrdb -s`](narzedzie-inspekcji.md) - mapa składowania, sekcje raportu, przykłady
* [Podsumowanie](podsumowanie.md) - uzasadnienie przyjętej struktury, porównanie podejść
