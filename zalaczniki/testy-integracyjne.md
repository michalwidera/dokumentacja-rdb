# Testy i weryfikacja

Silnik ma testy jednostkowe (`test/UnitTest`) i integracyjne (`test/IntegrationTest`). Testy integracyjne uruchamiają zainstalowane programy `xretractor`, `xqry` i `xtrdb`, a potem porównują ich wyjście z wzorcami lub sprawdzają pliki wynikowe. Osobne zestawy obejmują `rql2svg`, skrypty, API monitorowania i wiązanie Pythona.

## Uruchamianie

W katalogu `build/Debug` repozytorium silnika:

```bash
ninja install && ninja test    # testy jednostkowe i integracyjne
ninja test-valgrind            # kontrola pamięci na Linuksie
ninja test-api                 # klienci API monitorowania
ctest -R '^nazwa$' -V          # pojedynczy test
ctest -N                       # lista zarejestrowanych testów
```

## Suplement o testach

Szczegóły dla osób rozwijających silnik są w osobnym suplemencie: [HTML](https://dokumentacja.retractordb.com/testy/) i [PDF](https://dokumentacja.retractordb.com/testy/retractordb-testy.pdf).

- [Uruchamianie i zestawy testów](https://dokumentacja.retractordb.com/testy/)
- [Valgrind i sanitizery](https://dokumentacja.retractordb.com/testy/valgrind-i-sanitizery.html)
- [Wymagania w kodzie i powiązanie z testami](https://dokumentacja.retractordb.com/testy/wymagania-i-covers.html)
- [Mapa testów dla katalogu błędów RQL](https://dokumentacja.retractordb.com/testy/mapa-bledow-rql.html)
- Scenariusze: [wykonawcze i usługowe](https://dokumentacja.retractordb.com/testy/scenariusze-wykonawcze.html), [nowsze regresyjne](https://dokumentacja.retractordb.com/testy/scenariusze-regresyjne.html), [kompilacyjne i offline](https://dokumentacja.retractordb.com/testy/scenariusze-kompilacyjne.html)

Suplement opisuje, co testy mają sprawdzać. Nie jest raportem z ich wykonania: zgodność danej wersji silnika potwierdza dopiero przebieg testów.
