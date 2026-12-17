# Kolorowanie składni RQL

Pliki zapytań RetractorDB mają rozszerzenie `.rql`, a pliki deskryptorów strumieni - rozszerzenie `.desc`. Gotowe definicje kolorowania składni dla trzech środowisk pochodzą z dwóch osobnych repozytoriów:

- **Visual Studio Code** - oficjalne rozszerzenie [**RetractorDB RQL**](https://marketplace.visualstudio.com/items?itemName=MichalWidera.rql) (`MichalWidera.rql` w Visual Studio Marketplace, kod źródłowy w osobnym repozytorium [`michalwidera/rql-vscode`](https://github.com/michalwidera/rql-vscode)), obsługujące pliki `.rql` i `.desc` oraz opcjonalny podgląd planu zapytania przez [`rql2svg`](../opcje-wywolania/rql2svg.md),
- **Vim** oraz **`bat` / `batcat`** - katalog `scripts/` głównego repozytorium `retractordb` (`scripts/.vim/` dla Vima i plików `.rql`, `scripts/sublime/retractorql.sublime-syntax` dla `bat`/`batcat` i plików `.rql` oraz `.desc`).

Dodatkowo sama dokumentacja korzysta z osobnych definicji podświetlania RQL dla wersji HTML i PDF w repozytorium książki; ich porównanie z narzędziami edytorskimi znajduje się na końcu rozdziału.

## Visual Studio Code

Oficjalne rozszerzenie [**RetractorDB RQL**](https://marketplace.visualstudio.com/items?itemName=MichalWidera.rql) (identyfikator `MichalWidera.rql` w Visual Studio Marketplace, licencja MIT, kod źródłowy w osobnym repozytorium [`michalwidera/rql-vscode`](https://github.com/michalwidera/rql-vscode)) zapewnia dwie niezależne funkcje: kolorowanie składni z konfiguracją języka (`language-configuration.json`) dla plików `.rql` i `.desc` (automatyczne domykanie nawiasów `()`, `[]`, `{}`, apostrofów i cudzysłowów) oraz opcjonalny podgląd planu zapytania jako SVG. Rozszerzenie ma ikonę katalogową w Marketplace (`images/icon.png`), lecz nie rejestruje osobnej ikony typu pliku w eksploratorze VS Code.

### Instalacja kolorowania składni

Samo kolorowanie składni wymaga wyłącznie **VS Code w wersji 1.81.0 lub nowszej**. Działa na Linuksie, macOS i Windows bez instalowania RetractorDB, `xretractor`, `rql2svg` ani Pythona.

**1. Z Visual Studio Marketplace (zalecana):**

Rozszerzenie jest opublikowane w oficjalnym katalogu pod adresem [https://marketplace.visualstudio.com/items?itemName=MichalWidera.rql](https://marketplace.visualstudio.com/items?itemName=MichalWidera.rql). W panelu rozszerzeń (`Ctrl+Shift+X`, w macOS `Cmd+Shift+X`) wyszukaj **RetractorDB RQL** i wybierz **Install**, albo zainstaluj z linii poleceń:

```bash
code --install-extension MichalWidera.rql
```

W oknie VS Code połączonym z WSL, kontenerem lub przez SSH instalacja z poziomu tego okna umieszcza rozszerzenie po stronie zdalnej.

**2. Budowanie paczki `.vsix` ze źródeł (repozytorium `rql-vscode`):**

Repozytorium `rql-vscode` nie zawiera śledzonych plików `.vsix` (`*.vsix` jest w `.gitignore`), a w `package.json` (rewizja `1a66e25`) nie ma skryptu `compile` ani zależności npm - jedynym skryptem jest `test` (`node --test test/*.test.js`). Gotową paczkę `rql-<wersja>.vsix` (dla rewizji `1a66e25` jest to `rql-0.1.0.vsix`) tworzy dołączony skrypt `build.py` bez dodatkowych narzędzi:

```bash
git clone https://github.com/michalwidera/rql-vscode.git
cd rql-vscode
python3 build.py
code --install-extension rql-*.vsix
```

Alternatywnie, przy zainstalowanym Node.js 22+ i npm (w WSL - z Linuksa, nie z Windows), paczkę o tej samej nazwie `rql-<wersja>.vsix` buduje `vsce`:

```bash
npx @vscode/vsce package
code --install-extension rql-*.vsix
```

**3. Z gotowego pliku `.vsix` lub w trybie deweloperskim:**

Zbudowany wcześniej lub pobrany plik instaluje się poleceniem `code --install-extension rql-<wersja>.vsix` albo w panelu rozszerzeń przez menu `...` → **Install from VSIX...**, po czym należy przeładować okno (`Developer: Reload Window`). Do pracy nad samym rozszerzeniem wystarczy sklonować repozytorium bezpośrednio do `~/.vscode/extensions/rql-vscode` (lub uruchomić je klawiszem `F5`); testy jednostkowe logiki podglądu uruchamia `npm test` (wymaga tylko Node.js).

Po instalacji VS Code automatycznie rozpoznaje pliki `.rql` i `.desc` (na pasku stanu pojawia się `RQL`) i stosuje gramatykę TextMate z `syntaxes/rql.tmLanaguage` (generowaną z `syntaxes/rql.iro`). Kolory wynikają z aktywnego motywu VS Code; w `README.pl.md` repozytorium `rql-vscode` zamieszczono opcjonalną paletę `editor.tokenColorCustomizations` dla jasnych i ciemnych motywów.

### Wymagania opcjonalnego podglądu planu

Polecenie **„RQL: Pokaż plan zapytania”** (`rql.showPlan`) rysuje zapisany na dysku plik `.rql` jako SVG w karcie obok edytora albo w widoku **Plan** panelu dolnego (`rql.preview.location`: `editor` lub `panel`), z przełącznikami motywu (`auto`/`light`/`dark`), trybu `--mono`, widoku (`plan`/`cards`/`alphabet`) oraz języka komunikatów (`rql.language`: `auto`/`pl`/`en`). Wymagania tej funkcji są odrębne od wymagań samego kolorowania:

- **RetractorDB 0.1.15 lub nowszy** z programami `xretractor` i `rql2svg` (wersja `rql2svg --version` co najmniej `0.1.15`; `rql2svg` jest samodzielnym programem i nie wymaga Pythona),
- **środowisko Linux, WSL2 lub kontener** - rozszerzenie ma `extensionKind: ["workspace"]`, więc w oknie zdalnym (WSL, Dev Containers, SSH) powinno być zainstalowane po stronie zdalnej. Starszą lokalną kopię `0.0.x` w Windows trzeba odinstalować, ponieważ zasłania wersję zdalną i wyłącza podgląd. W lokalnym oknie Windows podgląd jest wyłączony automatycznie, podczas gdy kolorowanie nadal działa,
- **ścieżki programów poza `PATH`** - gdy VS Code uruchomiony z pulpitu nie ma `~/.local/bin` w `PATH`, wystarczy ustawić `rql.preview.xretractorPath` (zakres `machine`, tylko w ustawieniach użytkownika lub zdalnej maszyny); `rql2svg` jest wtedy wyszukiwane w tym samym katalogu, a w razie potrzeby można wskazać je osobno przez `rql.preview.rql2svgPath`.

Przy aktywacji rozszerzenie sprawdza `xretractor -h` i `rql2svg --version`. Jeśli narzędzi brakuje lub są za stare, kolorowanie składni działa bez zmian, pozycje menu podglądu pozostają ukryte, a przyczyna trafia jednym wierszem do kanału wyjścia **RQL** (`View` → `Output` → `RQL`) bez okien błędów.

### Zakres podświetlania w VS Code

Gramatyka `syntaxes/rql.iro` / `syntaxes/rql.tmLanaguage` w `rql-vscode` (`1a66e25`) pokrywa bieżący zestaw `RQL.g4` i `DESC.g4`:

- słowa kluczowe zapytań i dyrektyw (`SELECT`, `DECLARE`, `STREAM`, `FROM`, `RULE`, `ON`, `WHEN`, `DO`, `DUMP`, `TO`, `SYSTEM`, `RETENTION`, `VOLATILE`, `PERSISTENT`, `DEFAULT`, `DISPOSABLE`, `ONESHOT`, `LOOP`, `HOLD`, `TIMEOUT`, `BINFILE`/`BFILE`, `TEXTFILE`/`TFILE`, `DEVICE`, `STORAGE`, `ROTATION`, `SUBSTRAT`, `LET`, `VAR`, `SET`),
- stałe nazwane `LET` (`variable.other.constant.rql` dla nazwy po `LET` i wspólnych odwołań `?NAZWA`, także po `DO SET`), zmienne `VAR` (`variable.other.readwrite.rql` dla nazwy po `VAR`) oraz błędne odwołania `?` (`?`, `?A$B`, `?1`) i niedozwolony typ po dwukropku w `LET`/`VAR` jako `invalid.illegal.rql`,
- formy przestarzałe (`invalid.deprecated.rql`): `FILE` w `DECLARE` po interwale (w tym samym fizycznym wierszu) oraz przyrostkowe agregatory `.min`, `.max`, `.avg`, `.sumc`,
- typy danych (`INTEGER`, skrót `INT` wyłącznie wielkimi literami, `UINT`, `BYTE`, `CHAR`, `FLOAT`, `DOUBLE`, `STRING`, `RATIONAL` dla adnotacji `LET`/`VAR` oraz pól `.desc`) i profile pamięci (`MEMORY`, `DIRECT`, `POSIX`, `POSIXSHD`, `GENERIC`, w deskryptorach `{ ... }` także `TYPE`, `REF`, `RETENTION`, `RETMEMORY`, `TEXTSOURCE`),
- operatory logiczne `AND`, `OR`, `NOT` (osobny zakres `keyword.operator.logical.rql`), pozostałe operatory (`#`, `&`, `%`, `@`, `$`, `^`, …), agregatory (`MIN`, `MAX`, `AVG`, `SUMC`) i wszystkie 21 funkcji skalarnych z `src/include/rqlFunctions.hpp` z aliasami `int`, `float`, `real`, `str` (bez tokenów typu `INT`, `FLOAT`, `Float`),
- komentarze (`#` tylko od pierwszego niebiałego znaku wiersza w RQL, a `# ` również po poleceniu wewnątrz `{ ... }` w `.desc`; `//`; zagnieżdżone `/* ... */`), napisy `'...'` z ucieczką `''` (w `.desc` też `"..."`), liczby całkowite i zmiennoprzecinkowe (`.5`, `5.`) oraz tokeny wykładnicze z wielkim `E` (np. `1E5`). W VS Code ułamki `1/2` kolorowane są jako dwie liczby rozdzielone operatorem `/`, a podświetlenie tokenu wykładniczego z wielkim `E` odzwierciedla token leksera `REAL` w `RQL.g4` i nie oznacza, że parser dopuszcza taki literał w wyrażeniach (patrz uwaga przy tabeli Vima).

**Przykład podświetlonego zapytania w VS Code:**

```rql
STORAGE 'temp'

DECLARE a INTEGER STREAM core0, 0.1 DEVICE '/dev/urandom'

# Wybierz kolumnę i jej połowę
SELECT core0[0], core0[0] / 2 STREAM str1 FROM core0
```

![Podświetlenie składni RQL w edytorze Visual Studio Code - zrzut poglądowy](../../assets/vscode-podswietlenie-rql.png)

_Rys. 64. Poglądowy zrzut podświetlenia składni RQL w edytorze Visual Studio Code (zrzut historyczny z wcześniejszą formą `FILE` oraz odwołaniem `str[0]`; bieżący kompilowalny zapis podano powyżej)_

Jak widać na Rys. 64, słowa kluczowe (`STORAGE`, `DECLARE`, `SELECT`, `FROM`) są podświetlane jako komendy, a typy danych (`INTEGER`) jako typy. W aktualnym RQL `#` rozpoczyna komentarz tylko jako pierwszy niebiały znak całego wiersza; wewnątrz klauzuli `FROM` zawsze jest operatorem przeplotu. Komentarz kończący wiersz zaczyna się od `//`, a komentarz blokowy ma postać `/* ... */`.

***

## Vim

Repozytorium `retractordb` zawiera dwa pliki Vima w katalogu `scripts/.vim/`:

| Plik | Opis |
| --- | --- |
| `scripts/.vim/syntax/rql.vim` | Definicja grup składniowych i ich przypisań kolorystycznych |
| `scripts/.vim/ftdetect/rql.vim` | Automatyczne wykrywanie typu pliku po rozszerzeniu `.rql` |

### Instalacja przez buildrdb.sh

Najwygodniejsza metoda - skrypt kopiuje oba pliki do odpowiednich podkatalogów `~/.vim/`:

```bash
scripts/buildrdb.sh vimsyntax
```

Skrypt tworzy brakujące katalogi i informuje o lokalizacji docelowej:

```text
-- RetractorQL vim syntax installed to /home/user/.vim
```

### Instalacja przez CMake

Cel `vimconf` z `scripts/CMakeLists.txt` kopiuje cały katalog `scripts/.vim` do katalogu domowego (`cp -r .vim ~`). Po skonfigurowaniu drzewa budowy (np. `build/Debug` lub `build/Release`):

```bash
cmake --build build/Debug --target vimconf
```

### Instalacja ręczna

```bash
mkdir -p ~/.vim/syntax ~/.vim/ftdetect
cp scripts/.vim/syntax/rql.vim   ~/.vim/syntax/
cp scripts/.vim/ftdetect/rql.vim ~/.vim/ftdetect/
```

Po instalacji Vim automatycznie aktywuje kolorowanie dla każdego pliku z rozszerzeniem `.rql`. Plik `ftdetect/rql.vim` zawiera jedną linię i nie rejestruje rozszerzenia `.desc`:

```vim
au BufRead,BufNewFile *.rql set filetype=rql
```

### Podświetlane elementy

Poniższa tabela odpowiada bieżącej definicji `scripts/.vim/syntax/rql.vim` (rewizja `3802afbb`, z `syn case match`):

| Grupa Vima | Przykłady |
| --- | --- |
| `Keyword` (`rqlKey`) | `SELECT`, `DECLARE`, `STREAM`, `FROM`, `BINFILE`, `TEXTFILE`, `DEVICE`, `FILE`, `RULE`, `ON`, `WHEN`, `DO`, `DUMP`, `TO`, `SYSTEM`, `DISPOSABLE`, `ONESHOT`, `HOLD`, `TIMEOUT`, `RETENTION`, `VOLATILE`, `PERSISTENT`, `LET`, `VAR`, `SET` |
| `PreProc` (`rqlDirective`) | `STORAGE`, `ROTATION`, `SUBSTRAT` |
| `Identifier` (`rqlNamedValue`) | nazwa po `LET` i `VAR` (np. `LIM`, `THR`) oraz odwołania `?NAZWA` (np. `?LIM`, `?THR`) |
| `Operator` (`rqlLogic`, `rqlOperator`) | `AND`, `OR`, `NOT` oraz operatory znakowe (`:`, `=`, `<`, `>`, `!`, `#`, `&`, `%`, `@`, `+`, `$`, `*`, `/`, `~`, `^`, `|`, `-`) |
| `Constant` (`rqlProfile`) | `MEMORY`, `DEFAULT`, `DIRECT`, `POSIX`, `POSIXSHD`, `GENERIC` |
| `Type` (`rqlType`) | `INTEGER`, `FLOAT`, `BYTE`, `CHAR`, `UINT`, `STRING`, `DOUBLE`, `RATIONAL` (wielkimi literami lub z wielką pierwszą literą, np. `Integer`, `Rational`) |
| `Function` (`rqlAggregate`, `rqlFunction`) | agregatory `MIN`, `MAX`, `AVG`, `SUMC` oraz 21 funkcji skalarnych z `src/include/rqlFunctions.hpp` z aliasami `int`, `float`, `real`, `str` przed `(` (np. `Sqrt(...)`, `Abs(...)`, `Length(...)`, `null2zero(...)`; `Float(...)` i `FLOAT(...)` pozostają w grupie `Type`) |
| `Comment` (`rqlComment`, `rqlBlockComment`) | `# komentarz` (od pierwszego niebiałego znaku wiersza), `// komentarz`, zagnieżdżone `/* blok */` |
| `String` / `SpecialChar` (`rqlString`, `rqlStringEscape`) | `'ścieżka/do/pliku.dat'`, podwojony apostrof `''` wewnątrz napisu |
| `Number` (`rqlNumber`) | `42`, `3.14`, `.5`, `5.`, `1/2`, `1E5` |

Uwagi wynikające z porównania z gramatyką `src/retractor/lib/RQL.g4`:

- **Zapis wykładniczy (`1E5` vs `1e5`):** przy `syn case match` wzorzec `rqlNumber` wymaga wielkiej litery `E` (`1E5`, `1.5E-2`), zgodnie z definicją tokenu leksera `REAL` w `RQL.g4`; zapis `1e5` z małą literą `e` nie jest podświetlany jako liczba. Token `REAL` nie występuje jednak w żadnej regule parsera `RQL.g4`, więc `xretractor -c` odrzuca w wyrażeniach zarówno `1E5`, jak i `1e5` (kod `71`).
- **Typ `RATIONAL`:** w `RQL.g4` występuje wyłącznie w adnotacjach `LET`/`VAR NAZWA : RATIONAL = ...` (nie jako typ pola w `DECLARE`), a `rql.vim` podświetla go jako `Type` (`RATIONAL`, `Rational`).
- **Braki względem 0.1.15 w bieżącym `scripts/.vim/syntax/rql.vim`:** plik w repozytorium `retractordb` (`3802afbb`) nie zawiera jeszcze opcji `LOOP`/`loop`, skrótów `BFILE`/`bfile` i `TFILE`/`tfile` ani typu `INT` (przez co `INT(...)` dopasowuje się do `rqlFunction`, choć w gramatyce `INT` jest tokenem typu `INTEGER_T`). Uzupełnienie tych tokenów w `retractordb/scripts/` stanowi osobną zmianę narzędziową.

**Przykład pliku zapytania z zaznaczonymi fragmentami:**

```rql
DECLARE a UINT STREAM core0, 1 TEXTFILE 'datafile1.txt'
DECLARE a UINT STREAM core1, 2 TEXTFILE 'datafile2.txt' ONESHOT

SELECT str4[0] STREAM str4 FROM core0#core1

RULE regulation1 \
ON str4 \
WHEN str4[0] = 20 OR str4[0] = 23 \
DO SYSTEM 'echo "test"'
```

Widok tekstu w edytorze Vim przedstawia Rys. 65.

![Podświetlenie składni RQL w edytorze Vim - zrzut poglądowy](../../assets/vim-podswietlenie-rql.png)

_Rys. 65. Poglądowy zrzut podświetlenia składni RQL w edytorze Vim (zrzut historyczny z `FILE` zamiast `TEXTFILE` i jednowierszową regułą z małymi `when`/`or`)_

***

## bat / batcat

Narzędzie `bat` (na Debianie i Ubuntu dostępne jako `batcat`) to zamiennik `cat` z wbudowaną obsługą podświetlania składni. Obsługuje definicje w formacie Sublime Text 3, które repozytorium `retractordb` dostarcza pod ścieżką `scripts/sublime/retractorql.sublime-syntax`.

### Wymaganie wstępne

Upewnij się, że `bat` jest zainstalowany:

```bash
# Debian/Ubuntu
sudo apt-get install bat

# Sprawdzenie polecenia (może być bat lub batcat zależnie od dystrybucji)
command -v batcat || command -v bat
```

### Instalacja przez buildrdb.sh

```bash
scripts/buildrdb.sh batsyntax
```

Skrypt samodzielnie wykrywa polecenie (`batcat` lub `bat`), kopiuje plik składni do właściwego katalogu konfiguracyjnego i przebudowuje pamięć podręczną syntaktyk:

```text
-- RetractorQL syntax installed to /home/user/.config/bat/syntaxes
```

### Instalacja ręczna

```bash
# Wykryj nazwę polecenia
BAT=$(command -v batcat || command -v bat)

# Utwórz katalog na definicje syntaktyk
mkdir -p "$($BAT --config-dir)/syntaxes"

# Skopiuj definicję
cp scripts/sublime/retractorql.sublime-syntax "$($BAT --config-dir)/syntaxes/"

# Przebuduj pamięć podręczną
$BAT cache --build
```

### Użycie i zakres podświetlania

Po instalacji `bat` automatycznie koloruje pliki `.rql` oraz `.desc`:

```bash
bat query.rql
```

Można też wymusić podświetlanie ręcznie dla pliku o innym rozszerzeniu:

```bash
bat --language rql dowolny-plik.txt
```

**Weryfikacja instalacji - dostępne języki:**

```bash
bat --list-languages | grep -i rql
# RetractorQL:rql,desc
```

Definicja `scripts/sublime/retractorql.sublime-syntax` (rewizja `3802afbb`) pokrywa ten sam zakres konstrukcji RQL co plik dla Vima: słowa kluczowe łącznie z `LET`, `VAR` i `SET`, nazwy po `LET`/`VAR` i odwołania `?NAZWA` (`variable.other.rql`), dyrektywy `STORAGE`, `ROTATION`, `SUBSTRAT`, operatory logiczne `AND`, `OR`, `NOT`, profile z `DEFAULT` i `POSIXSHD`, typy z `RATIONAL`, agregatory i 21 funkcji skalarnych z aliasami, komentarze (`#` tylko od początku wiersza, `//`, zagnieżdżone `/* ... */`), napisy `'...'` z `''` oraz liczby `42`, `3.14`, `1/2` i `1E5` (wielkie `E`, nie `1e5`). Dla plików `.desc` wyróżnia polecenia `REF`, `TYPE`, `RETENTION`, `RETMEMORY` (a także historyczne `INTPAIR`, `IDXPAIR`), przy czym ścieżki w cudzysłowach `"..."` nie mają osobnego zakresu napisu. Tak jak w definicji Vima, brakuje jeszcze `LOOP`/`loop`, `BFILE`/`bfile`, `TFILE`/`tfile` i typu `INT` (`INT(...)` trafia do `support.function.rql`), co wymaga osobnej aktualizacji w `retractordb/scripts/`.

### Przykład wywołania

Dla pliku `query.rql` zawierającego:

```rql
STORAGE 'temp'

DECLARE a INTEGER STREAM core0, 0.1 BINFILE 'datafile2.dat'

SELECT str1[0] STREAM str1 FROM core0

RULE testrule1 ON str1 WHEN str1[0] < 15 DO DUMP -5 TO 5
RULE testrule2 ON str1 WHEN str1[0] > 11 DO DUMP -5 TO 5 RETENTION 100

RULE testrule3 \
ON str1 \
WHEN str1[0] = 13 OR str1[0] = 11 \
DO SYSTEM 'echo "systemcall"'
```

Wywołanie `bat query.rql` (lub `batcat query.rql`) wyświetla plik z numeracją wierszy i podświetleniem składni zgodnym z aktywnym motywem `bat` (Rys. 66).

<figure><img src="../../assets/batcat-polecenie-rql.png" alt="Widok polecenia batcat test.rql"><figcaption><p>Rys. 66. Poglądowy zrzut podświetlenia składni RQL w terminalu - polecenie batcat (zrzut historyczny z FILE zamiast BINFILE i jednowierszową regułą testrule3)</p></figcaption></figure>

***

## Porównanie definicji (edytory, HTML i PDF)

Sama dokumentacja podświetla bloki `rql` dwiema własnymi definicjami z repozytorium `dokumentacja-rdb`: skryptem `rql-highlight.js` dla `highlight.js` w mdBook (HTML) oraz definicją KDE Skylighting `syntaxes/rql.xml` przekazywaną do Pandoca w eksporcie PDF (`.github/workflows/deploy.yml`). Obie definicje książkowe są utrzymywane w pełnej zgodności tokenowej z bieżącą gramatyką `RQL.g4` i listą funkcji `rqlFunctions.hpp`. W osobnym eksporcie EPUB skrypt publikacji nie przekazuje jeszcze flag `--syntax-definition`, więc bloki RQL pozostają tam bez kolorowania (osobne zadanie eksportu).

| Środowisko i źródło | Rozszerzenia | `LET`/`VAR`/`SET`, `?NAZWA`, `RATIONAL` | `LOOP`, `BFILE`, `TFILE`, `INT` | Liczby `1/2` i `1E5` | Cechy szczególne |
| --- | --- | --- | --- | --- | --- |
| VS Code (`rql-vscode`, `1a66e25`) | `.rql`, `.desc` | Tak (osobne zakresy dla nazw `LET` i `VAR`, błędne `?` i typy jako `invalid.illegal`) | Tak (`INT` jako typ, `int`/`Int` jako funkcja) | `1E5` jako liczba; `1/2` jako `1`, `/`, `2` | Oznacza przestarzałe `FILE` i `.agg`, osobny kontekst `.desc` z `"..."`, opcjonalny podgląd planu (`rql2svg`) |
| Vim (`retractordb/scripts/.vim/`, `3802afbb`) | `.rql` | Tak (`rqlNamedValue` → `Identifier`, `RATIONAL` → `Type`) | Brak (do osobnej aktualizacji w `retractordb`) | `1/2` i `1E5` jako `Number` (`1e5` bez podświetlenia) | `syn case match`; `Float(`/`FLOAT(` w `Type`, `INT(` trafia tymczasowo do `Function` |
| `bat`/`batcat` (`retractordb/scripts/sublime/`, `3802afbb`) | `.rql`, `.desc` | Tak (`variable.other.rql`, `storage.type.rql`) | Brak (do osobnej aktualizacji w `retractordb`) | `1/2` (`rational`) i `1E5` (`float`); `1e5` bez podświetlenia | Słowa kluczowe `.desc` bez cudzysłowów `"..."`; `INT(` trafia tymczasowo do `support.function` |
| Książka HTML (`rql-highlight.js`) | bloki `rql` | Tak (`hljs-variable`, `hljs-type`) | Tak (`INT` jako `hljs-type`) | `1/2` i `1E5` jako `hljs-number`; `1e5` bez podświetlenia | Bezwielkościowe 21 funkcji z wyłączeniem tokenów `INT`, `FLOAT`, `Float`; identyfikatory z `$` nie rozbijają słów kluczowych |
| Książka PDF (`syntaxes/rql.xml`) | bloki `rql` | Tak (`dsVariable`, `dsDataType`) | Tak (`INT` jako `dsDataType`, bez niepoprawnych typów małymi literami) | `1/2` i `1E5` jako `dsDecVal`; `1e5` bez podświetlenia | Zgodność tokenowa 1:1 z `rql-highlight.js`; używane w eksporcie PDF (Pandoc) |
