# Mapa testów dla katalogu błędów RQL

Poniższa mapa rozwija odwołania z rozdziału [Błędy składni i kompilacji](https://dokumentacja.retractordb.com/konstrukcja-jezyka-zapytan/bledy-skladni-i-kompilacji.html). Nazwy CTest, przypadki GTest, asercje i znaczniki sprawdzono w rewizji `dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb`. Odnośniki do źródeł są przypięte do tej rewizji. To opis istniejących testów, nie raport ich nowego wykonania.

Kolumna wymagań przepisuje wyłącznie jawne `covers:` danego przypadku lub wskazanego skryptu/rejestracji. „Brak covers” oznacza brak formalnego powiązania w tym teście, mimo że jego asercje sprawdzają opisane zachowanie. Nie oznacza braku testu ani braku pokrycia wymagania w innych miejscach. Przypadki parametryzowane GTest mają przy uruchomieniu dodatkowo prefiks zestawu i identyfikator parametru.

<a id="rql-tests-syntax"></a>

## Składnia, komentarze i pozycje błędów

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xparser.check_multiline_backslash](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L185) | Kontynuacja polecenia w następnym wierszu. | Brak `covers:` w tym teście. |
| [xparser.syntax_error_reports_the_line_of_the_file](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2684) | Numer wiersza w pliku, także przy kontynuacji polecenia. | Brak `covers:` w tym teście. |
| [xparser.trailing_hash_comment_is_rejected](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2647) | Odmowa komentarza kończącego wiersz zapisanego przez #. | Brak `covers:` w tym teście. |
| [xparser.comparison_chain_in_rule_condition_is_a_syntax_error](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2494) | Odmowa łańcucha porównań i poprawny zakres przez AND. | Brak `covers:` w tym teście. |
| [xparser.not_negates_the_whole_comparison](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2521) | Zasięg NOT w WHEN i odmowa NOT w wyrażeniu SELECT. | Brak `covers:` w tym teście. |
| [xparser.parse_failure_does_not_poison_the_next_parse](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L1906) | Kolejne poprawne parsowanie po błędnym zapytaniu. | Brak `covers:` w tym teście. |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_adhoc_parse_error-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/adhoc_parse_error/CMakeLists.txt); [adhoc.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/adhoc_parse_error/adhoc.sh) | Kody odmowy i przyczyny w -c; serwer przeżywa błędne ad hoc i obsługuje późniejsze poprawne zapytanie. | Brak `covers:` w tym teście. |

<a id="rql-tests-numbers"></a>

## Liczby, interwały i limity

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xparser_out_of_range.literal_is_a_plan_error](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L340) | Parametryzowane przypadki literałów spoza zakresu. | Brak `covers:` w tym teście. |
| [xparser_dimension_limit.value_above_the_limit_is_a_plan_error](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L440) | Parametryzowane przypadki przekroczenia limitów parsera. | Brak `covers:` w tym teście. |
| [xparser.invalid_values_are_refused_without_killing_the_process](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L1928) | Zerowe interwały, mianowniki, wymiary i puste wartości dyrektyw. | Brak `covers:` w tym teście. |
| [xcompiler.derived_field_length_is_limited](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L3015) | Limit długości pola po połączeniu napisów. | Brak `covers:` w tym teście. |
| [xcompiler.agse_logical_origin_beyond_int_is_a_plan_error](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L3053) | Początek logiczny złożonego okna poza zakresem int. | [compiler.compiler.7~1](#req-compiler-compiler-7-v1) |
| [xcompiler.stream_history_in_memory_is_limited_by_the_config_budget](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L3076) | Budżet pamięci historii i jego konfiguracja. | [compiler.compiler.8~1](#req-compiler-compiler-8-v1) |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_adhoc_parse_error-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/adhoc_parse_error/CMakeLists.txt); [adhoc.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/adhoc_parse_error/adhoc.sh) | Kody odmowy i przyczyny w -c; serwer przeżywa błędne ad hoc i obsługuje późniejsze poprawne zapytanie. | Brak `covers:` w tym teście. |

<a id="rql-tests-references"></a>

## Odwołania, indeksy, przeplot i cykle

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xcompiler.missing_from_source_and_non_positive_agse_step_are_refused_after_generator_expansion](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5271) | Brak producenta w planie i niedodatni krok AGSE po ekspansji. | [compiler.compiler.3~1](#req-compiler-compiler-3-v1) |
| [xcompiler.rejects_stream_index_beyond_from_slots](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L3214) | Indeks poza płaskim rekordem wejściowym. | Brak `covers:` w tym teście. |
| [xcompiler.bare_array_name_is_not_a_field_reference](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L3904) | Nazwa całej tablicy nie zastępuje pojedynczego elementu. | Brak `covers:` w tym teście. |
| [xcompiler.interleave_constituent_reference_is_a_compilation_error](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L1223) | Odmowa odczytu nazwanej składowej przez #. | Brak `covers:` w tym teście. |
| [xcompiler.self_reference_over_bare_stream_is_rejected](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L1044) | Bezpośredni odczyt własnego wyniku w FROM. | Brak `covers:` w tym teście. |
| [xcompiler.still_reports_true_circular_dependency](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L1026) | Zachowanie diagnostyki rzeczywistego cyklu. | [compiler.compiler.1~1](#req-compiler-compiler-1-v1) |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_field_ref_outside_from-shape](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/field_ref_outside_from/CMakeLists.txt); [it_field_ref_outside_from-value](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/field_ref_outside_from/CMakeLists.txt); [shape.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/field_ref_outside_from/shape.sh) | Odmowa obcego źródła w -c oraz osobna kontrola wartości poprawnego wariantu w value.sh. | Brak `covers:` w tym teście. |
| [it_issue95_loopInCompile-compile](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/issue95_loopInCompile/CMakeLists.txt); [check_loop.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/issue95_loopInCompile/check_loop.sh) | Niezerowy kod, Circular dependency i ograniczony czas odmowy. | Brak `covers:` w tym teście. |

<a id="rql-tests-functions"></a>

## Funkcje i typy operandów

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xparser.unknown_function_is_rejected_at_compile_time](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2111) | Nieznane nazwy funkcji. | [compiler.compiler.2~1](#req-compiler-compiler-2-v1) |
| [xparser.declared_width_is_rejected_for_functions_without_width](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2136) | Szerokość podana funkcji innej niż to_string. | [compiler.compiler.2~1](#req-compiler-compiler-2-v1) |
| [xcompiler.rejects_a_stream_reducer_used_as_a_field_reference](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L4391) | Słowo reduktora użyte jako pole. | [compiler.compiler.2~1](#req-compiler-compiler-2-v1) |
| [xcompiler.bitwise_not_is_refused_outside_byte_and_uint](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2578) | Niedozwolone typy argumentu ~ w SELECT i RULE. | Brak `covers:` w tym teście. |
| [xcompiler.rejects_irrational_functions_over_a_rational_value](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L4549) | Odmowa funkcji o niewymiernym zakresie nad RATIONAL. | Brak `covers:` w tym teście. |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_reducer_field_ref-shape](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/reducer_field_ref/CMakeLists.txt); [it_reducer_field_ref-value](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/reducer_field_ref/CMakeLists.txt); [shape.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/reducer_field_ref/shape.sh) | Diagnostyka reduktora użytego jako pola i wartości po prawidłowej materializacji w value.sh. | Brak `covers:` w tym teście. |
| [it_unary_ops-value](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/unary_ops/CMakeLists.txt); [run.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/unary_ops/run.sh) | Wartości, typy i DUMP poprawnych operatorów jednoargumentowych; nie jest to katalog odmów. | Brak `covers:` w tym teście. |

<a id="rql-tests-windows"></a>

## Okna historyczne

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xcompiler.window_aggregate_rejects_plans_it_cannot_execute](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L4080) | Złożone FROM, zerowa szerokość, napis i okno w WHEN. | Brak `covers:` w tym teście. |
| [xcompiler.window_over_an_expression_rejects_what_it_cannot_execute](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L4023) | Zagnieżdżone okna, argument stały, tekst i mieszanie źródeł. | Brak `covers:` w tym teście. |
| [xparser.var_refusals_name_the_variable_the_context_and_its_position](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5669) | Zakaz VAR w argumencie i szerokości okna. | [rqlparser.parser-rql-string.14~1](#req-rqlparser-parser-rql-string-14-v1), [rqlparser.parser-rql-string.16~1](#req-rqlparser-parser-rql-string-16-v1) |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_window_aggregate](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/window_aggregate/CMakeLists.txt); [CMakeLists.txt](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/window_aggregate/CMakeLists.txt) | Wartości i schematy poprawnych okien wobec wzorca; odmowy sprawdzają wymienione testy jednostkowe. | [datamodel.data-model.7~1](#req-datamodel-data-model-7-v1), [streaminstance.stream-instance.4~1](#req-streaminstance-stream-instance-4-v1), [streaminstance.stream-instance.6~1](#req-streaminstance-stream-instance-6-v1) |

<a id="rql-tests-constants"></a>

## Stałe LET i adnotacje typu

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xparser.let_refusals_name_the_constant_and_its_position](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5400) | Nieznana stała, kolejność deklaracji i ograniczenia kontekstu. | [rqlparser.parser-rql-string.11~1](#req-rqlparser-parser-rql-string-11-v1) |
| [xparser.let_refusals_in_rational_and_scalar_contexts](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5499) | Niedozwolone użycie stałej w interwale lub wyrażeniu. | [rqlparser.parser-rql-string.12~1](#req-rqlparser-parser-rql-string-12-v1), [rqlparser.parser-rql-string.13~1](#req-rqlparser-parser-rql-string-13-v1) |
| [xparser.let_type_annotation_in_expressions_set_and_structural_contexts](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L6081) | Jawny typ stałej w wyrażeniu, SET i kontekście strukturalnym. | [rqlparser.parser-rql-string.21~1](#req-rqlparser-parser-rql-string-21-v1), [rqlparser.parser-rql-string.22~1](#req-rqlparser-parser-rql-string-22-v1), [rqlparser.parser-rql-string.19~1](#req-rqlparser-parser-rql-string-19-v1) |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_let_constants-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/let_constants/CMakeLists.txt); [CMakeLists.txt](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/let_constants/CMakeLists.txt) | Bajtowa równoważność planów z literałami i LET oraz ich wyników. | [rqlparser.parser-rql-string.10~1](#req-rqlparser-parser-rql-string-10-v1), [rqlparser.parser-rql-string.12~1](#req-rqlparser-parser-rql-string-12-v1), [rqlparser.parser-rql-string.13~1](#req-rqlparser-parser-rql-string-13-v1), [plansource.parse-plan-text.5~1](#req-plansource-parse-plan-text-5-v1) |
| [it_let_typed-value](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/let_typed/CMakeLists.txt); [run.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/let_typed/run.sh) | Wartości i typy stałych z adnotacją wobec niezależnej wyroczni. | [rqlparser.parser-rql-string.20~1](#req-rqlparser-parser-rql-string-20-v1), [rqlparser.parser-rql-string.21~1](#req-rqlparser-parser-rql-string-21-v1) |

<a id="rql-tests-variables"></a>

## Zmienne VAR i przypisania DO SET

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xparser.var_refusals_name_the_variable_the_context_and_its_position](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5669) | Wspólne nazwy LET/VAR, wartości i zakazane konteksty. | [rqlparser.parser-rql-string.14~1](#req-rqlparser-parser-rql-string-14-v1), [rqlparser.parser-rql-string.16~1](#req-rqlparser-parser-rql-string-16-v1) |
| [xparser.set_refusals_name_the_target_the_rule_and_the_position](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5860) | Niepoprawny cel, typ, obce pole, okno oraz SET na rodzinie. | [rqlparser.parser-rql-string.17~1](#req-rqlparser-parser-rql-string-17-v1), [compiler.compiler.15~1](#req-compiler-compiler-15-v1) |
| [xparser.var_type_annotation_converts_the_declared_literal](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5908) | Konwersja literału do jawnego typu VAR lub LET. | [rqlparser.parser-rql-string.18~1](#req-rqlparser-parser-rql-string-18-v1), [rqlparser.parser-rql-string.20~1](#req-rqlparser-parser-rql-string-20-v1), [rqlparser.parser-rql-string.21~1](#req-rqlparser-parser-rql-string-21-v1) |
| [xparser.set_single_literal_converts_to_the_variable_type](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5999) | Konwersja pojedynczego literału SET i podpowiedź typu zmiennej. | [rqlparser.parser-rql-string.19~1](#req-rqlparser-parser-rql-string-19-v1), [compiler.compiler.16~1](#req-compiler-compiler-16-v1) |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_var_read-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/var_read/CMakeLists.txt); [CMakeLists.txt](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/var_read/CMakeLists.txt) | Odczyty VAR bez SET wobec równoważnego planu LET. | [rqlparser.parser-rql-string.15~1](#req-rqlparser-parser-rql-string-15-v1), [datamodel.data-model.16~1](#req-datamodel-data-model-16-v1), [streaminstance.stream-instance.10~1](#req-streaminstance-stream-instance-10-v1) |
| [it_var_set-value](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/var_set/CMakeLists.txt); [run.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/var_set/run.sh) | Zmiana od następnego slotu, konflikty, NULL i wartości wobec niezależnej wyroczni. | [rqlparser.parser-rql-string.17~1](#req-rqlparser-parser-rql-string-17-v1), [streaminstance.stream-instance.11~1](#req-streaminstance-stream-instance-11-v1), [datamodel.data-model.17~1](#req-datamodel-data-model-17-v1) |
| [it_var_typed-value](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/var_typed/CMakeLists.txt); [run.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/var_typed/run.sh) | Typowane VAR i SET, wartości oraz powtarzalność dwóch przebiegów. | [rqlparser.parser-rql-string.18~1](#req-rqlparser-parser-rql-string-18-v1), [rqlparser.parser-rql-string.19~1](#req-rqlparser-parser-rql-string-19-v1) |
| [it_var_adhoc-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/var_adhoc/CMakeLists.txt); [run.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/var_adhoc/run.sh) | Dostęp do zmiennych ad hoc, dołączanie SET, odmowy i wymiana planu. | [rqlparser.plan-variable-names.1~1](#req-rqlparser-plan-variable-names-1-v1), [rqlparser.plan-variable-names.2~1](#req-rqlparser-plan-variable-names-2-v1), [datamodel.data-model.16~1](#req-datamodel-data-model-16-v1) |

<a id="rql-tests-generators"></a>

## Rodziny strumieni

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xcompiler.rejects_generator_without_ordinal](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2836) | Brak $ w szablonie rodziny. | [compiler.compiler.3~1](#req-compiler-compiler-3-v1) |
| [xcompiler.rejects_zero_sized_generator](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2847) | Zerowy rozmiar rodziny. | [compiler.compiler.3~1](#req-compiler-compiler-3-v1) |
| [xcompiler.rejects_reference_beyond_family_range](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L3362) | Indeks instancji poza zakresem rodziny. | Brak `covers:` w tym teście. |
| [xcompiler.rejects_file_directive_on_generator](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L3373) | Wspólna nazwa pliku FILE dla całej rodziny. | Brak `covers:` w tym teście. |
| [xcompiler.generator_plan_is_identical_to_hand_written_plan](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L2752) | Równoważność planu rodziny z ręcznie rozpisanym planem. | [compiler.compiler.4~1](#req-compiler-compiler-4-v1) |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_stream_generator-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/stream_generator/CMakeLists.txt); [verify.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/stream_generator/verify.sh) | Wyniki rodziny wobec ręcznego rozwinięcia oraz sprzątanie artefaktów. | Brak `covers:` w tym teście. |
| [it_generator_expanded_source-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/generator_expanded_source/CMakeLists.txt); [CMakeLists.txt](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/generator_expanded_source/CMakeLists.txt) | Indeksy generatora nad źródłem poszerzonym przez wcześniejsze rozwinięcie. | Brak `covers:` w tym teście. |

<a id="rql-tests-rules"></a>

## Cele RULE, zakresy DUMP i nazwy zrzutów

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xparser.rule_on_missing_stream_is_refused_not_ignored](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L195) | Reguła na nieistniejącym strumieniu. | Brak `covers:` w tym teście. |
| [xparser.rule_on_declaration_is_refused_without_killing_the_process](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L211) | Reguła na DECLARE. | Brak `covers:` w tym teście. |
| [xparser.duplicate_rule_name_on_one_stream_is_refused](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L223) | Powtórzona nazwa reguły na tym samym strumieniu. | Brak `covers:` w tym teście. |
| [xparser.dump_rules_sharing_a_dump_file_are_refused](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L241) | Kolizje rdzeni nazw plików DUMP. | Brak `covers:` w tym teście. |
| [xparser.empty_dump_range_is_refused_by_the_parser](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L283) | Pusty zakres DUMP. | Brak `covers:` w tym teście. |
| [xcompiler.rule_condition_reaching_another_stream_is_refused](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L468) | Warunek reguły odczytuje rekord obcego strumienia. | [compiler.compiler.6~1](#req-compiler-compiler-6-v1) |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_adhoc_rule-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/adhoc_rule/CMakeLists.txt); [CMakeLists.txt](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/adhoc_rule/CMakeLists.txt) | Dołączenie DUMP w locie oraz odmowy DO SYSTEM i niedostępnej historii. | [executorsm.executorsm.13~1](#req-executorsm-executorsm-13-v1) |

<a id="rql-tests-storage"></a>

## Źródła, dyrektywy i retencja

| Przypadek jednostkowy w ut_compiler | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [xparser.device_refuses_the_options_of_recorded_files](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5026) | HOLD i DISPOSABLE na DEVICE oraz pusta ścieżka źródła. | Brak `covers:` w tym teście. |
| [xparser.device_timeout_refusals](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5087) | Niepoprawny TIMEOUT i rodzaj źródła. | Brak `covers:` w tym teście. |
| [xparser.storage_profiles_are_only_writable_profiles](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L5154) | Rodzaje źródeł odrzucone jako profile wyniku lub SUBSTRAT. | Brak `covers:` w tym teście. |
| [xparser.rejects_misplaced_duplicate_or_conflicting_persistence](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L4961) | Pozycja DEFAULT VOLATILE i konflikty trwałości. | Brak `covers:` w tym teście. |
| [xparser.retention_without_segments_on_disk_storage_is_a_plan_error](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L4734) | Jednoargumentowa retencja przy magazynie dyskowym. | Brak `covers:` w tym teście. |
| [xparser.retention_segments_on_memory_storage_are_a_plan_error](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L4765) | Segmenty dyskowe przy magazynie w pamięci. | Brak `covers:` w tym teście. |
| [xcompiler.default_retention_too_small_for_the_plan_is_a_compilation_error](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/UnitTest/test_compiler.cpp#L4927) | Domyślna retencja zbyt mała dla wymaganej historii. | [compiler.compiler.8~1](#req-compiler-compiler-8-v1) |

| Wpis CTest i źródło scenariusza integracyjnego | Co weryfikuje | Identyfikatory z covers |
| --- | --- | --- |
| [it_source_kinds-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/source_kinds/CMakeLists.txt); [run.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/source_kinds/run.sh) | Jawne rodzaje źródeł, odmowy niezgodnego rodzaju pliku i zgodność deskryptorów. | Brak `covers:` w tym teście. |
| [it_device_timeout-run](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/device_timeout/CMakeLists.txt); [CMakeLists.txt](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/device_timeout/CMakeLists.txt) | Odczyt DEVICE, TIMEOUT, pierwszeństwo konfiguracji i zakończenie po EOF. | [datamodel.data-model.4~1](#req-datamodel-data-model-4-v1), [executorsm.executorsm.3~1](#req-executorsm-executorsm-3-v1), [executorsm.executorsm.7~1](#req-executorsm-executorsm-7-v1), [executorsm.executorsm.8~1](#req-executorsm-executorsm-8-v1) |
| [it_unbounded_storage](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/unbounded_storage/CMakeLists.txt); [run.sh](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/test/IntegrationTest/unbounded_storage/run.sh) | Raportowanie nieograniczonego wzrostu, trwałość i magazyn w pamięci. | Brak `covers:` w tym teście. |

## Nazwy i identyfikatory wymagań z mapy

Nazwy poniżej są skrótami ułatwiającymi nawigację. Wiążąca treść znajduje się w podlinkowanym punkcie kontraktu klasy lub funkcji.

| Identyfikator i deklaracja w kodzie | Nazwa wymagania |
| --- | --- |
| <a id="req-compiler-compiler-15-v1"></a>[compiler.compiler.15~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L62) | Kontrola prawej strony SET i zakaz SET na rodzinie |
| <a id="req-compiler-compiler-16-v1"></a>[compiler.compiler.16~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L65) | Podpowiedź typu VAR przy odmowie SET |
| <a id="req-compiler-compiler-1-v1"></a>[compiler.compiler.1~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L44) | Status odmowy planu i osobny błąd wewnętrzny |
| <a id="req-compiler-compiler-2-v1"></a>[compiler.compiler.2~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L45) | Kontrola funkcji, arności i reduktora użytego jako pola |
| <a id="req-compiler-compiler-3-v1"></a>[compiler.compiler.3~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L46) | Odmowa generatora, brakującego FROM i niedodatniego kroku AGSE |
| <a id="req-compiler-compiler-4-v1"></a>[compiler.compiler.4~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L48) | Ekspansja rodzin i limit liczby strumieni |
| <a id="req-compiler-compiler-6-v1"></a>[compiler.compiler.6~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L50) | Rozwiązanie schematów, odwołań, okien i typów |
| <a id="req-compiler-compiler-7-v1"></a>[compiler.compiler.7~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L51) | Początek logiczny i ogon każdego węzła |
| <a id="req-compiler-compiler-8-v1"></a>[compiler.compiler.8~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/compiler.hpp#L52) | Pojemność historii, budżet pamięci i domyślna retencja |
| <a id="req-datamodel-data-model-16-v1"></a>[datamodel.data-model.16~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/dataModel.hpp#L35) | Stan VAR przekazywany wyrażeniom i regułom |
| <a id="req-datamodel-data-model-17-v1"></a>[datamodel.data-model.17~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/dataModel.hpp#L36) | Zatwierdzenie SET na końcu udanego slotu |
| <a id="req-datamodel-data-model-4-v1"></a>[datamodel.data-model.4~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/dataModel.hpp#L19) | Kolejność faz źródeł i obliczeń w slocie |
| <a id="req-datamodel-data-model-7-v1"></a>[datamodel.data-model.7~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/dataModel.hpp#L24) | Rekord wejściowy, okna, wynik, zapis i reguły |
| <a id="req-executorsm-executorsm-13-v1"></a>[executorsm.executorsm.13~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/executorsm.hpp#L56) | Transakcyjny import ad hoc i odmowa DO SYSTEM |
| <a id="req-executorsm-executorsm-3-v1"></a>[executorsm.executorsm.3~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/executorsm.hpp#L32) | Budowa epoki i krok zerowy źródeł plikowych |
| <a id="req-executorsm-executorsm-7-v1"></a>[executorsm.executorsm.7~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/executorsm.hpp#L44) | Zakończenie po wyczerpaniu źródła |
| <a id="req-executorsm-executorsm-8-v1"></a>[executorsm.executorsm.8~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/executorsm.hpp#L47) | Faza DEVICE z efektywnym terminem |
| <a id="req-plansource-parse-plan-text-5-v1"></a>[plansource.parse-plan-text.5~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/planSource.hpp#L36) | Tablica stałych LET wspólna dla instrukcji jednego planu |
| <a id="req-rqlparser-parser-rql-string-10-v1"></a>[rqlparser.parser-rql-string.10~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L66) | Deklaracja i podstawienie stałej LET |
| <a id="req-rqlparser-parser-rql-string-11-v1"></a>[rqlparser.parser-rql-string.11~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L67) | Odmowy LET z nazwą i pozycją |
| <a id="req-rqlparser-parser-rql-string-12-v1"></a>[rqlparser.parser-rql-string.12~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L68) | Stała LET w interwale i TIMEOUT |
| <a id="req-rqlparser-parser-rql-string-13-v1"></a>[rqlparser.parser-rql-string.13~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L69) | Stała LET w wyrażeniu skalarnym |
| <a id="req-rqlparser-parser-rql-string-14-v1"></a>[rqlparser.parser-rql-string.14~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L70) | Deklaracja VAR i wspólna przestrzeń nazw LET/VAR |
| <a id="req-rqlparser-parser-rql-string-15-v1"></a>[rqlparser.parser-rql-string.15~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L71) | Odczyt VAR jako token PUSH_VAR |
| <a id="req-rqlparser-parser-rql-string-16-v1"></a>[rqlparser.parser-rql-string.16~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L72) | Zakaz VAR w strukturze planu i argumencie okna |
| <a id="req-rqlparser-parser-rql-string-17-v1"></a>[rqlparser.parser-rql-string.17~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L73) | Cel, program i kolejność tekstowa DO SET |
| <a id="req-rqlparser-parser-rql-string-18-v1"></a>[rqlparser.parser-rql-string.18~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L74) | Jawny typ deklaracji VAR i konwersja literału |
| <a id="req-rqlparser-parser-rql-string-19-v1"></a>[rqlparser.parser-rql-string.19~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L75) | Konwersja pojedynczego literału lub LET w SET |
| <a id="req-rqlparser-parser-rql-string-20-v1"></a>[rqlparser.parser-rql-string.20~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L76) | Jawny typ deklaracji LET i konwersja literału |
| <a id="req-rqlparser-parser-rql-string-21-v1"></a>[rqlparser.parser-rql-string.21~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L77) | Odczyt stałej LET z jawnym typem |
| <a id="req-rqlparser-parser-rql-string-22-v1"></a>[rqlparser.parser-rql-string.22~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L78) | Adnotacja LET zgodna z kontekstem strukturalnym |
| <a id="req-rqlparser-plan-variable-names-1-v1"></a>[rqlparser.plan-variable-names.1~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L98) | Nazwy i indeksy VAR dostępne parserowi ad hoc |
| <a id="req-rqlparser-plan-variable-names-2-v1"></a>[rqlparser.plan-variable-names.2~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/RQLParser.hpp#L99) | Wykluczenie stałych LET z tablicy zmiennych |
| <a id="req-streaminstance-stream-instance-10-v1"></a>[streaminstance.stream-instance.10~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/streamInstance.hpp#L40) | Przekazanie wartości VAR do pól i warunków |
| <a id="req-streaminstance-stream-instance-11-v1"></a>[streaminstance.stream-instance.11~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/streamInstance.hpp#L37) | Buforowanie SET i rozstrzyganie kolejnością reguł |
| <a id="req-streaminstance-stream-instance-4-v1"></a>[streaminstance.stream-instance.4~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/streamInstance.hpp#L26) | Redukcja okna historycznego i obsługa NULL |
| <a id="req-streaminstance-stream-instance-6-v1"></a>[streaminstance.stream-instance.6~1](https://github.com/michalwidera/retractordb/blob/dfcc42d2a5fee2efa0b531d682766e4b7b9b73bb/src/retractor/lib/streamInstance.hpp#L33) | Ewaluacja pól, warunków i wartości okien |
