# Algebra regularnych serii czasowych

Algebra – rozumiana jako konstrukcja w postaci zdefiniowanego zbioru i zdefiniowanych operacji na nim, stanowi podstawę dla opracowanego deklaratywnego język zapytań. W dalszej części pracy odnosząc się do Algebry (bez dodatkowego przymiotnika) będę ją rozumiał jako Algebrę regularnych serii czasowych. Jeśli będę chciał odwołać się do Algebry Relacji – jasno wyspecyfikuję przymiotnik.

Zaproponowałem \[[3](../literatura.md#3)] następującą definicje regularnej serii czasowej (tzw. Modelu danych) oraz następujące operacje i definicje.

> **✅ Uwaga**
>
> Przez strumień danych rozumiemy uporządkowaną parę S := (s<sub>n</sub>,∆) – gdzie pierwszy element to uporządkowania seria danych a drugi, oznaczony symbolem delty to regularny odstęp czasu pomiędzy kolejnymi elementami serii danych.


Przyjmujemy przy tym stałą konwencję indeksowania: indeksy strumienia biegną od zera, a element s<sub>n</sub> niesie domyślny (niejawny) znacznik czasu (n+1)·∆. Innymi słowy – pierwszy element strumienia pojawia się po upływie pełnego odstępu ∆ od chwili powstania strumienia. Znacznik czasu nie jest przenoszony w krotce; wynika z pozycji n i tempa ∆. To właśnie ten różnicowy model danych odróżnia system od klasycznych DSMS, w których strumień jest wielozbiorem par ⟨s,τ⟩ ze stemplem czasowym w każdej krotce.

Tak zdefiniowaną serię danych w systemie określam jako strumień danych. Taki regularnie przepływający przez system zestaw danych, zazwyczaj opisany schematem danych zawiera pola różnych typów. Każdy odczyt występuje w równym odstępie czasu pomiędzy kolejnymi pomiarami. Taka konstrukcja bardziej przypomina sygnał cyfrowy niż nieregularny strumień danych – jednak oznaczenie jej jako strumień w dalszej części prac badawczych okaże się uzasadnione.

> **ℹ️ Info**
>
> Uwaga:\
> Pojęcie strumień i Seria czasowa w tej pracy używane są zamiennie i oznaczają to samo.\
> Formalnie w literaturze naukowej strumień oznaczany jest jako zbiór par (a,t) – gdzie a oznacza krotkę, a czast oznacza jej moment zarejestrowania lub wystąpienia.\
> W strumieniu dopuszczalne są krotki, których czas t pokrywa się dla różnych krotek. W przypadku serii czasowej rozróżniamy dwa typy serii – regularne i nieregularne.\
> \- W przypadku serii nieregularnych – seria to sekwencja uporządkowanych krotek w czasie – {a<sub>t</sub>,t<sub>n</sub>}, gdzie czas t<sub>n</sub> jest unikalny w zbiorze dla każdej krotki.\
> \- Natomiast seria regularnej serii czasowej może zostać opisana sekwencją krotek i regularnym odstępem czasu pomiędzy ich występowaniem – ({a<sub>t</sub>},D) – i to ta ostatnia definicja jest bazą dalszych operacji w opracowanym systemie.


Operacje jakie możemy na takim zbiorze danych wykonać zdefiniowałem następująco:

* przeplot i rozplątanie
* suma i różnica
* przesunięcie sekwencji
* agregacja i serializacja

Przeplot dwóch strumieni A i B oznaczamy symbolem `#`. Dla dodatnich interwałów \\(\Delta_a\\) i \\(\Delta_b\\) definiujemy strumień `C = A # B` równaniem

\\[
c_n=\left\\{
\begin{array}{cc}
b_{n-\lfloor nz\rfloor} & \lfloor nz\rfloor = \lfloor(n+1)z\rfloor \\\\
a_{\lfloor nz\rfloor} & \lfloor nz\rfloor \ne \lfloor(n+1)z\rfloor
\end{array}
\right. ,\qquad z=\frac{\Delta_b}{\Delta_a+\Delta_b},\qquad
\Delta_c=\frac{\Delta_a\Delta_b}{\Delta_a+\Delta_b}.
\\]

Wśród pierwszych \\(n\\) rekordów C jest dokładnie \\(\lfloor nz\rfloor\\) rekordów A. Jeżeli po zwiększeniu \\(n\\) o jeden ta liczba rośnie, kolejny rekord pobieramy z A. W przeciwnym razie pobieramy go z B. Ponieważ \\(0<z<1\\), przeplot zaczyna się od \\(b_0\\).

**Rozplątanie (rozplot)** pozwala odzyskać każdą ze składowych przeplotu. Lewym argumentem operatora jest strumień C, a prawym liczba wymierna określająca interwał **drugiej składowej**. Interwał ten musi być dłuższy od \\(\Delta_c\\), ponieważ częstość przeplotu jest sumą częstości obu składowych.

**Rozplot lewostronny** (`&`) odzyskuje A. Podajemy interwał \\(\Delta_b\\) strumienia B.

\\[
a_n=c_{n+\left\lceil (n+1)\Delta_a/\Delta_b\right\rceil},\qquad
\Delta_a=\frac{\Delta_c\Delta_b}{\Delta_b-\Delta_c},\qquad
0<\Delta_c<\Delta_b.
\\]

**Rozplot prawostronny** (`%`) odzyskuje B. Podajemy interwał \\(\Delta_a\\) strumienia A.

\\[
b_n=c_{n+\left\lfloor n\Delta_b/\Delta_a\right\rfloor},\qquad
\Delta_b=\frac{\Delta_c\Delta_a}{\Delta_a-\Delta_c},\qquad
0<\Delta_c<\Delta_a.
\\]

Dla \\(\Delta_a=1/2\\) s i \\(\Delta_b=1\\) s przeplot ma interwał \\(1/3\\) s. Wyrażenie `C & 1` odtwarza zatem A, a `C % 1/2` odtwarza B. Odzyskujemy kolejność i wartości rekordów oraz interwał każdej składowej. Chwila dostępności rekordu zależy także od [ogona startowego](ogony-i-obserwowalnosc-operatorow.md#ogony-operatorów-fazowych).

Sumę `C = A + B` zdefiniowałem wzorem

\\[
c_{n}=\left\\{ 
\begin{array}{cc}
a_{n}|b_{ \left\lfloor  \frac{n\Delta_{a}}{\Delta_{b}} \right\rfloor }  & \Delta_{a}\leq \Delta_{b} \\\\ 
a_{ \left\lfloor  \frac {n\Delta_{b}}{\Delta_{a}} \right\rfloor }|b_{n} & \Delta_{a}>\Delta_{b}
\end{array}
\right. ,\Delta_{c}=\min \left( \Delta_{a},\Delta_{b}\right)
\\]

Szybszy strumień narzuca tempo wyniku. Każdy jego element zostaje sklejony z elementem zajmującym współindeksowany slot strumienia wolniejszego. Symbol `|` oznacza konkatenację krotek.

Różnica `M = C - r` wybiera ze strumienia C całe rekordy. Jej prawy argument \\(r\\) określa docelowy interwał wyniku.

\\[
m_n=c_{\left\lceil nr/\Delta_c\right\rceil},\qquad
\Delta_m=r,\qquad r\geq\Delta_c>0.
\\]

Przy \\(r=\Delta_c\\) zachowujemy wszystkie rekordy. Przy \\(r>\Delta_c\\) wybieramy z C tylko część z nich. Jeżeli C jest sumą A i B, to dla \\(r=\Delta_a\\) pola pochodzące z A odtwarzają kolejne rekordy A. Aby otrzymać samą składową A, trzeba jeszcze wybrać te pola na liście `SELECT`.

Wykonanie przyczynowe rozszerza matematyczny strumień S = (s<sub>n</sub>, ∆) o **początek logiczny** O<sub>S</sub> ∈ ℕ oraz **ogon startowy** W<sub>S</sub> ∈ ℕ. Początek logiczny wskazuje indeks pierwszego rekordu, który w ogóle istnieje, a ogon określa, przez ile kolejnych slotów istniejący rekord nie jest jeszcze gotowy. Żaden z tych slotów nie jest rekordem: silnik nie wstawia zer ani zastępczych rekordów all-null.

\\[
\widehat{S} := \left((s_n,\Delta),O_S,W_S\right)
\\]

Operację przesunięcia definiujemy jako odczyt starszego indeksu: rekord wynikowy \\(n\\) niesie treść rekordu \\(n-m\\) producenta. W realizacji przyczynowej:

\\[
O_{\tau_m(S)}=O_S+m,
\qquad
W_{\tau_m(S)}=\max(0,W_S-m),
\qquad m\in\mathbb{N}
\\]

Przesunięcie nie odrzuca elementów źródła i nie wytwarza prefiksu. Przenosi opóźnienie do początku logicznego, a odczyt starszego rekordu może pochłonąć część ogona producenta. Kompilator raportuje obie wielkości jako `origin=` i `tail=`. Runtime nie emituje rekordów w żadnym ze slotów milczenia, których jest `origin + tail`. Szczegóły: [Ogony, początki logiczne i obserwowalność operatorów](ogony-i-obserwowalnosc-operatorow.md).

Operację przesunięcia oznaczać będę za pomocą >.

Ostatnią operacją w ramach zdefiniowanej algebry jest operacja agregacji i serializacji – w skrócie Agse. O ile wydaje się że to dwie oddzielne operacje, zdefiniowałem dwuargumentowy operator implementujący logikę ruchomego okna danych. Pierwszym argumentem jest skok okna, drugim jest jego szerokość. Skok jest liczbą naturalną o ile ruchome okno danych należy przesunąć nad strumieniem. Zakładamy że źródłowy strumień danych rozbity zostaje względem schematu danych, modyfikując jego szybkość napływu. Szerokość okna jest liczbą całkowitą, różną od zera. Wartości ujemne szerokości przenoszą kolejność tworzonych elementów w odbiciu lustrzanym. Wartości dodatnie – zachowują sekwencyjny charakter tworzonych ruchomych okien danych.

Operację Agse oznaczać będę znakiem @.

Podsumowując, algebra będąca podstawą dla deklaratywnego języka zapytań prezentuje się następująco:

\\[
A_{rql}::=((s_n,\Delta_s), (\\#,\\&,\\%,+,-,>,@))
\\]

Gdzie pierwszy element pary definiującej algebrę to model danych (s\_n - seria danych, ∆\_s - jej regularny odstęp czasu) a drugi to zdefiniowane formalnie na tym modelu danych operacje.
