# Przykład serializacji

Na początku stwórzmy plik qplan3.rql o następującej zawartości:

```rql
DECLARE a BYTE, b BYTE STREAM A, 1 TEXTFILE 'data3.txt'
SELECT * STREAM str3 FROM A@(1,1)
```

Oraz przygotujmy plik `data3.txt`:

```bash
seq 0 9 | paste - - > data3.txt
```

Powstanie pięć wierszy z parami liczb rozdzielonymi białym znakiem (tabulacją):

```text
0       1
2       3
4       5
6       7
8       9
```

Źródło `TEXTFILE` czyta kolejne tokeny rozdzielone białymi znakami i w domyślnym trybie zapętlonym wraca po końcu pliku na jego początek niezależnie od końcowych znaków nowej linii – pusty wiersz na końcu pliku nie jest wymagany (wejścia bez końcowego `LF`, z jednym i z dwoma `LF` dają w `str3` ten sam ciąg bajtów; przy `-f -m 24` powstają identyczne 22 bajty: `0, 1, …, 9, 0, 1, …, 9, 0, 1`). Po uruchomieniu `xretractor qplan3.rql`, a w drugim oknie `xqry --null -s str3`, ujrzymy coś zbliżonego (pierwsza wyświetlona wartość zależy od chwili podłączenia klienta):

```
$ xqry --null -s str3
7
8
9
0
1
2
3
4
5
6
```

To co widzimy to przykład serializacji. Ciekawy aspekt operatora Agse w tym przypadku widać również w planie realizacji zapytania. Możemy zajrzeć do niego za pomocą polecenia:

```
$ xretractor -c qplan3.rql -f -p -d > out.dot && dot -Tsvg out.dot -o out.svg
```

W pliku out.svg zobaczymy następujący plan realizacji zapytania (Rys. 53):

<figure><img src="../../assets/plan_zapytania_agse.png" alt="Graf planu serializacji AGSE: strumień wynikowy str3 (interval=1/2, pole C_0 typu BYTE) skierowany krawędzią do deklaracji źródłowej (interval=1/1, dwa pola BYTE: a i b)"><figcaption><p>Rys. 53. Plan realizacji zapytania po kompilacji AGSE</p></figcaption></figure>

Ze strumienia źródłowego, w którym co sekundę przychodzą dane zawierające dwa bajty – tworzony jest strumień danych w którym co pół sekundy pojawia się jeden bajt.

Skoro mamy już w systemie strumień danych str3 zwracający sekwencyjne liczby – możemy go wykorzystać do dalszych transformacji. Dodajmy do pliku qplan3.rql następujące zapytanie:

```rql
SELECT * STREAM str4 FROM str3@(2,2)
```

Po uruchomieniu nie ujrzymy jednak oczekiwanej źródłowej postaci pliku `data3.txt`. Pojawi się natomiast coś podobnego:

```
$ xqry --null -s str4
2 1
4 3
6 5
8 7
0 9
2 1
4 3
6 5
```

Wynik ma najnowsze pole jako pierwsze, a jego pary obejmują elementy o indeksach 1..2, 3..4 itd. Zmiana znaku szerokości odwraca kolejność pól:

```rql
SELECT * STREAM str4 FROM str3@(2,-2)
```

Pierwsze rekordy takiego strumienia to:

```
$ xqry --null -s str4
1 2
3 4
5 6
7 8
9 0
...
```

Kolejność napływu jest już zachowana, ale para `1 2` nadal łączy pola z dwóch sąsiednich rekordów źródła. Sam minus nie zmienia fazy okna. Aby odtworzyć pierwotne pary `0 1`, `2 3` itd., zastąp ostatnie zapytanie następującym:

```rql
SELECT * STREAM str4 FROM (str3>1)@(2,-2)
```

Przesunięcie `>1` sprawia, że pozycje 1..2 przesuniętego strumienia niosą elementy 0..1 strumienia `str3`. Ujemna szerokość układa je w kolejności napływu. Pierwszy rekord `str4` ma indeks logiczny 1, a kolejne rekordy przywracają wartości i grupowanie źródła:

```
0 1
2 3
4 5
6 7
8 9
...
```

Generując obraz planu zapytania realizujący najpierw serializację a potem deserializację ujrzymy następującą zależność (Rys. 54):

```mermaid
%% pdf-width: 24%
%% pdf-height: 42%
flowchart BT
    A["A: BYTE a, BYTE b;<br/>delta=1"] --> S["str3: A@(1,1);<br/>delta=1/2"]
    S --> T["str3>1:<br/>wyrównanie fazy"]
    T --> R["str4: @(2,-2);<br/>delta=1"]
```

_Rys. 54. Serializacja, wyrównanie fazy i deserializacja_

Zaprezentowano tutaj najbardziej podstawowy przykład zastosowania operatora ruchomego okna danych. Jeśli zaczniemy eksperymentować ze skokiem i rozmiarem okna, zauważymy, że jesteśmy w stanie stworzyć dowolne, przesuwające się okno nad strumieniem danych lub pominąć niektóre elementy budując skok większy od szerokości okna.

<div class="no-print">

Historyczny zapis eksperymentu poniżej pokazuje serializację i odwracanie pól; nie obejmuje dodanego wyżej wyrównania fazy `>1`:

<figure><img src="../../assets/agse-example.svg" alt="Animowany zapis sesji terminala w tmux ilustrujący eksperyment z serializacją AGSE i odwracaniem kolejności pól"><figcaption><p>Animacja. Zapis sesji eksperymentu z serializatorem AGSE</p></figcaption></figure>

</div>

> **_NOTE:_** Opisana funkcjonalność ma pokrycie w testach: `agse1`, `agse2`, `agse3`, `Pattern6` opisanych w załączniku pt. [Testy Integracyjne](../../zalaczniki/testy-integracyjne.md).

