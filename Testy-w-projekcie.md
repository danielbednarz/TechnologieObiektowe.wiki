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

### Metodyka przeprowadzonych testów
Do pomiarów wydajnościowych zastosowana została klasa Stopwatch z biblioteki System.Diagnostics. Umożliwia ona wykonanie dokładnych pomiarów czasu jaki upłynął. W celu zachowania spójności i ułatwienia sporządzania pomiarów dla określonych operacji, została napisana metoda, która jako parametr przyjmuje delegatę (typ reprezentujący odwołanie do metody). Dzięki temu jako parametr można przekazywać metody, dla których następuje zmierzenie czasu jaki upłynął od jej wywołania do zakończenia.

```csharp
public class StopwatchHelper
    {
        public static TimeSpan MeasureExecutionTime(Action method)
        {
            Stopwatch stopwatch = new();

            stopwatch.Start();
            method();
            stopwatch.Stop();
            
            var elapsedTime = stopwatch.Elapsed;
            
            stopwatch.Reset();

            return elapsedTime;
        }
    }
```
_Tak prezentuje się klasa StopwatchHelper wraz z metodą MeasureExecutionTime realizującą pomiar czasu dla wybranych metod._

Jej wywołanie prezentuje się następująco:
```csharp
var addRangeElapsedTime = StopwatchHelper.MeasureExecutionTime(() => context.Medicaments.AddRange(medicaments));
var saveChangesElapsedTime = StopwatchHelper.MeasureExecutionTime(() => context.SaveChanges());
```

Do zapisu pomiarów przeprowadzonych za pomocą powyższej metody, została napisana osobna klasa Logger wraz z metodą WriteCsvLog. Realizuje ona zapis określonych wartości do pliku .csv. Dzięki temu, możliwe jest w wygodny sposób przejrzenie wyników, porównanie ich oraz sporządzenie na tej podstawie odpowiednich wykresów. 
```csharp
        public static void WriteCsvLog(OrmType orm, TableType table, OperationType operation, TimeSpan elapsedTime)
        {
            FileInfo logFileInfo;

            string logFilePath = "C:\\temp\\";
            logFilePath = logFilePath + "Log-" + System.DateTime.Today.ToString("MM-dd-yyyy") + "." + "csv";
            logFileInfo = new FileInfo(logFilePath);

            DirectoryInfo logDirInfo = new(logFileInfo.DirectoryName);
            if (!logDirInfo.Exists)
            {
                logDirInfo.Create();
            }

            FileStream fileStream;
            bool isNewFile = false;

            if (!logFileInfo.Exists)
            {
                fileStream = logFileInfo.Create();
                isNewFile = true;
            }
            else
            {
                fileStream = new FileStream(logFilePath, FileMode.Append);
            }

            StreamWriter log = new(fileStream);

            if (isNewFile)
            {
                log.WriteLine("ORM;Table;Operation;ElapsedTime;");
            }

            log.WriteLine($"{orm};{table};{operation};{elapsedTime};");
            log.Close();
        }
```
_Implementacja metody realizującej logowanie do pliku csv. Warto zwrócić uwagę na parametry jakie przyjmuje metoda (typu Enum). Dzieki temu logowane informacje są spójne._

#### SQL Server - różnice pomiędzy pierwszym uruchomieniem bazy danych, a kolejnym
Problemem na który warto zwrócić uwagę podczas tego typu testów jest cache'owanie zapytań w pamięci. Przy pierwszym wywołaniu zapytania, dane nie są w cache, z racji czego muszą być pobrane bezpośrednio z dysku. Ponadto, przygotowywany jest plan wykonania (ang. execution time), którego sporządzenie również wymaga dodatkowego nakładu czasu. Ma to przełożenie na czas wykonania zapytania - jest on dłuższy niż przy ponownym wywołaniu tego samego zapytania. Z tego względu, w celu zmierzenia prawidłowych wyników, przed każdym pomiarem należy czyścić pamięć cache bazy danych. Można to zrobić za pomocą następujących poleceń:
```sql
DBCC FREEPROCCACHE
DBCC DROPCLEANBUFFERS
```


## Przykładowe zapytania wykorzystane podczas testów

### SELECT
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

5. Zapytanie SELECT zwracające z każdego działu nazwisko i specjalizację lekarza oraz liczbę przeprowadzonych przez niego wizyt w danym roku.

```sql
SELECT Year(visit.[VisitDate]) as [Year], department.[Name], employee.[Surname], doctor.[Specialization], COUNT(*) as visitsPerDepartment
FROM Employees employee
JOIN Doctor doctor
ON employee.[Id] = doctor.[Id]
JOIN Departments department
ON employee.[DepartmentId] = department.[Id]
JOIN Visits visit
ON employee.[Id] = visit.[DoctorId]
GROUP BY Year(visit.VisitDate), department.[Name], employee.[Surname], doctor.Specialization
ORDER BY visitsPerDepartment desc
```

Rezultaty:

![image](https://user-images.githubusercontent.com/93934871/173434967-c67ebe05-2093-4639-8c51-113d9303369a.png)

6. Zapytanie SELECT, zwracające 5 najczęściej wypisywanych na receptach typów leków w pierwszym półroczu danego roku (wizyta + recepta), gdy pacjent był starszy niż 30 lat

``` sql
SELECT TOP 5 medicament.[Type], YEAR(visit.[VisitDate]) AS Year, COUNT(*) AS MedicamentTypeCount
FROM RecipeMedicaments recipeMedicament
JOIN Medicaments medicament
ON medicament.[Id] = recipeMedicament.[MedicamentId]
JOIN Recipes recipe
ON recipe.[Id] = recipeMedicament.[RecipeId]
JOIN Visits visit
ON recipe.[VisitId] = visit.[Id]
JOIN Patients patient
ON visit.[PatientId] = patient.[Id]
WHERE patient.[BirthDate] < DATEADD(year, -30, GETDATE())
AND MONTH(recipe.[IssueDate]) <= 6 
AND MONTH(visit.[VisitDate]) <= 6
GROUP BY medicament.[Type], YEAR(visit.[VisitDate])
ORDER BY medicamentTypeCount DESC
```
Rezultaty:

![image](https://user-images.githubusercontent.com/76397419/173624626-32007a7d-5e5b-4774-af82-eb2d66471e2c.png)


#### Realizacja w Entity Framework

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

5. Realizacja w LINQ:
```csharp
var query = context.Visits
    .Include(x => x.Doctor)
    .ThenInclude(x => x.Department)
    .GroupBy(x => new { x.VisitDate.Year, DepartmentName = x.Doctor.Department.Name, x.Doctor.Surname, x.Doctor.Specialization })
    .Select(x => new
    {
        x.Key.Year,
        x.Key.DepartmentName,
        x.Key.Surname,
        x.Key.Specialization,
        VisitsPerDeparment = x.Count()
    })
    .OrderByDescending(x => x.VisitsPerDeparment).ToList();
```
Wygenerowane zapytanie:

![image](https://user-images.githubusercontent.com/93934871/173442156-bb93da26-4763-49aa-ac67-fd2fd1ecbca8.png)

Warto zwrócić na różnicę przy pobieraniu roku z daty. W przypadku "ręcznie" napisanego zapytania SQL, posłużono się funkcją YEAR(), natomiast EF wykorzystał funkcję DATEPART(). Ponadto, EF zamiast robić standardowe złączenie, zastosował złączenie w którym stosuje podzapytanie, w którym to łączy tabelę pracowników z tabelą pochodną (lekarzy).

6. Realizacja w LINQ:
```csharp
var query = context.RecipeMedicaments
    .Include(x => x.Medicament)
    .Include(x => x.Recipe)
        .ThenInclude(y => y.Visit)
        .ThenInclude(z => z.Patient)
    .Where(x => x.Recipe.Visit.Patient.BirthDate < DateTime.Now.AddYears(-30) && x.Recipe.IssueDate.Month <= 6 && x.Recipe.Visit.VisitDate.Month <= 6)
    .GroupBy(x => new { x.Medicament.Type, x.Recipe.Visit.VisitDate.Year })
    .Select(x => new
        {
            x.Key.Type,
            x.Key.Year,
            MedicamentTypeCount = x.Count()
        })
        .Take(5)
        .OrderByDescending(x => x.MedicamentTypeCount).ToList();
```

Wygenerowane zapytanie:

![image](https://user-images.githubusercontent.com/93934871/173789998-2e4cc056-6ef6-4474-9962-abcf64452276.png)


#### Realizacja w NHibernate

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

5.
Realizacja w LINQ:
``` csharp
var query = context.Visits
    .Fetch(x => x.Doctor)
        .ThenFetch(x => x.Department)
    .GroupBy(x => new { x.VisitDate.Year, DepartmentName = x.Doctor.Department.Name, x.Doctor.Surname, x.Doctor.Specialization })
    .Select(x => new
    {
        x.Key.Year,
        x.Key.DepartmentName,
        x.Key.Surname,
        x.Key.Specialization,
        VisitsPerDeparment = x.Count()
    })
    .OrderByDescending(x => x.VisitsPerDeparment).ToList();
```

Wygenerowane zapytanie:
``` sql
select datepart(year, visit0_.VisitDate) as col_0_0_, department2_.Name as col_1_0_, doctor1_1_.Surname as col_2_0_, doctor1_.Specialization as col_3_0_, (count(*)) as col_4_0_ 
from Visits visit0_ 
left outer join Doctors doctor1_ on visit0_.DoctorId=doctor1_.Id 
left outer join Employees doctor1_1_ on doctor1_.Id=doctor1_1_.Id 
left outer join Departments department2_ on doctor1_1_.DepartmentId=department2_.Id 
group by datepart(year, visit0_.VisitDate) , department2_.Name , doctor1_1_.Surname , doctor1_.Specialization 
order by (count(*)) desc
```

6.
Realizacja w LINQ:
``` csharp
var types = context.RecipeMedicaments
    .Fetch(x => x.Medicament)
    .Fetch(x => x.Recipe)
        .ThenFetch(x => x.Visit)
            .ThenFetch(x => x.Doctor)
    .Fetch(x => x.Recipe)
        .ThenFetch(x => x.Visit)
            .ThenFetch(x => x.Patient)
    .Where(x => x.Recipe.IssueDate.Month <= 6 && x.Recipe.Visit.VisitDate.Month <= 6 && x.Recipe.Visit.Patient.BirthDate <= DateTime.Today.AddYears(-30))
    .GroupBy(x => new { MedicamentType = x.Medicament.Type, Year = x.Recipe.Visit.VisitDate.Year })
    .Select(x => new
    {
        MedicamentType = x.Key.MedicamentType,
        Year = x.Key.Year,
        MedicamentTypeCount = x.Count()
    })
    .OrderByDescending(x => x.MedicamentTypeCount)
    .Take(5)
    .ToList();
```

Wygenerowane zapytanie:
``` sql
select medicament4_.Type as col_0_0_, datepart(year, visit2_.VisitDate) as col_1_0_, (count(*)) as col_2_0_ 
from RecipeMedicaments recipemedi0_ 
inner join Recipes recipe1_ on recipemedi0_.RecipeId=recipe1_.Id 
inner join Visits visit2_ on recipe1_.VisitId=visit2_.Id 
inner join Patients patient3_ on visit2_.PatientId=patient3_.Id 
left outer join Medicaments medicament4_ on recipemedi0_.MedicamentId=medicament4_.Id 
where datepart(month, recipe1_.IssueDate)<=@p0 
and datepart(month, visit2_.VisitDate)<=@p1 
and patient3_.BirthDate<=@p2 
group by medicament4_.Type , datepart(year, visit2_.VisitDate) 
order by (count(*)) desc 
OFFSET 0 ROWS FETCH FIRST @p3 ROWS ONLY;
@p0 = 6 [Type: Int32 (0:0:0)], 
@p1 = 6 [Type: Int32 (0:0:0)], 
@p2 = 1992-06-14T00:00:00.0000000+02:00 [Type: DateTime2 (8:0:0)], 
@p3 = 5 [Type: Int32 (0:0:0)]
```

### UPDATE
1. Zapytanie aktualizujące opis wizyty na 'Leki wycofane' dla leków firmy Merck, gdzie typ leku to zastrzyk lub proszek.
```sql
UPDATE visit
SET [Description] = 'Leki wycofane'
FROM Visits visit
JOIN Recipes recipe
ON visit.Id = recipe.VisitId
JOIN RecipeMedicaments recipeMedicament
ON recipe.Id = recipeMedicament.RecipeId
JOIN Medicaments medicament
ON medicament.Id = recipeMedicament.MedicamentId
WHERE medicament.Company = 'Merck'
	AND medicament.[Type] IN ('proszek', 'zastrzyk')
```

2. Zapytanie, aktualizujące pensję każdego doktora o specjalizacji "Alergolog" na oddziałach, które w nazwie posiadają słowo "Chorób" o kwotę wynikającą z przemnożenia jego łącznej liczby wizyt * 20.
``` sql
UPDATE Employees
SET [Salary] = ([Salary] + (SELECT(count(*) * 20) FROM Visits visit WHERE visit.[DoctorId] = doctor.[Id]))
FROM Employees employee
JOIN Doctors doctor
ON doctor.[Id] = employee.[Id]
JOIN Departments department
ON department.[Id] = employee.[DepartmentId]
JOIN Visits visit
ON visit.[DoctorId] = doctor.[Id]
WHERE department.[Name] LIKE '%Chorób%' AND doctor.[Specialization] = 'Alergolog'
```

#### Realizacja w Entity Framework
1. Realizacja w LINQ
```csharp
var query = context.RecipeMedicaments
    .Include(x => x.Medicament)
    .Include(x => x.Recipe)
    .ThenInclude(y => y.Visit)
    .Where(x => x.Medicament.Company == "Merck" && (x.Medicament.Type == "proszek" || x.Medicament.Type == "zastrzyk")).ToList();

foreach (var record in query)
{
    record.Recipe.Visit.Description = "Leki wycofane";
}

context.SaveChanges();
```

Wygenerowane zapytanie:

![image](https://user-images.githubusercontent.com/93934871/173232650-b8cd72b0-8f13-4934-b90e-488353474dfa.png)

_Wygenerowany przez EF skrypt do aktualizacji rekordu. Dla każdego rekordu generowane jest osobne zapytanie._

Proszę zwrócić uwagę na wykorzystanie sparametryzowanych zapytań, gdzie jeden parametr odnosi się do Id, natomiast drugi do wartości jaką jest aktualizowany opis wizyty. Warto również podkreślić fakt, iż tak Entity Framework aktualizuje jedynie te kolumny, które zostały zmienione, pozostałe właściwości nie są dołączane do zapytania. Jest to tzw. partial-update.

2. Realizacja w LINQ
```csharp
List<Doctor> doctors = context.Doctors
    .Include(x => x.Department)
    .Include(x => x.Visits)
    .Where(x => x.Department.Name.Contains("Chorób") && x.Specialization == "Alergolog").ToList();

doctors.ForEach(x => x.Salary += x.Visits.Count * 20);

context.SaveChanges();
```

Wygenerowane zapytanie:
![image](https://user-images.githubusercontent.com/93934871/173247495-6711b603-615f-4831-b364-40ff27bba3fa.png)


#### Realizacja w NHibernate

1. Realizacja w LINQ
``` csharp
var recipeMedicaments = context.RecipeMedicaments
    .Fetch(x => x.Medicament)
    .Fetch(x => x.Recipe)
        .ThenFetch(y => y.Visit)
    .Where(x => x.Medicament.Company == "Merck" && (x.Medicament.Type == "proszek" || x.Medicament.Type == "zastrzyk")).ToList();

recipeMedicaments.ForEach(x => x.Recipe.Visit.Description = "Leki wycofane");
context.UpdateRange(recipeMedicaments);
context.Commit();
```

Wygenerowane zapytanie:
``` sql
UPDATE Employees SET Name = @p0, Surname = @p1, BirthDate = @p2, Gender = @p3, Address = @p4, Salary = @p5, DepartmentId = @p6 WHERE Id = @p7;
@p0 = 'Marianna' [Type: String (4000:0:0)], 
@p1 = 'Grabowska' [Type: String (4000:0:0)], 
@p2 = 1980-07-27T00:00:00.0000000 [Type: DateTime2 (8:0:0)], 
@p3 = 1 [Type: Int32 (0:0:0)], 
@p4 = 'IRQH' [Type: String (4000:0:0)], 
@p5 = 95165 [Type: Double (0:0:0)], 
@p6 = 6 [Type: Int32 (0:0:0)], 
@p7 = 910 [Type: Int32 (0:0:0)]
UPDATE Employees SET Name = @p0, Surname = @p1, BirthDate = @p2, Gender = @p3, Address = @p4, Salary = @p5, DepartmentId = @p6 WHERE Id = @p7;
@p0 = 'Bozena' [Type: String (4000:0:0)],
@p1 = 'Kowalska' [Type: String (4000:0:0)], 
@p2 = 1988-04-13T00:00:00.0000000 [Type: DateTime2 (8:0:0)], 
@p3 = 1 [Type: Int32 (0:0:0)], 
@p4 = 'GVSUFOBMMPRYS' [Type: String (4000:0:0)], 
@p5 = 64632 [Type: Double (0:0:0)], 
@p6 = 6 [Type: Int32 (0:0:0)], 
@p7 = 1054 [Type: Int32 (0:0:0)]
UPDATE Employees SET Name = @p0, Surname = @p1, BirthDate = @p2, Gender = @p3, Address = @p4, Salary = @p5, DepartmentId = @p6 WHERE Id = @p7;
@p0 = 'Stanislawa' [Type: String (4000:0:0)], 
@p1 = 'Wisniewska' [Type: String (4000:0:0)], 
@p2 = 1959-11-23T00:00:00.0000000 [Type: DateTime2 (8:0:0)], 
@p3 = 1 [Type: Int32 (0:0:0)], 
@p4 = 'EXQLJFZT' [Type: String (4000:0:0)], 
@p5 = 84570.5 [Type: Double (0:0:0)], 
@p6 = 4 [Type: Int32 (0:0:0)], 
@p7 = 1015 [Type: Int32 (0:0:0)]
```

2. Realizacja w LINQ
```csharp
List<Doctor> doctors = context.Doctors
    .Fetch(x => x.Department)
    .Fetch(x => x.Visits)
    .Where(x => x.Department.Name.Like("%Chorób%") && x.Specialization == "Alergolog").ToList();

doctors.ForEach(x => x.Salary += x.Visits.Count * 20);
context.UpdateRange(doctors);
context.Commit();
```

Wygenerowane zapytanie:
``` sql
UPDATE Employees SET Name = @p0, Surname = @p1, BirthDate = @p2, Gender = @p3, Address = @p4, Salary = @p5, DepartmentId = @p6 
WHERE Id = @p7; 
@p0 = 'Alicja' [Type: String (4000:0:0)], 
@p1 = 'Kozlowska' [Type: String (4000:0:0)], 
@p2 = 1961-01-23T00:00:00.0000000 [Type: DateTime2 (8:0:0)], 
@p3 = 1 [Type: Int32 (0:0:0)], 
@p4 = 'VNFMEJCFB' [Type: String (4000:0:0)], 
@p5 = 96431 [Type: Double (0:0:0)], 
@p6 = 6 [Type: Int32 (0:0:0)], 
@p7 = 1029 [Type: Int32 (0:0:0)]
```

