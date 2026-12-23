# rql2svg

`rql2svg` rysuje plan wykonania zapytania RQL w formacie SVG. Uruchamia [`xretractor` w trybie `-c`](../../kompilacja-zapytan/debugowanie-kompilacji.md) i odczytuje skompilowany plan, w tym strumienie pośrednie utworzone przez kompilator. Nie uruchamia przetwarzania próbek.

## Pierwszy rysunek

Po [instalacji wydania 0.1.16](../../instalacja-systemu/linux-releases.md) wykonaj poniższe polecenia w pustym katalogu. Do narysowania tego planu wystarczy plik zapytania. Nie musisz tworzyć pliku z próbkami `input.txt`.

```bash
mkdir -p demo
cat > demo/plan.rql <<'RQL'
DECLARE a INTEGER STREAM src, 1/2 TEXTFILE 'input.txt'
SELECT a*2 STREAM dst FROM src
RQL
rql2svg demo/plan.rql --cards --outfile plan.svg
```

Otwórz `plan.svg` w przeglądarce. Zielone koło oznacza źródło `src`, z którego co pół sekundy przychodzi jedna próbka (`Δ = 1/2`). Karta pod węzłem `dst` pokazuje wyrażenie `a*2`, które podwaja wartość wejściową. Interwał wyniku pozostaje taki sam.

<figure><img src="../../assets/rql2svg-plan.svg" alt="Plan zapytania wygenerowany przez rql2svg: zielone źródło src o interwale 1/2 zasila strumień wynikowy dst z kartą pola a*2"><figcaption><p>Plan zapytania z przykładu <code>demo/plan.rql</code> wygenerowany poleceniem <code>rql2svg --cards</code></p></figcaption></figure>

Znaczenie wszystkich znaków na rysunku wyjaśnia rozdział [Notacja graficzna planów zapytań](../../notacja-graficzna/README.md).

W [przykładzie z trzema źródłami](../../kompilacja-zapytan/debugowanie-kompilacji.md#plan-zapytania-w-svg) możesz porównać rysunek z tekstowym planem i sprawdzić, które strumienie zasilają wynik.

## Pliki i opcje

Możesz podać kilka plików lub katalogów. Program przeszukuje katalogi i ich podkatalogi w poszukiwaniu plików `*.rql`. Aby porównać rysunek z treścią zapytania, wygeneruj galerię i otwórz `index.html` w przeglądarce.

```bash
rql2svg demo/ --index
```

W tym przykładzie w bieżącym katalogu powstaną `demo_plan.svg` i `index.html`. Program zastępuje istniejące pliki wynikowe. Jeżeli dwa różne zapytania dałyby tę samą nazwę pliku, uruchom polecenie osobno dla każdego z nich z różnymi wartościami `--outfile`.

| Opcja | Działanie |
| --- | --- |
| `--outfile PLIK` | Wybiera nazwę pliku dla jednego zapytania. `--outfile -` wysyła sam SVG na standardowe wyjście. |
| `--index` | Tworzy dodatkowo galerię `index.html` z kodem źródłowym zapytań. Wyklucza `--outfile`. |
| `--cards` | Dodaje karty pól i reguł. |
| `--alphabet` | Pokazuje [widok uproszczony](../../notacja-graficzna/reguly-poprawnosci.md#widok-uproszczony): bez warstwy stanu, oznaczeń początku logicznego i ogona, liter portów i powtarzających się stempli. Wyklucza `--cards`. |
| `--invert` | Rysuje jasne elementy na czarnym tle. |
| `--mono` | Usuwa kolorowe wyróżnienia. |
| `--font "IBM Plex Mono"` | Wskazuje rodzinę fontów zapisaną w SVG. |
| `--version` | Wypisuje wersję narzędzia. |
| `-h`, `--help` | Wyświetla pomoc. |

## Diagnostyka

Kod wyjścia `0` oznacza powodzenie. Przy kodzie `1` program zapisał wynik, ale wykrył problemy w rysunku. Ostrzeżenia i informacje o kroju pisma trafiają na standardowe wyjście błędów. Kod `2` oznacza błąd. Jeśli kompilacja choćby jednego zapytania się nie powiedzie, program nie zapisze rysunków z tego wywołania.

Jeśli pojawi się komunikat `-c does not report field dimensions`, sprawdź wersję kompilatora. Zmienna `RQL2SVG_XRETRACTOR` pozwala wskazać ścieżkę do `xretractor` z tego samego wydania. Gdy zmienna jest pusta lub nieustawiona, `rql2svg` szuka kompilatora obok własnego pliku wykonywalnego po rozwiązaniu dowiązań, a następnie w `PATH`.
