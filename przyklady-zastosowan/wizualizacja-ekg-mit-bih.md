# Wizualizacja EKG i Detekcja Arytmii - baza MIT-BIH

## Źródło danych - PhysioNet MIT-BIH Arrhythmia Database

Baza MIT-BIH Arrhythmia Database jest publicznie dostępnym zbiorem nagrań elektrokardiograficznych opublikowanym przez PhysioNet pod adresem:

```
https://physionet.org/content/mitdb/1.0.0/
```

Zawiera 48 półgodzinnych nagrań dwukanałowych zebranych od 47 pacjentów w Beth Israel Hospital w Bostonie w latach 1975–1979. Nagrania zostały manualnie zaadnotowane przez co najmniej dwóch niezależnych kardiologów i są szeroko stosowane w badaniach nad automatyczną detekcją arytmii.

### Rekord 205

Przykład korzysta z rekordu **205** - nagrania 59-letniego mężczyzny leczonego Digoksyną i Quinaglutem. Rekord zawiera przypadki częstoskurczu komorowego (VT) i jest często cytowany w literaturze jako trudny diagnostycznie ze względu na dwie morfologicznie odmienne formy dodatkowych pobudzeń komorowych (PVC).

Parametry nagrania:

| Parametr                  | Wartość                                             |
| ------------------------- | --------------------------------------------------- |
| Czas trwania              | ≈ 30 min                                            |
| Częstotliwość próbkowania | 360 Hz                                              |
| Liczba próbek             | 650 000                                             |
| Kanał 1 (MLII)            | Zmodyfikowane odprowadzenie kończynowe II           |
| Kanał 2 (V1)              | Odprowadzenie przedsercowe V1                       |
| Rozdzielczość             | 12 bitów, wzmocnienie 200 LSB/mV, punkt zerowy 1024 |

Wartości surowe przechowywane są jako liczby całkowite bez jednostek (tzw. wartości ADC). Przeliczenie na miliwolty:

\\[\text{mV} = \frac{\text{ADC} - 1024}{200}\\]

Zakres rzeczywistych wartości w pliku rec205 mieści się w przedziale 589–1315 (MLII) i 718–1106 (V1), co odpowiada amplitudzie sygnału w granicach ok. ±1,5 mV.

## Przygotowanie danych

Oryginalne pliki nagrania (`205.hea`, `205.dat`, `205.atr`) są dostarczane w formacie MIT-BIH i wymagają konwersji do formatu binarnego rozpoznawanego przez RetractorDB.

### Format MIT-BIH 212

Sygnał w pliku `205.dat` jest spakowany dwanaście-bitowo w formacie 212: każde trzy bajty przechowują dwie kolejne próbki obu kanałów według schematu:

```
[B0][B1][B2] → MLII = B0  | ((B1 & 0x0F) << 8)
               V1   = B2  | ((B1 >>  4)  << 8)
```

Wartości są 12-bitowe ze znakiem (zakres –2048..2047).

### Konwersja do formatu RetractorDB

Skrypt `examples/ecg/mitbih2rdb.py` czyta nagłówek `205.hea`, dekoduje pary próbek i zapisuje je jako rekordy `int32` little-endian do pliku `rec205`:

```
650 000 rekordów × 2 pola × 4 bajty = 5 200 000 bajtów
```

Jednocześnie skrypt generuje skrypt RQL odtwarzający sygnał (`rec205-replay.rql`). Plik deskryptora `rec205.desc` jest tworzony przez `build.sh`.

Całość przygotowania uruchamia się jednym poleceniem z katalogu głównego projektu:

```bash
bash examples/ecg/build.sh
```

Wynikiem są trzy pliki w katalogu `examples/ecg/rec205/`:

| Plik                | Generuje        | Opis                    |
| ------------------- | --------------- | ----------------------- |
| `rec205`            | `mitbih2rdb.py` | Dane binarne (int32 LE) |
| `rec205.desc`       | `build.sh`      | Deskryptor strumienia   |
| `rec205-replay.rql` | `mitbih2rdb.py` | Skrypt RQL odtwarzania  |

## Zapytanie RQL

Plik `rec205-replay.rql` definiuje dwa strumienie:

```rql
DECLARE MLII INTEGER, V1 INTEGER STREAM ecg, 1/360 BINFILE 'rec205'

SELECT ecg.MLII, ecg.V1 STREAM s205out FROM ecg VOLATILE
```

Klauzula `STREAM ecg, 1/360` określa interwał czasowy jednej próbki jako 1/360 s, co odpowiada rzeczywistej częstotliwości próbkowania 360 Hz. Słowo `BINFILE` (w deskryptorze `TYPE BINFILE`) powoduje, że plik `rec205` jest czytany jako surowe rekordy binarne, sekwencyjnie w pętli (po ostatniej próbce odczyt wraca do początku), co umożliwia ciągłe odtwarzanie nagrania.

Strumień wyjściowy `s205out` jest zadeklarowany jako `VOLATILE`, dlatego nie jest zapisywany na dysk - dane trafiają wyłącznie do procesu konsumenta (`xqry`).

## Wizualizacja na ekranie

Do wyświetlenia wykresu w czasie rzeczywistym służy cel `ecg` w systemie budowania. Uruchamia on skrypt `scripts/xplot.sh`, który startuje `xretractor` w tle, a następnie przepuszcza strumień danych przez `xqry` do `gnuplot`.

```bash
# z katalogu build/Debug
ninja ecg
```

Wywołanie rozwijane przez CMake (`src/CMakeLists.txt`, katalog roboczy `examples/ecg/rec205`, zmienne `RDB_NAMESPACE=ecg_replay`, `XRETRACTOR`, `XQRY`, zależności `ecg-clean xretractor xqry`):

```bash
../../../scripts/xplot.sh s205out rec205-replay.rql 720,560,1360 --gnuplot-rtl ecg_replay
```

Znaczenie parametrów:

| Parametr            | Znaczenie                                                                  |
| ------------------- | -------------------------------------------------------------------------- |
| `s205out`           | Nazwa strumienia wynikowego                                                |
| `rec205-replay.rql` | Plik zapytań (w katalogu roboczym `examples/ecg/rec205`)                   |
| `720`               | Szerokość okna danych (próbki widoczne jednocześnie)                       |
| `560,1360`          | Zakres osi Y (wartości ADC pasujące do rzeczywistego sygnału)              |
| `--gnuplot-rtl`     | Najnowsze próbki po prawej stronie, wykres przesuwa się od prawej do lewej |
| `ecg_replay`        | Nazwa instancji `xretractor` / `xqry` (opcjonalny piąty argument skryptu)  |

Opcja `--gnuplot-rtl` jest parametrem `xqry` powodującym odwrócenie osi X gnuplota (`set xrange [720:0]`). Efekt jest taki, że najświeższe próbki pojawiają się po prawej stronie okna, a starsze przesuwają się w lewo - analogicznie do klasycznego wydruku EKG na taśmie papierowej.

Jeśli piąty argument zostanie pominięty (np. przy ręcznym uruchomieniu `scripts/xplot.sh` z katalogu `examples/ecg/rec205`), skrypt wywodzi nazwę instancji z bieżącego katalogu roboczego (`rec205`) i przekazuje ją do wszystkich wywołań `xqry --server`. Cel CMake podaje własną nazwę (`ecg_replay`) oraz osobną przestrzeń `RDB_NAMESPACE=ecg_replay`, dzięki czemu cele wykresowe z tego samego katalogu mogą działać równocześnie bez przejęcia cudzej instancji; jeśli podana nazwa jest już zajęta, skrypt kończy się przed usunięciem katalogu wynikowego `temp/`.

<figure><img src="../assets/ecg_in_retractor.png" data-pdf-width="58%" alt="Widok okna gnuplot z przebiegiem EKG odtwarzanym w RetractorDB"><figcaption><p>Rys. 60. Widok okna gnuplot z odtwarzanym sygnałem EKG (rekord 205)</p></figcaption></figure>

Okno przedstawione na Rys. 60 prezentuje 720 próbek, czyli dokładnie 2 sekundy sygnału przy 360 Hz, co odpowiada typowej szerokości jednego paska EKG używanej w diagnostyce.

## Detekcja QRS i identyfikacja arytmii

### Kontekst - algorytm Pan-Tompkins

Detekcja zespołów QRS jest fundamentem automatycznej analizy EKG. Zespół QRS reprezentuje depolaryzację komór serca i odpowiada każdemu uderzeniu serca widocznemu jako ostry pik w sygnale. Znając położenia QRS w czasie, można wyliczyć interwały RR, a na ich podstawie rozpoznać podstawowe zaburzenia rytmu:

| Miara pochodna od QRS | Zastosowanie                                      |
| --------------------- | ------------------------------------------------- |
| Interwały RR          | Częstotliwość akcji serca (HR), VT, bradykardia   |
| Zmienność RR (HRV)    | Autonomiczny układ nerwowy, przewidywanie zdarzeń |
| Morfologia QRS        | Rozróżnienie PVC od normalnego rytmu, APC         |
| Czas trwania QRS      | Blok odnogi pęczka Hisa (BBB)                     |

Algorytm Pan-Tompkins (1985) jest klasycznym, pięcioetapowym potokowym algorytmem cyfrowego przetwarzania sygnałów realizowanym za pomocą filtrów FIR. RetractorDB implementuje go bezpośrednio jako strumień zapytań RQL, bez specjalistycznych bibliotek DSP.

### Generowanie filtrów sygnałowych (coef)

Algorytm wymaga dwóch zestawów współczynników FIR, przechowywanych jako pliki tekstowe (`bp_coef.txt`, `d_coef.txt`). Generowane są jednorazowo skryptami Pythona przed uruchomieniem detekcji.

#### Filtr pasmowoprzepustowy - `gen_bp_coef.py`

Krok 1 algorytmu wywodzi współczynniki filtru FIR ze wzoru na filtr pasmowoprzepustowy 5–15 Hz przy fs = 360 Hz, aby wytłumić zakłócenia wysokoczęstotliwościowe (szumy mięśniowe, zakłócenia sieciowe) przy zachowaniu energii zespołów QRS.

Metoda projektowania to **okienkowy sinc** (windowed sinc):

```
h_bp[n] = (h_lp2[n] − h_lp1[n]) · w[n]
```

gdzie:

* `h_lp[n] = 2·fc·sinc(2·fc·(n−M))` - idealny filtr dolnoprzepustowy ze znormalizowaną funkcją `sinc(x) = sin(πx)/(πx)` (`sinc(0) = 1`)
* `w[n] = 0,54 − 0,46·cos(2πn/(N−1))` - okno Hamminga tłumiące efekty Gibbsa
* `M = (N−1)/2 = 12` - punkt centralny filtru (opóźnienie grupowe = 12 próbek, tj. 33,3 ms przy 360 Hz)

Parametry:

| Parametr                | Wartość                      |
| ----------------------- | ---------------------------- |
| Długość filtru N        | 25 współczynników            |
| Dolna f. graniczna fc₁  | 5 Hz (znorm. 5/360)          |
| Górna f. graniczna fc₂  | 15 Hz (znorm. 15/360)        |
| Skala całkowitoliczbowa | ×1000 (dzielona /1000 w RQL) |

Uruchomienie skryptu:

```bash
cd examples/ecg/rec205
python3 gen_bp_coef.py
# Zapisano 25 wspolczynnikow do .../examples/ecg/rec205/bp_coef.txt
# Wspolczynniki: [-2, -2, -1, 0, 3, 8, 14, 23, 32, 41, 49, 54, 56, 54, 49, 41, 32, 23, 14, 8, 3, 0, -1, -2, -2]
# Suma (wzmocnienie DC): 494 / 1000 = 0.4940
```

Wygenerowany plik jest identyczny z `examples/ecg/rec205/bp_coef.txt` oraz `test/IntegrationTest/ecg_qrs/bp_coef.txt`. Współczynniki są symetryczne względem centrum (`n = 12`), co potwierdza fazę liniową filtru i stałe opóźnienie grupowe 12 próbek, bez zniekształceń fazowych morfologii QRS.

Zwróć uwagę na rzeczywistą charakterystykę amplitudową tego krótkiego filtru przy `N = 25` i `fs = 360 Hz`: okno trwa jedynie `25/360 ≈ 69,4 ms`, czyli znacznie krócej niż jeden okres częstotliwości 5 Hz (`72` próbki). Obcięcie różnicy `h_lp2 − h_lp1` do 25 próbek z oknem Hamminga zostawia w oknie przede wszystkim dodatni listek główny o sumie całkowitej 494 (`0,4927` przed zaokrągleniem). Sam etap 1 ma więc maksimum wzmocnienia dla składowej stałej (`0 Hz`: `494/1000 = 0,494`, czyli `−6,13 dB`) i działa jak filtr **dolnoprzepustowy**: przy `5 Hz` daje `0,478` (`−6,42 dB`), przy `10 Hz` `0,428` (`−7,37 dB`), przy `15 Hz` `0,350` (`−9,13 dB`, spadek o `3,0 dB` względem DC), przy `30 Hz` `0,073` (`−22,7 dB`), a od `40 Hz` wzwyż nie przekracza `0,0046` (`≤ −46,8 dB`; dla `50 Hz` jest to `0,0033` / `−49,5 dB`, dla `60 Hz` `0,0020` / `−54,0 dB`). Krok 1 skutecznie tłumi zatem szumy wysokoczęstotliwościowe, lecz nie usuwa jeszcze składowej stałej ani wolnego dryftu linii bazowej - te zostają wyzerowane dopiero przez filtr różniczkujący w kroku 2.

#### Filtr różniczkujący - `gen_d_coef.py`

Krok 2 algorytmu stosuje filtr podkreślający strome zbocza QRS. Pan i Tompkins zaproponowali 5-punktowy estymator pochodnej:

```
y[n] = (1/8T) · (−x[n−4] − 2·x[n−3] + 2·x[n−1] + x[n])
```

Współczynniki (zapisane w `d_coef.txt` w kolejności od najstarszej do najnowszej próbki):

```
h = [−1, −2, 0, 2, 1]
```

Właściwości filtru przy fs = 360 Hz:

| Właściwość                               | Wartość                                                                           |
| ---------------------------------------- | --------------------------------------------------------------------------------- |
| Suma współczynników                      | 0 (zerowe wzmocnienie DC - eliminuje offset przepuszczony przez krok 1)           |
| Charakterystyka samego kroku 2 (`d_coef`) | rośnie w przybliżeniu liniowo w paśmie QRS (`10 Hz`: 1,38; `15 Hz`: 2,04; `25 Hz`: 3,22), maksimum 5,20 dla `60 Hz` |
| Kaskada kroków 1 i 2 (`bp_coef/1000 * d`) | `0` dla DC, maksimum `0,716` przy `16,1 Hz`, pasmo `−3 dB`: `8,2–24,6 Hz`, dla `≥ 40 Hz` ≤ `0,021` (`≤ −30,8 dB` wzgl. maksimum) |
| Czynnik skali (1/8T)                     | 360/8 = 45 Hz (pomijany - nie wpływa na relatywne progi detekcji)                 |

```bash
cd examples/ecg/rec205
python3 gen_d_coef.py
# Zapisano 5 wspolczynnikow do .../examples/ecg/rec205/d_coef.txt
# Wspolczynniki: [-1, -2, 0, 2, 1]
# Suma (wzmocnienie DC): 0  (powinno byc 0)
```

Wygenerowany plik jest identyczny z `examples/ecg/rec205/d_coef.txt` oraz `test/IntegrationTest/ecg_qrs/d_coef.txt`. Dopiero złożenie kroków 1 i 2 tworzy efektywną filtrację pasmowoprzepustową pasma QRS (`8,2–24,6 Hz` przy `−3 dB` i zerowym wzmocnieniu DC). W samym RQL okno `bp_out@(1,5)` umieszcza najnowszą próbkę pod indeksem `0`, a najstarszą pod `4`, więc iloczyn `bp_out[_]*df[_]` odwraca znak pochodnej względem wzoru wyżej; nie wpływa to na dalszy przebieg potoku, ponieważ krok 3 natychmiast podnosi `d_out[0]` do kwadratu (`(−d)² = d²`).

### Implementacja potoku w RQL - `rec205-detect.rql`

Plik `rec205-detect.rql` wczytuje oba kanały EKG (`MLII` i `V1`), prowadzi pięcioetapowy potok Pan-Tompkins nad kanałem `MLII` i zestawia wynik detekcji z oboma surowymi kanałami w strumieniu `detect_out`:

```rql
# Okna wydzielone automatycznie z FROM mają pozostać w pamięci
SUBSTRAT 'memory'

DECLARE MLII INTEGER, V1 INTEGER STREAM ecg, 1/360 BINFILE 'rec205'
DECLARE bp_coef INTEGER[25] STREAM bpf, 1 TEXTFILE 'bp_coef.txt' LOOP
DECLARE d_coef INTEGER[5]   STREAM df,  1 TEXTFILE 'd_coef.txt' LOOP

# Wyodrębnienie kanałów
SELECT ecg.MLII            STREAM mlii    FROM ecg VOLATILE
SELECT ecg.V1              STREAM v1      FROM ecg VOLATILE

# 1. Filtr pasmowoprzepustowy (5-15 Hz) - splot FIR 25-tap
SELECT mlii[_]*bpf[_]      STREAM bp_acc  FROM mlii@(1,25)+bpf VOLATILE
SELECT int(bp_acc[0]/1000) STREAM bp_out  FROM SUMC(bp_acc) VOLATILE

# 2. Różniczkowanie - splot FIR 5-tap
SELECT bp_out[_]*df[_]     STREAM d_acc   FROM bp_out@(1,5)+df VOLATILE
SELECT int(d_acc[0])       STREAM d_out   FROM SUMC(d_acc) VOLATILE

# 3. Kwadrat i skalowanie /1000 (kolejność działań: (d_out[0]^2)/1000)
SELECT d_out[0]^2/1000     STREAM sq_out  FROM d_out VOLATILE

# 4. Całkowanie ruchome 30 próbek (~83 ms)
SELECT int(sq_out[0])      STREAM mwi     FROM AVG(sq_out@(1,30)) VOLATILE

# 5. Próg adaptacyjny - 2× średnia ruchoma 180 próbek (0,5 s)
SELECT int(mwi[0])         STREAM mwi_thr FROM AVG(mwi@(1,180)) VOLATILE

# Wyjście: MLII wycentrowane, V1 wycentrowane, sygnał detekcji ×5
SELECT mlii[0]-900, v1[0]-900, (mwi[0]-mwi_thr[0]*2)*5 \
STREAM detect_out FROM mlii+v1+mwi+mwi_thr VOLATILE
```

#### Uzasadnienie parametrów

Operator `@(1,25)` tworzy ruchome okno 25 próbek bezpośrednio w `FROM`. Indeks `mlii[_]` rozwija się zgodnie z 25 slotami, które to okno wnosi do rekordu wejściowego, a `SUMC` sumuje iloczyny z `bpf[_]`. W ten sposób splot dyskretny nie wymaga osobnego zapytania `mlii_win`. Ten sam zapis tworzy pięcioelementowy splot różniczkujący - patrz rozdział [Przetwarzanie symbolu \_](../kompilacja-zapytan/przetwarzanie-symbolu-_.md).

Kompilator wydziela okna i reduktory z rozbudowanej klauzuli `FROM` jako własne substraty. `VOLATILE` dotyczy strumienia nazwanego w danym `SELECT`, nie tych automatycznych węzłów. Dyrektywa `SUBSTRAT 'memory'` utrzymuje cały potok pośredni w pamięci; bez niej wygenerowane okna korzystałyby z domyślnego składowania dyskowego.

Pliki współczynników mają po jednym rekordzie. `LOOP` czyta je od nowa także przy `xretractor -u`, więc przebieg kończy się na końcu nagrania, a nie po pierwszym okresie strumieni `bpf` i `df` - patrz [Opcje odczytu](../konstrukcja-jezyka-zapytan/polecenie-declare-opcje-odczytu.md#loop).

Dzielenie `bp_acc[0]/1000` w kroku 1 kompensuje skalę całkowitoliczbową współczynników filtru. W kroku 3 wyrażenie `d_out[0]^2/1000` jest obliczane jako `(d_out[0]^2)/1000`, ponieważ operator `^` wiąże mocniej niż `/` (kompilator emituje `POWER` przed `DIVIDE`). Późniejsze dzielenie przez 1000 **nie chroni samego potęgowania przed przepełnieniem `int32`**: dla `INTEGER` kontrola zakresu (`src/retractor/lib/expressionEvaluator.cpp`, test `int_overflow_returns_null` w `ut_expeval`) sprawdza wynik każdego operatora osobno, więc `v^2/1000` daje `2147395` dla `v = ±46340` (`46340^2 = 2 147 395 600 ≤ 2 147 483 647`), ale `NULL` już dla `v = ±46341` (`46341^2 = 2 147 488 281 > INT_MAX`), a `NULL / 1000` pozostaje `NULL`. W całym 650-tysięcznym nagraniu 205 `d_out` mieści się jednak w przedziale od −117 do 158 (`d_out[0]^2 ≤ 24 964`), daleko poniżej progu przepełnienia; dzielenie `/1000` skaluje więc wynik *po* potęgowaniu do małych liczb (`sq_out` w 0..24, `mwi` w 0..6, `mwi_thr` w 0..1), ułatwiając dalsze uśrednianie i wizualizację (dla sygnałów o znacznie większych amplitudach uniknięcie przepełnienia kwadratu wymagałoby przeskalowania przed potęgowaniem albo konwersji do `DOUBLE`).

Potok liczy w arytmetyce całkowitej, dlatego każdy wynik reduktora wraca do `INTEGER` jawnym `int(...)` (skrót `to_integer`). `SUMC` i `AVG` nad polem `INTEGER` dają `RATIONAL` (`boost::rational<int>`). W bieżącym silniku arytmetyka `RATIONAL` jest sprawdzana pod kątem przepełnienia (`src/retractor/lib/expressionEvaluator.cpp`, `checkedArith.hpp`, test `rational_overflow_returns_null` w `ut_expeval`): gdy skrócony licznik lub mianownik przestaje mieścić się w 32-bitowym `int`, wynik nie zawija się już po cichu jak w starszych wersjach, lecz staje się `NULL` i propaguje dalej. Bez rzutowań `int(...)` mianowniki rosną w tym potoku od `1000` (`bp_out`, `d_out`) do `1 000 000 000` (`sq_out = d_out[0]^2/1000`), a już w `AVG(sq_out@(1,30))` przekraczają `INT_MAX`, zamieniając `mwi` (i w konsekwencji `detect_out`) w `NULL`. Szczegóły priorytetów i kontroli zakresu obu typów opisuje rozdział [Wyrażenia pól i funkcje skalarne](../konstrukcja-jezyka-zapytan/polecenie-select/wyrazenia-pol-i-funkcje-skalarne.md) (plik `examples/ecg/rec205/rec205-detect.rql` w rewizji `3802afbb` wykonuje identyczne polecenia RQL, zachowując jeszcze starsze komentarze o przepełnieniu).

Wyrażenie wyjściowe `(mwi[0]-mwi_thr[0]*2)*5` implementuje próg adaptacyjny: wartość jest dodatnia tylko wówczas, gdy obwiednia `mwi` przekracza dwukrotność bieżącej średniej ruchomej `mwi_thr`. Mnożnik `×5` powiększa amplitudę sygnału detekcji na wykresie względem surowych kanałów EKG.

### Uruchomienie - ninja ecg-detect-qrs

Proces uruchamia się jedną komendą z katalogu `build/Debug`:

```bash
cd build/Debug
ninja ecg-detect-qrs
```

Cel `ecg-detect-qrs` w `src/CMakeLists.txt` zależy od `ecg-clean xretractor xqry`, pracuje w katalogu roboczym `examples/ecg/rec205` (gdzie znajdują się `rec205`, `bp_coef.txt`, `d_coef.txt` i `rec205-detect.rql`), ustawia zmienne środowiska `RDB_NAMESPACE=ecg_detect_qrs`, `XRETRACTOR` oraz `XQRY` (wskazujące zbudowane programy z drzewa kompilacji) i rozwija się do polecenia:

```bash
../../../scripts/xplot.sh detect_out rec205-detect.rql 720,-50,400 --gnuplot-rtl ecg_detect_qrs
```

Znaczenie parametrów:

| Parametr            | Znaczenie                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| `detect_out`        | Nazwa strumienia wynikowego (3 pola: `detect_out_0..2`, w legendzie gnuplot `[detect-out-0]`..`[detect-out-2]`) |
| `rec205-detect.rql` | Plik zapytań z powyższym potokiem (w katalogu roboczym `examples/ecg/rec205`)                                  |
| `720`               | Szerokość okna: 720 próbek = 2 sekundy przy 360 Hz                                                            |
| `-50,400`           | Zakres osi Y w jednostkach ADC (obejmuje początkowe przebiegi MLII, V1 i impulsy detekcji z większą rozdzielczością pionową; głębsze wychylenia w dalszej części nagrania 205 sięgają −311 w `mlii-900` i −182 w `v1-900`) |
| `--gnuplot-rtl`     | Najnowsze próbki po prawej stronie (`set xrange [720:0]`, przesuw od prawej do lewej)                         |
| `ecg_detect_qrs`    | Piąty argument `scripts/xplot.sh`: jawna nazwa instancji `xretractor --name` i `xqry --server`                |

Skrypt `scripts/xplot.sh` sprawdza najpierw kompilację (`xretractor rec205-detect.rql -c -r`), dostępność `gnuplot` oraz to, czy instancja `ecg_detect_qrs` nie jest już uruchomiona (`xqry --server ecg_detect_qrs -l`, przed usunięciem katalogu `temp/`). Następnie uruchamia w tle `xretractor rec205-detect.rql --name ecg_detect_qrs -k -r`, czeka na gotowość własnej instancji i łączy `xqry --server ecg_detect_qrs -s detect_out -p 720,-50,400 --gnuplot-rtl` przez potok FIFO z `gnuplot`; zamknięcie okna lub zakończenie jednego z procesów sprząta pozostałe procesy potomne.

W skompilowanym planie `rec205-detect.rql` strumień `detect_out` ma parametry `tail=359` i `origin=236`, więc przez pierwsze 595 slotów (~1,65 s przy 360 Hz) `xqry` odbiera wartości `NULL` (wypisywane do gnuplota jako `NaN`), a pierwszy poprawny rekord odpowiada próbce `t = 236` nagrania `rec205`. Test integracyjny `it_ecg_qrs-run` (`test/IntegrationTest/ecg_qrs`) sprawdza pokrewny potok oparty na `rec205-qrs.rql` (strumień `qrs_out` z obwiednią `mwi*5` zamiast kanału `V1` oraz węzeł `bp_dec`, na 2000-próbkowym prefiksie `ecgdata`). Odtworzenie samego strumienia `detect_out` i kadrów gnuplota `720,-50,400` wymaga osobnego uruchomienia `rec205-detect.rql` (celem `ninja ecg-detect-qrs` albo parą `xretractor` + `xqry` w katalogu roboczym z plikami danych).

### Opis rysunku - okno gnuplot

<figure><img src="../assets/ninja-ecg-detect-qrs.png" data-pdf-width="58%" alt="Okno gnuplot detekcji QRS: MLII, V1 i sygnał detekcji na rekordzie 205 (zrzut historyczny z zakresem osi Y od −400 do 400)"><figcaption><p>Rys. 61. Poglądowe okno gnuplot dla strumienia <code>detect_out</code> (rekord 205 MIT-BIH, 720 próbek = 2 s, RTL; zrzut zapisany przy zakresie osi Y −400..400 sprzed zmiany celu <code>ninja ecg-detect-qrs</code> na <code>720,-50,400</code>)</p></figcaption></figure>

Na Rys. 61 widoczne są trzy sygnały odpowiadające trzem polom strumienia `detect_out` (przy drukowaniu legendy `xqry` zamienia znaki `_` w nazwach pól na `-`). Bieżący cel `ninja ecg-detect-qrs` rysuje te same trzy przebiegi z zawężonym zakresem osi Y od −50 do 400, co powiększa pionowo niskie impulsy detekcji i odcina pustą dolną połowę pokazaną na starszym zrzucie.

**\[detect-out-0] linia czerwona - surowe MLII przesunięte o 900 (`mlii[0]-900`)**

Surowy (niefiltrowany) sygnał EKG z odprowadzenia MLII przesunięty w dół o stałą 900 ADC; ponieważ linia bazowa nagrania 205 leży powyżej 900 (w widocznym wycinku około +25..+40, mediana całego nagrania wynosi 957, a nominalny punkt zerowy w nagłówku MIT-BIH to 1024), krzywa przebiega nieco nad osią zero. Na Rys. 61 widać trzy pełne ostre piki R w okolicach próbek 715, 477 i 237 (licząc od prawej krawędzi przy odwróconej osi X `[720:0]`) oraz czwarty pik wchodzący na prawej krawędzi (`x ≈ 0`). Wysokość pików sięga ok. 270–290 na skali wykresu (ok. 1170–1190 ADC, tj. ok. 240–260 ADC ≈ 1,2–1,3 mV ponad lokalną linię bazową). Filtracja pasmowa nie działa na tę krzywą - obejmuje wyłącznie gałąź detekcji prowadzącą do `[detect-out-2]`.

**\[detect-out-1] linia niebieska - surowe V1 przesunięte o 900 (`v1[0]-900`)**

Surowy sygnał z odprowadzenia V1 tego samego nagrania (lokalna linia bazowa ok. +10..+30, mediana nagrania 939). W chwilach odpowiadających pikom R na MLII odprowadzenie V1 wykazuje znacznie mniejsze, przeważnie ujemne wychylenie (do ok. −14..−32 na wykresie) z niewielkim dodatnim załamkiem tuż po nim (do ok. +45..+50). Jednoczesne wyświetlenie V1 stanowi kontekst pomocniczy do późniejszego różnicowania morfologii pobudzeń (np. PVC względem rytmu prawidłowego); sam plik `rec205-detect.rql` nie filtruje kanału V1.

**\[detect-out-2] linia zielona - sygnał detekcji QRS (`(mwi[0]-mwi_thr[0]*2)*5`)**

Sygnał wyniku potoku Pan-Tompkins. Wartość **dodatnia** oznacza przekroczenie dwukrotności bieżącej średniej ruchomej (`mwi > 2·mwi_thr`). Na Rys. 61 widoczne są trzy schodkowe impulsy dodatnie (wartości +5 i +10) przesunięte o ok. 9–10 próbek w prawo (ku późniejszym chwilom) względem kolejnych pików R w MLII i szerokie na ok. 31–38 próbek (~86–106 ms), co wynika z opóźnienia grupowego filtrów FIR (12 + 2 próbki) oraz przyczynowego uśredniania w 30-próbkowym oknie `mwi`. Między uderzeniami w tym fragmencie przebieg leży na 0 (po obcięciu całkowitym `int(...)` `mwi` przyjmuje tu wartości 0, 1, 2, a `mwi_thr` wynosi 0; w skali całego 650-tysięcznego nagrania `detect_out[2]` mieści się w przedziale od −10 do +30).

**Co wynika z samego wykresu, a co wymaga adnotacji nagrania**

Bezpośrednio z przebiegów na Rys. 61 można odczytać położenia pików i odstępy między kolejnymi zespołami QRS: pomiędzy widocznymi pikami R (oraz początkami zielonych impulsów) upływa ok. 237–241 próbek (~240 próbek), co przy próbkowaniu 360 Hz odpowiada:

```
RR ≈ 240 / 360 ≈ 0,67 s  →  HR ≈ 90 bpm
```

Sam strumień `detect_out` sygnalizuje wyłącznie przekroczenia progu obwiedni i pozwala oszacować częstość akcji serca - **nie rozstrzyga klasy pobudzenia ani rodzaju rytmu** (prawidłowy rytm zatokowy, PVC, APC, VT). Takie wnioski wymagają zestawienia indeksów próbek z adnotacjami kardiologów z pliku `205.atr` albo zbudowania osobnych etapów klasyfikacji (Rys. 62). Dla porządku: wycinek pokazany na Rys. 61 odpowiada początkowym uderzeniom nagrania 205 (piki R w okolicach próbek `229`, `466`, `707` i `945`), które w `205.atr` są zaadnotowane jako **prawidłowy rytm zatokowy** (`(N`, pobudzenia `N`, zakres 80–99 bpm). Sześć epizodów częstoskurczu komorowego (VT) opisanych w dokumentacji rekordu 205 występuje dopiero znacznie później w nagraniu (pierwszy od `04:58`, próbka `107 561`).

### Schemat przepływu procesu

Poniższy diagram (Rys. 62) pokazuje kompletny przepływ danych od surowego nagrania MIT-BIH do identyfikacji arytmii, ze wskazaniem miejsca, w którym RetractorDB realizuje algorytm Pan-Tompkins, oraz powiązania z klasycznymi metodami rozpoznawania arytmii:

<figure><img src="../assets/qrs_pipeline_arytmia.svg" alt="Schemat przepływu danych w procesie detekcji QRS i identyfikacji arytmii"><figcaption><p>Rys. 62. Przepływ danych - od nagrania MIT-BIH przez potok Pan-Tompkins w RQL do wizualizacji i identyfikacji arytmii</p></figcaption></figure>

Prawa gałąź diagramu - **Identyfikacja arytmii** - reprezentuje klasyczne metody analizy po detekcji QRS, które można zbudować jako kolejne zapytania RQL nadbudowane na strumieniu `detect_out`:

| Metoda           | Opis                                   | Powiązanie z QRS                |
| ---------------- | -------------------------------------- | ------------------------------- |
| Interwały RR     | Czas między kolejnymi QRS → HR         | bezpośrednio z pozycji detekcji |
| HRV (zmienność)  | Odchylenie standardowe RR              | statystyki strumienia RR        |
| Klasyfikacja PVC | Szerokość QRS > 120 ms, morfologia V1  | szerokość okna `mwi`            |
| Detekcja VT      | Sekwencja ≥ 3 PVC z HR > 100 bpm       | RULE na strumieniu HR+PVC       |
| Detekcja APC     | Wczesny, wąski QRS poprzedzający pauzę | morfologia MLII vs V1           |

RetractorDB udostępnia operatory `RULE` oraz reduktory okienkowe (`AVG`, `SUMC`), które umożliwiają implementację powyższych metod w tym samym języku zapytań RQL, bez wychodzenia poza środowisko systemu. Detekcja QRS jest pierwszym i niezbędnym etapem tej hierarchii.
