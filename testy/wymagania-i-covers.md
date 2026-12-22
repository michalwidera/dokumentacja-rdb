# Wymagania w kodzie i powiązanie z testami

Wymagania są zapisane przy klasach, strukturach i funkcjach w blokach komentarzy `///`, np. w [kontrakcie klasy compiler](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L43). Każdy punkt ma stabilny identyfikator z wersją, np. `compiler.compiler.2~1`. W tym przykładzie nazwa `compiler.compiler.2` identyfikuje wymaganie, a `~1` jego wersję. Zmiana znaczenia wymagania zwiększa wersję; poprawka redakcyjna jej nie zmienia. Istniejących identyfikatorów nie przenumerowuje się po dodaniu lub usunięciu punktu.

Test deklaruje powiązanie komentarzem `covers:` zawierającym pełne, wersjonowane identyfikatory. Test jednostkowy umieszcza go na początku ciała przypadku GTest, np.:

```cpp
// covers: compiler.compiler.2~1
```

W testach integracyjnych znacznik `# covers: ...` znajduje się bezpośrednio nad `add_test` w `CMakeLists.txt` albo w skrypcie wykonywanym przez ten wpis CTest. Znacznik w skrypcie określa pokrycie tego skryptu; nie przypisuje automatycznie tych samych wymagań wszystkim testom z katalogu. Przykład [it_window_aggregate](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/window_aggregate/CMakeLists.txt#L12) wskazuje trzy wymagania: `datamodel.data-model.7~1`, `streaminstance.stream-instance.4~1` i `streaminstance.stream-instance.6~1`. Z kolei [it_let_typed-value](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/let_typed/run.sh#L2) deklaruje identyfikatory w wykonywanym `run.sh`.

Zależność jest wiele-do-wielu: jedno wymaganie może sprawdzać kilka testów jednostkowych i integracyjnych, a jeden scenariusz może obejmować kilka klas i wymagań. Przykładowo wymaganie `compiler.compiler.2~1` sprawdzają osobne przypadki dla nieznanej funkcji, niepoprawnej arności i reduktora użytego jako pola. Identyfikator wymagania nie jest nazwą testu CTest: `ut_compiler` uruchamia wiele przypadków `xparser.*` i `xcompiler.*`, a `it_window_aggregate` jest osobnym scenariuszem wykonawczym.

[scripts/req-trace.py](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/scripts/req-trace.py) odczytuje deklaracje z `src/` i `api/` oraz znaczniki z testów. Sprawdza składnię i unikalność identyfikatorów, istnienie wymagania, zgodność wersji w `covers:` oraz obecność deklarowanego pokrycia. Wymaganie może mieć jawne uzasadnienie `Nietestowalne:` albo `Kontrola strukturalna:`, zwalniające je z obowiązku `covers:`. Opis `Zakres testow:` nie jest takim zwolnieniem. Z katalogu repozytorium kodu można wywołać:

```bash
python3 scripts/req-trace.py
python3 scripts/req-trace.py --report
```

Druga komenda wypisuje macierz „wymaganie -> testy” z lokalizacją deklaracji i wskazanymi testami. Kontrola jest też zarejestrowana jako `st_req_trace`; `st_req_trace_selftest` sprawdza sam mechanizm wykrywania błędów. Zmiana wersji wymagania ujawnia stare odwołania, dzięki czemu trzeba ponownie ocenić test wobec nowej treści. Poprawna macierz potwierdza spójność deklaracji, a nie wykonanie testów ani kompletność ich asercji. Dopiero przebieg testu sprawdza obserwowalne zachowanie.
