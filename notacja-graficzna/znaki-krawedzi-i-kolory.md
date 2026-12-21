# Znaki krawędzi i kolory

Tor ma zawsze tę samą grubość, równą grubości obrysu pierścienia, więc węzeł wygląda jak zgrubienie toru, a grubość niczego nie koduje. Strumień opisują trzy wielkości: interwał, liczba pól oraz para O i W z początku strumienia. Każda z nich ma na torze własny znak z liczbą, więc wszystkie trzy da się odczytać jednocześnie i bez oceniania na oko.

## Interwał: owalny stempel

Stempel `Δ = 1/2` stoi tuż za węzłem, który ustala interwał. Odcinek bez stempla ma interwał poprzedniego odcinka. Wartość w stemplu odpowiada liczbie w nawiasie przy nazwie strumienia w wydruku `xretractor -c`, np. `F(1/3)`. Narzędzie zapisuje ją zawsze ułamkiem zwykłym, np. `Δ = 1/1000`. Stempel stoi tylko na prostym odcinku toru, bo na skosie byłby nieczytelny.

Stempla nie ma za operatorami, które nie zmieniają interwału: za przesunięciem `>` i za redukcjami.

## Liczba pól: ukośnik z liczbą

Kreska w poprzek toru z liczbą obok niej podaje liczbę pól strumienia. Ukośnik stoi tam, gdzie liczba pól się ustala: za źródłem, za sumą `+`, za oknem `@` i za redukcją. Dalej liczba przechodzi na kolejne odcinki bez powtarzania. Tablica liczbowa wnosi tyle pól, ile ma elementów, a `STRING[N]` to jedno pole. W [przykładzie operatorów](znaki-wezlow.md) strumień `B` ma pola `b INTEGER` i `c INTEGER[3]`, czyli cztery pola.

Przy przeplocie `#` ukośnik stoi zawsze na obu wejściach, bo oba strumienie muszą mieć tę samą liczbę pól. Dwie różne liczby przy jednym pierścieniu `#` oznaczają błąd planu, widoczny bez czytania zapytania.

## Początek logiczny O i ogon W

Dwa znaki opisują początek strumienia. Oba stoją tuż za węzłem, na krótkim odcinku toru o stałej długości, a liczba jest zapisana w etykiecie nad nim. Długość odcinka nie zależy od wartości.

| Znak | Etykieta | Wartość w `-c` | Znaczenie |
| --- | --- | --- | --- |
| kropkowany kontur wzdłuż obu krawędzi toru | `O = +n` | `origin=n` | początek logiczny: pierwszy rekord strumienia ma indeks n, więc pierwsze n slotów nie ma rekordów |
| pasy w poprzek toru | `W = n` | `tail=n` | ogon: rekordy istnieją, ale ich emisja opóźnia się o n slotów strumienia |
| zwykły tor z etykietą | `O = 0` albo `W = 0` | brak `origin=` albo `tail=` | początek logiczny albo ogon spadł w tym węźle do zera |

Żaden z tych odcinków nie oznacza zer ani rekordów `NULL`. Szczegółowe znaczenie obu wartości opisuje rozdział [Ogony, początki logiczne i obserwowalność operatorów](../podstawy-matematyczne/ogony-i-obserwowalnosc-operatorow.md).

Znaki O i W stoją tylko tam, gdzie para (O, W) zmienia się względem wejścia węzła. Odcinek bez tych znaków ma O i W swojego jedynego wejścia. Dlatego spadek do zera ma własną etykietę: w [przykładzie operatorów](znaki-wezlow.md) strumień `L` dziedziczy ogon `W = 1`, a za rozplotem `%` etykieta `W = 0` pokazuje, że `R` nie ma ogona. Za źródłem i za węzłem z dwoma wejściami, czyli `#` i `+`, nie ma czego dziedziczyć, więc brak znaku oznacza tam zero.

Na jednym odcinku znaki stoją zawsze w tej samej kolejności: węzeł, O, W, stempel interwału, ukośnik.

## Porty, skosy i kierunek

Przepływ biegnie zawsze w prawo. Źródła stoją w pierwszej kolumnie po lewej, a ujścia w ostatniej po prawej. Tor zmienia poziom tylko pod kątem 45°. Wszystkie współrzędne leżą na siatce 8 px.

Operatory dwuargumentowe `#` i `+` mają dwa porty pionowe opisane literami: `a` u góry dla lewego argumentu i `b` u dołu dla prawego. Operatory jednoargumentowe mają wejście z lewej i wyjście z prawej strony.

Dwa tory przecinające się bez kropki tylko krzyżują się na płaszczyźnie rysunku i nie wymieniają danych. Rozgałęzienie strumienia zawsze oznacza zielona kropka.

## Kolory

Notacja używa czterech kolorów i bieli. Każdy kolor ma jedno znaczenie.

| Kolor | Wartość | Gdzie występuje |
| --- | --- | --- |
| błękit | `#6699FF` | wyłącznie obrys pierścienia operatora strumieniowego |
| czerń | `#101114` | tory, stemple, ukośniki, plakietki, podpisy, czarny pierścień strumienia nazwanego oraz cała warstwa stanu i karty |
| zieleń | `#17A05C` | wnętrze kropki źródła i rozgałęzienia |
| czerwień | `#D33A2C` | styk z otoczeniem: grot ujścia oraz grot akcji `DUMP` i `SYSTEM` |

Kolory podlegają kilku zasadom:

* Kolor nigdy nie koduje liczby. Interwał, liczba pól, O i W są zawsze zapisane cyframi albo pokazane kształtem.
* Każdy kolor ma odpowiednik w kształcie. Opcja `--mono` zamienia wszystkie kolory na czerń, a rysunek nadal da się w pełni odczytać: pierścień operatora ma symbol w środku, a pierścień strumienia nazwanego jest pusty; kropka źródła jest pełna, a ujście ma kształt grota. Ten test czerni przechodzi każdy znak notacji.
* Kolor ma jedną wartość, bez odcieni, przezroczystości i gradientów.
* Zieleń i czerwień pojawiają się tylko na kropkach i grotach, nigdy na torze ani w tle plakietki.

Opcja `--invert` rysuje plan na czarnym tle, np. na slajd. Czerń i biel zamieniają się miejscami, a błękit, zieleń i czerwień pozostają bez zmian.
