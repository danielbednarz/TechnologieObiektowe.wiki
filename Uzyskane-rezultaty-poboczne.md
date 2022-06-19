#### Zestaw danych numer 1.
Pomiar został stworzony dla poniższego zestawu danych:
<table>
  <tr>
    <th>Tabela</th>
    <th>Liczba rekordów</th>
  </tr>
  <tr>
    <td>Leki</td>
    <td>500</td>
  </tr>
  <tr>
    <td>Wizyty</td>
    <td>200 000</td>
  </tr>
  <tr>
    <td>Recepty</td>
    <td>300 000</td>
  </tr>
  <tr>
    <td>Lekarze</td>
    <td>300</td>
  </tr>
  <tr>
    <td>Pacjenci</td>
    <td>8000</td>
  </tr>
  <tr>
    <td>Pielęgniarki</td>
    <td>600</td>
  </tr>
  <tr>
    <td>Pracownicy techniczni</td>
    <td>200</td>
  </tr>
</table>

### Wykazanie zależności czasu od logowania zapytań

![image](https://user-images.githubusercontent.com/76397419/173929170-81ecd8e1-c7a3-4727-890a-80ee24a240f4.png)

W związku ze zrealizowanymi obliczeniami, można stwierdzić, że pozostawienie uruchomionej funkcji logowania generowanych zapytań do konsoli w znacznym stopniu wydłuża czas realizacji zadań postawionych przed aplikacją. W przypadku Entity Framework, czas wzrósł o 31.3%, natomiast w NHibernate różnica wyniosła aż 54.8%.

### Porównanie typów otwieranych sesji w ORM-ie NHibernate

NHibernate udostępnia dwa różne typy sesji bazodanowych:
* ISession - umożliwia wprowadzanie zmian w bazie danych, poprzez edycję obiektów, gdyż wszelkie zmiany są na bieżąco śledzone:

``` csharp
User user = session.Get<User>(1);
user.Name = "Krzysztof";
transaction.Commit();
```

Taka operacja w sesji Session zmieni imię użytkownika na Krzysztof, natomiast w sesji StatelessSession nie wprowadzi żadnej zmiany. Są jednak wady takiego podejścia - wraz ze wzrostem liczby śledzonych obiektów, jego wydajność zauważalnie spada.

* IStatelessSession - stosowana do przeprowadzania hurtowych operacji. Wymaga mniejszej ilości pamięci, ale nie śledzi wprowadzanych zmian. Nie wspiera także lazy loadingu. Wykorzystywana w sytuacjach, gdy konieczne jest wykonanie dużej ilości zapytań do bazy danych.

W opisywanej bazie danych szpitala, wykorzystanie IStatelessSession przyniosło wzrost szybkości wykonywania wszystkich operacji INSERT o około 14%.

![image](https://user-images.githubusercontent.com/76397419/174489683-ce61e010-686b-4d29-8593-e501fa5b2ef9.png)