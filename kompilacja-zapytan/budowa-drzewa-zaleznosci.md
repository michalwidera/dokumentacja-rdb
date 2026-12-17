# Budowa drzewa zależności

Drzewo zależności to plan realizacji zapytań w postaci grafu skierowanego. Jest to struktura danych, która budowana jest w trakcie kompilacji oraz modyfikowana w trakcie dodawania zapytań AdHoc. Korzeniami tego grafu są deklaracje efemerydów. Wszelkiej postaci deklaracje tworzące obiekty zewnętrzne – tzw. Źródła danych. Wewnątrz grafu występują artefakty i substraty. Na końcu łańcucha przetwarzania znajdują się artefakty – jako wyniki końcowe łańcucha.

Taka konstrukcja to graf skierowany. Graf, który posiada wiele korzeni i wiele wierzchołków końcowych. Wewnątrz grafu znajdują się węzły łączące. Każdy węzeł znajduje się na drodze od korzenia do wierzchołka końcowego. Najlepiej to zwizualizuje przykład.

Na początku rozważmy następujące trywialne zapytanie:

```rql
DECLARE a UINT STREAM core0, 0.1 TEXTFILE 'datafile1.txt'
SELECT str1[0] STREAM str1 FROM core0
```

Graf, w którym uwypuklone zostaną dependencje pomiędzy poszczególnymi obiektami uzyskamy w następujący sposób (Rys. 33):

```
$ xretractor -c query5.rql -d > out.dot && dot -Tsvg out.dot -o out.svg
```

Pełny opis flag `-d -f -s` i interpretacja wyjścia - patrz [Debugowanie kompilacji](debugowanie-kompilacji.md).

<figure><img src="../assets/dependencja_efemeryda_artefakt.svg" alt="Graf zależności z jednym źródłem: artefakt str1 (interval=1/10) skierowany krawędzią do deklaracji core0 (interval=1/10)"><figcaption><p>Rys. 33. Dependencja efemeryd-artefakt</p></figcaption></figure>

Skomplikujmy trochę ten graf dodając dwie deklaracje efemerydów i dodatkowy artefakt.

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

Jak widać na Rys. 35 strumień str3 nie jest zależny bezpośrednio od danych dostarczanych przez strumienie core0 i core1. Zapytania tworzą graf zależności a kolejności ich wywoływania jest uporządkowana. Wartość interwału w strumieniach rośnie w kierunku korzeni. Wzrost w kierunku korzenia wynika z równań wyznaczających interwały opracowanej algebry.

Proszę zwrócić uwagę, że zapytania w pliku rql przetwarzane są sekwencyjnie. Próba odwołania się w zapytaniu do obiektu, który nie jest jeszcze zdefiniowany, skończy się błędem kompilacji.

W przypadku dołączenia do drzewa zależności następującego zapytania wytworzymy dodatkowy substrat.

```rql
SELECT str4[0] STREAM str4 FROM (core1+core0)>2
```

Tak dołączone zapytanie spowoduje modyfikację drzewa zależności w sposób przedstawiony na Rys. 36.

<figure><img src="../assets/dependencja_z_substratem.svg" alt="Graf zależności z automatycznym substratem: artefakt str4 (interval=1/10, origin=2) zależy od brązowego węzła substratu STREAM_ADD_core1_core0 (Auto), odwołującego się do core0 i core1"><figcaption><p>Rys. 36. Dependencja z substratem</p></figcaption></figure>

Substrat został oznaczony innym kolorem oraz oznaczeniem Auto znajdującym się obok interwału czasowego.

Graf zależności musi być acyklicznym grafem skierowanym (DAG). Próba zdefiniowania strumienia odwołującego się do własnych wyników tworzy cykl i kończy się błędem kompilacji. Mechanizm wykrywania opisany jest w rozdziale [Wykrywanie pętli w kompilacji](wykrywanie-petli.md).

> **_NOTE:_** Opisana funkcjonalność ma pokrycie w teście: `subquery` opisanym w załączniku pt. [Testy Integracyjne](../zalaczniki/testy-integracyjne.md).
