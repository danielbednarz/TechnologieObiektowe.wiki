# Operacje w Entity Framwork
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