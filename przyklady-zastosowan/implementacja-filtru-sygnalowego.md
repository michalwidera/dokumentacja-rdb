# Implementacja filtru sygnałowego

Zagadnienia związane z przetwarzaniem sygnałów cyfrowych zawierają w sobie problemy związane z filtracją. Celem filtracji jest rozdzielenie informacji zawartych wewnątrz sygnału. Zazwyczaj celem jest oddzielenie sygnału od jego zakłóceń.

Filtry mogą być analogowe oraz cyfrowe. W ramach proponowanego rozwiązania skupimy się na filtrach cyfrowych. Filtr cyfrowy implementowany jest jako ciąg operacji na kolejnych danych przetwarzanego sygnału w danym oknie czasowym. Z reguły dobierając filtr cyfrowy musimy zdecydować na jakie kompromisy musimy się zgodzić. Dodatkowo, możemy trafić na zabezpieczenia prawne związane z niektórymi algorytmami lub metodami \[[9](../literatura.md#9)].

### Projektowanie filtru w Octave

Projektując filtr cyfrowy musimy określić jaki zakres częstotliwości chcemy wytłumić a jaki wzmocnić lub pozostawić nienaruszony. Parametry te określamy jako pasmo zaporowe i przepustowe. Jednym ze znanych mi narzędzi używanych do konstrukcji filtrów cyfrowych jest program GNU Octave ([https://octave.org](https://octave.org)) z pakietem `signal`. Za pomocą tego narzędzia możemy wygenerować wymagane współczynniki do obliczeń prostego cyfrowego filtru sygnałowego. Do uruchomienia przykładu i wizualizacji potrzebne są dodatkowo programy `xretractor`, `xqry` oraz `gnuplot` (a do wygenerowania grafu planu także narzędzie `dot` z pakietu Graphviz).

Dla przykładu przyjmiemy następujące wartości wymagane do konstrukcji filtru sygnałowego:

* Częstotliwość próbkowania sygnału wejściowego: 50 Hz
* Pasmo przepustowe: 0–2 Hz
* Pasmo zaporowe: 5–25 Hz

Częstotliwość próbkowania sygnału wejściowego 50 Hz oznacza, że 50 próbek pojawi się w ciągu sekundy. W systemie RetractorDB oznacza to, że sygnał źródłowy powinien napływać z interwałem Delta = 0,02 s (1/50 s). I taką szybkość powinno wspierać zdefiniowane źródło danych.

W funkcji `remez(n, f, m)` z pakietu `signal` pierwszy argument `n` oznacza **rząd filtru**, a wynikiem jest wektor `n + 1` współczynników. Aby uzyskać dokładnie 25 współczynników dopasowanych do pola `INTEGER[25]` i okna `source@(1,25)`, przyjmujemy rząd `filtord = 24`. Dla takich założeń program w języku Octave tworzący filtr sygnałowy przedstawia się następująco:

```octave
pkg load signal
filtord = 24; % Rząd filtru (24 daje 25 współczynników)
Fs = 50;      % Częstotliwość próbkowania 50 Hz
FNq = Fs/2;   % Częstotliwość Nyquista (25 Hz)
F1c = 2;      % Pasmo przepustowe 0–2 Hz
F2c = 5;      % Początek pasma zaporowego 5 Hz
F3c = 25;     % Koniec pasma zaporowego 25 Hz
f = [0, F1c/FNq, F2c/FNq, F3c/FNq];
m = [1, 1, 0, 0];
freqz(remez(filtord, f, m));
```

Tak przygotowany plik powinniśmy zapisać na dysku lub wkopiować bezpośrednio do okna terminala programu Octave.

Parametry zmiennoprzecinkowe filtru możemy wyświetlić wydając polecenie `remez(filtord, f, m)`. Graficzną charakterystykę filtru (wraz z idealną maską pasm) uzyskamy wydając następujące polecenia:

```octave
[h, w] = freqz(remez(filtord, f, m));
subplot(2,1,1);
plot(f, m, '', w/pi, abs(h), '');
xlabel('Znormalizowana częstotliwość')
ylabel('wzmocnienie')
grid on
subplot(2,1,2);
plot(f, 20*log10(m+1e-5), '', w/pi, 20*log10(abs(h)), '');
xlabel('Znormalizowana częstotliwość')
ylabel('wzmocnienie (dB)')
grid on
```

Uruchomienie powyższego kodu w programie Octave zaprezentuje następującą odpowiedź w postaci graficznej (Rys. 56):

<figure><img src="../assets/czestotliwosci.svg" alt="Charakterystyka amplitudowa filtru FIR rzędu 24 w skali liniowej i decybelowej w funkcji znormalizowanej częstotliwości od 0 do 1"><figcaption><p>Rys. 56. Reprezentacja graficzna w dziedzinie częstotliwości wyznaczonego filtru cyfrowego (rząd 24, 25 współczynników)</p></figcaption></figure>

Na osi odciętych (poziomej) Octave przedstawia znormalizowaną częstotliwość. Zakres od 0 do 1 odpowiada częstotliwościom od 0 Hz do częstotliwości Nyquista 25 Hz: granica pasma przepustowego 2 Hz wypada w punkcie 0,08, a początek pasma zaporowego 5 Hz w punkcie 0,20. Na osi rzędnych (pionowej) górny wykres prezentuje liniowe wzmocnienie, a dolny tę samą wielkość w skali logarytmicznej (dB). W paśmie przepustowym 0–2 Hz wzmocnienie waha się w przedziale 0,979–1,021 (±0,19 dB), a w paśmie zaporowym 5–25 Hz nie przekracza 0,0214 (−33,4 dB).

Parametry zmiennoprzecinkowe filtru (25 symetrycznych współczynników o sumie 0,9787) można wyświetlić za pomocą polecenia:

```
octave:11> remez(filtord, f, m)
ans =
  -1.3915e-02
  -1.8598e-02
  -1.4766e-02
  -1.8988e-02
  -8.2637e-03
   1.0813e-03
…
```

Chcąc otrzymać stałoprzecinkowe parametry 16-bitowego filtru (skalowanie czynnikiem `32767 = 2^15 − 1`) i zapisać jeden pełny rekord bezpośrednio do pliku `filterremez.txt`, należy wydać polecenia:

```octave
c = floor(remez(filtord, f, m) * 32767);
fid = fopen('filterremez.txt', 'w');
fprintf(fid, '%d\n', c);
fclose(fid);
```

Zapis funkcją `fprintf` z formatem `%d\n` daje czyste liczby całkowite rozdzielone znakami nowej linii, bez nagłówków komentarza ani notacji naukowej (w przeciwieństwie do domyślnego `save`, którego wynik nie nadaje się dla pól `INTEGER` źródła `TEXTFILE`). Plik `filterremez.txt` zawiera wówczas dokładnie jeden pełny rekord złożony z 25 symetrycznych liczb całkowitych (ich suma wynosi 32059):

```text
-456
-610
-484
-623
-271
35
753
1463
2398
3192
3953
4383
4593
4383
3953
3192
2398
1463
753
35
-271
-623
-484
-610
-456
```

### Implementacja w systemie RetractorDB

Dla celów testowych sygnał źródłowy pobierzemy z generatora liczb pseudolosowych `/dev/urandom` z częstotliwością 50 Hz (interwał `0.02` s). Pełny plik `query.rql`, łączący deklaracje obu źródeł i trzy etapy przetwarzania sygnału, przedstawia się następująco:

```rql
DECLARE coef INTEGER[25] STREAM filter, 1 TEXTFILE 'filterremez.txt'
DECLARE data BYTE STREAM source, 0.02 DEVICE '/dev/urandom'

SELECT source[_] * filter[_] STREAM accRow FROM source@(1,25)+filter
SELECT accRow[0] STREAM output FROM SUMC(accRow)
SELECT int(output[0]/32767),source[0] STREAM outputAll FROM output+source
```

W przykładzie muszą zgadzać się trzy liczby: liczba współczynników w pliku `filterremez.txt` (25, czyli `filtord + 1` dla rzędu 24), szerokość pola tablicowego `INTEGER[25]` w deklaracji `filter` oraz szerokość okna przesuwnego `source@(1,25)`. Źródło `TEXTFILE` w domyślnym trybie cyklicznym czyta kolejne tokeny i po osiągnięciu końca pliku wraca na jego początek (`src/rdb/lib/facctxtsrc.cc`). Gdy plik zawiera dokładnie 25 liczb, każdy kolejny odczyt co 1 s ładuje ten sam, niezmienny wektor współczynników `(-456, -610, …, -610, -456)`. Gdyby plik zawierał 26 liczb (np. z rzędu 25), pierwszy odczyt pobrałby elementy 0..24, a po zawinięciu każdy kolejny rekord przesuwałby współczynniki cyklicznie o jedną pozycję, deformując odpowiedź filtru już po pierwszej sekundzie. Jeżeli w testach offline zastąpisz `/dev/urandom` ograniczonym plikiem `BINFILE` i uruchomisz `xretractor -u` (`--until-eof`), dopisz opcję `LOOP` do deklaracji `filter`, aby pojedynczy rekord współczynników nie zatrzymał planu po pierwszej sekundzie (zobacz [Opcje odczytu](../konstrukcja-jezyka-zapytan/polecenie-declare-opcje-odczytu.md#loop)).

Pierwsze z trzech zapytań umieszcza okno bezpośrednio w klauzuli `FROM`. Indeks `source[_]` przyjmuje szerokość 25 slotów wnoszonych przez `source@(1,25)` (od najnowszej próbki w `source[0]` do najstarszej w `source[24]`), dlatego kompilator tworzy 25 iloczynów z odpowiadającymi współczynnikami `filter[_]`. Ponieważ wektor współczynników jest symetryczny (`c[k] = c[24 − k]`), filtr ma fazę liniową (stałe opóźnienie grupowe 12 próbek, czyli 0,24 s przy 50 Hz), a kierunek okna daje ten sam wynik splotu. Nie jest potrzebny osobny, nazwany strumień okna; kompilator wydziela go jako substrat `STREAM_AGSE_1_25_source` (`origin=24`). Następnie `SUMC(accRow)` sumuje iloczyny, a ostatnie zapytanie łączy wynik filtru z bieżącą próbką źródła (`origin=24`, `tail=49`).

Współczynniki w `filterremez.txt` mają sumę 32059 (a sumę wartości bezwzględnych 41835, więc dla próbek `BYTE` z zakresu 0–255 suma `output[0]` nie przekracza 10 667 925 i bezpiecznie mieści się w 32-bitowym typie `INTEGER`). Ponieważ w Octave pomnożono współczynniki przez `32767`, podzielenie wyniku `SUMC` przez `32767` przywraca projektowane wzmocnienie filtru: dla składowej stałej (DC, 0 Hz) wynosi ono `32059/32767 ≈ 0,9784` (−0,19 dB, zgodnie z sumą wag zmiennoprzecinkowych 0,9787), w paśmie przepustowym 0–2 Hz leży w przedziale 0,978–1,021, a w paśmie zaporowym 5–25 Hz nie przekracza 0,0215 (−33,4 dB). Dla stałego wejścia `100` wyrażenie `int(output[0]/32767)` daje `97` (`3205900/32767 ≈ 97,84`), a dla `200` daje `195` (`6411800/32767 ≈ 195,68`). Przy zmiennym wejściu bajtowym ujemne współczynniki pozwalają jednak uzyskać wynik od −38 do 287. Aby odtworzyć maksimum, podaj 255 na pozycjach dodatnich współczynników i 0 na pozostałych. Aby otrzymać minimum, zamień 255 z 0. Ustawienie `-p 50:256` pokazuje zakres od 0 do 256. Pełny zakres wyniku zobaczysz przy `-p 50,-40,290`.

Dla porównania dzielenie `output[0]/25/1000` (czyli łącznie przez `25000`, spotykane jeszcze w starszym teście kompilacyjnym `test/IntegrationTest/dsp/query.rql`) nie kompensuje dokładnie czynnika `32767` i wprowadza dodatkowe wzmocnienie `32767/25000 ≈ 1,311` (+2,35 dB), podnosząc wzmocnienie DC do `32059/25000 ≈ 1,282` (+2,16 dB; do 1,339 w paśmie przepustowym) – dla stałego wejścia `100` daje `128`, a już dla `200` daje `256`, wychodząc ponad skalę 0–255.

Suma z `SUMC` ma typ `RATIONAL`, dlatego ostatnie zapytanie skaluje ją i rzutuje funkcją `int(...)` na liczbę całkowitą `INTEGER` (obcinając część ułamkową w stronę zera); bez rzutowania `xqry` wypisywałby dokładne ułamki postaci `3205900/32767`, z których `gnuplot` odczytuje tylko licznik, i przebieg przefiltrowany znalazłby się poza zakresem osi.

Po rozwinięciu symbolu `[_]` plan zawiera wiele pól, więc pełny wynik kompilacji zajmuje kilka ekranów. Możliwy do szybkiej analizy podgląd procesu można uzyskać poleceniem:

```bash
$ xretractor -c query.rql -p -d > out.dot && dot -Tsvg out.dot -o out.svg
```

Ujrzymy następujący obraz (Rys. 57):

<figure><img src="../assets/zaleznosc_strumieni_filtr_sygnalowy.svg" width="50%" alt="Graf zależności strumieni planu filtru FIR: source, STREAM_AGSE_1_25_source, filter, accRow, output i outputAll"><figcaption><p>Rys. 57. Zależność przetwarzanych strumieni danych w trakcie realizacji filtru sygnałowego</p></figcaption></figure>

### Uruchomienie

Próba podejrzenia zawartych pól oraz typów danych spowoduje rozszerzenie wygenerowanego rysunku na tyle, że niemożliwe jest załączenie tutaj wygenerowanego wyniku bez utraty czytelności.

Pragnąc podejrzeć proces przetwarzania sygnałów w czasie rzeczywistym powinniśmy w katalogu zawierającym pliki `query.rql` oraz `filterremez.txt` wydać następujący ciąg poleceń:

* w pierwszym oknie uruchomić proces serwera przetwarzający dane:

```bash
$ xretractor query.rql
```

* w drugim oknie uruchomić wizualizację bieżącego strumienia wynikowego:

```bash
$ xqry -s outputAll -p 50:256 | gnuplot
```

Na ekranie powinniśmy ujrzeć wykres biegnący z lewa na prawo, wypełniany na bieżąco danymi (Rys. 58):

<figure><img src="../assets/gnuplot_filtracja_sygnalu.png" alt="Przykładowy zrzut z gnuplot: szybko zmienny niebieski sygnał wejściowy oraz wygładzona czerwona krzywa wyjścia filtru FIR"><figcaption><p>Rys. 58. Filtracja sygnału zrealizowana wewnątrz RetractorDB</p></figcaption></figure>

Na Rys. 58 widzimy dwa wykresy nałożone na siebie. Ten bardziej zróżnicowany – na ekranie komputera widoczny jako niebieska linia zawierająca dużą zmienność – to wizualizacja sygnału wejściowego: dane pobrane z generatora liczb pseudolosowych z częstotliwością 50 próbek na sekundę. Drugi wykres – prezentowany w kolorze czerwonym, bardziej łagodny – to dane przefiltrowane opracowanym filtrem sygnałowym, którego pasmo przepustowe zostało ograniczone do 0–2 Hz (niskich częstotliwości), a pasmo 5–25 Hz zostało wytłumione. Obrazowo można powiedzieć, że wyizolowaliśmy linię melodyczną dla basów. Rys. 58 oraz Rys. 59 są poglądowymi zrzutami działania na żywo zapisanymi jeszcze ze starszym dzielnikiem `/25/1000`, dlatego krzywa przefiltrowana przebiega tam nieco wyżej niż średnia około 125 uzyskiwana z dzielnikiem `/32767` dla jednostajnych bajtów 0–255.

Należy pamiętać, że na ekranie komputera ten wykres przesuwa się w prawo bardzo szybko, prezentując obraz możliwości bieżącego przetwarzania danych realizowanych w systemie RetractorDB.

Zapis ekranu w trakcie realizacji procesu przetwarzania przedstawia Rys. 59:

<figure><img src="../assets/dsp-record (1).gif" width="75%" data-pdf-link="https://dokumentacja.retractordb.com/przyklady-zastosowan/implementacja-filtru-sygnalowego.html" alt="Animacja działania filtru FIR w czasie rzeczywistym w oknie gnuplot"><figcaption><p>Rys. 59. Animacja procesu filtracji sygnału w czasie rzeczywistym</p></figcaption></figure>

> **_NOTE:_** Opisana struktura planu ma regresję kompilacyjną w teście `dsp` (`it_dsp`) opisanym w [suplemencie o testach](https://dokumentacja.retractordb.com/testy/scenariusze-kompilacyjne.html). Test sprawdza wyłącznie wynik kompilacji (`xretractor -c`), nie uruchamia potoku ani nie weryfikuje stałości wektora współczynników; w rewizji silnika `3802afbb` katalog testu oraz `examples/dsp/remex.m` zachowują jeszcze starszy wariant rzędu 25 (26 liczb) i dzielnik `/25/1000` (ich osobna aktualizacja w repozytorium silnika pozostaje rozdzielona od korekty książki).
