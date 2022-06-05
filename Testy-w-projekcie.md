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

### Przykładowe zapytania wykorzystane podczas testów

**SELECT**
Zapytanie SELECT zwracające liczbę wszystkie tabletki dla recept starszych niż 2015, gdzie koszt wizyty był większy niż 300zł oraz pacjent był kobietą.

```sql
SELECT medicament.[Name], medicament.[Type], medicament.[Company], COUNT(*) medicamentCount
FROM Medicaments medicament
JOIN MedicamentRecipes medicamentRecipe
ON medicament.[Id] = medicamentRecipe.[MedicamentId]
JOIN Recipes recipe
ON recipe.[Id] = medicamentRecipe.[RecipeId]
JOIN Visits visit
ON visit.[Id] = recipe.[VisitId]
JOIN Patients patient
ON patient.[Id] = visit.[PatientId]
WHERE recipe.[IssueDate] < '2015-01-01'
	AND medicament.[Type] = 'tabletki'
	AND visit.[Cost] > 300
	AND patient.[Gender] = 0
GROUP BY medicament.[Name], medicament.[Type], medicament.[Company]
```

Zapytanie SELECT zwracający łączny koszt wizyt dla każdego działu posortowany malejąco, gdzie długość diagnozy jest większa niż 10 znaków.

```sql
SELECT department.[Name], SUM(visit.Cost) as VisitTotalCost
FROM Employees employee
JOIN Visits visit
ON visit.[DoctorId] = employee.[Id]
JOIN Departments department
ON department.[Id] = employee.[DepartmentId]
WHERE LEN(visit.[Diagnosis]) > 10
GROUP BY department.[Name]
ORDER BY VisitTotalCost DESC
```

Zapytanie SELECT zwracające firmy wraz z liczbą leków przepisanych, posortowanych malejąco.

```sql
SELECT medicament.[Company], medicament.[Name], COUNT(medicament.[Name]) as PrescribedMedicamentsCount
FROM Medicaments medicament
JOIN MedicamentRecipes medicamentRecipe
ON medicament.[Id] = medicamentRecipe.[MedicamentId]
JOIN Recipes recipe
ON recipe.[Id] = medicamentRecipe.[RecipeId]
JOIN Visits visit
ON visit.[Id] = recipe.[VisitId]
GROUP BY medicament.[Company], medicament.[Name]
ORDER BY PrescribedMedicamentsCount DESC
```

Zapytanie SELECT zwracające pacjenta, który ma przepisane największą liczbę leków.

```sql
SELECT TOP 1 patient.[Id], patient.[Name], patient.[Surname], COUNT(recipe.[Id]) as NumberOfVisits
FROM Patients patient
JOIN Visits visit
ON patient.[Id] = visit.[PatientId]
JOIN Recipes recipe
ON recipe.[VisitId] = visit.[Id]
GROUP BY patient.[Id], patient.[Name], patient.[Surname]
ORDER BY NumberOfVisits DESC
```