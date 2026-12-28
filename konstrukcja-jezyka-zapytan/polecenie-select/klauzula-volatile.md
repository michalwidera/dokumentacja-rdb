# Klauzula VOLATILE

Klauzula `VOLATILE` w poleceniu `SELECT` tworzy strumień przechowywany w pamięci. Na dysku pojawia się jedynie plik deskryptora `.desc` opisujący schemat danych. Same dane i ich indeks `NULL` (plik `.meta`) nie są zapisywane. Wydania do 0.1.17 włącznie [tworzą także `.meta`](../../architektura-systemu-przetwarzania-danych/format-zapisu-danych/pliki.md#plik-metadanych-meta).

## Domyślna ulotność i wyjątek PERSISTENT

Dyrektywa `DEFAULT VOLATILE` ustawia przechowywanie w pamięci dla wyników `SELECT` bez jawnej polityki oraz dla substratów kompilatora. Zastępuje więc powtarzane `VOLATILE` i dyrektywę `SUBSTRAT 'memory'`:

```rql
DEFAULT VOLATILE
DECLARE a INTEGER STREAM sensor, 0.1 DEVICE '/dev/sensor0'
SELECT sensor[0]*100 STREAM scaled  FROM sensor
SELECT scaled[0]     STREAM history FROM scaled PERSISTENT
```

`scaled` pozostaje w pamięci, a `history` zapisuje dane na dysku według zwykłych zasad `FILE`, `RETENTION` i `STORAGE`. `PERSISTENT` dotyczy tylko wyniku danego `SELECT`; jego substraty nadal dziedziczą domyślną ulotność.

Dyrektywa może wystąpić tylko raz, przed pierwszym `DECLARE`, `SELECT` lub `RULE`. Nie zmienia źródeł `DECLARE`. Bez niej dotychczasowe programy zachowują swoje ustawienia. `VOLATILE` i `PERSISTENT` są wzajemnie wykluczającymi się klauzulami.

Jawne `STORAGE profil` przy `SELECT` zastępuje ustawienie domyślne; np. `STORAGE DEFAULT` wybiera zwykły magazyn plikowy. Jawne `VOLATILE` zachowuje pierwszeństwo nad `STORAGE`, tak jak wcześniej. Połączenie `PERSISTENT STORAGE MEMORY` jest błędem. Jawne `SUBSTRAT 'profil'` wybiera magazyn substratów niezależnie od kolejności tych dwóch dyrektyw w nagłówku. Samo `FILE` lub `RETENTION` nie wyłącza domyślnej ulotności: do zapisu historii należy dodać `PERSISTENT`. `RETENTION pojemność segmenty` przy strumieniu w pamięci jest błędem kompilacji z tą podpowiedzią.

## Działanie

```rql
SELECT wyrażenie STREAM nazwa FROM źródło VOLATILE
```

Parser ustawia typ przechowywania na `MEMORY` z początkową pojemnością `1` albo `n` z klauzuli `RETENTION n`:

```cpp
if (ctx->VOLATILE() != nullptr || inheritVolatile) {
    qry.policy = std::make_pair("MEMORY", std::max<size_t>(qry.policy.second, 1));
}
```

Następnie kompilator wyznacza pojemność wymaganą przez plan. Jeśli inny strumień czyta historię wyniku `VOLATILE`, bufor może pomieścić więcej niż jeden rekord. Oznacza to, że:

* bufor w pamięci przechowuje co najmniej ostatni rekord oraz historię potrzebną konsumentom,
* dane nie trafiają na dysk,
* deskryptor `.desc` jest tworzony - inne procesy mogą poznać schemat strumienia.

Pierścień ma pojemność `max(RETENTION n, potrzeba planu, 1)` i wlicza się do budżetu `[limits] history_memory_mib`. Przy dołączaniu reguły ad hoc `DO DUMP -H TO M` potrzeba `H+1` slotów, wliczając rekord bieżący. Dla `H > 0` serwer odrzuca żądanie, gdy pojemność `N <= H`; pierścienia nie można powiększyć w działającym planie. Zasady oczekiwania na historię opisuje [Realizacja alarmowania](../../realizacja-zapytan/realizacja-alarowania.md#faza-1-dane-historyczne-przy-rejestracji-zadania). Zobacz [Granice wymiarów planu](../../kompilacja-zapytan/granice-wymiarow-planu.md#budżet-historii-w-ram).

## Różnica względem `STORAGE MEMORY`

| Cecha                | `VOLATILE`                                      | `STORAGE MEMORY`                        |
| -------------------- | ----------------------------------------------- | --------------------------------------- |
| Pojemność bufora     | 1 rekord albo `RETENTION n`; może wzrosnąć według planu | 1 rekord albo `RETENTION n`; może wzrosnąć według planu |
| Klauzula `RETENTION n` | rozmiar pierścienia                           | rozmiar pierścienia                     |
| Klauzula `RETENTION n s` | błąd kompilacji                             | błąd kompilacji                         |
| Pierwszeństwo nad `STORAGE` | tak                                      | -                                       |
| Deskryptor na dysku  | tak                                             | tak                                     |
| Dane na dysku        | nie                                             | nie                                     |
| Indeks `.meta` na dysku | nie                                          | nie                                     |

`VOLATILE` przydaje się gdy wynik zapytania jest pobierany przez `xqry` na bieżąco i historia nie jest potrzebna - np. aktualna wartość czujnika udostępniana przez system operacyjny.

## Przykład

```rql
DECLARE a INTEGER STREAM sensor, 0.1 DEVICE '/dev/sensor0'

SELECT sensor[0] * 100 STREAM scaled FROM sensor VOLATILE
```

Strumień `scaled` zawiera w każdej chwili jedną, aktualną wartość. Proces `xqry` może ją odczytać przez pamięć współdzieloną.
