### Wykazanie zależności czasu od logowania zapytań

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

![image](https://user-images.githubusercontent.com/76397419/173929170-81ecd8e1-c7a3-4727-890a-80ee24a240f4.png)

W związku ze zrealizowanymi obliczeniami, można stwierdzić, że pozostawienie uruchomionej funkcji logowania generowanych zapytań do konsoli w znacznym stopniu wydłuża czas realizacji zadań postawionych przed aplikacją. W przypadku Entity Framework, czas wzrósł o 31.3%, natomiast w NHibernate różnica wyniosła aż 54.8%.