# Wiele instancji i magistrala

Na jednym hoście może działać równocześnie wiele procesów `xretractor`. Każda instancja ma własną nazwę, blokadę, obszar IPC, plan i klientów. Wspólna magistrala `xrdbbus` rejestruje żywe instancje, umożliwia ich wyszukiwanie przez `xqry` i pilnuje, aby dwa plany nie przejęły zasobów, których nie mogą bezpiecznie współdzielić.

<figure><img src="../assets/wiele-instancji-magistrala.svg" width="100%" alt="Schemat wielu instancji xretractor (alfa, beta, gamma) korzystających ze wspólnego rejestru magistrali w /dev/shm, odrębnych obiektów IPC z sufiksem nazwy instancji, wspólnego katalogu magazynu z rozłącznymi plikami oraz routingu klienta xqry"><figcaption><p>Rys. 13. Równolegle działające instancje i wspólna magistrala xrdbbus</p></figcaption></figure>

Na Rys. 13 każda instancja kompiluje własny plan i zgłasza własny zestaw nazw strumieni w slocie magistrali; ponumerowane węzły zastępują tam nazwy, bo istotne jest tylko to, że nie powtarzają się one między instancjami. Rozłączne są nazwy obiektów, nie obszar pamięci: na Linuksie segment magistrali i obiekty IPC wszystkich instancji leżą w tym samym `/dev/shm`, a odróżnia je sufiks nazwy instancji - dla instancji `alfa` są to kolejka poleceń `RetractorQueryQueue.alfa`, segment odpowiedzi `RetractorReply_v1.alfa` i kolejka subskrypcji klienta `brcdbr.alfa.<pid>`. Segment odpowiedzi ma stałe sloty i atomowe stany; nie używa osobnego nazwanego muteksu mapy. Wspólny jest również katalog magazynu, w którym pliki poszczególnych instancji pozostają rozłączne.

Wyjątkiem jest tryb usługowy: w domyślnej przestrzeni hosta może działać dokładnie jedna instancja oznaczona jako usługa. Domyślnie otrzymuje ona stałą nazwę `service`, dzięki czemu skrypty mogą kierować polecenia do `--server service` bez wcześniejszego przeglądania magistrali.

## Tożsamość instancji

Instancję można wskazać na trzy sposoby:

| Mechanizm | Znaczenie |
| --- | --- |
| `xretractor --name pomiary plan.rql` | Stała nazwa podana przez operatora. |
| `xretractor --autoname plan.rql` | Losowa nazwa w stylu nazw kontenerów; jest wypisywana przy starcie. |
| `server.autoname = true` | Automatyczna nazwa ustawiona w pliku TOML, o ile nie podano `--name`. |

Jawne `--name` ma pierwszeństwo przed konfiguracją. Nazwa musi pasować do `[a-z][a-z0-9_-]*` i może mieć najwyżej 32 znaki. `--name` i `--autoname` wzajemnie się wykluczają.

Brak nazwy zachowuje historyczną tożsamość: nazwy obiektów IPC i pliku blokady nie mają sufiksu. Taka instancja również pojawia się w magistrali, jako `(unnamed)`, i uczestniczy w kontroli kolizji.

Zmienna `RDB_NAMESPACE` wybiera osobny segment magistrali oraz, jeżeli nie podano `--name` ani `--autoname`, staje się domyślną nazwą serwera i celem `xqry`. Jest używana przede wszystkim przez równoległe testy integracyjne. Jawne opcje `--name`, `--autoname` i `--server` pozostają nadrzędne. Limit jednej usługi jest egzekwowany osobno w każdej przestrzeni magistrali. Różne wartości `RDB_NAMESPACE` przy tej samej jawnej nazwie serwera nie rozdzielają jednak obiektów IPC: o ich nazwach decyduje wybrana tożsamość instancji.

Przed uruchomieniem instancja zajmuje blokadę swojego pliku w katalogu `paths.lock_dir` (domyślnie katalogu tymczasowym) oraz dodatkową blokadę tożsamości IPC pod `/tmp/xretractor_ipc.<nazwa-kolejki-poleceń>.lock`. Druga lokalizacja jest stała i niezależna od `TMPDIR` oraz `paths.lock_dir`. Zajęta tożsamość IPC blokuje start przed usuwaniem artefaktów i tworzeniem IPC, również gdy magistrala jest niedostępna. Zmiana katalogu blokad lub przestrzeni magistrali nie pozwala przejąć obiektów żywego serwera.

Blokada tożsamości IPC jest plikiem w `/tmp`. Czyszczenie katalogu tymczasowego według wieku (`systemd-tmpfiles`, na macOS `periodic daily`) może go usunąć spod działającego serwera, a `PrivateTmp=yes` w jednostce daje procesom różne pliki przy wspólnym `/dev/shm`. Dlatego po sprawdzeniu wyłączności trybu usługowego magistrala sprawdza także tożsamość: instancja o tej samej nazwie co żywy wpis magistrali, w tym druga instancja bezimienna, dostaje odmowę `is already running` z kodem `ENOLCK` (`37` na Linuksie), zanim usunie artefakty lub utworzy IPC ([#565](https://github.com/michalwidera/retractordb/issues/565)). Przy niedostępnej magistrali tożsamość chroni wyłącznie plik blokady.

## Zasoby prywatne i wspólne

Nazwane instancje mają rozłączne obiekty Boost.Interprocess. Nazwy bazowe kolejki poleceń i segmentu odpowiedzi otrzymują sufiks instancji, a kolejka subskrybenta zawiera również PID klienta. Zatrzymanie jednej instancji kończy tylko jej subskrypcje i usuwa jej IPC; może również posprzątać porzucone zasoby po martwych procesach. Zasoby żywych instancji pozostają chronione.

Instancja może zachować najwyżej dwie kolejki porzucone przez potwierdzone nieistniejące procesy klientów, aby użyć ich ponownie po opróżnieniu. Dla `alfa` nazwy puli to `brcdbr.alfa.p0` i `brcdbr.alfa.p1`; kolejki nadal zajmują pamięć dzieloną. Warunki ponownego użycia, opróżnianie porcjami i diagnostykę opisują [Błędy wykonania](../realizacja-zapytan/bledy-wykonania.md#pełne-porzucone-i-ponownie-używane-kolejki-klientów).

Nowe obiekty IPC tworzone przez serwer otrzymują jawny tryb `0600`, który ogranicza dostęp do konta serwera bez polegania na umask procesu. Dotyczy to kolejki poleceń, kolejek subskrypcji, segmentu odpowiedzi i segmentu magistrali. Rozłączne nazwy oddzielają zasoby współpracujących instancji, a blokady koordynują ich tworzenie i sprzątanie.

Naprawa [#465](https://github.com/michalwidera/retractordb/issues/465) wprowadza tworzenie kolejki poleceń, kolejek subskrypcji i segmentu odpowiedzi przez `create_only`. Kolizja nazwy nie prowadzi do przejęcia istniejącego obiektu. Przy otwieraniu kolejki lub segmentu serwer i klient wymagają właściciela zgodnego ze swoim efektywnym UID (`geteuid()`) oraz dokładnego trybu `0600`. Oczekiwany UID pochodzi z uprawnień procesu, nie z metadanych otwieranego obiektu. Przed mapowaniem sprawdzane są również typ obiektu, pojedyncze dowiązanie, zgodność nazwy z otwartym obiektem i ochrona katalogów przed podmianą wpisów przez inne konto.

Przy starcie lub restarcie serwer może usunąć pozostałości własnego konta po zajęciu blokady tożsamości IPC; stare szersze uprawnienia takiego obiektu nie wykluczają jego sprzątnięcia. Ponowna subskrypcja usuwa własną poprzednią kolejkę i otrzymuje nową albo gotową, opróżnioną kolejkę z puli o dokładnie żądanej pojemności. Sprzątanie odmawia usunięcia obiektu innego UID, także gdy wykonuje je root. Porzucone blokady innych kont są pomijane, a blokady tożsamości i obecności nadal chronią zasoby żywych instancji. Sprzątacz nie usuwa też obiektów IPC instancji, która ma żywy slot w magistrali bieżącej przestrzeni `RDB_NAMESPACE`, nawet gdy jej plik blokady tożsamości zniknął. Sprzątacz pozostałości nie wyszukuje wszystkich kolejek subskrypcji po SIGKILL.

Odmowa jest logowana na poziomie ERROR, także w Release, z nazwą obiektu, powodem oraz UID właściciela, jeżeli można go ustalić. Obca kolejka poleceń lub obcy segment odpowiedzi powoduje odmowę startu; obca kolejka subskrypcji powoduje odmowę tej subskrypcji. Magistrala może otworzyć istniejący segment dopiero po tej samej weryfikacji, a odrzucony segment pozostaje nietknięty. Jej niedostępność zachowuje opisany poniżej tryb awaryjny pojedynczego serwera.

> **⚠️ Ostrzeżenie**
>
> `xqry` musi działać z tym samym efektywnym UID co serwer. Dotyczy to również administratora: samo uruchomienie klienta jako root nie uprawnia go do otwarcia IPC usługi należącej do innego konta. Dla usługi działającej jako `retractor` użyj na przykład `sudo -u retractor xqry --server service --dir`. Współdzielenie magistrali wymaga tego samego UID; nazwa instancji ani `RDB_NAMESPACE` nie zastępują kontroli właściciela. Dopuszczenie reguł `SYSTEM` w wymienianym planie nadal zależy od `service.unrestricted` (zobacz [xqry](../zalaczniki/opcje-wywolania/xqry.md#reguła-do-system-nie-przechodzi-tym-kanałem)).

Magistrala jest wspólna dla hosta lub przestrzeni `RDB_NAMESPACE`. Każdy żywy serwer publikuje w niej nazwę, PID, tryby pracy, plik planu i nazwy strumieni. Gdy wpis procesu jest czytelny, slot pozostaje żywy przy zgodnym PID i niezerowym czasie startu; proces zombie nie blokuje zasobów. Na Linuksie silnik czyta `/proc/<pid>/task/<pid>/stat`, a na macOS korzysta z adaptera systemowego.

Nieczytelny wpis procesu oznacza brak możliwości rozstrzygnięcia, a nie potwierdzenie śmierci właściciela. Na Linuksie nieudany odczyt potwierdza brak procesu dopiero wtedy, gdy `kill(pid, 0)` zwraca `ESRCH`; sukces lub `EPERM` pozostawia wynik niepewny. `bus::isProcessAlive()` zachowuje wtedy slot i jego roszczenia, również gdy nie może porównać czasu startu. Chroni to właściciela ukrytego przez `hidepid` lub `ProtectProc`, lecz może utrzymywać stare roszczenia po ponownym użyciu PID. Sam brak dostępu do wpisu nie uprawnia więc do zwolnienia zasobów. Regułę sprawdza `ut_bus::BusFixture.UnreadableOwnerKeepsSlot`.

Na Rys. 13 widnieje wcześniejsza nazwa `xrdbbus_v5`. Bieżąca wersja układu używa segmentu `xrdbbus_v7`, a przy ustawionym `RDB_NAMESPACE` segmentu `xrdbbus_v7_<RDB_NAMESPACE>`. Każda przestrzeń ma osobny rejestr i osobną kontrolę kolizji. Użytkownicy segmentu utrzymują blokadę obecności `flock` na pliku `/tmp/<segment>.lock`. Ostatni wychodzący, a po awarii sprzątacz, usuwa segment tylko wtedy, gdy zajmie wyłączną blokadę obecności i żaden slot nie należy do żywej instancji. Drugi warunek chroni serwer, którego plik obecności usunęło czyszczenie katalogu tymczasowego albo który pracuje w innym `PrivateTmp`: krótkotrwały `xqry --bus` nie usuwa wtedy jego segmentu, a kolejna instancja widzi jego roszczenia zamiast zakładać drugi segment. Tej ochrony nie mają procesy mapujące segment bez slotu (klienci) ani serwer w krótkim oknie przed zajęciem slotu. `xqry --bus` nie pokazuje przestrzeni, której plik obecności zniknął, do następnego podłączenia uczestnika. Wersje układu mają osobne rejestry: równoczesne uruchomienie binariów v6 i v7 nie zapewnia między nimi kontroli kolizji strumieni i magazynów. Przed aktualizacją należy zakończyć starsze instancje.

Zajmowanie współdzielonej blokady obecności ponawia nieblokujące próby `flock` przez okres do 500 ms. Przejściowy właściciel blokady wyłącznej może ją w tym czasie zwolnić; jeśli nadal ją trzyma, magistrala pozostaje niedostępna zamiast bezterminowo blokować jej dołączenie. Ten termin dotyczy oczekiwania na `flock`, nie całej procedury otwierania pliku. Osobna pętla otwarcia lub utworzenia ma limit 100 prób. Blokady obecności i tożsamości IPC wymagają zwykłego pliku bez podążania za dowiązaniem; ponieważ są otwierane tylko do odczytu, nie wymagają właściciela zgodnego z UID czytelnika. Zapisywana blokada instancji dodatkowo wymaga tego samego UID i jednego dowiązania - zobacz [warunki startu](../zalaczniki/opcje-wywolania/xretractor.md#wiele-instancji).

Przed uruchomieniem albo wymianą planu magistrala sprawdza rozłączność:

- nazw wszystkich strumieni, również wygenerowanych przez kompilator i dodanych ad hoc;
- znormalizowanych ścieżek zapisywanych plików magazynu;
- pliku licznika dyrektywy `ROTATION`.

Roszczenie następuje przed usuwaniem starych artefaktów i zakładaniem IPC. Przegrana instancja nie może więc skasować danych działającego właściciela. Komunikat odmowy podaje kolidujący zasób, nazwę instancji i jej PID.

Przy `xqry --reset` zasoby nowego planu są najpierw rezerwowane. Na granicy slotu stary model jest rozbierany, plan wymieniany, a rezerwacja zastępuje aktywny zestaw zasobów magistrali. Model nowej epoki powstaje dopiero po tej aktywacji; polecenia wymagające modelu czekają na jego publikację. Błąd parsowania, kompilacji, limitu lub kolizja wykryta przed przyjęciem resetu pozostawia dotychczasowy plan i jego roszczenia bez zmian.

Nieodwracalny błąd muteksu magistrali `ENOTRECOVERABLE` jest raportowany na poziomie ERROR, także w Release, raz na obiekt `Bus`. Komunikat wskazuje segment `/dev/shm` do usunięcia po zakończeniu wszystkich instancji, które go mapują. Usunięcie segmentu używanego przez działającą instancję może rozdzielić rejestr zasobów. Start i import ad hoc zachowują tryb awaryjny opisany poniżej; przy resecie niesprawny muteks dołączonej magistrali powoduje odmowę na etapie rezerwacji, zanim klient otrzyma potwierdzenie przyjęcia.

Jeżeli blokada magistrali zawiedzie dopiero przy aktywacji po przyjęciu resetu, stary model jest już rozebrany. Serwer kontynuuje nowym planem w trybie awaryjnym, bez publikacji nowego zestawu zasobów i bez egzekwowania ich rozłączności. Slot magistrali może nadal pokazywać nazwy starego planu, więc routing według niego nie jest wtedy wiarygodny. Brak wymaganej rezerwacji lub slotu jest odrębnym naruszeniem niezmiennika i kończy proces przez `FatalError`. Reset nie daje pełnej gwarancji wycofania awarii po przyjęciu.

> **⚠️ Ostrzeżenie**
>
> Niedostępność lub uszkodzenie magistrali nie zatrzymuje pojedynczego serwera, o ile może on zająć blokady instancji i tożsamości IPC. Start jest dopuszczany z ostrzeżeniem, ale globalna ochrona nazw strumieni i ścieżek magazynu nie jest wtedy egzekwowana. Blokada tożsamości IPC nadal obowiązuje. To tryb awaryjny, a nie poprawna konfiguracja wieloserwerowa.

## Routing poleceń `xqry`

`xqry` rozstrzyga cel na podstawie jednej migawki magistrali bieżącej przestrzeni `RDB_NAMESPACE`, bez odpytywania kolejnych serwerów i bez czekania na ich timeouty. Zbiorczy przegląd `--bus` nie rozszerza zasięgu routingu pozostałych poleceń.

| Sytuacja | Wynik |
| --- | --- |
| Podano `--server nazwa` | Wskazana instancja jest używana bez automatycznego routingu. |
| Działa dokładnie jedna instancja | Klient wybiera ją automatycznie. |
| Kilka instancji, `--select` lub `--detail` | Wybierany jest właściciel strumienia. |
| Kilka instancji, ad hoc `SELECT` | Wszystkie źródła muszą należeć do jednej instancji. |
| Kilka instancji, ad hoc `RULE` | Celem jest właściciel strumienia z klauzuli `ON`. |
| Kilka instancji, ad hoc `DECLARE` | Trzeba podać `--server`, bo deklaracja nie ma właściciela wejścia. |
| Kilka instancji, polecenie całej instancji | `--hello`, `--dir`, `--kill` i `--reset` wymagają `--server`. |

Zapytanie ad hoc nie może łączyć źródeł z różnych instancji. RetractorDB nie przesyła strumieni pomiędzy serwerami; plany są niezależnymi grafami wykonania.

## Przegląd magistrali

Polecenie `xqry --bus` nie kontaktuje się z żadnym serwerem. Bez ustawiania `RDB_NAMESPACE` wykrywa wszystkie dostępne dla bieżącego konta magistrale bieżącej wersji, które mają żywe instancje. Dla każdej wypisuje osobną sekcję `NAMESPACE:` z nazwami instancji, PID, trybem, plikiem zapytań i strumieniami; `(default)` oznacza magistralę bez przestrzeni nazw. Modyfikator `--yaml` daje jeden dokument `apiVersion: xqry/v1` z listą `servers`; każdy wpis ma pole `namespace`, równe `null` dla magistrali domyślnej albo cytowanej nazwie przestrzeni. Gdy nie ma żywych instancji, tabela jest pusta, a YAML zawiera `servers: []`.

Kolumna `MODE` może zawierać kilka liter:

| Litera | Tryb |
| --- | --- |
| `N` | zwykłe wykonanie taktowane zegarem |
| `R` | `--realtime` |
| `F` | `--no-clock` |
| `U` | `--until-eof` |
| `M` | ustawiony limit `--llimitqry` |
| `X` | `--xqrywait` |
| `S` | tryb usługowy lub jednostka systemd |

Przykładowa sesja:

```bash
xretractor alfa.rql --name alfa --noanykey &
xretractor beta.rql --name beta --noanykey &

xqry --bus
xqry --select temperatura          # routing według właściciela strumienia
xqry --server alfa --dir           # jawne polecenie całej instancji
xqry --server beta --kill          # zatrzymuje tylko instancję beta
```
