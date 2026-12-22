# Analiza artefaktów

Analizując szerzej potencjalne ścieżki danych na Rys. 14 ostatnią nieopisaną ścieżką jest ścieżka w której bierze udział narzędzie xtrdb.

W trakcie tworzenia systemu potrzebowałem narzędzia umożliwiającego dostęp do artefaktów w celu przeprowadzenia testów integracyjnych. W celu weryfikacji poprawności musiałem porównać wyniki przetwarzania na różnych etapach. Na Rys. 32 przedstawiono kompletny przepływ danych uwzględniający rolę narzędzia xtrdb.

<figure><img src="../assets/przeplyw_danych_analiza_artefaktow.svg" width="100%" alt="Schemat przepływu danych w analizie artefaktów: xretractor (1) zapisuje wyniki w bazie plików, a narzędzie xtrdb (0) odczytuje z niej artefakty i wypisuje dane tekstowe"><figcaption><p>Rys. 32. Przepływ danych w analizie artefaktów</p></figcaption></figure>

W celu przedstawienia procesu analizy artefaktów konieczne jest uwzględnienie całego ciągu przetwarzania. Użyjemy tego samego zapytania co poprzednio. Uruchomimy jednak nasz proces przetwarzania danych w trochę inny sposób.

```
$ xretractor -m 10 query.rql
```

Tak wywołany proces przetwarzania zapytań zakończy swoją pracę po 10 cyklach przetwarzania. Parametr `-m` określa liczbę iteracji pętli głównej, nie liczbę sekund - czas działania zależy od interwału strumieni źródłowych. Dla strumieni z interwałem 0.1 s (10 Hz) oznacza to \~1 sekundę działania. Po zakończeniu działania i przejrzeniu katalogu w którym realizowaliśmy zapytanie powinniśmy zobaczyć następujące pliki:

```
$ ls -al
total 36
drwxr-xr-x 2 michal michal 4096 Dec 22 21:44 .
drwxr-xr-x 6 michal michal 4096 Dec 22 21:44 ..
-rw-r--r-- 1 michal michal   51 Dec 22 21:44 core0.desc
-rw-r--r-- 1 michal michal   43 Dec 22 21:44 core1.desc
-rw-r--r-- 1 michal michal   27 Dec 22 21:44 datafile1.txt
-rw-r--r-- 1 michal michal  185 Dec 22 21:44 query.rql
-rw-r--r-- 1 michal michal   64 Dec 22 21:44 str1
-rw-r--r-- 1 michal michal   34 Dec 22 21:44 str1.desc
-rw-r--r-- 1 michal michal   26 Dec 22 21:44 str1.meta
-rw-r--r-- 1 michal michal    0 Dec 22 21:44 str1.shadow
```

Jak widać powstały trzy pliki `.desc` i plik `str1` z artefaktem, a obok niego indeks `str1.meta` i pusty plik cienia `str1.shadow`. Artefakt ma 64 bajty, czyli 8 rekordów po 8 bajtów. Jest ich mniej niż 10, bo `-m` liczy obroty pętli, a nie rekordy: pierwszy obrót zajmuje krok zerowy, a o kolejny slot opóźnia wynik `tail=1`, widoczne w planie na Rys. 29. Jeśli zajrzymy do pliku str1 to zobaczymy bardzo skromną zawartość:

```
$ hexdump str1
0000000 0014 0000 0019 0000 0015 0000 001a 0000
0000010 0016 0000 0016 0000 0017 0000 0017 0000
0000020 0018 0000 001f 0000 0019 0000 0020 0000
0000030 001a 0000 001b 0000 001b 0000 001c 0000
0000040
```

Wraz z plikiem artefaktu powstają pliki metadanych. Ich zawartość informuje o strukturze pliku.

```bash
$ cat str1.desc
```

```desc
{       INTEGER str1_0
        INTEGER str1_1
}
```

O wiele ciekawsze są opisy plików efemerydów. Pliki opisu danych efemerycznych wskazują na pliki w systemie Linux.

```bash
$ cat core0.desc
```

```desc
{       INTEGER a
        REF "datafile1.txt"
        TYPE TEXTSOURCE
}
```

```bash
$ cat core1.desc
```

```desc
{       BYTE a
        REF "/dev/urandom"
        TYPE DEVICE
}
```

Pliki opisu metadanych są tworzone automatycznie w momencie zarejestrowania w systemie RetractorDB obiektu. Należy pamiętać aby usunąć te deskryptory w przypadku zmodyfikowania pliku query.rql

Po uruchomieniu programu xtrdb w terminalu narzędzie wyświetli znak zachęty w postaci kropki (`.`). Znak ten to wyłącznie prompt - nie jest częścią polecenia. Można od razu rozpocząć komunikację z tym narzędziem. Przykład sesji:

```
$ xtrdb
.open str1
ok
.desc
{       INTEGER str1_0
        INTEGER str1_1
}
.list 1
{ str1_0:20 str1_1:25 }
.quit
```

Praca z tym narzędziem przypomina pracę z klasyczną, starą bazą danych dbase. Nie mamy tu jednak maszyny stanów, pętli czy warunków. Tylko odczyt i modyfikacje plików binarnych opisanych metadanymi.

Głównym celem tego narzędzia było wsparcie przy tworzeniu skryptów testowych. RetractorDB jest deterministyczny. W systemie nie występuje zjawisko wyścigu – dane, które trafią na wejście – zawsze powinny dać te same wyniki na wyjściu. Chyba że zmieszamy wyniki z danymi przypadkowymi jak w przedstawionym przykładzie.

> **_NOTE:_** Opisana funkcjonalność ma pokrycie w testach: `issue113_meta_xtrdb`, `issue113_meta`, `issue113_null_txtsrc`, `Pattern5` opisanych w załączniku pt. [Testy Integracyjne](../zalaczniki/testy-integracyjne.md).

Bardzo użyteczną funkcją w tym narzędziu jest funkcja `list` oraz `rlist`. Listująca początkowe elementy pliku lub końcowe elementy pliku - uwzględniając strukturę opisaną w metadanych.

```
.list 4
{ str1_0:20 str1_1:25 }
{ str1_0:21 str1_1:26 }
{ str1_0:22 str1_1:22 }
{ str1_0:23 str1_1:23 }
.rlist 4
{ str1_0:27 str1_1:28 }
{ str1_0:26 str1_1:27 }
{ str1_0:25 str1_1:32 }
{ str1_0:24 str1_1:31 }
```

Zachęcam do eksperymentów i przejrzenia źródeł tego narzędzia. Jest to jeden z mniej skomplikowanych a bardzo użytecznych elementów systemu RetractorDB.

## Inspekcja metadanych null/gap

Każdy artefakt ma skojarzony plik indeksu `.meta` opisany szczegółowo w rozdziale dotyczącym formatu zapisu. Zawartość tego pliku można obejrzeć bezpośrednio w xtrdb poleceniem `meta`:

```
.open str1
ok
.meta
meta: str1.meta
interval: 1/1  total records: 8
[0] [str1_0:ok str1_1:ok] runs:8
1 segment(s)
```

Każdy wiersz z numerem w nawiasie to jeden segment indeksu. Segment danych podaje dla każdego pola `ok` albo `null`, a `runs` to liczba kolejnych rekordów o tym samym wzorcu. Przerwa w transmisji ma postać `gap (duration:N)`. Dane bez żadnych braków tworzą jeden segment, w którym `runs` jest równe łącznej liczbie rekordów. Wartość `interval: 1/1` nie jest interwałem strumienia: plik `.meta` go nie przechowuje, więc `xtrdb` wypisuje wartość domyślną.
