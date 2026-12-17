# Przegląd polskiej dokumentacji RetractorDB 0.1.15

Stan z 17 grudnia 2026 r. Przegląd obejmuje wszystkie 89 stron [spisu treści](SUMMARY.md), materiały dołączane z `regen/`, ilustracje i trzy formaty publikacji. Kontrola techniczna objęła całą książkę. Weryfikacja merytoryczna trwa. Poniżej są wyniki pierwszych prób, kolejność prac i lista stron do odbioru.

Podstawą jest polska książka `dac9520` oraz lokalny `retractordb/master` `3802afbb`. Tag wydania `v0.1.15` wskazuje `bc1a2929`. Jeśli instrukcja dla wydania różni się od zachowania bieżącej wersji, sprawdzić ją także na tym tagu. Ścieżki stron odnoszą się do tego repozytorium, a ścieżki kodu i testów do `retractordb`, o ile nie wskazano innego projektu. Numery wierszy dotyczą wersji wyjściowej.

## Kolejność prac

1. **Poprawić obliczenia i wyniki przykładów PL** (P1–P3). Zacząć od rozplotu, filtru FIR i EKG. Dla każdej zmiany zachować dane wejściowe, oczekiwany wynik i przykład ujawniający dotychczasowy błąd.
2. **Uzgodnić instrukcje PL z zachowaniem programów** (P4–P7). Sprawdzić te same polecenia w opisie języka, architekturze, instrukcji uruchamiania, CLI, API i diagnostyce. Przygotować osobne zmiany dla narzędzi i katalogu testów.
3. **Przejść po całej liście stron PL** (01–89), wraz ze stronami bez wykrytej dotąd usterki. Dla każdej porównać tekst, wzory, tabele, kod, dane, wyniki i ilustracje ze wskazanymi źródłami. Do rozstrzygania rozbieżności użyć najpierw implementacji i konfiguracji kompilacji, potem asercji testów. Oddzielić fakty historyczne, założenia modelu i zachowanie programu. Ujednolicić nazewnictwo, składnię, jednostki, pisownię i odwołania, zachowując autorski charakter narracji.
4. **Sprawdzić polską książkę po zmianach** (P8–P10). Odtworzyć materiały, sprawdzić nawigację, HTML, PDF i EPUB. Powtórzyć próby z pierwszego przeglądu. Warunki odbioru PL i ostatni etap prac znajdują się pod tabelą.

## Potwierdzone rozbieżności i sposób odbioru

### P1. Rozplot dla różnych interwałów (09, 10, 12, 13, 54)

**Stan wyjściowy w PL `dac9520`**

W [definicji](podstawy-matematyczne/algebra-regularnych-serii-czasowych.md#L55) argument opisano jako interwał odzyskiwanej składowej. Dla `C = A # B` odzyskanie A przez `&` wymaga interwału B, a odzyskanie B przez `%` wymaga interwału A. Zapisać warunek `argument > ΔC` i mianownik `argument − ΔC`. Wartość bezwzględna zaciera ograniczenie dziedziny.

Oba [skrypty rozplotu](podstawy-matematyczne/implementacja-programowa.md#L65) wywołują `hash(B, deltaB, A, deltaA)`, a wypisują `Hash(A,B)`. Po zmianie samego `deltaB` na `Fraction(1)` przy `deltaA = 1/2` pierwszy zwraca `[2, 'a', 4, 'b', 6, 'c']`, drugi `[1, 3, 5, 7, 9, 11]`. Uzgodnić kolejność argumentów, ilorazy interwałów oraz nazwy Div i Mod. Odtworzyć oba prefiksy długości sześciu i oba interwały dla par (1/2, 1/2), (1/2, 1) i (1, 1/2). Uwzględnić osobno czas dostępności wyniku.

Punktem odniesienia są `src/include/SOperations.hpp:68–101`, `src/retractor/lib/compiler.cpp:282–334`, `ProofOracle.deinterleave_inverts_interleave` i `it_deinterleave_roundtrip-run`. Ten ostatni sprawdza przypadek 1/16 i 1/8.

**Poprawka PL sprawdzona lokalnie 17 grudnia 2026 r.**

- Na stronach 09 i 10 uzgodniono dziedzinę i wzory z `SOperations.hpp` oraz `compiler.cpp` w `3802afbb`. Na stronie 10 sprawdzono także przypisanie pozycji do składowych według `Deinterleave.lean`, `ExactInvertibility.lean` i `test/proof_manifest.tsv`. Na stronie 12 skorygowano rachunek K i L dla `E = B # D`. Strona 54 podawała poprawny warunek. Dla obu operatorów kompilator odrzucił argument równy interwałowi źródła i krótszy od niego (kod 71), także dla interwału wyliczonego z przeplotu.
- Wszystkie pięć samodzielnych programów ze strony 13 odtworzyło wydruki łącznie z odstępami. Dla trzech par z P1, w podanej kolejności, `Div` zwrócił `[1, 2, 3, 4, 5, 6]` z interwałami 1/2, 1/2, 1 s, a `Mod` zwrócił `['a', 'b', 'c', 'd', 'e', 'f']` z interwałami 1/2, 1, 1/2 s. Sprawdzono także sumę i różnicę dla tych samych par.
- W próbie RQL według `test/IntegrationTest/deinterleave_roundtrip/query.rql` użyto dwóch strumieni `UINT` o wartościach 1–100 i 1001–1100. Dla każdej pary zmieniono oba interwały i odpowiednio argumenty rozplotów. `xretractor -c` potwierdził interwały i ogony z tabeli na stronie 13. Przy `-f -m 48` liczby rekordów (C, lewy rozplot, prawy rozplot) wyniosły (46, 22, 23), (33, 21, 11) i (34, 10, 22). Wszystkie wartości zgadzały się z oczekiwanymi prefiksami. Czasy w tabeli dotyczą osi czasu planu.
- Na stronach 09 i 12 uściślono także działanie różnicy. W `M = (A + B) - 1` dla A co 1 s o rekordach (1, 101), (2, 102), … i B co 1/2 s o wartościach 1001, 1002, … wynik zachowuje wszystkie trzy pola. Przy `-f -m 18` uzyskano 8 z 16 rekordów sumy, począwszy od (1, 101, 1001) i (2, 102, 1003). Interwał docelowy 1/4 s został odrzucony. Porównano z `Subtract`, `ProofOracle.rateDiff_table` i `ProofOracle.diff_recovers_sum`.
- Przeszły `proof_drift`, `it_provenance_guard` i `it_deinterleave_roundtrip-run` w Debug `8e5f8afc` oraz `ut_proofOracle`, `ut_soperations` i `ut_compiler` w Release `fc3c098b`. Nie przebudowywano Lean. Po budowie mdBook sprawdzono na czterech zmienionych stronach 44 odsyłacze lokalne, pięć bloków Pythona i 151 wzorów w MathJax 2.7.1. Pełny odbiór stron pozostaje otwarty.

### P2. Stałość współczynników FIR (70, 71, 88)

**Stan wyjściowy w PL `dac9520`**

W [przykładzie FIR](przyklady-zastosowan/implementacja-filtru-sygnalowego.md#L23) `remez(25, f, m)` oznacza rząd 25, czyli 26 współczynników według [dokumentacji funkcji remez](https://octave.sourceforge.io/signal/function/remez.html). Plik `test/IntegrationTest/dsp/filterremez.txt` zawiera 26 liczb. Przykład czyta po 25 i stosuje `@(1,25)`. Po zawinięciu pliku współczynniki zmieniają pozycję. W próbie z `-f -m 5` pola `filter[0], filter[1], filter[24]` dały kolejno `(-140, -661, -661)` i `(-140, -140, -488)`. Wynika to z odczytu kolejnych tokenów w `src/rdb/lib/facctxtsrc.cc`. Test `it_dsp` porównuje skompilowany plan, więc nie wykrywa przesunięcia.

Proponowany wariant zachowuje okno 25 i używa rzędu 24. Wygenerować od nowa jeden pełny rekord, podać komendę zapisu i sprawdzić zgodność liczby współczynników, szerokości pola oraz okna. Przeliczyć skalowanie `32767` i `/25/1000`, opisać wzmocnienie i poprawić zamienione w tekście osie wykresu. Porównać kilka okresów na deterministycznych próbkach z obliczeniem referencyjnym. Powtórzyć dla przykładu z `regen/filter.rql`. Powiązane zmiany w `examples/dsp/remex.m` i danych testu silnika rozpatrzyć osobno, bez ręcznego skracania wektora.

**Poprawka PL sprawdzona lokalnie 17 grudnia 2026 r.**

- W GNU Octave 11.3.0 z pakietem `signal` 1.4.7 odtworzono najpierw rząd 25 (26 liczb identycznych z `test/IntegrationTest/dsp/filterremez.txt`), a następnie wygenerowano rząd 24 (`filtord = 24`, `pkg load signal`): 25 symetrycznych współczynników o sumie zmiennoprzecinkowej `0,978684` i sumie całkowitej `sum(floor(b * 32767)) = 32059` (`sum(|c|) = 41835`). Na stronie 71 podano komendę zapisu przez `fopen`/`fprintf('%d\n', c)` oraz cały 25-elementowy rekord `filterremez.txt`. Zgodność wyjścia Octave z blokiem w książce potwierdzono bajtowo. Odtworzono rys. 56 (`assets/czestotliwosci.svg`) dla rzędu 24, poprawiono zamienione osie (odciętych = znormalizowana częstotliwość 0–1 odpowiadająca 0–25 Hz; rzędnych = wzmocnienie liniowe i w dB) oraz uzupełniono teksty `alt` wszystkich czterech rysunków strony 71.
- W `query.rql` (strona 71) oraz `regen/filter.rql` użyto kompletnego zapisu z `TEXTFILE`, `DEVICE` i dzielnikiem `/32767`, który przywraca projektowane wzmocnienie (DC `32059/32767 ≈ 0,9784`, pasmo 0–2 Hz: `0,978–1,021`, zaporowe 5–25 Hz: `≤ 0,0215`, tj. `−33,4 dB`; stałe wejście 100 daje 97, 200 daje 195). Przeliczono i opisano dla porównania historyczny dzielnik `/25/1000` (`= /25000`, dodatkowe wzmocnienie `32767/25000 ≈ 1,311`, DC `32059/25000 ≈ 1,282`, stałe 100 daje 128, 200 daje 256 powyżej skali 0–255), zachowany jeszcze w `test/IntegrationTest/dsp/query.rql` oraz na poglądowych zrzutach rys. 58 i 59. Potwierdzono w `xtrdb` postać ułamków `RATIONAL` bez `int(...)` (`3205900/32767` vs `32059/250`) oraz obsługę `-p 50:256` w `src/qry/qryLauncher.cpp:292–302`.
- Odtworzono stary błąd na 26 liczbach z `test/IntegrationTest/dsp/filterremez.txt` (`filter[0,1,12,24]` przesuwało się kolejno: `(-140,-661,4529,-661)`, `(-140,-140,4202,-488)`, `(-661,-140,3597,-596)`, `(-488,-661,2803,-460)`). Dla nowego 25-elementowego rekordu na deterministycznych danych wejściowych `BINFILE` (350 próbek: sygnał 1 Hz + 10 Hz na DC 128, odcinki stałe 100 i 200 oraz impuls 255) sprawdzono zarówno wyekstrahowany `query.rql`, jak i `regen/filter.rql` w `xretractor` (kompilacja Debug `8e5f8afc`): przez 6 pełnych odczytów `filter` (7 okresów po 50 próbek) wszystkie 25 współczynników pozostało stałe, a wszystkie 276 rekordów `accRow` i `outputAll` przy `-f -m 350` (oraz 277 rekordów przy `-f -u` z `LOOP` na `filter`, podczas gdy brak `LOOP` z `-u` kończył plan na 0 rekordach) zgodziło się bez rozbieżności z niezależnym obliczeniem referencyjnym w Pythonie, włącznie z symetryczną odpowiedzią impulsową i obcięciem `int(...)` w stronę zera dla liczb ujemnych.
- Zaktualizowano `regen/filter.rql` i odtworzono rys. 57 (`assets/zaleznosc_strumieni_filtr_sygnalowy.svg`; węzeł `source` ma teraz kolor `PaleGreen` dla `DEVICE`), potwierdzając bajtową zgodność planów `-c`, DOT i SVG między stroną 71, `regen/filter.rql` i `assets/`. Na stronie 70 doprecyzowano zależności i kroki przykładu FIR, a na stronie 88 (wiersz `dsp`) rozgraniczono kompilacyjny zakres `it_dsp` od bieżącego przykładu w książce. Plików `examples/dsp/remex.m` i `test/IntegrationTest/dsp/*` w repozytorium silnika nie zmieniano (osobna zmiana bez ręcznego skracania wektora).
- Przeszły `it_provenance_guard`, `it_dsp` i `it_namespace_pool-cleanup` w Debug (`3/3`), `scripts/unwrap_paragraphs.py --check` (`0` plików), `inspect_text.py --json` (czyste dla zmienionych plików) oraz próbna budowa mdBook z kopii źródeł (3 zmienione strony, 100 lokalnych odsyłaczy i kotwic oraz 4 obrazy bez błędów). Pełny odbiór stron pozostaje otwarty.

### P3. Wyniki generatora, arytmetyka i wykres EKG (20, 70, 72)

**Stan wyjściowy w PL `dac9520`**

- [Opis filtru](przyklady-zastosowan/wizualizacja-ekg-mit-bih.md#L169) podaje sumę 5. Program `examples/ecg/rec205/gen_bp_coef.py` zwrócił 25 wartości o sumie 494 i wzmocnieniu DC `494/1000 = 0,494`. Plik jest identyczny z danymi przykładu i `test/IntegrationTest/ecg_qrs/bp_coef.txt`. Dla `gen_d_coef.py` potwierdzono pięć wartości i sumę 0. Poprawić wydruk i opis, ponownie sprawdzić charakterystykę.
- Wiersze 230 i 252 błędnie sugerują, że dzielenie przez 1000 po potęgowaniu chroni przed przepełnieniem. Wiersz 254 pomija obsługę przepełnienia liczb wymiernych. Dla `INTEGER` wyrażenie `v^2/1000` daje 2147395 przy 46340 i `NULL` przy 46341. Opisać kolejność działań i kontrolę zakresu także dla `RATIONAL`. Źródłami są `src/retractor/lib/expressionEvaluator.cpp` i testy `int_overflow_returns_null` oraz `rational_overflow_returns_null` w `ut_expeval`.
- Wiersze 270 i 280 podają `720,-400,400`. Cel `ecg-detect-qrs` w `src/CMakeLists.txt:110–117` przekazuje `720,-50,400` oraz nazwę `ecg_detect_qrs`. Sprawdzić parametry, katalog roboczy i podpis rys. 61 razem z `scripts/xplot.sh`. Test `it_ecg_qrs-run` sprawdza pokrewny potok, a odtworzenie wykresu `detect_out` wymaga osobnej próby. Oddzielić opis uzyskanego sygnału od wniosków wymagających porównania z adnotacjami nagrania.

**Poprawka PL sprawdzona lokalnie 17 grudnia 2026 r.**

- Uruchomiono kopie `examples/ecg/rec205/gen_bp_coef.py` i `gen_d_coef.py` w katalogu tymczasowym: potwierdzono bajtową zgodność `bp_coef.txt` (25 współczynników, suma `494`, wzmocnienie DC `494/1000 = 0,4940`) oraz `d_coef.txt` (`[-1, -2, 0, 2, 1]`, suma `0`) z `examples/ecg/rec205/` i `test/IntegrationTest/ecg_qrs/`. Na stronie 72 poprawiono oba wydruki i charakterystykę częstotliwościową przy `fs = 360 Hz`: sam krótki filtr 25-współczynnikowy (`69,4 ms` wobec okresu 5 Hz = 72 próbki) ma maksimum w DC (`0,494`, `−6,13 dB`), punkt `−3 dB` wzgl. DC przy `15,0 Hz` (`0,350`) i tłumienie `≤ −46,8 dB` od `40 Hz` (`50 Hz`: `−49,5 dB`, `60 Hz`: `−54,0 dB`), działając dolnoprzepustowo; dopiero kaskada z różniczkowaniem kroku 2 (maksimum samego `d_coef` w `60 Hz`: `5,20`) zeruje DC i tworzy pasmo przepustowe `8,2–24,6 Hz` (`−3 dB`, maksimum `0,716` w `16,1 Hz`, `≤ −30,8 dB` od `40 Hz`). Doprecyzowano też kolejność slotów okna `bp_out@(1,5)` (odwrócenie znaku pochodnej znoszone w kroku 3 przez kwadrat) oraz odtworzono `examples/ecg/build.sh` (`rec205` i `rec205.desc` bajtowo identyczne z repozytorium).
- Na stronach 20 i 72 opisano kolejność działań (`^` przed `/`) i kontrolę zakresu `INTEGER` oraz `RATIONAL` na podstawie `src/retractor/lib/expressionEvaluator.cpp`, `checkedArith.hpp` oraz `ut_expeval` (`int_overflow_returns_null`, `rational_overflow_returns_null`). W próbie `xretractor` (kompilacja Debug `8e5f8afc`) potwierdzono dla `INTEGER` kolejność `POWER` przed `DIVIDE` oraz wyniki `v^2/1000`: `2147395` dla `±46340` i `NULL` dla `±46341`. Dla potoku EKG bez rzutowań `int(...)` potwierdzono w `xretractor` wzrost mianowników `RATIONAL` (`bp_out`: `/1000`, `d_out`: `/1000`, `sq_out`: `/1000000000`) i przepełnienie `AVG(sq_out@(1,30))` dające `NULL` w `mwi`. Dla całego 650-tysięcznego nagrania `rec205` zweryfikowano (z 100% zgodnością bajtową referencji wobec `xretractor` na 5000 cyklach / 4404 rekordach `detect_out`), że `d_out` mieści się w `−117..158` (`d_out^2 ≤ 24 964`), więc `/1000` skaluje wynik po potęgowaniu (`sq_out` w `0..24`, `mwi` w `0..6`, `mwi_thr` w `0..1`, `detect_out[2]` w `−10..+30`). Plików w `examples/ecg/rec205/` nie zmieniano (komentarze w `rec205-detect.rql` do osobnej korekty w repozytorium silnika).
- Na stronie 72 uzgodniono cele `ecg` i `ecg-detect-qrs` z `src/CMakeLists.txt:89–117` i `scripts/xplot.sh` (`720,-50,400`, `RDB_NAMESPACE`, piąty argument `ecg_replay` / `ecg_detect_qrs`, katalog roboczy `examples/ecg/rec205`, `DEPENDS ecg-clean xretractor xqry`), podano parametry planu (`detect_out(1/360) tail=359 origin=236`, 595 początkowych slotów `NaN`), rozgraniczono zakres testu `it_ecg_qrs-run` od osobnej próby `detect_out` i odtworzono żywe kadry `xqry --server ... -s detect_out -p 720,-50,400 --gnuplot-rtl` (w tym nagłówki gnuplot, legendy `[detect-out-0..2]` i wartości sygnałów). Poprawiono podpis, tekst `alt` i opis rys. 61 (zrzut historyczny dla `−400..400`; `[detect-out-0]` to surowe `mlii[0]-900` z trzema pełnymi pikami R przy `x ≈ 715, 477, 237` i czwartym przy `x ≈ 0`; opóźnione impulsy zielone `+5/+10` o szerokości `31–38` próbek; `RR ≈ 237–241` próbek ≈ `0,67 s` → `HR ≈ 90 bpm`), oddzielając obserwację wykresu od klasyfikacji wymagającej `205.atr` (w adnotacjach ten początkowy fragment to prawidłowy rytm zatokowy `(N`, a pierwszy epizod VT zaczyna się w `04:58`, próbka `107 561`). Na stronie 70 poprawiono opis przykładu EKG (plik binarny `BINFILE` zamiast tekstowego, zakres potoku nad `MLII`, zależności i oddzielenie detekcji od klasyfikacji arytmii).
- Przeszły `it_provenance_guard`, `it_ecg_qrs-run` i `it_namespace_pool-cleanup` w Debug (`3/3`), `ut_expeval` w Release `fc3c098b` (w tym `int_overflow_returns_null` i `rational_overflow_returns_null`), `test/doc_drift_scalar_functions.py` (`ZGODNY: 21 funkcji`), porównanie planów `-c` obu bloków RQL ze strony 72 z `rec205-replay.rql` i `rec205-detect.rql`, `scripts/unwrap_paragraphs.py --check` (`0` plików), `inspect_text.py` (`Suspicious: 0` dla wszystkich zmienionych plików) oraz próbna budowa mdBook z kopii źródeł (3 zmienione strony, 43 lokalne odsyłacze i kotwice oraz 3 obrazy bez błędów). Pełny odbiór stron pozostaje otwarty.

### P4. Zapis dyrektyw w pliku RQL (32, 35, 36, 48, 77, 81, 82)

**Stan wyjściowy w PL `dac9520`**

[Opis wejścia kompilatora](kompilacja-zapytan/README.md#L13) pokazuje `:STORAGE`. W próbie `xretractor -c` odrzucił dwukropek na początku wiersza. Wersja `STORAGE 'temp'` przeszła, a w wydruku pojawiło się `:STORAGE`. Rozróżnić zapis wejściowy i identyfikator w planie we wszystkich sześciu plikach z `:STORAGE`, `:SUBSTRAT` lub `:ROTATION`. Zachować wierne wydruki. Sprawdzić `src/retractor/lib/RQL.g4:50`, `RQLParser.cpp:1619`, `test/UnitTest/test_compiler.cpp:2140–2148` i stronę 32.

**Poprawka PL sprawdzona lokalnie 17 grudnia 2026 r.**

- Zweryfikowano gramatykę i parser w `src/retractor/lib/RQL.g4:13,50,418–420,427,429,448–452`, `src/retractor/lib/RQLParser.cpp:1603–1651`, `src/retractor/lib/presenter.cpp:84–85,364–392`, `src/retractor/launcher.cpp:534,872–879`, `src/embed/engine.cc:120–124,146–152` oraz `test/UnitTest/test_compiler.cpp:2137–2149,5277–5307,5529–5573` (brak różnic tych plików między tagiem `v0.1.15` `bc1a2929` a `3802afbb`). W próbach `xretractor -c` (kompilacja Debug `8e5f8afc`) potwierdzono: `:STORAGE 'temp'` daje błąd składni (`extraneous input ':' expecting {SELECT, DECLARE, STORAGE, ROTATION, SUBSTRAT, RULE, DEFAULT, LET, VAR}`, kod `71`), natomiast zapis bez dwukropka (`STORAGE`, `SUBSTRAT`, `ROTATION`, `DEFAULT VOLATILE`, niezależnie od wielkości liter) przechodzi, a parser zapisuje dyrektywy w `qTree` pod wielkoliterowymi identyfikatorami z dwukropkiem (`:DEFAULT\tVOLATILE`, `:STORAGE\ttemp_folder/` z dopisanym końcowym `/`, `:SUBSTRAT\tmemory`, `:ROTATION\trotation_counter.txt`). Te identyfikatory pojawiają się w wydruku `-c` i `-c --csv`, a są pomijane w `-c -d` (DOT).
- Na stronie 32 rozdzielono zapis źródłowy RQL od wewnętrznych identyfikatorów planu (z bajtowo potwierdzonym wydrukiem `rasm` dla `xretractor -c`), doprecyzowano odrzucanie pustych wartości `''` i rodzajów źródeł tylko do odczytu (`device`, `binfile`, `textfile`, dawne `textsource`) w `SUBSTRAT`, kolejność dyrektyw (`STORAGE`/`SUBSTRAT`/`ROTATION` w dowolnym miejscu vs jednorazowe `DEFAULT VOLATILE` przed `DECLARE`, `SELECT` i `RULE`), pierwszeństwo `SUBSTRAT` nad `DEFAULT VOLATILE` niezależnie od kolejności w nagłówku oraz pierwszeństwo `STORAGE` nad `storage.dir` z TOML (wraz z walidacją `storage.dir` przy ładowaniu konfiguracji także dla `-c` i brakiem dopisywania go do wydruku `-c`).
- We wszystkich sześciu pozostałych plikach z `:STORAGE`, `:SUBSTRAT` lub `:ROTATION` rozdzielono zapis wejściowy RQL od identyfikatora w planie: na stronie 48 poprawiono opis wejścia `.rql`, kolejności (`DECLARE`/`SELECT` vs `RULE`, `LET`, `VAR`, `DEFAULT VOLATILE`) i reprezentacji dyrektyw w `qTree`; na stronie 77 oddzielono dyrektywę RQL `ROTATION` od jej identyfikatora planu `:ROTATION` w komunikacie `CompileError` silnika osadzonego; na stronach 35, 36, 81 i 82 zamieniono zapisy dyrektyw wejściowych na formy bez dwukropka (`STORAGE`, `SUBSTRAT`, `ROTATION`, a przy pełnym zestawie planu także `DEFAULT VOLATILE`). Przeszukanie całego repozytorium poza `book/` i planem przeglądu potwierdziło, że jedyne pozostałe wystąpienia `:STORAGE`, `:SUBSTRAT`, `:ROTATION` i `:DEFAULT` opisują wyłącznie identyfikatory planu lub dosłowny wydruk `xretractor -c`.
- Przeszły `it_provenance_guard`, `it_service_reset`, `it_adhoc_parse_error-run`, cztery warianty `it_config_storage_validation-*` i `it_namespace_pool-cleanup` w Debug, `ut_appConfig`, `ut_compiler`, `ut_embedEngine`, `ut_planSource` i `ut_presenter` w Release `fc3c098b` (`10/10`), oba bloki RQL ze strony 32 w `xretractor -c`, `scripts/unwrap_paragraphs.py --check` (`0` plików), `inspect_text.py` (`Suspicious: 0` dla wszystkich zmienionych plików) oraz próbna budowa mdBook z kopii źródeł (7 zmienionych stron, 114 lokalnych odsyłaczy i kotwic oraz 4 obrazy bez błędów). Pełny odbiór stron pozostaje otwarty.

### P5. Zakończenie odczytu i serializacja (05, 18, 65, 69, 77, 81, 88)

- [Tabela opcji i tryb wsadowy](zalaczniki/opcje-wywolania/xretractor.md#L66) (wiersze 66 i 120), [błędy wykonania](realizacja-zapytan/bledy-wykonania.md#L65) i [opis testu](zalaczniki/testy-integracyjne.md#L350) pomijają wyjątek `LOOP`. `-u` wymusza `ONESHOT` tylko na źródłach bez `LOOP`. Bez `-u` nadal działa jawne `ONESHOT`. Dopisać skutki dla planu z samymi zapętlonymi plikami, osobno opisać `DEVICE` i zachować dosłowny cytat pomocy z objaśnieniem. Za wzór przyjąć [opcje DECLARE](konstrukcja-jezyka-zapytan/polecenie-declare-opcje-odczytu.md#loop). W `src/retractor/lib/executorsm.cpp:496` i `executorsmAdHoc.cpp:179` oraz `src/embed/engine.cc:206` widać warunek `!isLoop`. Test `it_untileof_stop-run` daje po 3 rekordy na obu wyjściach bez `LOOP` i po 8 z `LOOP` na krótszym pliku.
- W [serializacji](realizacja-zapytan/ruchome-okno-danych-agse/przyklad-serializacji.md#L26) usunąć wymóg pustego wiersza. Podać `seq 0 9 | paste - - > data3.txt` jako polecenie tworzące plik. Przy `-f -m 24` wejścia bez końcowego LF, z jednym i dwoma LF dały identyczne 22 bajty `str3`. Porównać `src/rdb/lib/facctxtsrc.cc` i `TextSourceROTest.test_loop_to_beginning`.

### P6. Rozszerzenie VS Code i kolorowanie (74, 87)

[Instrukcja](zalaczniki/kolorowanie-skladni/README.md#L3) przypisuje wszystkie pliki katalogowi `scripts/` i podaje `npm run compile`. Oddzielić Vim i bat od repozytorium `rql-vscode`. W rewizji `1a66e25` w `package.json` jest tylko skrypt `test`. W czystej kopii `python3 build.py` utworzył `rql-0.1.0.vsix`. Poprawić również wzorzec nazwy paczki. Sprawdzić podświetlanie `LET`, `VAR`, `SET`, `?NAZWA`, `RATIONAL` i `1E5` na podstawie gramatyki, `scripts/.vim/syntax/rql.vim` i definicji bat. Rozdzielić instalację kolorowania i wymagania podglądu planu.

### P7. Zakres kontroli testów (74, 75, 88)

- [Procedura](zalaczniki/testy-integracyjne.md#L7) odsyła do usuniętego `test/CLAUDE.md`. Opisać porównanie programów z `PATH` z celami budowy oraz bieżących źródeł i bitów wykonywalności z manifestem z konfiguracji. Test może zmieniać kopie robocze. Źródła to `CONTRIBUTING.md`, `test/provenance_guard.py` oraz `it_provenance_guard`.
- Usunąć deklaracje wariantów Valgrinda w wierszach 345–346. Dla `slot_schedule` i `source_kinds` ich `CMakeLists.txt` i `ctest -N` pokazują tylko `-run`. Dodać zakres `nightly-sanitize` i wyłączenia `it_slot_schedule-run` oraz `it_packaging` według `scripts/test-ci.sh:603–609` i `.circleci/config.yml:672–687`.
- Uzgodnić zapowiedź „wszystkich testów” z faktycznym zakresem katalogu. Jest 157 katalogów z `CMakeLists.txt` w `test/IntegrationTest` i 122 różne odsyłacze do takich katalogów przez `tree/master`. Część scenariuszy jest opisana przy konkretnych rewizjach. Sprawdzić brakujące opisy po nazwach i asercjach. Oddzielić `test/Rql2svgTest`, testy API i wiązania Python od `test/IntegrationTest`.

### P8. Rysunki i nawigacja PL (01, 27, 45, 59, 71, 84)

- Odtworzyć rys. 29 i 57 z `regen/runtime-plan.rql` i `regen/filter.rql` po uzgodnieniu deklaracji ze stronami. W `assets/graf_plan_zapytania_2.svg` węzeł `core1` oraz w `assets/zaleznosc_strumieni_filtr_sygnalowy.svg` węzeł `source` mają kolor `Skyblue` przypisany `BINFILE`. Dla `DEVICE` program zwraca `PaleGreen`. Sprawdzono `src/retractor/lib/presenter.cpp:92–101` oraz `presenter.dot_colors_dependencies_and_optional_details_are_printed`. (Rys. 57 odtworzono już w P2 z `regen/filter.rql`; do odtworzenia pozostaje rys. 29.)
- W `pdf-link.js:5` przycisk polskiej książki kieruje do domeny angielskiej. Uzgodnić z odsyłaczem w `README.md:23` i przetestować także z podrozdziału. Na stronie 27 zastąpić „na stronie 24” odsyłaczem do składni `RULE`. Sprawdzić podpisy i 34 wystąpienia pustego `alt`, uwzględniając rolę każdej ilustracji.

- Podczas kontroli P1 w Chromium na stronach 09, 10, 12 i 13 skrypt `mermaid-init.js` zgłaszał błąd przy `addEventListener` w wierszu 25. mdbook-mermaid 0.17.0 szuka przycisku o identyfikatorze `ayu`, a mdBook 0.5.4 generuje `mdbook-theme-ayu`. Sprawdzić zmianę motywu na stronach z diagramami i sposób generowania skryptu.

### P9. Odsyłacze po scaleniu rozdziałów (01–89)

W plikach XHTML wewnątrz EPUB 446 z 1277 lokalnych odsyłaczy i odwołań do zasobów wskazuje pliki, których brakuje w archiwum. To 425 ścieżek do Markdown, 20 do katalogów i jedna do SVG. W PDF `pdfinfo -url` pokazuje m.in. `instalacja-systemu/running.md#standalone-plik-do-eof`. W `.github/workflows/deploy.yml` przed scaleniem rozwiązać ścieżki względem strony źródłowej, przypisać unikalne kotwice i przepisać cele wewnętrzne, również dla katalogów, numerów literatury i powtarzających się tytułów. Zachować adresy zewnętrzne. Po eksporcie sprawdzić istnienie każdego celu w archiwum i poprawność przejść w PDF.

### P10. Wzory i bloki kodu w eksporcie (09–13, 72 i pozostałe strony z przykładami)

Przy generowaniu EPUB Pandoc zgłosił 45 ostrzeżeń o wzorach i zostawił część jako tekst TeX. Próba z `--mathml` dała 276 elementów MathML i zero ostrzeżeń konwersji. Przed przyjęciem zmiany sprawdzić skład w czytniku, zwłaszcza podłogi, sufity, tablice i ułamki. Funkcja `demote_headings` w `.github/workflows/deploy.yml` zmienia też komentarze kodu, np. `# Okna wydzielone…` na `## Okna wydzielone…`. Ograniczyć zmianę poziomu do rzeczywistych nagłówków. Porównać treść bloków po rozwinięciu włączeń z treścią przed eksportem.

Po P1 wykonano próbny eksport stron 09–14. Sprawdzono w PDF wzory, przykład K i L oraz tabelę dostępności. W EPUB liczba ostrzeżeń o wzorach w tym wycinku spadła z 33 do 32. Próba z `--mathml` dała 241 elementów MathML bez ostrzeżeń konwersji. Sprawdzono strukturę ZIP i składnię XHTML, pozostaje ocena w czytniku.

## Co już sprawdzono przed poprawkami

- Zbudowano lokalną kopię źródeł bez katalogów `.git` i `book/`. mdBook 0.5.4 i mdbook-mermaid 0.17.0 dały 89 różnych stron HTML. Preprocesor zgłosił, że zbudowano go z mdBook 0.5.0. W treści stron sprawdzono 529 lokalnych odsyłaczy i 58 obrazów, w tym 233 odsyłacze z fragmentem. Wszystkie cele poza osobno generowanymi PDF i EPUB istniały. Wyniki budowy HTML z tym planem i bez niego były identyczne. Dla 273 różnych adresów `blob` i `tree` do repozytorium silnika sprawdzono lokalnie ścieżkę w odpowiedniej rewizji i zakres numerów wierszy. Pełna kontrola zewnętrznych witryn pozostaje otwarta.
- Z kroków lokalnego eksportu z `.github/workflows/deploy.yml` uzyskano PDF o 450 stronach i EPUB z poprawną strukturą ZIP. Wyrenderowano 23 diagramy Mermaid. Wykryte problemy opisano w P8–P10. Próby wykonano w katalogach tymczasowych, bez publikacji.
- Sprawdzono 193 bloki `rql` z 41 stron. Na stronie 33 sprawdzono 48 bloków oraz 68 par z tabel. Zastosowano wspólny nagłówek z wiersza 49, z wyjątkiem gotowych planów i samego nagłówka. Otrzymano 92 sukcesy i 92 oczekiwane odmowy z kodem 71, w tym wszystkie 68 oczekiwanych fragmentów diagnostyki z tabel. Na pozostałych stronach 75 ze 145 bloków skompilowało się samodzielnie. Pozostałe 70 wymaga oceny w kontekście, np. po dołączeniu deklaracji, jako wzór składni lub celowa odmowa.
- `test/doc_drift_scalar_functions.py` potwierdził obecność 21 funkcji w tabeli PL. Pięć skryptów w Pythonie ze strony 13 odtworzyło wydruki po pominięciu różnic w odstępach. Próbę z innymi danymi opisano w P1. Przykład instalacyjny ze strony 05 dał osiem rekordów po cztery bajty o wartościach 20, 40, 60, 80, 100, 120, 140 i 160.
- `regen/pic_and_qry.sh` w kopii dał 10 identycznych listingów i 9 z 11 identycznych plików SVG. Dwie różnice koloru opisano w P8. W próbie `rql2svg` odtworzono plan z jednej deklaracji oraz galerię. Dla `regen/debug.rql` różniły się wyłącznie nazwy w `title` i `aria-label` zależne od ścieżki.
- W Debug przeszły `proof_drift`, `rql2svg_contract`, `it_provenance_guard`, `it_untileof_stop-run`, `it_dsp`, `it_ecg_qrs-run`, `it_source_kinds-run` i `it_deinterleave_roundtrip-run`. Lokalny `xretractor` identyfikuje kompilację `8e5f8afc`. Do `3802afbb` zmieniły się tylko dwa pliki przykładu `rec205_h10`. W dostępnej kompilacji Release `fc3c098b` przeszły `ut_crsMath`, `ut_expeval`, `ut_presenter`, `ut_proofOracle` i `ut_soperations`. Próby nie obejmowały przebudowy wydania ani ponownego sprawdzenia wszystkich dowodów w Lean.

## Lista kontroli stron PL

Numer oznacza kolejność w `SUMMARY.md`. Kolumna RQL podaje liczbę samodzielnych kompilacji zakończonych kodem 0 względem liczby bloków. Na stronie 33 podano liczbę bloków zgodnych z oczekiwanym wynikiem po uwzględnieniu kontekstu. Kreska oznacza brak tak oznaczonych bloków. Po sprawdzeniu całej strony wpisać w kolumnie „Odbiór” wynik, źródło lub test i rewizję. „Otwarty” obejmuje również strony z częściowo sprawdzoną treścią.

| Nr | Strona PL | RQL | Co sprawdzić w treści | Odbiór |
| --- | --- | --- | --- | --- |
| 01 | [RetractorDB](README.md) | – | Ścieżki lektury, zakres ESPE, odwołania do literatury i pobieranie plików (P8). | Otwarty |
| 02 | [Instalacja systemu](instalacja-systemu/README.md) | – | Wybór wariantu instalacji i komplet czterech narzędzi. | Otwarty |
| 03 | [Gotowe wydania na Linuksie](instalacja-systemu/linux-releases.md) | – | Archiwa, architektury, DEB, aktualizacja i usługa względem instalatora w rdbweb i pakietów wydania. | Otwarty |
| 04 | [Budowanie ze źródeł](instalacja-systemu/source-build.md) | – | Od zera sprawdzić polecenia CMake i Conan, RDB_RQL2SVG oraz podział Linux i macOS. | Otwarty |
| 05 | [Uruchamianie](instalacja-systemu/running.md) | – | Powtórzyć pierwszy odczyt przez xtrdb, następnie start usługi i reset (P5). | Otwarty |
| 06 | [Python i Jupyter](instalacja-systemu/python-jupyter.md) | – | Sprawdzić nazwy i sumy kół, wersje CPython, rejestrację kernela i odnośniki do notebooków. | Otwarty |
| 07 | [Budowanie biblioteki Python](instalacja-systemu/python-build.md) | – | Porównać budowę modułu, testy i wheel z pyproject.toml oraz src/python/CMakeLists.txt. | Otwarty |
| 08 | [Podstawy matematyczne](podstawy-matematyczne/README.md) | – | Spójność definicji próbki, rekordu, indeksu, częstotliwości i interwału. | Otwarty |
| 09 | [Algebra regularnych serii czasowych](podstawy-matematyczne/algebra-regularnych-serii-czasowych.md) | – | Porównać wzory i dziedziny z SOperations.hpp, zwłaszcza argument rozplotu (P1). | Otwarty. Wzory przeplotu, rozplotu i różnicy sprawdzono w P1. |
| 10 | [Formalne podstawy i dowody](podstawy-matematyczne/formalne-podstawy-i-dowody.md) | – | Powiązać twierdzenia, założenia i ograniczenia z plikami Lean, proof_manifest.tsv i wyrocznią (P1). | Otwarty. Odwracalność przeplotu sprawdzono w P1. |
| 11 | [Ogony, początki logiczne i obserwowalność operatorów](podstawy-matematyczne/ogony-i-obserwowalnosc-operatorow.md) | – | Przeliczyć origin i tail dla złożeń, sprawdzić ograniczenia pamięci i obserwowalność. | Otwarty |
| 12 | [Wyrażenia algebraiczne](podstawy-matematyczne/wyrazenia-algebraiczne.md) | – | Przeliczyć przykłady oraz sprawdzić wskazane testy operacji. | Otwarty. Wyrażenia E, K, L i M sprawdzono w P1. |
| 13 | [Implementacja modelu](podstawy-matematyczne/implementacja-programowa.md) | – | Porównać pięć skryptów z definicjami i testami dla nierównych interwałów (P1). | Otwarty. Pięć programów i tabelę dostępności sprawdzono w P1. |
| 14 | [Reprezentacja graficzna](podstawy-matematyczne/zaleznosci-pomiedzy-operatorami-algebry.md) | – | Porównać każdą krawędź diagramu z odpowiednim operatorem i tekstem alternatywnym. | Otwarty |
| 15 | [Podsumowanie](podstawy-matematyczne/podsumowanie.md) | – | Sprawdzić, czy skrót zachowuje zakres i warunki twierdzeń. | Otwarty |
| 16 | [Konstrukcja języka zapytań](konstrukcja-jezyka-zapytan/README.md) | – | Porównać listę poleceń, komentarze i kontynuacje z RQL.g4 oraz parserem. | Otwarty |
| 17 | [Polecenie DECLARE](konstrukcja-jezyka-zapytan/polecenie-declare.md) | 7/8 | Sprawdzić typy źródeł, aliasy, TIMEOUT, FILE i odmowy przy błędnej ścieżce. | Otwarty |
| 18 | [Opcje odczytu](konstrukcja-jezyka-zapytan/polecenie-declare-opcje-odczytu.md) | 5/6 | Sprawdzić macierz opcji dla plików i DEVICE, w tym usuwanie i wstrzymanie odczytu (P5). | Otwarty |
| 19 | [Polecenie SELECT](konstrukcja-jezyka-zapytan/polecenie-select/README.md) | 2/5 | Przetestować listę pól, generatory, indeksy i priorytety FROM. | Otwarty |
| 20 | [Wyrażenia pól i funkcje skalarne](konstrukcja-jezyka-zapytan/polecenie-select/wyrazenia-pol-i-funkcje-skalarne.md) | 2/5 | Sprawdzić typy, literały, konwersje, NULL i kolejność działań (P3). | Otwarty. Kolejność `^` przed `/` oraz kontrolę przepełnienia `INTEGER` i `RATIONAL` sprawdzono w P3. |
| 21 | [Sekwencjonowanie operacji sumowania](konstrukcja-jezyka-zapytan/polecenie-select/sekwencjonowanie-operacji-sumowania.md) | 2/2 | Porównać siatkę czasu sumy z diagramem i wynikiem kompilatora. | Otwarty |
| 22 | [Sekwencjonowanie operacji przeplotu](konstrukcja-jezyka-zapytan/polecenie-select/sekwencjonowanie-operacji-przeplotu.md) | 1/1 | Przeliczyć sekwencje i fazę przeplotu dla różnych interwałów. | Otwarty |
| 23 | [Klauzula VOLATILE](konstrukcja-jezyka-zapytan/polecenie-select/klauzula-volatile.md) | 2/3 | Porównać DEFAULT VOLATILE, PERSISTENT i STORAGE MEMORY. | Otwarty |
| 24 | [Typy STORAGE](konstrukcja-jezyka-zapytan/polecenie-select/typy-storage.md) | 1/2 | Zestawić profile z fabryką magazynów, retencją i kontrolą ścieżek. | Otwarty |
| 25 | [Operatory agregujące](konstrukcja-jezyka-zapytan/polecenie-select/operatory-agregujace.md) | 6/14 | Rozdzielić agregację rekordu i historii, przeliczyć okna z NULL i typy wyników. | Otwarty |
| 26 | [Polecenie RULE](konstrukcja-jezyka-zapytan/polecenie-rule.md) | 1/11 | Zweryfikować składnię, kolejność i ograniczenia SYSTEM, SET i DUMP. | Otwarty |
| 27 | [Konstrukcja mechanizmu](konstrukcja-jezyka-zapytan/polecenie-rule/alarmowanie.md) | 1/1 | Porównać opis alarmowania z warunkami uruchomienia reguły i odsyłaczem (P8). | Otwarty |
| 28 | [Warunek logiczny](konstrukcja-jezyka-zapytan/polecenie-rule-warunek-logiczny.md) | 0/6 | Sprawdzić wiązanie NOT, nawiasy i zakres widoczności pól. | Otwarty |
| 29 | [Przykład alarmowania](konstrukcja-jezyka-zapytan/polecenie-rule/przyklad-alarmowania.md) | 3/3 | Odtworzyć zrzuty, nazwy plików, przedziały i rotację w katalogu roboczym. | Otwarty |
| 30 | [Polecenie LET](konstrukcja-jezyka-zapytan/polecenie-let.md) | 3/4 | Sprawdzić podstawienie, deklaracje typów i odtwarzalność cytowanych pomiarów. | Otwarty |
| 31 | [Polecenie VAR i akcja DO SET](konstrukcja-jezyka-zapytan/polecenie-var.md) | 4/4 | Potwierdzić kolejność zapisów, zmianę w następnym slocie, konflikty i restart. | Otwarty |
| 32 | [Dyrektywy konfiguracyjne](konstrukcja-jezyka-zapytan/dyrektywy-konfiguracyjne.md) | 2/2 | Uzgodnić gramatykę, kolejność i pierwszeństwo dyrektyw nad TOML (P4). | Otwarty. Zapis bez dwukropka, identyfikatory planu `:STORAGE`/`:SUBSTRAT`/`:ROTATION`/`:DEFAULT`, kolejność, odmowy `SUBSTRAT` i pierwszeństwo wobec TOML sprawdzono w P4. |
| 33 | [Błędy składni i kompilacji](konstrukcja-jezyka-zapytan/bledy-skladni-i-kompilacji.md) | 48/48 z kontekstem | Po korektach powtórzyć 184 przypadki, osobno sprawdzić odmowy ad hoc i resetu. | Otwarty |
| 34 | [Architektura systemu](architektura-systemu-przetwarzania-danych/README.md) | – | Porównać opis składników i kierunek przepływu danych ze schematami. | Otwarty |
| 35 | [Perspektywa ogólna](architektura-systemu-przetwarzania-danych/schemat-architektury.md) | – | Sprawdzić role procesów, bezczynność serwisu i przyjmowanie planu (P4). | Otwarty. Zapis dyrektyw pełnego zestawu RQL sprawdzono w P4. |
| 36 | [Wiele instancji i magistrala](architektura-systemu-przetwarzania-danych/wiele-instancji-i-magistrala.md) | – | Zweryfikować magistralę, blokady, identyfikację klientów i kolizje zasobów (P4). | Otwarty. Zapis dyrektywy `ROTATION` w kontroli kolizji sprawdzono w P4. |
| 37 | [Przepływ danych i sterowania](architektura-systemu-przetwarzania-danych/przeplyw-danych-i-sterowania.md) | – | Prześledzić zatrzymanie, wysyłkę do klienta i sprzątanie po awarii. | Otwarty |
| 38 | [Artefakty, Substraty, Efemerydy](architektura-systemu-przetwarzania-danych/artefakty-substraty-efemerydy.md) | – | Porównać pochodzenie strumienia z faktycznym sposobem utrwalania. | Otwarty |
| 39 | [Format zapisu danych](architektura-systemu-przetwarzania-danych/format-zapisu-danych/readme.md) | – | Sprawdzić tabelę akcesorów, nazwy typów i diagram. | Otwarty |
| 40 | [Pliki](architektura-systemu-przetwarzania-danych/format-zapisu-danych/pliki.md) | 2/2 | Porównać DESC.g4, układ bajtów, metadane, NULL i pliki shadow z src/rdb/lib. | Otwarty |
| 41 | [Mechanizm rotacji](architektura-systemu-przetwarzania-danych/format-zapisu-danych/rotacja.md) | 1/1 | Prześledzić zmianę segmentu, trwałość licznika i błędy wejścia/wyjścia. | Otwarty |
| 42 | [Narzędzie inspekcji xtrdb -s](architektura-systemu-przetwarzania-danych/format-zapisu-danych/narzedzie-inspekcji.md) | – | Odtworzyć mapy xtrdb -s dla pliku prostego, luk, edycji i retencji. | Otwarty |
| 43 | [Podsumowanie](architektura-systemu-przetwarzania-danych/format-zapisu-danych/podsumowanie.md) | – | Uzgodnić podsumowanie z formatem plików i wyjątkami dotyczącymi rotacji. | Otwarty |
| 44 | [Kompilacja i budowa planu](architektura-systemu-przetwarzania-danych/kompilacja-i-budowa-planu.md) | 1/1 | Sprawdzić zgodność RQL, planu i rys. 27 z materiałami regen. | Otwarty |
| 45 | [Przetwarzanie i dystrybucja danych](architektura-systemu-przetwarzania-danych/przetwarzanie-i-dystrybucja-danych.md) | 1/1 | Uzgodnić TEXTFILE z zapowiedzią pliku binarnego, rys. 29 i opis drugiej kolumny z podanymi liczbami (P8). | Otwarty |
| 46 | [Analiza artefaktów](architektura-systemu-przetwarzania-danych/analiza-artefaktow.md) | – | Odtworzyć sesję xtrdb, sprawdzić stany rekordów i metadane. | Otwarty |
| 47 | [Podsumowanie](architektura-systemu-przetwarzania-danych/podsumowanie.md) | – | Uzgodnić skrót ze ścieżką od źródła do klienta i magazynu. | Otwarty |
| 48 | [Kompilacja zapytań](kompilacja-zapytan/README.md) | – | Oddzielić tekst źródłowy od wydruku planu i sprawdzić kolejność zależności (P4). | Otwarty. Rozdział wejścia RQL od identyfikatorów `qTree` i kolejność instrukcji sprawdzono w P4. |
| 49 | [Przebiegi kompilacji](kompilacja-zapytan/przebiegi-kompilacji.md) | 1/1 | Porównać etapy z compiler::compile(), warunki optymalizacji i listing przykładu. | Otwarty |
| 50 | [Granice wymiarów planu](kompilacja-zapytan/granice-wymiarow-planu.md) | – | Potwierdzić granice i wartości tuż poza nimi względem sizeLimits.hpp. | Otwarty |
| 51 | [Budowa drzewa zależności](kompilacja-zapytan/budowa-drzewa-zaleznosci.md) | 2/4 | Sprawdzić wierzchołki i krawędzie na przykładach dag-1 do dag-4. | Otwarty |
| 52 | [Substraty](kompilacja-zapytan/substraty.md) | 6/12 | Zweryfikować wydzielanie, deduplikację i warunki współdzielenia substratów. | Otwarty |
| 53 | [Rozwijanie symbolu \*](kompilacja-zapytan/rozwijanie-symbolu.md) | 1/1 | Porównać schemat wyniku i kolejność pól z wildcard.rql. | Otwarty |
| 54 | [Rozwiązywanie interwałów](kompilacja-zapytan/rozwiazywanie-interwalow.md) | 1/6 | Przeliczyć delty i odmowy dla niedozwolonych argumentów (P1). | Otwarty. Dziedzinę rozplotu i odmowy sprawdzono w P1. |
| 55 | [Wykrywanie pętli w kompilacji](kompilacja-zapytan/wykrywanie-petli.md) | 0/3 | Porównać przypadki cyklu i braku źródła z kontrolą postępu kompilatora. | Otwarty |
| 56 | [Aliasowanie](kompilacja-zapytan/aliasowanie.md) | 1/6 | Sprawdzić mapowanie indeksów i odwołania spoza FROM. | Otwarty |
| 57 | [Przetwarzanie symbolu \_](kompilacja-zapytan/przetwarzanie-symbolu-_.md) | 2/6 | Sprawdzić szerokości rozwinięcia, okna i odmowy przy różnych wymiarach. | Otwarty |
| 58 | [Równanie typów w górę](kompilacja-zapytan/rownanie-typow-w-gore.md) | 0/1 | Porównać tabelę promocji z wynikami wyrażeń i konwersji. | Otwarty |
| 59 | [Debugowanie kompilacji](kompilacja-zapytan/debugowanie-kompilacji.md) | 1/1 | Porównać wydruki -c, DOT, SVG, ograniczenia i komunikaty na tym samym planie (P8). | Otwarty |
| 60 | [Realizacja zapytań](realizacja-zapytan/README.md) | – | Sprawdzić opis faz realizacji i przejścia do sekcji szczegółowych. | Otwarty |
| 61 | [Algorytm przeglądu drzewa zapytań](realizacja-zapytan/algorytm-przegladu-drzewa-zapytan.md) | – | Prześledzić krok zerowy, sloty, horyzont i warunki zakończenia w executorsm oraz CRSMath. | Otwarty |
| 62 | [Zapytania Ad hoc](realizacja-zapytan/zapytania-ad-hoc.md) | 1/1 | Sprawdzić dodawanie pojedynczego polecenia, ograniczenia, odmowy i cofanie zmian. | Otwarty |
| 63 | [Realizacja alarmowania](realizacja-zapytan/realizacja-alarowania.md) | – | Porównać warunki WHEN, kolejność SET, zakres DUMP i retencję z dumpManager.cpp. | Otwarty |
| 64 | [Ruchome okno danych AGSE](realizacja-zapytan/ruchome-okno-danych-agse/README.md) | 0/1 | Przeliczyć interwał z kroku i liczby płaskich elementów wejścia. | Otwarty |
| 65 | [Przykład serializacji](realizacja-zapytan/ruchome-okno-danych-agse/przyklad-serializacji.md) | 1/4 | Odtworzyć serializację, zmianę znaku szerokości oraz kolejność bajtów (P5). | Otwarty |
| 66 | [Przykład średniej ruchomej](realizacja-zapytan/ruchome-okno-danych-agse/przyklad-sredniej-ruchomej.md) | 1/1 | Sprawdzić pierwsze pełne okno, wynik wymierny i prezentację NULL. | Otwarty |
| 67 | [Różne typy okien](realizacja-zapytan/ruchome-okno-danych-agse/rozne-typy-okien.md) | 2/6 | Porównać okna rozłączne, przesuwne, lustrzane i próbkowanie z indeksami AGSE. | Otwarty |
| 68 | [Odtwarzanie strumienia](realizacja-zapytan/odtwarzanie-strumienia.md) | 1/1 | Odtworzyć HOLD z subskrypcją i późniejszym dodaniem konsumenta. | Otwarty |
| 69 | [Błędy wykonania](realizacja-zapytan/bledy-wykonania.md) | – | Przypisać objawy, kody i skutki do ścieżek wykonania oraz reakcji operatora (P5). | Otwarty |
| 70 | [Przykłady zastosowań](przyklady-zastosowan/README.md) | – | Sprawdzić, czy każdy przykład podaje dane, zależności i kroki potrzebne do odtworzenia (P2, P3). | Otwarty. Opisy przykładów FIR i EKG uzgodniono w P2 i P3. |
| 71 | [Implementacja filtru sygnałowego](przyklady-zastosowan/implementacja-filtru-sygnalowego.md) | 1/1 | Odtworzyć projekt Octave, dane, skalowanie, plan i wykres FIR (P2, P8). | Otwarty. Projekt rzędu 24, zapis `filterremez.txt`, skalowanie, osie, rys. 56–57, `regen/filter.rql` i wykonanie deterministyczne sprawdzono w P2. |
| 72 | [Wizualizacja EKG i Detekcja Arytmii - baza MIT-BIH](przyklady-zastosowan/wizualizacja-ekg-mit-bih.md) | 2/2 | Porównać konwersję, oba generatory, RQL, wynik i wykres z przykładem rec205 (P3). | Otwarty. Generatory, charakterystykę filtrów, przepełnienie `INTEGER`/`RATIONAL`, cele `ecg`/`ecg-detect-qrs`, żywe kadry `detect_out` oraz opis rys. 61 i rozdział od adnotacji `205.atr` sprawdzono w P3. |
| 73 | [Wykres świecowy (OHLC)](przyklady-zastosowan/wykres-swiecowy-ohlc.md) | 1/1 | Zestawić kolejność OHLC i próbek, 14 pól wyniku i parametry celu candlestick. | Otwarty |
| 74 | [Załączniki](zalaczniki/README.md) | – | Uzgodnić indeks z rozdziałami o narzędziach i rzeczywistym zakresem katalogu testów (P6, P7). | Otwarty |
| 75 | [Budowanie produkcyjne i warianty diagnostyczne](zalaczniki/budowanie-produkcyjne-i-warianty-badawcze.md) | – | Sprawdzić warianty produkcyjne, sondę, flagi, pakiety i sanitizery (P7). | Otwarty |
| 76 | [API monitorowania strumieni](zalaczniki/api-monitorowania-strumieni.md) | – | Porównać JSON Lines v1, cykl subskrypcji i błędy klientów z API i testami. | Otwarty |
| 77 | [API Python i Jupyter](zalaczniki/python-jupyter-api.md) | – | Zweryfikować wykonanie osadzone, magazyn, wyjątki, NumPy i DLPack (P4, P5). | Otwarty. Rozdział dyrektywy `ROTATION` od identyfikatora `:ROTATION` w komunikacie `CompileError` sprawdzono w P4. |
| 78 | [Historia integracji osadzonej](zalaczniki/embedded-integration-history.md) | – | Oddzielić historię wariantów od bieżącego kontraktu Engine. | Otwarty |
| 79 | [Odbiór notebooków i Colab](zalaczniki/notebook-acceptance.md) | – | Sprawdzić instrukcje dla modułu i koła, oddzielić rzeczywiste próby Colab CPU i GPU. | Otwarty |
| 80 | [Opcje wywołania](zalaczniki/opcje-wywolania/README.md) | – | Porównać listę programów z zawartością pakietów. | Otwarty |
| 81 | [xretractor](zalaczniki/opcje-wywolania/xretractor.md) | – | Sprawdzić opcje w obu trybach, kolizje skrótów, TOML, reset i EOF (P4, P5). | Otwarty. Zapis dyrektyw `STORAGE` i `ROTATION` sprawdzono w P4. |
| 82 | [xqry](zalaczniki/opcje-wywolania/xqry.md) | – | Sprawdzić routing, limity, wyjście i różnicę między resetem a ad hoc (P4). | Otwarty. Zapis dyrektyw pełnego planu dla `--reset` sprawdzono w P4. |
| 83 | [xtrdb](zalaczniki/opcje-wywolania/xtrdb.md) | – | Odtworzyć sesje offline, odmowy dostępu, edycję i błędy zapisu. | Otwarty |
| 84 | [rql2svg](zalaczniki/opcje-wywolania/rql2svg.md) | – | Porównać przykłady SVG, galerię, źródło kompilatora i kody wyjścia. | Otwarty |
| 85 | [Geneza systemu](zalaczniki/geneza-systemu/README.md) | – | Sprawdzić daty i rewizje w historii Git, zachować rozróżnienie relacji autora i faktów z repozytorium. | Otwarty |
| 86 | [Dlaczego wybrano taką nazwę dla systemu?](zalaczniki/geneza-systemu/dlaczego-wybrano-taka-nazwe-dla-systemu.md) | – | Uzgodnić znaczenie nazwy z wprowadzeniem i zachować głos autora. | Otwarty |
| 87 | [Kolorowanie składni RQL](zalaczniki/kolorowanie-skladni/README.md) | 3/3 | Przejść procedury VS Code, Vim i bat oraz porównać podświetlanie HTML i PDF (P6). | Otwarty |
| 88 | [Testy integracyjne](zalaczniki/testy-integracyjne.md) | – | Porównać rejestrację CTest z opisami, asercjami i wersjami wymagań covers (P2, P5, P7). | Otwarty. Zakres kompilacyjny testu `dsp` uściślono w P2. |
| 89 | [Literatura](literatura.md) | – | Sprawdzić 30 pozycji, autorów, daty, DOI i przypisanie cytowań. Wyjaśnić brak bezpośrednich odsyłaczy do pozycji 8 i 10. | Otwarty |

## Warunki odbioru PL

- Każda strona z bieżącego `SUMMARY.md` ma wynik przeglądu merytorycznego i językowego. Po zmianach spisu porównać zestaw ścieżek z tabelą. Wiersz zamknąć po sprawdzeniu poprawki lub zapisaniu dowodu zgodności. Każdą otwartą wątpliwość opisać wraz z brakującym dowodem.
- Dla każdego przykładu odnotować, czy jest gotowym programem, fragmentem wymagającym kontekstu, schematem, czy przykładem odmowy. Dla gotowych programów sprawdzić dane wejściowe, wynik i zakończenie, dla odmów również przyczynę. Nie uruchamiać poleceń zmieniających system ani kasujących dane w środowisku użytkownika. Próby prowadzić w odrębnych katalogach i przestrzeniach IPC.
- Sprawdzić `SUMMARY.md`, 11 dyrektyw włączania, `regen/README.md`, skrypty generujące i źródła ilustracji. Poza spisem pozostał `przeglad-rozwiazan.md` z samym tytułem. Ocenić jego związek z przeglądem wprowadzającym w `README.md` przed decyzją o dalszym wykorzystaniu. Sprawdzić też `book.toml`, JavaScript, CSS, definicje składni i eksport w `.github/workflows/deploy.yml`.
- Uruchomić `python3 scripts/unwrap_paragraphs.py --check` i sprawdzić zmieniony tekst narzędziem `inspect_text.py`. Lokalnie budować z kopii źródeł bez `.git` i istniejącego `book/`, uruchomić `mdbook-mermaid install .` i `mdbook build -d` z oddzielną ścieżką wyjściową. Po regeneracji porównać listingi, diagramy i przykładowe wyniki z zaakceptowanymi zmianami.
- Sprawdzić cele odsyłaczy i kotwice w każdym formacie. Zweryfikować wzory w MathJax, diagramy Mermaid, układ długich tabel, podziały stron, podpisy i czytelność wykresów w PDF i EPUB. Powtórzyć próby P1–P10. Zachować listę zmian PL z odpowiadającymi im testami i rewizją. Dopiero po odbiorze PL rozpocząć synchronizację.

## Przeniesienie poprawek do wersji angielskiej po odbiorze PL

Punktem odniesienia dla tłumaczenia będzie zatwierdzona wersja PL. Przed przeniesieniem zmian porównać aktualne spisy obu książek i różnice od `dac9520` w PL oraz `6380ed6` w EN. Dopasować strony po temacie i ścieżce. Numery poniżej dotyczą wyłącznie powyższej tabeli. Zachować niezależne zmiany w tłumaczeniu.

| Nr PL | Odpowiednik w `documentation-rdb` |
| --- | --- |
| 01 | `README.md` |
| 09 | `mathematical-foundations/algebra-of-regular-time-series.md` |
| 10 | `mathematical-foundations/formal-foundations-and-proofs.md` |
| 12 | `mathematical-foundations/algebraic-expressions.md` |
| 13 | `mathematical-foundations/model-implementation.md` |
| 18 | `query-language-construction/declare-command-read-options.md` |
| 20 | `query-language-construction/select-command/field-expressions-and-scalar-functions.md` |
| 27 | `query-language-construction/rule-command/alerting.md` |
| 32 | `query-language-construction/configuration-directives.md` |
| 35 | `data-processing-system-architecture/architecture-overview.md` |
| 36 | `data-processing-system-architecture/multiple-instances-and-bus.md` |
| 45 | `data-processing-system-architecture/data-processing-and-distribution.md` |
| 48 | `query-compilation/README.md` |
| 54 | `query-compilation/interval-resolution.md` |
| 59 | `query-compilation/compilation-debugging.md` |
| 65 | `query-execution/agse-sliding-window/serialization-example.md` |
| 69 | `query-execution/runtime-errors.md` |
| 70 | `usage-examples/README.md` |
| 71 | `usage-examples/signal-filter-implementation.md` |
| 72 | `usage-examples/ecg-visualization-mit-bih.md` |
| 74 | `appendices/README.md` |
| 75 | `appendices/production-builds-and-research-variants.md` |
| 77 | `appendices/python-jupyter-api.md` |
| 81 | `appendices/command-line-options/xretractor.md` |
| 82 | `appendices/command-line-options/xqry.md` |
| 84 | `appendices/command-line-options/rql2svg.md` |
| 87 | `appendices/syntax-highlighting/README.md` |
| 88 | `appendices/integration-tests.md` |

Rozszerzyć mapę o wszystkie strony zmienione podczas pełnego przeglądu. Przenieść treść, przykłady, wymagane pliki, podpisy, diagramy i poprawki eksportu. Zachować liczby, jednostki, zakres twierdzeń, identyfikatory oraz dosłowne komunikaty. Przeliczyć angielskie kotwice. Zachować angielską domenę pobierania PDF.

Na końcu odtworzyć próby w EN na tej samej wersji silnika, uruchomić `doc_drift_scalar_functions` dla obu książek i porównać wyniki, schematy oraz nawigację HTML, PDF i EPUB. Zamknąć etap po przypisaniu każdej zmianie PL zweryfikowanego odpowiednika EN albo uzasadnienia, dlaczego dotyczy tylko PL.
