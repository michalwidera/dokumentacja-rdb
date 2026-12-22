# Przetwarzanie i dystrybucja danych

W przypadku rozpoczęcia procesu przetwarzania danych analizując przedstawiony na Rys. 14 można wydzielić następujący schemat przepływu - Rys. 28:

<figure><img src="../assets/schemat_przeplywu_przetwarzanie.svg" width="100%" alt="Schemat przepływu danych w trakcie przetwarzania: plik RQL oraz źródła plikowe i urządzeniowe zasilają xretractor (1), który zapisuje artefakty w bazie plików i udostępnia strumień przez xqry (N) do gnuplot i netcat"><figcaption><p>Rys. 28. Schemat przepływu sterowania w procesie przetwarzania</p></figcaption></figure>

Do przeprowadzania procesu przetwarzania potrzebne będzie przygotowanie danych i zbudowanie ciągu przetwarzającego dane. W ramach tego ciągu na wejściu użyjemy przygotowanego pliku z planem realizacji zapytania oraz przygotujemy plik tekstowy z danymi (a drugim źródłem będzie urządzenie `/dev/urandom`). Zbudujemy proces przetwarzający dane i prezentujący wyniki.

Źródłowy plik danych query.rql zmienimy na następujący:

```rql
DECLARE a INTEGER STREAM core0, 0.1 TEXTFILE 'datafile1.txt'
DECLARE a BYTE STREAM core1, 0.2 DEVICE '/dev/urandom'

SELECT str1[0], str1[0] + str1[1]/20 STREAM str1 FROM core0 + core1
```

W tym przykładzie deklarujemy istnienie pliku tekstowego zawierającego dane tekstowe. Proponuję wypełnić plik datafile1.txt następującą zawartością:

```
$ seq 20 28 > datafile1.txt
```

```
20
21
22
23
24
25
26
27
28
```

Plik będzie zawierać kolejne liczby od 20 do 28.

Rzut oka na plan realizacji zapytania przedstawi obraz na Rys. 29:

<figure><img src="../assets/graf_plan_zapytania_2.svg" width="100%" alt="Graf planu zapytania z dwoma źródłami: artefakt str1 (interval=1/10, tail=1) z operacją STREAM_ADD oraz dwoma polami całkowitymi odwołuje się do źródła tekstowego core0 (interval=1/10) i źródła urządzeniowego core1 (interval=1/5)"><figcaption><p>Rys. 29. Graficzna reprezentacja planu realizacji zapytania 2</p></figcaption></figure>

Jeśli przygotowaliśmy plik z danymi możemy uruchomić proces kompilacji i przetwarzania danych. Realizujemy to wydając następujące polecenie:

```
$ xretractor query.rql
```

I tu pojawia się istotna właściwość opracowanego systemu. System powinien rozpocząć natychmiast realizację procesu. Dowolny klawisz naciśnięty w terminalu przerwie ten proces.

Proponuję uruchomić drugie okno terminala i tam kontynuować sesję. W drugim oknie terminala możemy wydać następujące polecenie:

```
$ xqry -d
name  | duration | size | count | location      | cap
------+----------+------+-------+---------------+----
core0 | 1/10     | -1   | 50    | datafile1.txt | 4
core1 | 1/5      | -1   | 24    | /dev/urandom  | 3
str1  | 1/10     | 384  | 48    |               | 0
```

Powinno się pojawić coś podobnego. Oczywiście liczniki danych przy str1 powinny się różnić. Logicznym jest że za każdym odczytem otrzymamy większe wartości dotyczące rozmiaru zgromadzonego strumienia str1.

Jeśli chcemy na ekranie zobaczyć co tam się właśnie dzieje wewnątrz procesu przetwarzania danych proponuję wydać poniższe polecenie i po kilku wierszach na ekranie nacisnąć dowolny klawisz aby przerwać ten proces:

```
$ xqry -s str1
20 26
21 33
22 34
23 27
24 28
25 35
26 36
27 28
```

Pierwsza kolumna zawiera sekwencję liczb – taką jaką wpisaliśmy do pliku datafile1.txt. Druga kolumna zawiera efekt przetwarzania: do pierwszej kolumny dodawana jest nieujemna wartość typu `BYTE` (0–255) pobrana z generatora liczb pseudolosowych i podzielona całkowicie przez 20 (dodatek od 0 do 12), dlatego druga kolumna przebiega powyżej kolumny pierwszej (lub pokrywa się z nią, gdy dodatek wynosi 0).

Jak można to zobaczyć w formie graficznej? Proponuję wydać następujące polecenie:

```
$ xqry -s str1 -p 50,50 | gnuplot
```

Na ekranie pojawi się następujące okno z płynącymi na bieżąco danymi:

<figure><img src="../assets/gnuplot_dane_realtime.png" alt="Wykres w oknie gnuplot dla strumienia str1: czerwona piła wartości str1-0 (20–28) oraz przebiegająca nad nią nieregularna niebieska krzywa str1-1"><figcaption><p>Rys. 30. Zrzut zawartości okna gnuplot przedstawiający dane napływające</p></figcaption></figure>

Na Rys. 30 widzimy to co dane przedstawiały w postaci numerycznej. Kształt piły to pierwsza kolumna, nieregularny kształt opływający kształt piły od góry to druga kolumna. Rysunek przedstawia dane statyczne – w oknie jednak dane te napływają i rysunek jest aktualizowany na bieżąco.

Typowym pomysłem na wysłanie danych poza system na którym funkcjonuje xretractor i xqry jest użycie polecenia:

```
$ xqry -s str1 | nc -l 8888
```

na drugim komputerze trzeba napisać:

```
$ nc nazwa_serwera_lub_jego_ip 8888
```

> **ℹ️ Info**
>
> Flaga `-p` w netcat (składnia BSD) nie jest obsługiwana przez GNU netcat dostępny na współczesnych systemach Ubuntu/Debian. Poprawna składnia to `nc -l 8888` (bez `-p`).


Transmisja danych odbędzie się przez sieć.

Jeśli chcemy zakończyć proces xretractor za pomocą polecenia xqry możemy wydać następujące polecenie:

```
$ xqry -k
```

Po wydaniu tego polecenia proces xretractor zakończy swoje działanie i przerwie przetwarzane planów realizacji zapytań.

Zapis procesu prezentowany na ekranie (Rys. 31) przedstawia się następująco:

<figure><img src="../assets/simple-record.gif" width="100%" data-pdf-width="58%" alt="Animacja okna gnuplot prezentująca aktualizowane na bieżąco przebiegi str1-0 (czerwona piła) i str1-1 (niebieska krzywa powyżej)"><figcaption><p>Rys. 31. Zapis procesu przetwarzania danych w czasie rzeczywistym</p></figcaption></figure>
