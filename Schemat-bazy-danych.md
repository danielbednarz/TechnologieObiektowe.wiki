### Schemat bazy danych

Do przedstawienia porównania działań narzędzi odwzorowania obiektowo-relacyjnego, nieodzowne było utworzenie projektu bazy danych, która będzie wykorzystana w ramach projektu. Zrealizowano bazę szpitala, której schemat przedstawiono poniżej:

![image](https://user-images.githubusercontent.com/76397419/161441157-ba760d6d-54b5-468e-a2b0-cd0689ca23f9.png)

_Rys. 2. Schemat bazy danych szpitala. [Źródło: Opracowanie własne z wykorzystaniem narzędzia [DbDiagram](https://dbdiagram.io)]_

***

Opis tabel w bazie danych:
* **Patients** - tabela przechowuje rekordy wszystkich pacjentów, zawiera informacje na temat imienia i nazwiska, daty urodzenia, płci oraz adresu.
* **Employees** - ta tabela, zawiera informacje o pracownikach szpitala. Dziedziczą po niej poniższe tabele, które w szczegółowy sposób opisują wyszczególnione typy pracowników:
     * **Doctors,**
     * **Nurses,**
     * **TechnicalWorkers.**
* **Medicaments** - tabela zawiera informacje na temat leków, możliwych do przepisywania na receptach. Opisuje ich nazwę, typ oraz firmę, przez którą zostały wyprodukowane.
* **Recipes** - przechowuje wszystkie wypisane recepty. Każdy rekord jest przypisany do konkretnej wizyty.
* **RecipeMedicaments** - tabela pośrednicząca pomiędzy lekami, a receptami.
* **Visits** - tabela przechowująca rekordy na temat wszystkich wizyt pacjentów w szpitalu. Jej kolumny, zawierają informacje, takie jak data, diagnoza oraz opis i opcjonalny koszt, a także identyfikatory pacjenta oraz lekarza.
* **Departments** - jest to tabela, zawierająca wszystkie oddziały szpitalne, do których są przypisywani pracownicy.