# Kompilacja i budowa planu

Proces kompilacji odbywa się przed każdym uruchomieniem procesu xretractor, o ile podano plik z sekwencją poleceń i zapytań. Argument ten jest wymagany w trybie `-c` (tylko kompilacja) - bez niego nie ma czego kompilować; w trybie przetwarzania jego pominięcie uruchamia [tryb bezczynny](schemat-architektury.md), w którym etap kompilacji jest w całości pomijany. W oparciu o przepływ przedstawiony na Rys. 14 przygotowałem opis procesu Rys. 26 realizujący proces kompilacji w trybie rozwojowym. Samą kompilację można wywołać niezależnie od działających instancji. W trybie wykonania ponowne użycie tej samej nazwy instancji jest odrzucane, ale inna nazwa uruchamia osobny plan, o ile magistrala nie wykryje kolizji jego strumieni, plików magazynu lub licznika rotacji.

<figure><img src="../assets/schemat_procesu_kompilacji.png" width="100%" alt="Schemat procesu kompilacji: plik RQL wchodzi do xretractor (1), który generuje przerywanymi ścieżkami tekstowy plan zapytania (.txt) oraz plik .DOT przekazywany do Graphviz"><figcaption><p>Rys. 26. Proces kompilacji</p></figcaption></figure>

Jako przykładowy plik przeznaczony do kompilacji przyjmiemy plik query.rql o następującej zawartości:

```rql
DECLARE a INTEGER STREAM core0, 0.1 BINFILE 'datafile1.dat'

SELECT str1[0]+1 STREAM str1 FROM core0>2
```

Jest to bardzo prosty przykład pliku zawierającego dwie dyrektywy. Pierwsza deklaruje istnieje efemerydu w postaci źródła danych binarnych zawierającego 4-bajtowe liczby typu INTEGER. Dane z tego pliku będą czytane z szybkością 10 razy na sekundę. A nazwa tego obiektu to core0.

Drugie polecenie tworzy artefakt o nazwie str1 pobierający przesunięte w czasie od dwa odczyty czyli 0.2 sekundy dane efemeryczne. W trakcie tworzenia kolejnych elementów strumienia wynikowego dochodzi do przetwarzania danych odczytanych z core0 i do każdej odczytanej wartości dodawana jest wartość 1.

Aby przeprowadzić kompilację tego pliku należy wywołać następujące polecenie:

```
$ xretractor -c query.rql
```

Na ekranie wyświetli się następująca odpowiedź systemu:

```rasm
{{#include ../regen/out/plan-basic.txt}}
```

Pominięcie parametru `-c` powoduje kompilację i próbę uruchomienia planu. Brak pliku źródłowego `datafile1.dat` zatrzymuje start błędem środowiska K4, z kodem `EIO` (`5` na Linuksie) oraz nazwą strumienia, ścieżką i przyczyną w komunikacie. Samo `-c` nie wymaga obecności danych wejściowych. Start wymaga także istniejącego katalogu magazynu i poprawnych zachowanych deskryptorów; kontrole i kody odmowy opisuje [xretractor](../zalaczniki/opcje-wywolania/xretractor.md#odmowa-planu-a-awaria-środowiska).

Oprócz przeglądu tekstowego możemy obejrzeć również pliki kompilacji w postaci graficznej. Do tego celu należy wywołać następujący ciąg poleceń:

```
$ xretractor -c -d -f -t -s query.rql > out.dot && dot -Tsvg out.dot -o out.svg
```

Zakładając że w środowisku uruchomieniowym masz zainstalowany program dot z pakietu graphivz wygenerujesz tym poleceniem plik graficzny przedstawiający odpowiedź systemu w postaci grafu.

<figure><img src="../assets/graf_plan_zapytania.svg" data-pdf-width="60%" alt="Graf planu zapytania dla core0 i str1: artefakt str1 (interval=1/10, origin=2) z programem strumienia STREAM_TIMEMOVE 2 i programem pola dodającym 1 odwołuje się do deklaracji binarnej core0"><figcaption><p>Rys. 27. Graficzna reprezentacja planu zapytania</p></figcaption></figure>

System RetractorDB potrafi wygenerować rysunek jako odpowiedź na jeden ze zleconych ciągów przetwarzania danych. Prezentacja graficzna jest najbardziej odpowiednia w przypadku tworzenia i przedstawiania grafów przetwarzania danych. Niestety czytelność ucierpi w przypadku bardzo skomplikowanych schematów.

Na Rys. 27 widać trywialny plan realizacji zapytania jaki powstał w wyniku kompilacji dwulinijkowego pliku query.rql. U samej góry widać obiekt str1 tworzący artefakty z częstotliwością 10 rekordów na sekundę. Informacja o szybkości tworzenia artefaktów nie występuje w zapytaniu, jest wyznaczana w oparciu wyrażenie algebraiczne z klauzuli FROM w zapytaniu SELECT. Widać też w jaki sposób wytwarzane są kolejne rekordy strumienia str1. Tutaj mamy do czynienia z typowym algorytmem przetwarzania danych na stosie. Najpierw na stos odkładana jest wartość efemeryczna powstałego z wyrażenia algebraicznego a następnie umieszczana jest na stosie wartość 1. Polecenie ADD zdejmuje obie wartości ze stosu pozostawiając na stosie wynik dodawania. To co zostało na stosie – czyli wynik dodawania umieszczane jest w polu tworzonego rekordu.

Z drugiej strony widać operacje na strumieniach. Operacje na strumieniach realizowane są w innej domenie. Tam występuje przetwarzanie obiektów dwu lub jednowartościowych. Operacjom poddawane są albo dwa strumienie albo tylko jeden z argumentem. Klasyczny stos w przypadku Algebraicznych operacji strumieniowych nie ma zastosowania. Dla uproszczenia zapis przypomina trochę operacje na stosie. Widzimy w załączonym przykładzie że operacje na danych bieżących realizujemy poprzez przesunięcie danych w czasie o 2. Celowo nie mówię że to 2 sekundy – tutaj 2 oznacza wartość relatywną względem szybkości napływu. W przypadku szybkości napływu 10 próbek na sekundę – wartość 2 oznacza przesunięcie w czasie o 0.2 sekundy.

Skomplikowane wyrażenia algebraiczne w których biorą udział co najmniej dwa operatory strumieniowe powodują powstanie wspominanych w poprzednich rozdziałach substratów. Każde zapytanie, które zawiera wyrażenia algebraiczne w klauzuli from z więcej niż jednym operatorem są rozbijane na operacje dwuargumentowe, zależne od siebie. Lista argumentów substratu to domyślnie pełne rozwinięcie schematu.

## Dostępne flagi xretractor

W trybie kompilacji (`-c`) i w trybie wykonania dostępne są różne zestawy flag. Poniżej flagi trybu kompilacji używane przy generowaniu grafów:

| Flaga | Pełna nazwa      | Znaczenie                                      |
| ----- | ---------------- | ---------------------------------------------- |
| `-c`  | `--onlycompile`  | tylko kompilacja - nie uruchamia przetwarzania |
| `-d`  | `--dot`          | generuj wyjście w formacie DOT (graphviz)      |
| `-f`  | `--fields`       | pokaż pola strumieni w grafie DOT              |
| `-t`  | `--tags`         | pokaż programy poszczególnych pól (`-f`)       |
| `-s`  | `--streamprogs`  | pokaż programy strumieni w grafie DOT          |
| `-u`  | `--rules`        | pokaż reguły RULE w grafie DOT                 |
| `-p`  | `--transparent`  | przezroczyste tło grafu DOT                    |
| `-i`  | `--hideruleprog` | ukryj program warunku reguły (z `-u`)          |
| `-m`  | `--csv`          | wyjście w formacie CSV                         |

Flagi trybu wykonania (bez `-c`):

| Flaga  | Pełna nazwa     | Znaczenie                                        |
| ------ | --------------- | ------------------------------------------------ |
| `-m N` | `--llimitqry N` | uruchom N cykli przetwarzania, potem zakończ     |
| `-k`   | `--noanykey`    | nie czekaj na klawisz - tryb daemon/skrypt       |
| `-t`   | `--realtime`    | tryb czasu rzeczywistego (SCHED\_FIFO, mlockall) |
| `-x`   | `--xqrywait`    | czekaj na obsłużenie pierwszego polecenia xqry przed startem |
| `-s`   | `--status`      | sprawdź czy instancja xretractor już działa      |
| `-v`   | `--verbose`     | wyświetl parametry strumieni przy starcie        |
| `-j`   | `--service`     | tryb usługowy - dziennik na stderr (journald)    |
| `-g F` | `--config F`    | plik konfiguracyjny TOML zamiast wyszukiwania    |
| `-b`   | `--build-info`  | wypisz konfigurację optymalizatora i zakończ     |

> **ℹ️ Info**
>
> Parametr `-m N` liczy iteracje pętli głównej, nie sekundy. Dla strumieni z interwałem 0.1 s (10 Hz), `-m 10` oznacza \~1 sekundę przetwarzania.


> **⚠️ Ostrzeżenie**
>
> Przy odbiorze wyników ograniczonego przebiegu `-m N` przez `xqry` dodaj `-x` (`--xqrywait`). Bez tej flagi serwer może przetworzyć cały budżet, zanim klient zdąży się podłączyć. Bramka opada po obsłużeniu pierwszego polecenia: `xqry --select` rejestruje wtedy subskrypcję przed rozpoczęciem obliczeń. Także `--dir` lub `--hello` innego klienta zwalnia bramkę, więc nie jest ona barierą gotowości wszystkich odbiorców. Przy analizie artefaktów po zakończeniu procesu `-x` nie jest potrzebne i bez komendy klienta wstrzyma przebieg.


Pełna lista wszystkich opcji z opisem każdej z nich - w tym opcja `--realtime` wymagająca uprawnień systemowych - znajduje się w [Załączniku A](../zalaczniki/opcje-wywolania/xretractor.md).
