# Przykłady zastosowań

W niniejszym rozdziale zostaną przedstawione krótkie przykłady zastosowania systemu RetractorDB w rozwiązaniu konkretnych zagadnień spotykanych w konstrukcjach systemów monitorowania.

Każdy przykład jest kompletny - zawiera opis problemu, projekt zapytań RQL, uruchomienie oraz interpretację wyników. Przykłady można uruchomić samodzielnie: wymagane pliki danych i skrypty są opisane krok po kroku.

<div class="timeline">

- **[Filtracja sygnałów (FIR)](implementacja-filtru-sygnalowego.md)**

  Przykład demonstruje, jak zrealizować **cyfrowy filtr FIR** bezpośrednio w strumieniu zapytań RQL, bez zewnętrznych bibliotek DSP. Zagadnienie jest reprezentatywne dla szerokiej klasy problemów przetwarzania sygnałów: filtracja szumów, separacja pasm częstotliwości, wygładzanie serii czasowych.

  Przykład obejmuje:

  - projektowanie 25-współczynnikowego filtru rzędu 24 w programie GNU Octave z pakietem `signal` (algorytm Remeza, funkcja `remez()`),
  - zapis kompletnego rekordu współczynników do pliku `filterremez.txt` i wczytanie go jako strumień `DECLARE ... TEXTFILE`,
  - implementację splotu dyskretnego jako zestawu zapytań `SELECT` z operatorem ruchomego okna `@(1,25)`, rozwinięciem symbolu `_`, redukcją `SUMC` i przeskalowaniem wyjścia,
  - wizualizację grafu planu (`dot` z pakietu Graphviz) oraz przebiegu filtracji w czasie rzeczywistym za pomocą `xqry` i `gnuplot`.

  Wynikiem jest działający system filtrujący sygnał pseudolosowy (50 Hz) do pasma 0–2 Hz, obserwowany na żywo podczas działania `xretractor`.

- **[Analiza sygnałów EKG (MIT-BIH)](wizualizacja-ekg-mit-bih.md)**

  Przykład demonstruje zastosowanie RetractorDB do **przetwarzania klinicznych sygnałów EKG** z publicznej bazy MIT-BIH Arrhythmia Database (PhysioNet). Jest to złożony przypadek użycia łączący kilka mechanizmów systemu: wielokanałowe strumienie wejściowe, wieloetapowy potok filtracji FIR, adaptacyjny próg detekcji oraz wizualizację w czasie rzeczywistym.

  Przykład obejmuje:

  - przygotowanie danych: konwersja nagrań MIT-BIH (format WFDB) do plików tekstowych kompatybilnych z RetractorDB,
  - implementację pięcioetapowego algorytmu Pan-Tompkins w RQL: filtr pasmowoprzepustowy → różniczkowanie → potęgowanie → całkowanie ruchome → detekcja progowa,
  - wizualizację sygnału EKG i wyniku detekcji QRS w oknie gnuplot (tryb RTL - najnowsze próbki po prawej),
  - interpretację wyników: odczyty interwałów RR, identyfikacja epizodów arytmii na rekordzie 205 MIT-BIH.

  Wynikiem jest działający detektor QRS przetwarzający dwukanałowy sygnał EKG (MLII + V1) z częstotliwością 360 Hz, realizowany wyłącznie zapytaniami RQL bez specjalistycznych bibliotek.

- **[Wykres świecowy (OHLC)](wykres-swiecowy-ohlc.md)**

  Przykład demonstruje, jak z regularnego strumienia próbek zbudować **świece OHLC** (otwarcie, maksimum, minimum, zamknięcie) i narysować je na żywo razem z próbkami, z których powstały. Ta sama konstrukcja pasuje do każdego sygnału, który ogląda się w przedziałach: notowań, pomiarów czujników, obciążenia.

  Przykład obejmuje:

  - wygładzenie szumu agregatem okna rekordowego `AVG(... : 25)`,
  - okno rozłączne z agregacją lustrzaną `@(10,-10)`, które wyznacza granice świecy i kolejność jej próbek,
  - reduktory `MAX` i `MIN` w klauzuli `FROM` oraz złożenie świecy i jej próbek w jeden rekord operatorem `+`,
  - wizualizację w trybie `xqry --gnuplot-ohlc` uruchamianą celem `ninja candlestick`.

  Wynikiem jest wykres 25 świec po 10 próbek, odświeżany co 0,2 s, w którym każda świeca stoi dokładnie nad próbkami, z których powstała.

</div>
