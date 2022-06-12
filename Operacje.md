## Entity Framework
### Dodawanie danych
* **Add()** - metoda dodająca pojedynczy rekord do kontekstu bazy danych.
* **AddRange()** - metoda dodająca listę obiektów do kontekstu bazy danych.

Po wykonaniu jednej z powyższych metod, status **EntityState** zostaje zmieniony na **Added**, co jednak jeszcze nie powoduje dodania rekordów do bazy danych. W tym celu należy posłużyć się metodą **SaveChanges()**, która generuje i wykonuje instrukcję **INSERT**, dodając elementy dodane uprzednio do kontekstu. 
```csharp
var departmentsVM = DepartmentsGenerator.GenerateDepartments();
List<Department> departments = departmentsVM.Select(x => new Department()
{
    Name = x.Name,
    PhoneNumber = x.PhoneNumber
}).ToList();

context.Departments.AddRange(departments);
context.SaveChanges();
```
_Listing 1. Operacja dodawania listy działów do EntityFramework._

### Usuwanie danych
* **Remove()** - metoda usuwająca jeden rekord.
* **RemoveRange()** - metoda umożliwiająca usunięcie listy obiektów.

Po wykonaniu metody, dochodzi do zmiany **EntityState** na **Deleted**. Następnie, po wywołaniu **SaveChanges()** dochodzi do wygenerowania i wywołania operacji **DELETE** na bazie danych.

```csharp
List<TechnicalWorker> technicalWorkersToDelete = context.TechnicalWorkers.Where(x => x.Salary > 3000).ToList();

context.TechnicalWorkers.RemoveRange(technicalWorkersToDelete);
context.SaveChanges();
```
_Listing 2. Operacja usuwania pracowników technicznych o wynagrodzeniu większym od 3000._
### Aktualizacja danych
* **Update()** - aktualizuje pojedynczy rekord.
* **UpdateRange()** - aktualizuje listę rekordów.

Po wykonaniu metody, **EntityState** zostaje zmieniony na **Updated**. Następnie, wywołanie **SaveChanges()** generuje zapytanie **UPDATE** na bazie danych.

```csharp
var visitsToUpdate = context.Visits.Where(x => x.VisitDate > DateTime.Now).ToList();

foreach(var visit in visitsToUpdate)
{
    visit.Cost = 0;
}

context.Visits.UpdateRange(visitsToUpdate);
context.SaveChanges();
```
_Listing 3. Ustawienie kosztu na 0 dla przyszłych wizyt._

## NHibernate
### Dodawanie danych
Metoda **Save()** jest wykorzystywana do dodania rekordu do utworzonego kontekstu bazy danych. Generuje ona i przypisuje unikalny identyfikator do tworzonego obiektu. NHibernate, w przeciwieństwie do Entity Framework, nie wymaga ręcznego śledzenia zmian w obiektach. Użytkownik rozpoczyna transakcję, wykonuje wszystkie operacje, a następnie wykonuje Commit() lub Rollback() w zależności, czy wszystko przebiegło poprawnie, czy jednak wystąpiły błędy.
Istotną różnicą w stosunku do Entity Framework jest brak odpowiednika dla metody **AddRange()**. W realizowanym projekcie, wykonano jej własną wersję w kontekście bazodanowym poprzez połączenie pętli foreach z opisaną wcześniej metodą **Save()**.

``` csharp
try
{
    context.BeginTransaction();

    var selectReceiptsElapsedTime = StopwatchHelper.MeasureExecutionTime(() => Query.SelectReceipts(context));
    Logger.WriteCsvLog(OrmType.NHibernate, TableType.MultipleTables, OperationType.Select, selectReceiptsElapsedTime);

    var selectDepartmentsVisitsCostsElapsedTime = StopwatchHelper.MeasureExecutionTime(() => Query.SelectDepartmentsVisitsCosts(context));
    Logger.WriteCsvLog(OrmType.NHibernate, TableType.MultipleTables, OperationType.Select, selectDepartmentsVisitsCostsElapsedTime);

    var selectCompaniesWithMedicamentsCountElapsedTime = StopwatchHelper.MeasureExecutionTime(() => Query.SelectCompaniesWithMedicamentsCount(context));
    Logger.WriteCsvLog(OrmType.NHibernate, TableType.MultipleTables, OperationType.Select, selectCompaniesWithMedicamentsCountElapsedTime);

    var selectPatientWithMostMedicinesElapsedTime = StopwatchHelper.MeasureExecutionTime(() => Query.SelectPatientWithMostMedicines(context));
    Logger.WriteCsvLog(OrmType.NHibernate, TableType.MultipleTables, OperationType.Select, selectPatientWithMostMedicinesElapsedTime);
}
catch (Exception ex)
{
    Console.WriteLine(ex.ToString());
    await context.RollbackAsync();
}
finally 
{
    context.CloseTransaction();
    Console.WriteLine("Zakończono działanie");
}

```

Istnieje również trzecia, specjalna metoda - **SaveOrUpdate()**. Jej rolą jest wykonanie odpowiedniej operacji - dodania lub aktualizacji w zależności od faktu, czy obiekt już istnieje w bazie. Zazwyczaj jest wykorzystywana podczas pracy na kolekcji, gdzie mogą znaleźć się zarówno nowe obiekty, jak i już istniejące, jednak zmodyfikowane względem ich pierwotnych wersji.