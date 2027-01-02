# Klauzula FILE

Klauzula `FILE 'nazwa'` w poleceniu `SELECT` nadaje nazwę plikowi wyniku. Bez niej plik nazywa się tak jak strumień. Ścieżka względna liczy się od katalogu z dyrektywy [`STORAGE`](../dyrektywy-konfiguracyjne.md#znaczenie-poszczególnych-dyrektyw), a ścieżka bezwzględna obowiązuje bez zmian. Klauzula nie zmienia nazwy deskryptora: zawsze jest to `<strumień>.desc` w katalogu `STORAGE`.

> **⚠️ Ostrzeżenie**
>
> Plik wyniku należy do silnika. Bez dyrektywy `ROTATION` start planu kasuje go jako pozostałość poprzedniego przebiegu, a z `ROTATION` plik trafia do archiwum `.old<N>`. Nie wskazuj w `FILE` pliku, który chcesz zachować: jeśli plan nigdzie więcej go nie używa, silnik nie rozpozna, że to nie jego wynik.

## Jeden plik, jeden właściciel

Silnik odrzuca plan, w którym plik wyniku należy też do:

- innego strumienia, np. gdy dwa `SELECT` mają ten sam `FILE` albo `FILE` podaje nazwę innego strumienia;
- źródła `DECLARE`, także gdy trafia w nie sama nazwa strumienia, bez klauzuli `FILE`;
- licznika z dyrektywy `ROTATION`.

W tym planie oba wyniki trafiają do pliku `temp/result`:

```rql
STORAGE 'temp'
DECLARE v INTEGER STREAM src, 1/50 TEXTFILE 'samples.txt'

SELECT src[0]   STREAM raw   FROM src FILE 'result'
SELECT src[0]*2 STREAM twice FROM src FILE 'result'
```

```
xretractor: stream 'twice': file 'temp/result' is in use by stream 'raw'
```

Aby naprawić plan, nadaj wynikowi inną nazwę w `FILE` albo zmień nazwę strumienia.

Ta sama kontrola działa przy starcie, dostarczeniu planu do usługi, `xqry --reset`, zapytaniu ad hoc i w `Engine.compile()` w Pythonie. Odmowa zapada przed zmianą jakiegokolwiek pliku, a działający serwer zachowuje dotychczasowy plan. Start kończy się kodem `EPROTO` (`71` na Linuksie). Tryb `xretractor -c` nie sprawdza plików, więc taki plan przyjmie.

> **⚠️ Ostrzeżenie**
>
> Wydania do 0.1.16 włącznie nie mają tej kontroli. W 0.1.16 plan, którego wynik wskazuje plik źródła, niszczy to źródło: bez `ROTATION` kasuje je przy starcie, a z `ROTATION` nadpisuje jego koniec wynikami i zmienia mu nazwę na `.old<N>`. Przed uruchomieniem planu w tych wydaniach sprawdź samodzielnie, czy nazwy plików się nie powtarzają.

## Co liczy się jako ten sam plik

- **Cała rodzina plików wyniku:** dane, `.shadow`, `.meta`, `.meta.shadow`, deskryptor `<strumień>.desc` i segmenty retencji `<nazwa>_segment_<N>`. Dlatego strumienie `a` i `a_segment_0` nie mogą wystąpić w jednym planie, nawet bez `RETENTION`.
- **Nazwy różniące się tylko wielkością liter**, np. strumienie `raw` i `Raw`. Na części systemów plików, domyślnie na macOS, to jeden plik, a poprawność planu nie może zależeć od komputera.
- **Różne zapisy jednej ścieżki**, np. `result` i `sub/../result`, oraz źródło podane przez dowiązanie symboliczne.
- **Wyniki w pamięci** (`VOLATILE`, `STORAGE MEMORY`) podlegają tej samej regule co wyniki na dysku.
- **Archiwa rotacji.** Przy `ROTATION` ani plik wyniku, ani plik licznika nie może mieć nazwy archiwum któregokolwiek wyniku, np. `out.old2`, niezależnie od numeru. Źródło może wskazywać archiwum wcześniejszej sesji, ale nie takie, które dopiero powstanie, czyli z numerem tej sesji albo wyższym: `source 'temp/out.old0' is named like a rotation archive of stream 'out' that is still to be written`. Zmień wtedy nazwę źródła albo, jeżeli to archiwum wcześniejszej sesji, podnieś numer w pliku licznika. Wydania do 0.1.18 włącznie nie sprawdzają tych nazw i przy zamknięciu sesji nadpisują taki plik, także źródło.

Kontrola nie ogranicza samego odczytu. Dwie deklaracje mogą czytać jedno źródło, a zapytanie ad hoc może zadeklarować jako źródło plik, który działający plan właśnie zapisuje.
