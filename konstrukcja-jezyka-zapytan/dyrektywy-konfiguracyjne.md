# Dyrektywy konfiguracyjne

Dostępne są cztery dyrektywy konfiguracyjne:

* STORAGE
* SUBSTRAT
* ROTATION
* DEFAULT VOLATILE

`STORAGE`, `SUBSTRAT` i `ROTATION` przyjmują niepusty parametr tekstowy w apostrofach; pusty napis `''` jest odrzucany przez parser. `DEFAULT VOLATILE` nie przyjmuje parametru. Słowa kluczowe dyrektyw można zapisać wielkimi lub małymi literami (np. `STORAGE` albo `storage`). Przykład dyrektyw z parametrem:

```rql
STORAGE 'temp_folder'
SUBSTRAT 'memory'
ROTATION 'rotation_counter.txt'
```

![Diagram składni dyrektyw konfiguracyjnych](../assets/railroad-dyrektywy.svg)

_Rys. 11. Diagram składni dyrektyw konfiguracyjnych_

Diagram składni (railroad) przedstawiony na Rys. 11 został wygenerowany na podstawie reguł `compiler_option` i `default_statement` z gramatyki ANTLR4 systemu (`RQL.g4`). Trzy górne gałęzie (reguła `compiler_option`) mają identyczną budowę: jedno ze słów kluczowych STORAGE, SUBSTRAT lub ROTATION (zaokrąglone zielone pola), po którym następuje wartość ujęta w apostrofy - dowolny tekst (ścieżka katalogu dla STORAGE, nazwa pliku licznika dla ROTATION) albo nazwa jednego z predefiniowanych profili magazynu (dla SUBSTRAT). Dolna gałąź (reguła `default_statement`) to para słów kluczowych DEFAULT VOLATILE bez żadnej wartości.

## Zapis w pliku RQL a identyfikatory w planie

W pliku `.rql` wszystkie dyrektywy zapisuje się **bez** wiodącego dwukropka: `STORAGE 'temp_folder'`, `SUBSTRAT 'memory'`, `ROTATION 'rotation_counter.txt'` oraz `DEFAULT VOLATILE`. Dwukropek na początku wiersza, np. `:STORAGE 'temp_folder'`, jest błędem składni parsera (`extraneous input ':' expecting {SELECT, DECLARE, STORAGE, ROTATION, SUBSTRAT, RULE, DEFAULT, LET, VAR}`; `xretractor -c` kończy się kodem `EPROTO`, czyli `71` na Linuksie).

Wiodący dwukropek nadaje dopiero parser (`RQLParser`) podczas budowy wewnętrznej reprezentacji planu `qTree`: zapisuje nazwę dyrektywy wielkimi literami jako identyfikator `:STORAGE`, `:SUBSTRAT`, `:ROTATION` lub `:DEFAULT` (z wartością `VOLATILE`), a ścieżce z `STORAGE` dopisuje końcowy ukośnik `/`, jeśli go brakuje. W wydruku skompilowanego planu `xretractor -c` (oraz w tabeli `-c --csv`) trzy powyższe dyrektywy i `DEFAULT VOLATILE` pojawiają się więc z dwukropkiem:

```rasm
:DEFAULT	VOLATILE
:STORAGE	temp_folder/
:SUBSTRAT	memory
:ROTATION	rotation_counter.txt
```

Graf zależności DOT (`xretractor -c -d`) pomija węzły dyrektyw.

Gramatyka (`RQL.g4`) dopuszcza `STORAGE`, `SUBSTRAT` i `ROTATION` w dowolnym miejscu pliku `.rql`, choć ze względu na czytelność umieszcza się je w nagłówku. `DEFAULT VOLATILE` podlega ostrzejszym warunkom: może wystąpić co najwyżej raz i musi poprzedzać wszystkie instrukcje `DECLARE`, `SELECT` oraz `RULE` (inne dyrektywy oraz deklaracje `LET` i `VAR` mogą stać przed nią lub po niej).

## Znaczenie poszczególnych dyrektyw

Dyrektywa `STORAGE` wskazuje katalog plików wynikowych. Bez niej `xretractor` podczas uruchamiania i wymiany planu używa `storage.dir` z konfiguracji TOML (w trybie `-c` klucz z TOML nie jest dopisywany do wydruku planu), a dopiero gdy ten klucz również nie jest ustawiony - bieżącego katalogu procesu. Jawna dyrektywa `STORAGE` w pliku RQL ma pierwszeństwo przed `storage.dir` z konfiguracji (patrz [plik konfiguracyjny](../zalaczniki/opcje-wywolania/xretractor.md#plik-konfiguracyjny-toml)), a w silniku osadzonym Pythona - przed argumentem `storage_dir` przekazanym do `Engine`. Jeśli jednak `storage.dir` jest ustawiony w pliku TOML, `xretractor` sprawdza istnienie i zapisywalność tego katalogu przy wczytywaniu konfiguracji, także w trybie `-c` i przy jawnej dyrektywie `STORAGE`.

Substraty to zapytania oraz ich efekty, które powstają w wyniku rozkładu poleceń systemu przez kompilator na podstawie wyrażeń algebry szeregów czasowych. Są to zapytania, które widać w planie realizacji zapytań ale nie są one specyfikowane bezpośrednio w pliku .rql. Wynikają one z implementacji procesu konstrukcji planu realizacji zapytań.

Bez `DEFAULT VOLATILE` lub jawnego `SUBSTRAT` takie zapytania materializują dane na dysku w magazynie `DEFAULT`. Bez retencji ich pliki rosną bez ograniczenia; klucz `storage.default_retention` w konfiguracji TOML może ograniczyć także historię substratów. Przechowywanie wyników pośrednich na dysku bywa przydatne przy rozwoju oprogramowania, a `SUBSTRAT 'memory'` pozwala zachować tylko historię potrzebną planowi w ograniczonym buforze RAM.

Możliwe opcje w dyrektywie `SUBSTRAT` to zapisywalne profile magazynu: `memory`, `default`, `direct`, `posix`, `posixshd`, `generic` (wielkość liter nie ma znaczenia). Inna wartość - w tym pusty napis `''` oraz nazwy rodzajów źródeł tylko do odczytu (`device`, `binfile`, `textfile` i dawne `textsource`) - jest odrzucana na etapie parsowania komunikatem `is not a storage profile` albo `requires a non-empty value`. Pełny opis każdego profilu - klasa C++, obsługa retencji i shadow - znajdziesz w rozdziale [Typy STORAGE](polecenie-select/typy-storage.md).

Ostatnia dyrektywa z parametrem - `ROTATION` - wskazuje na odmienny tryb kończenia pracy przez system. Domyślnie po kompilacji wszystkie pliki wytworzone przez system pozostają w stanie w jakim system zarejestrował dane. Po kolejnym wywołaniu polecenia systemowego – wszystkie pliki artefaktów i substratów są usuwane. Użycie dyrektywy `ROTATION` w pliku `.rql` z deklaracją zapytań sprawi że system utworzy plik wymieniony w parametrze dyrektywy i umieści tam licznik zwiększany z każdym uruchomieniem systemu. Plikom z artefaktami i substratami po każdym zakończeniu pracy systemu zostanie zmieniona nazwa – dostaną rozszerzenie `.old` oraz numer wynikający ze wzrastającego licznika. Ten proces nazywamy rotacją artefaktów (szczegóły: [Mechanizm rotacji](../architektura-systemu-przetwarzania-danych/format-zapisu-danych/rotacja.md)).

## DEFAULT VOLATILE

```rql
DEFAULT VOLATILE
```

Ta dyrektywa (reguła `default_statement`) ustawia domyślny magazyn pamięciowy zarówno dla nazwanych wyników `SELECT`, jak i substratów kompilatora. Umieszcza się ją raz w nagłówku, przed `DECLARE`, `SELECT` i `RULE`. Jawny `SUBSTRAT` ma pierwszeństwo dla substratów niezależnie od kolejności obu dyrektyw w nagłówku; `PERSISTENT` lub jawne `STORAGE` przy `SELECT` zastępuje ustawienie domyślne dla jego wyniku. Źródła `DECLARE` pozostają bez zmian. Przykład i pełne zasady: [VOLATILE i PERSISTENT](polecenie-select/klauzula-volatile.md).
