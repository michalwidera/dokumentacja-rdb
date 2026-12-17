# Implementacja modelu

Równania algebry zaimplementowałem pierwotnie w języku Python. Jest to znany mi najbardziej efektywny sposób modelowania i numerycznego weryfikowania hipotez. Do obliczeń na liczbach wymiernych użyłem typu `Fraction` z modułu `fractions`. W przykładach wystarczą nam początkowe fragmenty strumieni. Aby łatwo rozpoznać pochodzenie każdego elementu, oznaczymy rekordy A liczbami, a rekordy B literami.

### Operacja przeplotu

Zacznijmy od dwóch strumieni o jednakowych interwałach. Funkcja `hash` tworzy pierwszych 20 rekordów przeplotu. Zmienna `j` podaje, ile rekordów A pobraliśmy przed krokiem `i`.

**Kod źródłowy**

```python
from fractions import Fraction
from math import floor

A = range(1, 24)
deltaA = Fraction(1, 2)
B = list("abcdefghijklmnopqrstuvwxyz")
deltaB = Fraction(1, 2)

def hash(A, deltaA, B, deltaB):
    z = deltaB / (deltaA + deltaB)
    C = []
    for i in range(20):
        j = floor(i * z)
        if j == floor((i + 1) * z):
            C.append(B[i - j])
        else:
            C.append(A[j])
    return C, deltaA * deltaB / (deltaA + deltaB)

def main():
    print("A:", A[:10], "deltaA:", deltaA)
    print("B:", B[:10], "deltaB:", deltaB)
    C, deltaC = hash(A, deltaA, B, deltaB)
    D, deltaD = hash(B, deltaB, A, deltaA)
    print("Hash(A,B):", C[:10], "deltaHash:", deltaC)
    print("Hash(B,A):", D[:10], "deltaHash:", deltaD)

if __name__ == '__main__':
    main()
```

**Wynik**

```
$ python hash.py
A: range(1, 11) deltaA: 1/2
B: ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j'] deltaB: 1/2
Hash(A,B): ['a', 1, 'b', 2, 'c', 3, 'd', 4, 'e', 5] deltaHash: 1/4
Hash(B,A): [1, 'a', 2, 'b', 3, 'c', 4, 'd', 5, 'e'] deltaHash: 1/4
```

Przeplot zaczyna się od rekordu prawego argumentu. Zamiana kolejności argumentów zachowuje interwał wyniku, ale zmienia kolejność rekordów. Przeplot nie jest więc przemienny.

### Operacja rozplątania

Przy równych interwałach wystarczyłoby wybierać z przeplotu co drugi rekord. Zmieńmy teraz tylko `deltaB` na `Fraction(1)`. W przeplocie `C = A # B` po każdej literze występują dwie liczby. Pierwsze sześć liczb znajdziemy pod indeksami 1, 2, 4, 5, 7, 8, a pierwsze sześć liter pod indeksami 0, 3, 6, 9, 12, 15.

Oba poniższe programy można uruchomić niezależnie. Każdy buduje ten sam przeplot i sprawdza, czy [rozplot](algebra-regularnych-serii-czasowych.md) odtwarza sześć pierwszych rekordów oraz interwał wybranej składowej.

**Rozplot lewostronny (`&`, `Div`)**

Aby odzyskać A, przekazujemy funkcji `Div` interwał B. Z niego i z interwału C obliczamy `deltaA`. Indeks w C wyznaczamy za pomocą sufitu.

```python
from fractions import Fraction
from math import ceil, floor

A = range(1, 24)
deltaA = Fraction(1, 2)
B = list("abcdefghijklmnopqrstuvwxyz")
deltaB = Fraction(1)

def hash(A, deltaA, B, deltaB):
    z = deltaB / (deltaA + deltaB)
    C = []
    for i in range(20):
        j = floor(i * z)
        if j == floor((i + 1) * z):
            C.append(B[i - j])
        else:
            C.append(A[j])
    return C, deltaA * deltaB / (deltaA + deltaB)

def Div(C, deltaC, deltaB):
    if not 0 < deltaC < deltaB:
        raise ValueError("Wymagane 0 < deltaC < deltaB")
    deltaA = deltaC * deltaB / (deltaB - deltaC)
    result = [C[i + ceil((i + 1) * deltaA / deltaB)] for i in range(6)]
    return result, deltaA

def main():
    C, deltaC = hash(A, deltaA, B, deltaB)
    result, deltaDiv = Div(C, deltaC, deltaB)
    print("Hash(A,B):", C[:10], "deltaHash:", deltaC)
    print("Div(Hash):", result, "deltaDiv:", deltaDiv)
    assert result == list(A[:6]) and deltaDiv == deltaA

if __name__ == '__main__':
    main()
```

**Wynik**

```
$ python dehash_div.py
Hash(A,B): ['a', 1, 2, 'b', 3, 4, 'c', 5, 6, 'd'] deltaHash: 1/3
Div(Hash): [1, 2, 3, 4, 5, 6] deltaDiv: 1/2
```

**Rozplot prawostronny (`%`, `Mod`)**

Aby odzyskać B, przekazujemy funkcji `Mod` interwał A. Tym razem obliczamy `deltaB`, a do wyznaczenia indeksu w C używamy podłogi.

```python
from fractions import Fraction
from math import floor

A = range(1, 24)
deltaA = Fraction(1, 2)
B = list("abcdefghijklmnopqrstuvwxyz")
deltaB = Fraction(1)

def hash(A, deltaA, B, deltaB):
    z = deltaB / (deltaA + deltaB)
    C = []
    for i in range(20):
        j = floor(i * z)
        if j == floor((i + 1) * z):
            C.append(B[i - j])
        else:
            C.append(A[j])
    return C, deltaA * deltaB / (deltaA + deltaB)

def Mod(C, deltaC, deltaA):
    if not 0 < deltaC < deltaA:
        raise ValueError("Wymagane 0 < deltaC < deltaA")
    deltaB = deltaC * deltaA / (deltaA - deltaC)
    result = [C[i + floor(i * deltaB / deltaA)] for i in range(6)]
    return result, deltaB

def main():
    C, deltaC = hash(A, deltaA, B, deltaB)
    result, deltaMod = Mod(C, deltaC, deltaA)
    print("Hash(A,B):", C[:10], "deltaHash:", deltaC)
    print("Mod(Hash):", result, "deltaMod:", deltaMod)
    assert result == B[:6] and deltaMod == deltaB

if __name__ == '__main__':
    main()
```

**Wynik**

```
$ python dehash_mod.py
Hash(A,B): ['a', 1, 2, 'b', 3, 4, 'c', 5, 6, 'd'] deltaHash: 1/3
Mod(Hash): ['a', 'b', 'c', 'd', 'e', 'f'] deltaMod: 1
```

**Kiedy dostępny jest pierwszy rekord?**

Skrypty wyznaczają wartości i interwały. W planie rekord o indeksie \\(n\\) jest dostępny w chwili \\((n+1+W)\Delta\\), gdzie \\(\Delta\\) jest interwałem wyniku, a \\(W\\) jego [ogonem startowym](ogony-i-obserwowalnosc-operatorow.md#ogony-operatorów-fazowych) wyrażonym w slotach tego wyniku. Przyjmijmy, że oba źródła zaczynają się od indeksu 0 i mają zerowe ogony.

W każdym z trzech przypadków `Div` odtwarza interwał A, a `Mod` interwał B. Ostatnie dwie kolumny podają chwile, w których otrzymujemy pierwszy rekord każdej składowej.

| Interwały A i B [s] | Interwał C [s] | Ogony C, `Div`, `Mod` | Pierwszy wynik `Div` [s] | Pierwszy wynik `Mod` [s] |
|---|---|---|---|---|
| 1/2, 1/2 | 1/4 | 1, 1, 0 | 1 | 1/2 |
| 1/2, 1 | 1/3 | 2, 2, 0 | 3/2 | 1 |
| 1, 1/2 | 1/3 | 1, 1, 1 | 2 | 1 |

W drugim wierszu `Mod` odczytuje literę `'a'` z pozycji 0 w C po (0 + 1 + 2)·⅓ s = 1 s. Liczba `1` zajmuje pozycję 1 w C i jest dostępna po (1 + 1 + 2)·⅓ s = 4/3 s. Strumień `Div` ma interwał ½ s, więc może wydać tę liczbę dopiero po 3/2 s. W dwóch wcześniejszych slotach nie emituje żadnego rekordu.

### Operacja sumy

Sumowanie łączy rekordy dwóch strumieni w rytmie szybszego z nich. W tym przykładzie każda litera występuje w dwóch kolejnych rekordach wyniku.

**Kod źródłowy**

```python
# operacja sumowania dwóch list z określonymi krokami (delta).
from fractions import Fraction
from math import floor, ceil

A = range(1, 24)
deltaA = Fraction(1, 2)
B = list(map(chr, range(ord('a'), ord('z')+1)))
deltaB = Fraction(1)

def sum(A: list, deltaA: Fraction, B: list, deltaB: Fraction):
  result = []
  deltaC = min(deltaA, deltaB)
  for i in range(0, 20):
      if deltaC == deltaA:
          result.append(str(A[i])+B[int(i*deltaA/deltaB)]),
      else:
          result.append(str(A[int(i*deltaB/deltaA)])+B[i]),
  return result, deltaC

def main():
    print("A:", A[0:10], " deltaA:", deltaA)
    print("B:", B[0:10], " deltaB:", deltaB)
    sum_result, delta_sum = sum(A, deltaA, B, deltaB)
    print("Sum:", sum_result[0:10], " deltaSum:", delta_sum)

if __name__ == '__main__':
    main()
```

---

**wynik**

```
$  python sum.py
A: range(1, 11)  deltaA: 1/2
B: ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j']  deltaB: 1
Sum: ['1a', '2a', '3b', '4b', '5c', '6c', '7d', '8d', '9e', '10e']  deltaSum: 1/2
```


### Operacja różnicy

Sprawdźmy, które rekordy sumy wybierze operacja różnicy dla każdego z dwóch interwałów wejściowych.

**Kod źródłowy**

```python
# Operacja różnicy (diff) dwóch list z określonymi krokami (delta).
from fractions import Fraction
from math import floor, ceil

A = range(1, 24)
deltaA = Fraction(1, 2)
B = list(map(chr, range(ord('a'), ord('z')+1)))
deltaB = Fraction(1)

def sum(A: list, deltaA: Fraction, B: list, deltaB: Fraction):
  result = []
  deltaC = min(deltaA, deltaB)
  for i in range(0, 20):
      if deltaC == deltaA:
          result.append(str(A[i])+B[int(i*deltaA/deltaB)]),
      else:
          result.append(str(A[int(i*deltaB/deltaA)])+B[i]),
  return result, deltaC

def diff(C: list, deltaA: Fraction, deltaB: Fraction):
  result = []
  for i in range(0, 10):
      if deltaA > deltaB:
          result.append(C[int(ceil(i*deltaA/deltaB))])
      else:
          result.append(C[i])
  return result, deltaA

def main():
    sum_result, delta_sum = sum(A, deltaA, B, deltaB)
    diff_result, delta_diff = diff(sum_result, deltaA, deltaB)
    slow_result, delta_slow = diff(sum_result, deltaB, deltaA)
    print("Sum:", sum_result[0:10], " deltaSum:", delta_sum)
    print("Diff(Sum):", diff_result[0:10], " deltaDiff:", delta_diff)
    print("Diff(Sum, slower):", slow_result[0:10], " deltaDiff:", delta_slow)

if __name__ == '__main__':
    main()
```

---

**wynik**

```
$ python diff.py
Sum: ['1a', '2a', '3b', '4b', '5c', '6c', '7d', '8d', '9e', '10e']  deltaSum: 1/2
Diff(Sum): ['1a', '2a', '3b', '4b', '5c', '6c', '7d', '8d', '9e', '10e']  deltaDiff: 1/2
Diff(Sum, slower): ['1a', '3b', '5c', '7d', '9e', '11f', '13g', '15h', '17i', '19j']  deltaDiff: 1
```

Funkcja `diff` przyjmuje interwał docelowy jako `deltaA`, a `deltaB` jest interwałem drugiej składowej złączenia. Interwał wejścia `C` wynosi `min(deltaA, deltaB)`. Wynik musi zwracać interwał docelowy, także gdy jest on większy od wejściowego: drugi przykład wybiera co drugi rekord i ma interwał 1, a nie 1/2. Różnica wybiera całe rekordy złączenia; nie usuwa z nich pól drugiej składowej.


### Kody źródłowe

W katalogu [`examples/python-model/`](https://github.com/michalwidera/retractordb/tree/master/examples/python-model) znajdują się historyczne wersje skryptów. Aby odtworzyć podane wyniki rozplotu i różnicy, zapisz kod z powyższych przykładów w plikach o nazwach podanych przy poleceniach uruchomienia.

W przeglądarce można też wypróbować [przeplot](https://retractordb.com/assets/interlace.html) i [sumę](https://retractordb.com/assets/sum.html) w języku JavaScript.
