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

![image](https://user-images.githubusercontent.com/93934871/173781352-0fda5f2d-1532-4e05-b15b-a457f976742c.png)

Pomimo w zasadzie pokrywających się prawie wszystkich pomiarów, warto zwrócić uwagę na pomiar czasowy SELECT numer 5 dla Entity Framework TPT. Ewidentnie widać tutaj, iż dla tego typu dziedziczenia, narzędzie nie radzi sobie z powyższym zapytaniem, wykonując się w średnio 30 sekund, gdzie pozostałe pomiary nie przekraczają 4 sekund.

##### Porównanie czasu wykonania zapytań UPDATE w zależności od ORM i typu dziedziczenia.

![image](https://user-images.githubusercontent.com/93934871/173785429-a23c04c0-21b8-4031-8908-60e87e7dbefe.png)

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
    <td>50000</td>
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

![image](https://user-images.githubusercontent.com/93934871/175818698-459ffaf9-6cca-43c1-a5a2-af240f3fd571.png)

##### Porównanie czasu wykonania zapytań UPDATE w zależności od ORM i typu dziedziczenia.

![image](https://user-images.githubusercontent.com/93934871/175818857-7e89be10-d6d5-4a1c-a904-95da5b8b974d.png)