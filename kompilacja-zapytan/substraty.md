# Substraty

O substratach, efemerydach i artefaktach wspomniałem w rozdziale dotyczącym architektury systemu. W tym przypadku przedstawię przykład.

Na początek chciałbym zwrócić uwagę na pewną własność wprowadzonych wyrażeń algebraicznych. W praktyce możemy zapisać dowolne wyrażenie, skompilować i przedstawić wzór na operacje na poszczególnych elementach serii czasowych umożliwiających uzyskanie pożądanego wyniku.

W praktyce w systemie realizuję wyłącznie operacje jedno lub dwuargumentowe. Przykładem operacji jednoargumentowych to przesunięcie w czasie lub operacja Agse. Tam argumentem jest tylko jeden strumień danych. Reszta operacji to operacje na dwóch strumieniach danych. W trakcie kompilacji wszystkie wyrażenia algebraiczne rozbijane są na takie, które mają dwa argumenty.

Parser akceptuje zarówno formę z nawiasami, jak i łańcuchy bez nawiasów, np. `s1+s2+s3`, `s1#s2#s3` oraz `s1+s2+s3+s4`. Taki zapis jest następnie redukowany do sekwencji operacji dwuargumentowych z automatycznymi substratami pośrednimi.

Przykład używa kanonicznych deklaracji z całego rozdziału - trzy strumienie o różnych typach i interwałach:

```rql
DECLARE a BYTE, b INTEGER STREAM core0, 0.1 TEXTFILE 'sensor_a.txt'
DECLARE c INTEGER, d FLOAT STREAM core1, 0.2 TEXTFILE 'sensor_b.txt'
DECLARE e INTEGER STREAM core2, 0.3 TEXTFILE 'sensor_c.txt'

SELECT merged[0] STREAM merged FROM (core0 # core1) + core2
```

Kompilacja:

```bash
$ xretractor -c query.rql
```

```rasm
{{#include ../regen/out/substrate-hash.txt}}
```

Pojawił się niezapowiedziany strumień `STREAM_HASH_core0_core1` - to właśnie substrat. Kompilator rozbił `(core0 # core1) + core2` na dwie operacje dwuargumentowe i wstawił pośredni strumień. Delta substratu: Δ = (1/10 · 1/5) / (1/10 + 1/5) = 1/15.

Co się stanie po dołączeniu zapytania:

```rql
SELECT merged2[0] STREAM merged2 FROM (core0 # core1) > 2
```

Pełny plan po dołączeniu zapytania pokazuje niżej, że dochodzi jeden blok `merged2`, korzystający z już utworzonego substratu `STREAM_HASH_core0_core1`:

```rasm
{{#include ../regen/out/substrate-hash-plus.txt}}
```

Zastanawiasz się pewnie dlaczego tylko jedno a nie ponownie dwa? Odpowiedź to optymalizacja. Korzystamy z pośrednich wyników poprzedniego. To jedna z nieoczekiwanych korzyści zastosowania RetractorDB.

Dyrektywa `SUBSTRAT` wybiera profil magazynu wyników pośrednich. Przyjmuje nazwę w apostrofach: `memory`, `default`, `direct`, `posix`, `posixshd` albo `generic`, bez względu na wielkość liter. `device` i `textsource` są rodzajami źródeł tylko do odczytu, więc parser odrzuca je jako profile substratów. Domyślny profil `default` zapisuje wyniki pośrednie na dysku; bez retencji ich historia rośnie bez ograniczenia. `SUBSTRAT 'memory'` utrzymuje w RAM tylko historię potrzebną planowi. Właściwości i zastosowania wszystkich obsługiwanych profili opisuje rozdział [Typy STORAGE](../konstrukcja-jezyka-zapytan/polecenie-select/typy-storage.md).

Dodanie zapytania o tych samych operacjach, ale innej nazwie może spowodować deduplikację substratów. Jeśli program, delta i schemat są równoważne, kompilator przepnie odwołania `PUSH_STREAM` na istniejący strumień i usunie duplikat.

> **_NOTE:_** Opisana funkcjonalność ma pokrycie w testach: `issue96_no_substrat_reduction`, `issue96_substrat_reference` opisanych w załączniku pt. [Testy Integracyjne](../zalaczniki/testy-integracyjne.md).

## Redukcja substratów

Kompilator realizuje optymalizację zwaną **redukcją substratów** (funkcja `deduplicateSubstrats`). Polega ona na tym, że jeśli użytkownik zdefiniował zapytanie strukturalnie identyczne z wygenerowanym substratem, substrat jest usuwany z planu, a jego odwołania zastępowane są nazwą zapytania użytkownika.

### Warunki redukcji

Redukcja substratu do zapytania użytkownika następuje wtedy i tylko wtedy, gdy spełnione są jednocześnie trzy warunki:

1. **Ten sam kształt schematu** - liczba pól oraz ich typy, rozmiary w bajtach i liczności są identyczne. Nazwy pól nie są porównywane.
2. **Ta sama delta** - częstotliwość próbkowania strumieni jest taka sama.
3. **Te same operacje przetwarzania** - sekwencja instrukcji `PUSH_STREAM` / `STREAM_TIMEMOVE` / `STREAM_HASH` itp. jest identyczna.

### Przykład redukcji

Rozważmy zapytanie z kanonicznymi deklaracjami:

```rql
DECLARE a BYTE, b INTEGER   STREAM core0, 0.1 TEXTFILE 'sensor_a.txt'
DECLARE c INTEGER, d FLOAT  STREAM core1, 0.2 TEXTFILE 'sensor_b.txt'

SELECT merged[0]  STREAM merged  FROM (core0 > 2) + core1
SELECT shifted[0] STREAM shifted FROM core0 > 2
```

Bez redukcji kompilator wygenerowałby trzy strumienie: substrat `STREAM_TIMEMOVE_2_core0`, `merged` i `shifted`. Substrat i `shifted` mają identyczną strukturę - ten sam strumień źródłowy `core0` i tę samą operację `>2`. Po redukcji substrat jest usuwany, a odwołanie `PUSH_STREAM(STREAM_TIMEMOVE_2_core0)` w `merged` zostaje zastąpione przez `PUSH_STREAM(shifted)`:

```rasm
{{#include ../regen/out/substrate-shift.txt}}
```

### Ważne ograniczenie: tylko substraty są redukowane

Redukcja dotyczy wyłącznie substratów wygenerowanych przez kompilator (`isSubstrat = true`). Zapytania zdefiniowane jawnie przez użytkownika **nigdy** nie są redukowane, nawet jeśli dwa z nich mają identyczną strukturę.

Przykład - dwa zapytania użytkownika o tej samej operacji:

```rql
DECLARE a BYTE, b INTEGER   STREAM core0, 0.1 TEXTFILE 'sensor_a.txt'

SELECT shifted1[0] STREAM shifted1 FROM core0 > 2
SELECT shifted2[0] STREAM shifted2 FROM core0 > 2
```

Wynik kompilacji zachowa oba strumienie bez żadnej redukcji:

```rasm
core0(1/10)	sensor_a.txt
	a: BYTE
	b: INTEGER
shifted1(1/10)	origin=2
	:- PUSH_STREAM(core0)
	:- STREAM_TIMEMOVE(2)
	shifted1_0: BYTE
		PUSH_ID(shifted1[0])
shifted2(1/10)	origin=2
	:- PUSH_STREAM(core0)
	:- STREAM_TIMEMOVE(2)
	shifted2_0: BYTE
		PUSH_ID(shifted2[0])
```

Oba przesunięte strumienie zaczynają się od indeksu logicznego `2`, stąd `origin=2`. Ich ogon wynosi zero, więc `tail` nie jest wypisywany. Producent `core0` występuje przed swoimi konsumentami.

Semantyczna decyzja jest tu celowa: użytkownik zadeklarował dwa odrębne strumienie wynikowe i oba mają prawo istnieć niezależnie w planie wykonania. Przebieg `deduplicateSubstrats()` nie usuwa żadnego z nich. Kompilator może natomiast współdzielić ich wewnętrzne obliczenie, pozostawiając oba publiczne strumienie - opisuje to następny podrozdział.

## Współdzielenie równoważnych obliczeń SELECT

Przebieg `shareEquivalentSelectComputations()` wykrywa jawne zapytania `SELECT`, które wykonują ten sam program pól nad równoważnymi drzewami `FROM` zawierającymi `STREAM_ADD`. Zamiast wykonywać kosztowny program osobno dla każdego zapytania, kompilator tworzy jeden substrat `STREAM_SELECT_*`. Publiczne strumienie pozostają w planie jako lekkie projekcje tego substratu.

Przykład:

```rql
SELECT a[_] * b[_] STREAM c1 FROM a+b
SELECT a[_] * b[_] STREAM c2 FROM b+a
```

Po rozwiązaniu referencji oba programy pól pobierają te same wartości z `a` i `b`, mimo że operator strumieniowy `+` buduje wejście w innej kolejności. Plan zawiera jedno wspólne obliczenie, przykładowo `STREAM_SELECT_c1`, oraz dwa publiczne strumienie `c1` i `c2` wskazujące na jego pola.

### Warunki równoważności

Dwa zapytania mogą współdzielić obliczenie tylko wtedy, gdy:

1. mają ten sam interwał wynikowy;
2. mają tę samą liczbę i kolejność pól wynikowych;
3. odpowiadające pola mają ten sam typ, rozmiar i liczność;
4. po rozwiązaniu referencji i rozwinięciu `[_]` programy pól pobierają te same pola źródłowe oraz wykonują te same operacje w tej samej kolejności;
5. drzewa `FROM` są równoważne z zachowaniem ich grupowania.

Podpis drzewa porządkuje kanonicznie dwoje dzieci każdego pojedynczego węzła `STREAM_ADD`, dlatego `a+b` może być równoważne `b+a`. Nie spłaszcza jednak drzewa i nie korzysta z łączności operatora. Jest to istotne dla trzech źródeł o różnych interwałach:

```rql
SELECT p[_] * q[_] + r[_] STREAM x1 FROM (p+q)+r
SELECT p[_] * q[_] + r[_] STREAM x2 FROM (q+p)+r
SELECT p[_] * q[_] + r[_] STREAM x3 FROM (r+q)+p
```

Zapytania `x1` i `x2` mogą współdzielić obliczenie, ponieważ zamieniają tylko dzieci tego samego wewnętrznego węzła. Zapytanie `x3` ma inne grupowanie i inny substrat pośredni; jego rytm uruchomienia może być inny, dlatego pozostaje niezależne.

Kolejność wejścia jest również widoczna dla pełnego skanu i kolejności projekcji. Następujących par nie wolno scalać:

```rql
SELECT *          STREAM d1 FROM a+b
SELECT *          STREAM d2 FROM b+a
SELECT a[0], b[1] STREAM n1 FROM a+b
SELECT b[1], a[0] STREAM n2 FROM b+a
```

### Zachowanie publicznego kontraktu

Optymalizacja współdzieli wyłącznie wewnętrzne obliczenie. Każdy jawny strumień zachowuje własną nazwę, schemat i deskryptor, reguły, retencję, politykę storage oraz artefakty. Automatyczne nazwy pól mogą zatem nadal różnić się między `c1` i `c2`, mimo że ich dane są identyczne. Nie jest to pełny alias: żaden publiczny strumień nie znika z planu, IPC ani storage.

Po utworzeniu wspólnego `STREAM_SELECT_*` kompilator usuwa osierocone substraty do punktu stałego. Podczas importu ad-hoc analiza jest ograniczona do nowych identyfikatorów, aby ponowna kompilacja nie przepisała strumieni już utworzonych w aktywnym planie.

Przebieg działa po `resolveFieldReferences()` i `expandIndexWildcards()`, ale przed `localizeFieldOffsets()`. Dzięki temu podpis pola porównuje tożsamość źródła i jego indeks, a nie lokalny offset zależny od kolejności argumentów `a+b` lub `b+a`.

Test `select_cse_commutative_add` sprawdza kształt planu oraz wykonanie. Obejmuje równoważne projekcje indeksowane i jawne listy pól, wartości NULL i ich metadane, osobne deskryptory publiczne, `SELECT *`, zmianę kolejności pól oraz dodatni i ujemny przypadek trzech źródeł. Test porównuje bajtowo dane równoważnych par i potwierdza różnicę wyników dla kontrprzykładów - patrz [Testy Integracyjne](../zalaczniki/testy-integracyjne.md).

## Eliminacja duplikatów substratów

Gdy kilka zapytań korzysta z tej samej operacji strumieniowej – np. `core0 + core1` – faza ekstrakcji substratów (`extractIntermediateStreams`) tworzy dla każdego z nich osobny substrat. Bez kolejnej fazy naprawczej w grafie powstawałyby równoległe, identyczne węzły pośrednie obliczające dokładnie tę samą wartość.

### Kiedy substrat jest tworzony

Substrat generowany jest dla każdego zapytania, którego program zawiera więcej niż jeden operator strumieniowy. Dotyczy to operatorów: `STREAM_ADD`, `STREAM_SUBTRACT`, `STREAM_HASH`, `STREAM_DEHASH_DIV`, `STREAM_DEHASH_MOD`, `STREAM_TIMEMOVE`, `STREAM_AGSE`. Warunek sprawdza funkcja `query::isReductionRequired()`.

Nowo powstałemu substratowi nadawana jest nazwa zbudowana z symbolu operacji, jej parametru oraz nazw operandów, np. `STREAM_ADD_core1_core0`, `STREAM_TIMEMOVE_2_core0` albo `STREAM_AGSE_1_10_core0` (funkcja `composeStreamName` w `compiler.cpp`). Parametr jest częścią tożsamości: dwa różne okna nad tym samym źródłem nie mogą otrzymać tej samej nazwy. Znaki niedozwolone w identyfikatorze są kodowane, np. liczba ujemna używa `N`, a kreska ułamkowa `_`.

Czytelna nazwa rośnie wraz ze złożonością klauzuli `FROM` i jest jednocześnie nazwą pliku substratu. Po przekroczeniu 200 bajtów kompilator zachowuje nazwę operatora, a resztę zastępuje stabilnym, 16-znakowym skrótem FNV-1a, np. `STREAM_ADD_x92741c15f69ba93f`. Dzięki temu szerokie wyrażenie nie przekracza systemowego `NAME_MAX`; ta sama struktura planu zawsze dostaje tę samą nazwę, a inna kolejność operandów daje inny skrót. `validateSubstratNameUniqueness()` odrzuca nazwę oznaczającą dwa różne programy, zarówno przy kolizji skrótu, jak i zwykłych nazw z podkreśleniami, np. `A_B + C` oraz `A + B_C`. Pierwsza kontrola odbywa się przed sortowaniem po nazwach, aby drugi program nie zniknął z planu; identyczne duplikaty są dozwolone. Kolejność opisują [Przebiegi kompilacji](przebiegi-kompilacji.md#validatesubstratnameuniqueness).

W programie zapytania macierzystego token operatora zastępowany jest tokenem `PUSH_STREAM` wskazującym na substrat.

### Prawo wynoszenia wspólnego przesunięcia czasu przed przeplot

> **ℹ️ Info** Polska nazwa jest świadomie opisowa i nie stanowi dosłownego tłumaczenia angielskiego terminu *matched interleave-shift factorization*, pozostawionego w angielskiej wersji dokumentacji.

Po wyodrębnieniu substratów i rozwiązaniu ich interwałów kompilator stosuje regułę algebraiczną:

\\[
(A > i) \mathbin{\\#} (B > k) \longrightarrow (A \mathbin{\\#} B) > (i+k),
\qquad i\Delta_{a}=k\Delta_{b}
\\]

Warunek \\(i\Delta_{a}=k\Delta_{b}\\) oznacza, że oba argumenty przeplotu są przesunięte o ten sam czas fizyczny. Bez tego warunku przekształcenie nie jest równoważne i kompilator pozostawia pierwotny plan.

Niech zredukowany stosunek \\(\Delta_a/\Delta_b\\) będzie równy \\(p/q\\). Ogon przeplotu chroni wszystkie fazy okresu \\(p+q\\), bo kompilator przegląda ten okres slot po slocie i bierze maksimum wymaganego opóźnienia - wzór i uzasadnienie w rozdziale [Formalne podstawy i dowody](../podstawy-matematyczne/formalne-podstawy-i-dowody.md).

Przesunięcie jest opóźnieniem realizacji przyczynowej: przesuwa **początek logiczny** `O` o `N`, a swój ogon ustawia na \\(\max(0,W_S-N)\\) - nie zmienia ciągu rekordów i nie wstawia prefiksu. Dla \\(\Delta_c=\Delta_a\Delta_b/(\Delta_a+\Delta_b)\\) warunek dopasowania daje dokładnie:

\\[
\frac{i\Delta_a}{\Delta_c}
=\frac{k\Delta_b}{\Delta_c}
=i+k
\\]

Dlatego przesunięcie każdego wejścia odpowiada tej samej liczbie `i+k` slotów wyjścia i początek logiczny obu stron jest identyczny. **Ogony identyczne nie są.** Strona sfaktoryzowana czyta treść wprost z przeplotu, a strona niesfaktoryzowana - dopiero po własnym przesunięciu składowych, więc czeka dłużej:

\\[
W_{\mathrm{RHS}}=\max\left(0,\;W_{\varphi(A,B)}-(i+k)\right)\le W_{\mathrm{LHS}}
\\]

Reguła zachowuje więc emitowany ciąg, interwał i `origin=`, a `tail=` może **zmniejszyć**. Jest optymalizacją opóźnienia, nie przepisaniem neutralnym; pełny dowód i kontrprzykład: [Formalne podstawy i dowody](../podstawy-matematyczne/formalne-podstawy-i-dowody.md).

Przed optymalizacją plan zawiera dwa substraty:

```
STREAM_TIMEMOVE_i_A = A > i
STREAM_TIMEMOVE_k_B = B > k
result = STREAM_TIMEMOVE_i_A # STREAM_TIMEMOVE_k_B
```

Po optymalizacji pozostaje jeden:

```
STREAM_HASH_A_B = A # B
result = STREAM_HASH_A_B > (i + k)
```

Przebieg `factorMatchedHashTimeMoves()` nie usuwa jawnych strumieni użytkownika ani substratów używanych przez innych konsumentów. Wykonuje się przed deduplikacją, dzięki czemu ujawniony substrat `A # B` może zostać następnie współdzielony z innym równoważnym planem.

Deklaracja dowolnej zmiennej `VAR` wyłącza R1 dla całego planu. Przeplot zachowuje wtedy ogon bez faktoryzacji, dzięki czemu odczyty `?VAR` i reguły `DO SET` zachowują swoje sloty. Szczegóły i regresję opisuje [przebieg `factorMatchedHashTimeMoves`](przebiegi-kompilacji.md#factormatchedhashtimemoves).

Test `issue202_hash_shift_e2e` wykonuje obie strony tożsamości na niezależnych kopiach plikowych źródeł danych. Obie strony są tu sfaktoryzowane do tej samej postaci, więc porównanie jest pełne: bajtowo artefakty `matched` i `CC`, ich metadane z pominięciem zarezerwowanego nagłówka, pełna sekwencja wobec wzorca wyprowadzonego z okresu przeplotu `B,A,A` oraz równość deklaracji (`origin=3` przy zerowym ogonie - \\(\tau_3\\) nad przeplotem o ogonie 2 pochłania go w całości). Żadna strona nie emituje rekordów zastępczych. Osobno `computeRequiredCapacities()` przydziela źródłu deklarowanemu `N+1+2` rekordów historii: `N+1` na sam zakres odczytu oraz dwa na wyprzedzenie czoła deklaracji, którego adresowanie indeksem logicznym nie skraca.

Test `r1_identity_nulls` sprawdza tę samą tożsamość dla stosunku \\(\Delta_a/\Delta_b=3/2\\), który wymaga maksimum fazowego \\(H_{a,b}=2\\), chociaż pierwsza faza wymaga tylko jednego slotu. Porównuje przepisany plan, zablokowaną przed przepisaniem lewą stronę i jawną prawą stronę. Plan przepisany i jawna prawa strona są równe w pełni. Lewa strona **zablokowana** przed przepisaniem ma ten sam początek logiczny i tę samą treść, ale ogon ściśle większy - porównanie obejmuje wspólny prefiks payloadu i mapy `NULL`, a osobna asercja wymaga, żeby strona sfaktoryzowana była ściśle dłuższa. Niepusty, okresowy rekord w całości `NULL` chroni przed ukryciem błędnego ogona przez brak danych. Testy jednostkowe kompilatora obejmują również stosunki \\(3/5\\), \\(7/11\\) i \\(160/147\\).

### Algorytm deduplikacji

Po ekstrakcji substratów i wyznaczeniu interwałów czasowych kompilator uruchamia krok `deduplicateSubstrats()`. Algorytm działa iteracyjnie – pętla `while(changed)` powtarza przeszukiwanie aż do momentu, gdy żadna para duplikatów nie zostanie już znaleziona.

W każdym przebiegu dla każdej pary substratów `(it, it2)` sprawdzane są kolejno pięć warunków równoważności:

1. **Interwał czasowy** – `it->rInterval == it2->rInterval`
2. **Długość programu** – liczba tokenów w `lProgram` musi być identyczna
3. **Długość schematu** – liczba pól w `lSchema` musi być identyczna
4. **Zawartość programu** – każdy token porównywany jest według typu polecenia (`getCommandID()`) i wartości parametru (`getVT()`)
5. **Zawartość schematu** – każde pole porównywane jest według typu (`rtype`), rozmiaru w bajtach (`rlen`) i liczności (`rarray`)

Jeśli wszystkie warunki są spełnione, substrat `it` uznawany jest za duplikat substratu `it2`. Kompilator przechodzi przez cały `coreInstance` i we wszystkich tokenach `PUSH_STREAM` odnoszących się do starej nazwy (`it->id`) podstawia nową nazwę (`it2->id`). Następnie duplikat jest usuwany z listy zapytań (`coreInstance.erase(it)`), a pętla startuje od początku.

### Miejsce w potoku kompilacji

Deduplikacja następuje po ustaleniu interwałów i wyniesieniu wspólnych przesunięć czasu, przed drugą kontrolą nazw substratów. Kolejność w `compiler::compile()` jest następująca:

<div class="timeline compact">

- `checkFunctionCalls` - nazwy i arność funkcji skalarnych
- `checkStreamReducerFieldRefs` - reduktor strumieniowy poza klauzulą `FROM`
- `expandStreamGenerators` - rozwinięcie rodzin strumieni
- `snapshotNamedSourceRefs` - migawka odwołań użytkownika
- `extractIntermediateStreams` - wyodrębnienie substratów
- `validateSubstratNameUniqueness` - pierwsza kontrola przed sortowaniem
- `expandSchemaWildcards` - rozwinięcie `*` oraz `[_]`
- `resolveStreamIntervals` - obliczenie interwałów czasowych
- `factorMatchedHashTimeMoves` - prawo wynoszenia wspólnego przesunięcia czasu przed przeplot
- **`deduplicateSubstrats` - eliminacja duplikatów ← ten krok**
- `validateSubstratNameUniqueness` - kontrola jednoznaczności nazw
- `resolveFieldReferences` - rozwiązanie referencji do pól
- `resolveWindowAggregates` - grupy agregatów okna rekordowego
- `inferFieldShapes` - kształt pól wynikowych
- `checkRuleConditionShapes` - obliczalność warunków reguł
- `simplifyFieldExpressions` - uproszczenie programów pól i reguł
- `shareEquivalentSelectComputations` - współdzielenie równoważnych obliczeń SELECT
- `localizeFieldOffsets` - wyznaczenie przesunięć pól
- `computeLogicalOrigin` - wyznaczenie początku logicznego
- `computeStartupLatency` - obliczenie ogonów startowych
- `computeRequiredCapacities` - obliczenie wymaganej historii
- `validateConstraints` - kontrola ograniczeń operatorów
- `applyCapacitiesToStreams` - zastosowanie pojemności
- `topologicalSort` - końcowy porządek producent–konsument

</div>

Wyniesienie wspólnego przesunięcia czasu przed przeplot i deduplikacja muszą nastąpić po rozwiązaniu interwałów, ponieważ obie operacje je porównują. Deduplikacja następuje po przepisaniu algebraicznym, aby mogła scalać ujawnione przez nie substraty przeplotu.

Współdzielenie obliczeń `SELECT` następuje dopiero po rozwiązaniu referencji i rozwinięciu `[_]`, ponieważ porównuje gotowe programy pól. Musi jednak poprzedzać lokalizację offsetów, aby równoważne źródła nie wyglądały na różne wyłącznie z powodu kolejności w lokalnym buforze wejściowym.

Każdy przebieg przepisujący (`factorMatchedHashTimeMoves`, `deduplicateSubstrats`, `shareEquivalentSelectComputations`) jest otoczony kontrolą `verifyUserFieldNamesPreserved()`. Nazwy pól publicznych strumieni są częścią deskryptora `.desc` i nie mogą zmienić się wskutek optymalizacji. Ogon jest liczony dopiero dla ostatecznego planu. Końcowe sortowanie topologiczne jest bezwarunkowe, ponieważ wcześniejsze sortowanie po interwale może umieścić szybszego konsumenta `#` przed jego producentami.

### Efekt w grafie zależności

Rozważmy zapytania:

```rql
DECLARE a UINT STREAM core0, 0.1 TEXTFILE 'datafile1.txt'
DECLARE a UINT STREAM core1, 0.1 TEXTFILE 'datafile2.txt'
SELECT str4[0] STREAM str4 FROM (core0+core1)>2
SELECT str5[0] STREAM str5 FROM (core0+core1)>3
```

Oba zapytania wymagają uprzedniego obliczenia sumy `core0+core1`.

Faza `extractIntermediateStreams` tworzy osobny substrat dla każdego zapytania, co daje dwa identyczne węzły pośrednie w grafie (Rys. 37):

<figure><img src="../assets/dedup_przed.svg" width="70%" alt="Graf przed deduplikacją: artefakty str4 (origin=2) i str5 (origin=3) korzystają z dwóch osobnych, identycznych substratów STREAM_ADD_core0_core1 połączonych z core0 i core1"><figcaption><p>Rys. 37. Graf przed deduplikacją - dwa identyczne substraty sumy core0+core1</p></figcaption></figure>

Po uruchomieniu `deduplicateSubstrats()` jeden z duplikatów jest usuwany, a wszystkie odwołania `PUSH_STREAM` przepinane są do ocalałego węzła. W grafie pozostaje jeden wspólny substrat (Rys. 38):

<figure><img src="../assets/dedup_po.svg" width="40%" alt="Graf po deduplikacji: oba artefakty str4 (origin=2) i str5 (origin=3) wskazują na jeden wspólny substrat STREAM_ADD_core0_core1 zależny od core0 i core1"><figcaption><p>Rys. 38. Graf po deduplikacji - jeden wspólny substrat, wygenerowany poleceniem: xretractor dedup.rql -c -d</p></figcaption></figure>

Graf po deduplikacji to dokładnie to, co zwraca `xretractor -c -d` - kompilator zawsze prezentuje wynik po wszystkich fazach optymalizacji.

## Wchłonięcie substratu przez jawny strumień

Pętla wewnętrzna w `deduplicateSubstrats()` nie sprawdza flagi `isSubstrat` dla kandydata `it2` - sprawdzenie to istnieje tylko w pętli zewnętrznej. Oznacza to, że substrat automatyczny może zostać wchłonięty nie tylko przez inny substrat, ale przez **dowolny strumień o identycznym programie i schemacie** - w tym przez strumień zdefiniowany jawnie przez użytkownika.

Rozważmy zapytanie zawierające wyłącznie złożone wyrażenie:

```rql
DECLARE a UINT STREAM core0, 0.1 TEXTFILE 'datafile1.txt'
DECLARE a UINT STREAM core1, 0.1 TEXTFILE 'datafile2.txt'
SELECT str4[0] STREAM str4 FROM (core0+core1)>2
```

`extractIntermediateStreams` wyodrębnia tutaj substrat `STREAM_ADD_core0_core1` dla wyrażenia `core0+core1`. Artefakt `str4` zależy od niego (Rys. 39):

<figure><img src="../assets/absorb_bez_mysum.svg" alt="Graf przed wchłonięciem substratu: artefakt str4 (origin=2) zależy od automatycznego substratu STREAM_ADD_core0_core1, wskazującego na core0 i core1"><figcaption><p>Rys. 39. Graf z automatycznym substratem STREAM_ADD_core0_core1</p></figcaption></figure>

Gdy użytkownik doda jawną deklarację strumienia będącego dokładnie tą samą sumą:

```rql
SELECT * STREAM mysum FROM core0+core1
```

substrat `STREAM_ADD_core0_core1` spełnia wszystkie warunki równoważności względem `mysum` - identyczny interwał, identyczny program tokenów, identyczny schemat pól. Faza `deduplicateSubstrats()` usuwa substrat i przepina wszystkie odwołania `PUSH_STREAM` na `mysum`. Substrat znika z grafu w zupełności (Rys. 40):

<figure><img src="../assets/absorb_z_mysum.svg" alt="Graf po wchłonięciu substratu: automatyczny węzeł został zastąpiony przez jawny artefakt mysum (interval=1/10), od którego zależy str4 (origin=2)"><figcaption><p>Rys. 40. Graf po dodaniu SELECT * STREAM mysum FROM core0+core1 - substrat zastąpiony przez jawny strumień</p></figcaption></figure>

Efekt uboczny: `mysum` staje się węzłem wspólnym - obsługuje zarówno własnych konsumentów, jak i tych, którzy wcześniej korzystali z automatycznego substratu. Użytkownik zyskuje przy tym jawną nazwę dla wyników pośrednich i może odpytywać je przez `xqry`.

## Aktualizacja schematu po wchłonięciu

Samo przepięcie tokenów `PUSH_STREAM` to za mało. Każdy strumień przechowuje w `lSchema` sekwencję instrukcji opisujących, jak zbudować wartość wyjściową każdego pola - w tym tokeny `PUSH_ID(nazwa_strumienia, N)`, które mówią: „weź N-te pole z bufora wejściowego o nazwie `nazwa_strumienia`". Gdy substrat zostaje wchłonięty, te tokeny wciąż odnoszą się do starej, usuniętej nazwy substratu. Krok `localizeFieldOffsets()` buduje mapę offsetów ze źródeł klauzuli `FROM` - tokenów `PUSH_STREAM` w programie oraz źródeł schowanych za substratami kompilatora - i według niej zamienia każdy `PUSH_ID(źródło, N)` na pozycję we własnym buforze wejściowym. Nazwa, której w mapie nie ma, przerywa kompilację błędem krytycznym, bo jej pozycji nie da się wyznaczyć.

### Scenariusz błędu przy niezerowym offsecie

Rozważmy zapytanie:

```rql
DECLARE a INTEGER STREAM s1, 1 BINFILE 'data1.dat'
DECLARE b INTEGER STREAM s2, 1 BINFILE 'data2.dat'
DECLARE c INTEGER STREAM s3, 1 BINFILE 'data3.dat'

SELECT * STREAM mysum  FROM s1+s2
SELECT * STREAM merged FROM s3+(s1+s2)
```

Kompilator tworzy substrat `STREAM_ADD_s1_s2`. Strumień `merged` ma dwa źródła: `s3` (offset 0) i substrat `STREAM_ADD_s1_s2` (offset 1, bo s3 zajmuje pozycję 0). Dla pól pochodzących z substratu funkcja `buildOutputSchema` zapisuje w `merged.lSchema` tokeny:

```rasm
PUSH_ID(STREAM_ADD_s1_s2, 0)   ← pole STREAM_ADD_s1_s2_1 (a z s1)
PUSH_ID(STREAM_ADD_s1_s2, 1)   ← pole STREAM_ADD_s1_s2_2 (b z s2)
```

Po wchłonięciu `deduplicateSubstrats()` przepina `PUSH_STREAM` z `STREAM_ADD_s1_s2` na `mysum`. Bez aktualizacji `lSchema` tokeny `PUSH_ID` nosiłyby jednak starą nazwę, której `localizeFieldOffsets()` nie znajdzie w mapie offsetów. Dziś kończy się to błędem krytycznym kompilacji. Do 2026-09-14 brakujący klucz dostawał po cichu offset 0, czyli pozycję `s3` - pola z `mysum` były wtedy odczytywane z offsetu 0 zamiast z offsetu 1, a kompilator o tym nie informował.

### Poprawka: aktualizacja lSchema w deduplicateSubstrats

Aby uniknąć tej rozbieżności, `deduplicateSubstrats()` po zaktualizowaniu tokenów `PUSH_STREAM` wykonuje dodatkowy przebieg przez `lSchema` wszystkich zapytań i przepisuje:

- tokeny `PUSH_ID(stara_nazwa, N)` na `PUSH_ID(nowa_nazwa, N)` - to przypadek pól z `buildOutputSchema` dla `STREAM_ADD`,
- tokeny `PUSH_ID2("stara_nazwa[N]")` na `PUSH_ID2("nowa_nazwa[N]")` - to przypadek symbolicznych nazw tworzonych przez `buildOutputSchema` dla `STREAM_TIMEMOVE`, `STREAM_HASH`, `STREAM_SUBTRACT`.

Po poprawce wyjście kompilatora (`xretractor -c`) dla strumienia `merged` z powyższego przykładu wygląda poprawnie:

```rasm
merged(1/1)
        :- PUSH_STREAM(s3)
        :- PUSH_STREAM(mysum)
        :- STREAM_ADD
        s3_0: INTEGER
                PUSH_ID(merged[0])
        STREAM_ADD_s1_s2_1: INTEGER
                PUSH_ID(merged[1])
        STREAM_ADD_s1_s2_2: INTEGER
                PUSH_ID(merged[2])
```

Pola pochodzące z `mysum` zaczynają się od offsetu 1 (`merged[1]`, `merged[2]`), co odpowiada faktycznej pozycji `mysum` w buforze `merged` - po polu `s3_0` ze strumienia `s3` na pozycji 0. Pola zachowują nazwę wchłoniętego substratu: nazwy pól strumieni użytkownika trafiają do deskryptora `.desc`, więc ustala się je przed optymalizacjami, a kontrola `verifyUserFieldNamesPreserved()` pilnuje, by deduplikacja ich nie zmieniła.

### Kaskadowe wchłonięcie

> **_NOTE:_** Opisana funkcjonalność ma pokrycie w testach: `issue167_dedup_cascaded`, `issue167_dedup_field_names`, `issue167_dedup_nonzero_offset`, `issue167_dedup_positive`, `issue167_triarg` opisanych w załączniku pt. [Testy Integracyjne](../zalaczniki/testy-integracyjne.md).

`deduplicateSubstrats()` działa iteracyjnie (`while(changed)`), co pozwala na wielokrokowe wchłonięcia. W przykładzie:

```rql
SELECT * STREAM mysum   FROM s1+s2
SELECT * STREAM shifted FROM (s1+s2)>1
SELECT * STREAM merged  FROM s3+((s1+s2)>1)
```

w pierwszej rundzie `mysum` wchłania `STREAM_ADD_s1_s2` i przepisuje jego nazwy - również w schemacie pośredniego substratu `STREAM_TIMEMOVE_1_STREAM_ADD_s1_s2`. Dzięki temu w drugiej rundzie `shifted` może wchłonąć ten substrat (warunek programowy jest teraz spełniony, bo oba wskazują na `mysum`). Po dwóch rundach w planie nie pozostaje żaden substrat automatyczny, a `merged` korzysta bezpośrednio z `s3` i `shifted`.
