### Testy dwóch narzędzi odwzorowania obiektowo-relacyjnego - Entity Framework oraz NHibernate

***

Przeprowadzone testy obu narzędzi zostaną zrealizowane na tym samym komputerze. Rozważane jest przeprowadzenie tej samej grupy testów na kilku urządzeniach o różniących się specyfikacjach.

Etap testów podzielono na kilka części:
* testy wydajnościowe - pomiar czasów wykonywania operacji przez oba narzędzia ORM, zrealizowany za pomocą klasy Stopwatch, która umożliwi realizację dokładnego pomiaru czasów wykonywanych operacji tego samego typu:
    * dodanie 1 000, 10 000 oraz 100 000 rekordów do wybranej tabeli w bazie danych z wykorzystaniem obu narzędzi,
    * porównanie szybkości usuwania rekordów o określonych parametrach (np. wizyty zrealizowane przed 2021 rokiem),
    * edycja wielu rekordów o wybranym parametrze (ID/nazwa),
    * porównanie szybkości znajdowania rekordu o określonych parametrach w obu narzędziach ORM.
* testy porównujące ilość zajmowanego miejsca na dysku (sprawdzany po wykonaniu określonych operacji),
* porównanie złożoności zapytań generowanych przez oba narzędzia,
* przetestowanie kilku typów dziedziczeń:
    * Table-per-Hierarchy (TPH),
    * Table-per-Concrete-Type (TPC),
    * Table-per-Type (TPT).