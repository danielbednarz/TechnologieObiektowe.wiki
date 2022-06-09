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

**SELECT**<br />
1. Zapytanie SELECT zwracające liczbę wszystkie tabletki dla recept starszych niż 2015, gdzie koszt wizyty był większy niż 300zł oraz pacjent był kobietą.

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
Rezultat:

![image](https://user-images.githubusercontent.com/93934871/172066417-e13844d8-c7ea-42e8-89b6-81fc73a1cf12.png)


2. Zapytanie SELECT zwracający łączny koszt wizyt dla każdego działu posortowany malejąco, gdzie długość diagnozy jest większa niż 10 znaków.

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

Rezultat:

![image](https://user-images.githubusercontent.com/93934871/172066429-94d2efa3-f496-4028-8bae-ccf03c7b61f0.png)

3. Zapytanie SELECT zwracające firmy wraz z liczbą leków przepisanych, posortowanych malejąco.

```sql
SELECT medicament.[Company], medicament.[Name], COUNT(*) as PrescribedMedicamentsCount
FROM Medicaments medicament
JOIN MedicamentRecipes medicamentRecipe
ON medicament.[Id] = medicamentRecipe.[MedicamentId]
JOIN Recipes recipe
ON recipe.[Id] = medicamentRecipe.[RecipeId]
GROUP BY medicament.[Company], medicament.[Name]
ORDER BY PrescribedMedicamentsCount DESC
```

Rezultat (pierwsze 10 wierszy):

![image](https://user-images.githubusercontent.com/93934871/172066469-a6d9f556-19d2-47ee-929b-00beec3a4f97.png)


4. Zapytanie SELECT zwracające pacjenta, który ma przepisane największą liczbę leków.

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

Rezultaty:

![image](https://user-images.githubusercontent.com/93934871/172066791-8b0674c0-ee71-487b-9461-100d9822dd40.png)


### Realizacja w Entity Framework

1. Realizacja w LINQ:
```csharp
var query = context.MedicamentRecipes.Include(x => x.Medicament)
                .Include(x => x.Recipe)
                    .ThenInclude(y => y.Visit)
                    .ThenInclude(z => z.Patient)
                .Where(x =>
                    x.Recipe.IssueDate < new DateTime(2015, 1, 1)
                    && x.Medicament.Type == "tabletki"
                    && x.Recipe.Visit.Cost > 300
                    && x.Recipe.Visit.Patient.Gender == 0)
                .GroupBy(x => new { x.Medicament.Name, Type = x.Medicament.Type, Company = x.Medicament.Company })
                .Select(g => new
                {
                    Name = g.Key,
                    Company = g.Key.Company,
                    Type = g.Key.Type,
                    MedicamentCount = g.Count()
                }).ToList();
```
Wygenerowane zapytanie:

![image](https://user-images.githubusercontent.com/93934871/172066108-ce628e4c-65de-417f-9db3-c9c07c6298c3.png)


2. Realizacja w LINQ:
```csharp
var query = context.Visits.Include(x => x.Doctor)
                .ThenInclude(y => y.Department)
                .Where(x => x.Diagnosis.Length > 10)
                .GroupBy(x => new { x.Doctor.Department.Name })
                .Select(g => new
                {
                    Name = g.Key,
                    VisitTotalCost = g.Sum(x => x.Cost)
                }).OrderByDescending(x => x.VisitTotalCost).ToList();
```

Wygenerowane zapytanie:

![image](https://user-images.githubusercontent.com/93934871/172066203-d666bfd8-8dee-4282-8e23-530412cc3115.png)

3. Realizacja w LINQ:
```csharp
var query = context.MedicamentRecipes.Include(x => x.Medicament)
                .Include(x => x.Recipe)
                    .ThenInclude(y => y.Visit)
                .GroupBy(x => new { Company = x.Medicament.Company, Name = x.Medicament.Name })
                .Select(g => new
                {
                    Company = g.Key.Company,
                    Name = g.Key.Name,
                    PrescribedMedicamentsCount = g.Count()
                }).OrderByDescending(x => x.PrescribedMedicamentsCount).ToList();
```

Wygenerowane zapytanie:

![image](https://user-images.githubusercontent.com/93934871/172066227-48caca48-2b68-47d0-b539-34d6cfb47a8d.png)

Warto tutaj zwrócić uwagę na nadmiarowe złączenia. Pomimo złączenia tabel Recipes oraz Visits w LINQ, w wygenerowanym przez EF zapytaniu brak złączeń do tych tabel. Jest to na tyle "inteligentne" narzędzie, że samo wykrywa niepotrzebne złączenia i nie uwzględnia ich w generowanym zapytaniu w celu zapewnienia jak najlepszej wydajności.

4. Realizacja w LINQ:
```csharp
var query = context.MedicamentRecipes
                .Include(x => x.Recipe)
                    .ThenInclude(y => y.Visit)
                    .ThenInclude(z => z.Patient)
                .GroupBy(x => new { PatientId = x.Recipe.Visit.Patient.Id, PatientName = x.Recipe.Visit.Patient.Name, PatientSurname = x.Recipe.Visit.Patient.Surname })
                .Select(x => new
                {
                    PatientId = x.Key.PatientId,
                    PatientName = x.Key.PatientName,
                    PatientSurname = x.Key.PatientSurname,
                    MedicamentsCount = x.Count()
                })
                .OrderByDescending(x => x.MedicamentsCount)
                .First();
```

Wygenerowane zapytanie:

![image](https://user-images.githubusercontent.com/93934871/172066916-2b95021c-5d21-49a3-baf1-23abafe06507.png)


### Realizacja w NHibernate

1. 
Realizacja w LINQ:
```csharp
var list = context.RecipeMedicaments
    .Fetch(x => x.Medicament)
    .Fetch(x => x.Recipe)
        .ThenFetch(y => y.Visit)
            .ThenFetch(z => z.Patient)
    .Where(x =>
        x.Recipe.IssueDate < new DateTime(2015, 1, 1) &&
        x.Medicament.Type == "tabletki" &&
        x.Recipe.Visit.Cost > 300 &&
        x.Recipe.Visit.Patient.Gender == 0)
    .GroupBy(x => new { Name = x.Medicament.Name, Type = x.Medicament.Type, Company = x.Medicament.Company })
    .Select(x => new
    {
        Name = x.Key.Name,
        Type = x.Key.Type,
        Company = x.Key.Company,
        MedicamentCount = x.Count()
    })
    .ToList();
```

Wygenerowane zapytanie:
```sql
select medicament2_.Name as col_0_0_, medicament2_.Type as col_1_0_, medicament2_.Company as col_2_0_, (count(*)) as col_3_0_ 
from RecipeMedicaments recipemedi0_ 
inner join Recipes recipe1_ on recipemedi0_.RecipeId=recipe1_.Id 
inner join Visits visit3_ on recipe1_.VisitId=visit3_.Id 
inner join Patients patient4_ on visit3_.PatientId=patient4_.Id 
inner join Medicaments medicament2_ on recipemedi0_.MedicamentId=medicament2_.Id 
where recipe1_.IssueDate<@p0 and medicament2_.Type=@p1 and visit3_.Cost>@p2 and patient4_.Gender=@p3 
group by medicament2_.Name , medicament2_.Type , medicament2_.Company;
@p0 = 2015-01-01T00:00:00.0000000 [Type: DateTime2 (8:0:0)], 
@p1 = 'tabletki' [Type: String (4000:0:0)], 
@p2 = 300 [Type: Double (0:0:0)], 
@p3 = 0 [Type: Int32 (0:0:0)]
```

2.
Realizacja w LINQ:
``` csharp
var list = context.Visits
    .Fetch(x => x.Doctor)
        .ThenFetch(y => y.Department)
    .Where(x => x.Diagnosis.Length > 10)
    .GroupBy(x => new { DepartmentName = x.Doctor.Department.Name })
    .Select(x => new
    {
        DepartmentName = x.Key.DepartmentName,
        TotalCost = x.Sum(y => y.Cost)
    })
    .OrderByDescending(x => x.TotalCost)
    .ToList();
```

Wygenerowane zapytanie:
```sql
select department2_.Name as col_0_0_, (sum(visit0_.Cost)) as col_1_0_ 
from Visits visit0_ 
left outer join Doctors doctor1_ on visit0_.DoctorId=doctor1_.Id 
left outer join Employees doctor1_1_ on doctor1_.Id=doctor1_1_.Id 
left outer join Departments department2_ on doctor1_1_.DepartmentId=department2_.Id 
where len(visit0_.Diagnosis)>@p0 
group by department2_.Name 
order by (sum(visit0_.Cost)) desc;
@p0 = 10 [Type: Int32 (0:0:0)]
```

3.
Realizacja w LINQ:
```csharp
var list = context.RecipeMedicaments
    .Fetch(x => x.Medicament)
    .Fetch(x => x.Recipe)
        .ThenFetch(y => y.Visit)
    .GroupBy(x => new { Company = x.Medicament.Company, Name = x.Medicament.Name })
    .Select(g => new
    {
        Company = g.Key.Company,
        Name = g.Key.Name,
        PrescribedMedicamentsCount = g.Count()
    })
    .OrderByDescending(x => x.PrescribedMedicamentsCount)
    .ToList();
```

Wygenerowane zapytanie:
```sql
select medicament1_.Company as col_0_0_, medicament1_.Name as col_1_0_, (count(*)) as col_2_0_ 
from RecipeMedicaments recipemedi0_ 
left outer join Medicaments medicament1_ on recipemedi0_.MedicamentId=medicament1_.Id 
group by medicament1_.Company , medicament1_.Name 
order by (count(*)) desc
```

4.
Realizacja w LINQ:
```csharp
var patient = context.RecipeMedicaments
    .Fetch(x => x.Recipe)
        .ThenFetch(y => y.Visit)
            .ThenFetch(z => z.Patient)
    .GroupBy(x => new { PatientId = x.Recipe.Visit.Patient.Id, PatientName = x.Recipe.Visit.Patient.Name, PatientSurname = x.Recipe.Visit.Patient.Surname })
    .Select(x => new
    {
        PatientId = x.Key.PatientId,
        PatientName = x.Key.PatientName,
        PatientSurname = x.Key.PatientSurname,
        MedicamentsCount = x.Count()
    })
    .OrderByDescending(x => x.MedicamentsCount)
    .First();
```

Wygenerowane zapytanie:
```sql
select visit2_.PatientId as col_0_0_, patient3_.Name as col_1_0_, patient3_.Surname as col_2_0_, (count(*)) as col_3_0_ 
from RecipeMedicaments recipemedi0_ 
left outer join Recipes recipe1_ on recipemedi0_.RecipeId=recipe1_.Id 
left outer join Visits visit2_ on recipe1_.VisitId=visit2_.Id 
left outer join Patients patient3_ on visit2_.PatientId=patient3_.Id 
group by visit2_.PatientId , patient3_.Name , patient3_.Surname 
order by (count(*)) desc 
OFFSET 0 ROWS 
FETCH FIRST 1 ROWS ONLY
```