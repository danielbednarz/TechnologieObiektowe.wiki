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

#### Zestaw danych numer 2.
Pomiar został stworzony dla poniższego zestawu danych:
<table>
  <tr>
    <th>Tabela</th>
    <th>Liczba rekordów</th>
  </tr>
  <tr>
    <td>Leki</td>
    <td>200</td>
  </tr>
  <tr>
    <td>Wizyty</td>
    <td>1 000</td>
  </tr>
  <tr>
    <td>Recepty</td>
    <td>1 500</td>
  </tr>
  <tr>
    <td>Lekarze</td>
    <td>50</td>
  </tr>
  <tr>
    <td>Pacjenci</td>
    <td>400</td>
  </tr>
  <tr>
    <td>Pielęgniarki</td>
    <td>100</td>
  </tr>
  <tr>
    <td>Pracownicy techniczni</td>
    <td>50</td>
  </tr>
</table>

### Porównanie Add/AddRange oraz wpływu SaveChanges w EF
W starszych wersjach Entity Framework różnica pomiędzy Add a AddRange była znaczna. Wynikała z faktu, że po każdym dodaniu, wywoływana była metoda DetectChanges, co skutkowało sprawdzaniem wykonanych zmian po dodaniu każdego rekordu. Tylko AddRange wykonywał tzw. batching, czyli dodawanie rekordów w sposób hurtowy. W aktualnej wersji Entity Framework Core, opisany problem już nie występuje - batching jest możliwy również przy Add. Można wymusić wykonanie DetectChanges poprzez wywołanie SaveChanges po dodaniu każdego rekordu. Spowoduje to znaczne wydłużenie realizacji operacji dodawania, a różnica będzie tym większa, im więcej będzie rekordów [1].

![image](https://user-images.githubusercontent.com/76397419/175818639-ce163378-f6ec-4d04-b48e-e4dbd8d33858.png)


***
Bibliografia:

[[1] H. Schwichtenberg - Modern Data Access with Entity Framework Core](https://books.google.pl/books?id=j1diDwAAQBAJ&pg=PA213&lpg=PA213&dq=why%20is%20addrange%20not%20faster%20than%20add%20entity%20framework&source=bl&ots=UkL01fryob&sig=ACfU3U1-pQV2ng79tRUANACaO0QqMSIPnw&hl=pl&sa=X&ved=2ahUKEwiGyv24l8v4AhUNt4sKHcACCPIQ6AF6BAgvEAM&fbclid=IwAR2ZJpBkL-EYKgvc0j5SZqOyWEVVQTy2R8KZ9RQKKFWvEWIB-0ftI1jJjG8#v=onepage&q&f=false)