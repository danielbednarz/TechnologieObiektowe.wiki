### Porównanie czasów wypełnienia bazy danymi w zależności od ORM oraz typu dziedziczenia.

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

![image](https://user-images.githubusercontent.com/93934871/175819886-4155e91c-f732-454e-9ebe-748d4cd8fec4.png)

Powyższy wykres pozwala zauważyć, iż najszybszy czas wypełnienia danymi bazy danych umożliwia wykorzystanie Entity Framework wraz z typem dziedziczenia TPT. Wykorzystanie tego ORMa wraz z typem dziedziczenia TPH daje minimalnie gorsze wyniki (w granicach błędu pomiarowego). NHibernate wypada zauważalnie gorzej w porównaniu do Entity Framework, warto jednak zaznaczyć, iż porównując typy dziedziczenia, zdecydowanie lepiej wypada tu TPH. Najwolniej wypadł typ dziedziczenia TPC.

##### Porównanie czasu wykonania zapytań SELECT w zależności od ORM i typu dziedziczenia.

![image](https://user-images.githubusercontent.com/93934871/175821493-a0a17faf-e26b-41d6-a0ab-c14d33fd22e4.png)

Pomimo w zasadzie pokrywających się prawie wszystkich pomiarów, warto zwrócić uwagę na pomiar czasowy SELECT numer 5 dla Entity Framework TPT. Ewidentnie widać tutaj, iż dla tego typu dziedziczenia, narzędzie nie radzi sobie z powyższym zapytaniem, wykonując się w średnio 30 sekund, gdzie pozostałe pomiary nie przekraczają 4 sekund.

##### Porównanie czasu wykonania zapytań UPDATE w zależności od ORM i typu dziedziczenia.

![image](https://user-images.githubusercontent.com/93934871/175822009-065a5c14-abe7-47e2-a7db-e95bf0621a42.png)

UPDATE 1. wypadł bardzo podobnie we wszystkich pomiarach. W UPDATE 2. można dostrzec wyraźnie wolniejsze działanie w NHibernate, gdzie średni czas wykonania w zależności od typu dziedziczenia waha się między 4 a 7 sekund.

#### Zestaw danych numer 2.
Pomiar został stworzony dla poniższego zestawu danych:
<table>
  <tr>
    <th>Tabela</th>
    <th>Liczba rekordów</th>
  </tr>
  <tr>
    <td>Leki</td>
    <td>50 000</td>
  </tr>
  <tr>
    <td>Wizyty</td>
    <td>700 000</td>
  </tr>
  <tr>
    <td>Recepty</td>
    <td>1 000 000</td>
  </tr>
  <tr>
    <td>Lekarze</td>
    <td>15 000</td>
  </tr>
  <tr>
    <td>Pacjenci</td>
    <td>100 000</td>
  </tr>
  <tr>
    <td>Pielęgniarki</td>
    <td>20 000</td>
  </tr>
  <tr>
    <td>Pracownicy techniczni</td>
    <td>10 000</td>
  </tr>
</table>

![image](https://user-images.githubusercontent.com/93934871/175821213-a31192b1-d845-4c93-8d9d-fea5371e197e.png)

##### Porównanie czasu wykonania zapytań SELECT w zależności od ORM i typu dziedziczenia.

![image](https://user-images.githubusercontent.com/93934871/175821357-8d1871d2-c0de-4e85-a1b4-9c1378049244.png)

##### Porównanie czasu wykonania zapytań UPDATE w zależności od ORM i typu dziedziczenia.

![image](https://user-images.githubusercontent.com/93934871/175821417-2ea6ac1d-d63b-4ad5-a176-e096bbace953.png)