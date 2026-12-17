# Odtwarzanie strumienia

Serie czasowe bardzo często rozumiemy jako dane oznaczone znacznikami czasowymi. Dane zachowane np. w pliku możemy dowolnie przetwarzać – zachowując ich kolejność w oparciu o zarejestrowane zależności czasowe. System RetractorDB został wyposażony w możliwość ponownego wyemitowania takiego strumienia zachowując zarejestrowane zależności czasowe, tak jakby faktycznie ponownie te dane napływały.

W celu przedstawienia przykładu przygotujmy plik tekstowy wypełniony danymi np. od 30 do 45.

```
$ seq 30 45 > dane.txt
```

Tak przygotowany plik będziemy odtwarzać w systemie RetractorDB.

W kolejnym kroku stwórzmy następujący plik wypełniony zapytaniami dla systemu – query.rql zawierający tylko jedną deklarację zakończoną HOLD.

```rql
DECLARE a INTEGER STREAM core, 1 TEXTFILE 'dane.txt' HOLD
```

Uruchamiamy w jednym oknie polecenie:

```
$ xretractor query.rql
```

W kolejnym wydajemy polecenie:

```
$ xqry -s core
0
0
0
…
```

Zobaczymy ciąg zer …

W kolejnym oknie wydajemy następujące polecenie:

```
$ xqry -a "SELECT * STREAM ping FROM core VOLATILE"
```

Kod wyjścia `0` bez komunikatu oznacza, że zapytanie zostało przyjęte. W tym momencie w oknie prezentującym wartości ze strumienia core pojawią się wartości core.

```
$ xqry -s core
0
0
0
…
0
0
0
30
31
32
33
…
```

Nagrany przykład poniżej (Rys. 55):

<figure><img src="../assets/adhoc-example.svg" data-pdf-link="https://dokumentacja.retractordb.com/realizacja-zapytan/odtwarzanie-strumienia.html" alt="Animowany zapis sesji terminala w tmux pokazujący wstrzymany strumień HOLD (zera w xqry -s core) uruchamiany poleceniem ad hoc xqry -a"><figcaption><p>Rys. 55. Nagrany przykład odtwarzania strumienia</p></figcaption></figure>
