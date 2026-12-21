# Reprezentacja graficzna

Na Rys. 2 przedstawiono schematycznie zależności pomiędzy opracowanymi operatorami algebry serii czasowych. Na rysunku połączyłem zależności opracowanych operatorów, ich symboliczne oznaczenia stosowane w języku zapytań oraz kierunki przetwarzania danych.

Przedstawiony rysunek stanowi też graficzne podsumowanie treści zaprezentowanych w tym rozdziale. Przedstawiony graficzny sposób reprezentacji mam nadzieję ułatwi przyswojenie zasad panujących pomiędzy wprowadzonymi operatorami. Dla czytelności pominięte zostały operatory agregacji i serializacji oraz przesunięcia czasowego. Należy mieć świadomość że do pełnego obrazu brakuje ich na tym schemacie.

<figure><img src="../assets/zaleznosci_operatorow_algebry.png" alt="Schemat zależności operatorów algebry serii czasowych: sumy C = A + B, przeplotu C = A # B, rozplotu C &amp; var oraz C % var i różnicy C - var wraz ze wzorami i kierunkami przepływu danych" width="503" data-pdf-height="60%"><figcaption><p>Rys. 2. Zależności pomiędzy operatorami algebry</p></figcaption></figure>

Na rysunku `var` oznacza argument operatora. Dla `C & var` podajemy interwał B, a dla `C % var` interwał A. Oba muszą być dłuższe od interwału C. Wartości bezwzględne na rysunku mają zastosowanie tylko w tej dziedzinie. Różnica `C - var` zachowuje całe rekordy. Aby otrzymać wyłącznie pola A lub B, wybieramy je na liście `SELECT`. Zobacz [definicje operatorów](algebra-regularnych-serii-czasowych.md).

Rys. 2 przedstawia relacje algebraiczne, a nie przepływ danych. Plany zapytań rysuje się w osobnej notacji, opisanej w rozdziale [Notacja graficzna planów zapytań](../notacja-graficzna/README.md).
