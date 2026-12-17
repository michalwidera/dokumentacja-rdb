# Załączniki

W obszarze załączników znalazły się dokumenty, które nie są związane bezpośrednio z konstrukcją systemu, ale stanowią opis motywacji decyzji projektowych, dokumentację narzędzi oraz materiał pomocniczy dla osób wdrażających lub rozwijających system.

<div class="timeline">

- **[Budowanie produkcyjne i warianty diagnostyczne](budowanie-produkcyjne-i-warianty-badawcze.md)**

  Opis kontraktu bezpieczeństwa produkcyjnego `release` oraz izolowanych trybów `release-ablation` i `probe`. Rozdział przedstawia kontrolę czystości źródeł, jawne wartości przełączników optymalizatora, rozdzielenie katalogów CMake i Conan, weryfikację konfiguracji gotowej binarki oraz niezmiennik zgodności wyniku między wariantami.

- **[API monitorowania strumieni](api-monitorowania-strumieni.md)**

  Wersjonowany kontrakt JSON Lines oraz opcjonalne biblioteki Python i C++ do obserwacji strumieni jawnie nazwanej instancji. Rozdział opisuje mapowanie typów, cykl życia subskrypcji, timeouty, ograniczone bufory, obsługę błędów oraz osobne cele budowania, instalowania i testowania API.

- **[Geneza systemu](geneza-systemu/)**

  Opis historycznych okoliczności, które doprowadziły do powstania RetractorDB. Punkt wyjścia stanowi doświadczenie autora przy budowie systemu nadzoru neonatologicznego na początku XXI wieku - zderzenie z ograniczeniami relacyjnych baz danych przy rejestracji sygnałów o wysokiej granulacji, próby oparte na ówczesnych systemach strumieniowych oraz ewolucja ku dedykowanemu silnikowi przetwarzania serii czasowych. Rozdział wyjaśnia również, skąd pochodzi nazwa „Retractor" - nawiązanie do grupy narzędzi chirurgicznych rozdzielających i łączących struktury tkankowe, traktowane tu jako analogia do operacji na strumieniach danych.

- **[Kolorowanie składni RQL](kolorowanie-skladni/)**

  Pliki zapytań RetractorDB (`.rql`) oraz deskryptory strumieni (`.desc`) mają definicje kolorowania składni dla trzech środowisk rozdzielonych na dwa repozytoria:

  - **Visual Studio Code** - oficjalne rozszerzenie [**RetractorDB RQL**](https://marketplace.visualstudio.com/items?itemName=MichalWidera.rql) (`MichalWidera.rql` w Visual Studio Marketplace, kod źródłowy w osobnym repozytorium [`rql-vscode`](https://github.com/michalwidera/rql-vscode)) dla plików `.rql` i `.desc`, z opcjonalnym podglądem planu zapytania opartym na `rql2svg` i `xretractor` (RetractorDB ≥ 0.1.15 w Linuksie, WSL2 lub kontenerze),
  - **Vim** - pliki `scripts/.vim/syntax/rql.vim` i `scripts/.vim/ftdetect/rql.vim` w repozytorium `retractordb` (dla `.rql`), instalowane przez `scripts/buildrdb.sh vimsyntax`, cel CMake `vimconf` lub ręcznie do `~/.vim/`,
  - **bat / batcat** - definicja `scripts/sublime/retractorql.sublime-syntax` w repozytorium `retractordb` (format Sublime Text 3 dla `.rql` i `.desc`), instalowana przez `scripts/buildrdb.sh batsyntax` lub ręcznie.

  Wszystkie trzy środowiska podświetlają polecenia RQL (`SELECT`, `DECLARE`, `RULE`, `LET`, `VAR`, `SET`, …), odwołania `?NAZWA`, dyrektywy (`STORAGE`, `SUBSTRAT`, `ROTATION`), typy danych (w tym `RATIONAL`), funkcje skalarne, agregatory, komentarze, literały łańcuchowe i wartości liczbowe; rozszerzenie VS Code obejmuje ponadto skróty i opcje wydania 0.1.15 (`LOOP`, `BFILE`, `TFILE`, `INT`), a definicje dla Vima i `bat` wymagają osobnej aktualizacji o te tokeny. Rozdział porównuje też definicje używane w tej książce (HTML i PDF).

- **[Opcje wywołania](opcje-wywolania/)**

  Opcje i przykłady wywołań programów `xretractor`, `xqry` i `xtrdb` oraz [`rql2svg`](opcje-wywolania/rql2svg.md) do rysowania planów zapytań.

- **[Testy integracyjne](testy-integracyjne.md)**

  Katalog wszystkich testów integracyjnych systemu z opisem weryfikowanej funkcjonalności. Testy integracyjne uruchamiają rzeczywiste binaria (`xretractor`, `xqry`, `xtrdb`, `rql2svg`) i porównują wyniki z wzorcami - w odróżnieniu od testów jednostkowych GTest, które testują izolowane klasy bibliotek.

  Scenariusze znajdują się we wspólnym drzewie **`test/IntegrationTest`**. Testy uruchamiające serwer otrzymują jedną z szesnastu przestrzeni `RDB_NAMESPACE` i blokadę zasobu CTest dla swojego katalogu, dzięki czemu większość z nich może działać równolegle bez kolizji nazw strumieni, IPC ani plików roboczych. Scenariusze badające globalną tożsamość, współpracę wielu serwerów i sprzątanie pozostałości mogą wymagać `RUN_SERIAL`.

  Uruchomienie: `ninja test` lub `ctest -R <nazwa> -V` w katalogu `build/Debug/`.

- **[API Python i Jupyter](python-jupyter-api.md)**

  Kontrakt silnika osadzonego, katalogu magazynu, błędów, kopii NumPy/DLPack i urządzeń.

- **[Historia integracji](embedded-integration-history.md)**

  Materiały C2/C3 i decyzje projektowe oddzielone od aktualnego API.

- **[Odbiór notebooków i Colab](notebook-acceptance.md)**

  Procedura smoke lokalnego modułu i wheel oraz osobnego odbioru w Colab CPU/GPU.

</div>
