# Budowa drzewa zależności

Kompilator buduje plan zapytania jako skierowany graf zależności. Wspólne źródło może zasilać kilka strumieni, więc graf nazywany tu drzewem może mieć wiele ścieżek do tego samego wierzchołka. Dodanie zapytania ad hoc może rozszerzyć graf.

Dane płyną od źródeł zadeklarowanych przez `DECLARE` przez substraty i artefakty do wyników końcowych. Na rysunkach strzałka wskazuje zależność w przeciwnym kierunku. Wychodzi ze strumienia wynikowego i prowadzi do jego argumentu.

Zapiszmy pierwszy przykład w pliku `query5.rql`.

```rql
DECLARE a UINT STREAM core0, 0.1 TEXTFILE 'datafile1.txt'
SELECT str1[0] STREAM str1 FROM core0
```

Aby narysować graf zależności z przezroczystym tłem (rys. 33), przekażmy wynik kompilacji do programu `dot` z pakietu Graphviz.

```
$ xretractor -c query5.rql -d -p > out.dot && dot -Tsvg out.dot -o out.svg
```

Pełny opis flag `-d -f -s` i interpretacja wyjścia - patrz [Debugowanie kompilacji](debugowanie-kompilacji.md).

<figure><img src="../assets/dependencja_efemeryda_artefakt.svg" alt="Graf zależności z jednym źródłem: artefakt str1 (interval=1/10) skierowany krawędzią do deklaracji core0 (interval=1/10)"><figcaption><p>Rys. 33. Dependencja efemeryd-artefakt</p></figcaption></figure>

Dodajmy drugą deklarację źródła i jeszcze jeden artefakt.

```rql
DECLARE a UINT STREAM core0, 0.1 TEXTFILE 'datafile1.txt'
DECLARE a UINT STREAM core1, 0.1 TEXTFILE 'datafile2.txt'
SELECT str1[0] STREAM str1 FROM core0
SELECT str2[0] STREAM str2 FROM core0 + core1
```

Graf zależności dla powyższego zestawu zapytań prezentuje się następująco (Rys. 34):

<figure><img src="../assets/dependencja_efemerydy_artefakty.svg" alt="Graf zależności z dwoma źródłami i dwoma artefaktami: str1 zależy od core0, a str2 od core0 i core1 (wszystkie o interwale 1/10)"><figcaption><p>Rys. 34. Dependencja efemerydy-artefakty</p></figcaption></figure>

Zbudujmy dodatkowy węzeł zależny od artefaktów. Najprościej dodać następujące zapytanie na końcu:

```rql
SELECT str3[0] STREAM str3 FROM str1#str2
```

Graf zmieni swoją postać:

<figure><img src="../assets/dependencja_efemerydy_artefakty_artefakty.svg" alt="Wielopoziomowy graf zależności: artefakt str3 (interval=1/20, tail=1) zależy od artefaktów str1 i str2, które odwołują się do deklaracji core0 i core1"><figcaption><p>Rys. 35. Dependencja efemerydy-artefakty-artefakty</p></figcaption></figure>

Na Rys. 35 strumień `str3` zależy od `core0` i `core1` za pośrednictwem `str1` i `str2`. Idąc wzdłuż strzałek od `str3` do jego argumentów, przechodzimy od interwału 1/20 s do 1/10 s. Kierunek zmiany zależy od operatora. Na przykład `core0-1` ma interwał 1 s, choć interwał `core0` wynosi 1/10 s.

Parser czyta plik sekwencyjnie. Zależności między strumieniami rozwiązuje później kompilator, więc `SELECT` może odwołać się do strumienia zdefiniowanego dalej w pliku. Brak definicji albo cykl zależności powoduje błąd kompilacji. Dla `RULE`, `LET`, `VAR` i `DEFAULT VOLATILE` obowiązują [ograniczenia kolejności](./).

W przypadku dołączenia do drzewa zależności następującego zapytania wytworzymy dodatkowy substrat.

```rql
SELECT str4[0] STREAM str4 FROM (core1+core0)>2
```

Tak dołączone zapytanie spowoduje modyfikację drzewa zależności w sposób przedstawiony na Rys. 36.

<figure><img src="../assets/dependencja_z_substratem.svg" alt="Graf zależności z automatycznym substratem: artefakt str4 (interval=1/10, origin=2) zależy od brązowego węzła substratu STREAM_ADD_core1_core0 (Auto), odwołującego się do core0 i core1"><figcaption><p>Rys. 36. Dependencja z substratem</p></figcaption></figure>

Substrat został oznaczony innym kolorem oraz oznaczeniem Auto znajdującym się obok interwału czasowego.

Graf zależności musi być acyklicznym grafem skierowanym (DAG). Próba zdefiniowania strumienia odwołującego się do własnych wyników tworzy cykl i kończy się błędem kompilacji. Mechanizm wykrywania opisany jest w rozdziale [Wykrywanie pętli w kompilacji](wykrywanie-petli.md).

> **ℹ️ Info**
>
> Scenariusz `subquery` sprawdza kompilację i graf DOT dla zagnieżdżonych operacji przeplotu i przesunięcia. Zobacz [Testy integracyjne](../zalaczniki/testy-integracyjne.md).
