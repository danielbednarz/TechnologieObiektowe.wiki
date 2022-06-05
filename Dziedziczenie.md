### Wstęp
Dziedziczenie w Entity Framework oraz NHibernate jest podobne do dziedziczenia klasycznych klas w języku C#. W zależności od wykorzystanego typu, relacja zostanie odwzorowana w bazie w inny sposób. Poniżej zamieszczono opis każdego z rodzajów wraz z przykładem pochodzącym z bazy danych, gdzie jako klasę bazową wybrano Pracowników, natomiast potomkowie to Pielęgniarki, Lekarze i Pracownicy Techniczni. 

### Table-per-Hierarchy (TPH)
Typ mapowania stosowany domyślnie w Entity Framework. Zakłada utworzenie wyłącznie jednej tabeli w bazie danych, do której mapowane są wszystkie encje. Głównym ograniczeniem podczas zastosowania tej strategii, jest fakt, że kolumny deklarowane przez podklasy, nie mogą być walidowane po stronie bazy danych poprzez warunek _NOT NULL_. W większości przypadków, typ ten, jest wydajniejszy od pozostałych metod [2].

![image](https://user-images.githubusercontent.com/76397419/172059983-e450445d-0cd5-4c04-a719-f7e6eac8541b.png)

_Rys. 1. Przykład dziedziczenia Table-per-Hierarchy_


### Table-per-Type (TPT)
Nazywany również Table-per-Subclass. Wykorzystując tę metodę, każdy z utworzonych typów zostaje zmapowany do osobnej tabeli. W wyniku tego, często konieczne jest wykonywanie skompikowanych operacji łączenia. Przez ten fakt, w większości przypadków, wydajność jest najniższa spośród wymienionych typów. Korzystając z tego typu dziedziczenia, klucz główny każdej z podklas jest jednocześnie kluczem obcym do klasy macierzystej (relacja 1:1). Zaletą tej metody jest przejrzystość utworzonych tabel oraz brak niewykorzystywanych kolumn.

![image](https://user-images.githubusercontent.com/76397419/172059815-083c0a75-4660-4c14-bcea-d848d31b58db.png)

_Rys. 2. Przykład dziedziczenia Przykład dziedziczenia Table-per-Type_


### Table-per-Concrete-Type (TPC)
Zakłada, że każda klasa nieabstrakcyjna (której obiekt może zostać utworzony) jest mapowana do osobnej tabeli w bazie danych. W tej sytuacji, każda z tabel musi zawrzeć kolumny klasy bazowej (z identycznymi nazwami w każdym przypadku) oraz własne, które ją wyróżniają. Seed kluczy głównych powinien być współdzielony pomiędzy tworzonymi tabelami. Typ nie jest wspierany przez Entity Framework Core.

![image](https://user-images.githubusercontent.com/76397419/172060402-2a42d57b-a48a-4009-8911-fca10061e70d.png)

_Rys. 3. Przykład dziedziczenia Table-per-Concrete-Type_


***
Bibliografia:

[[1] EF Core docs - Inheritance](https://docs.microsoft.com/en-us/ef/core/modeling/inheritance) 

[[2] EF Core docs - Modeling for Performance](https://docs.microsoft.com/en-us/ef/core/performance/modeling-for-performance#inheritance-mapping)

[[3] NHibernate docs - Inheritance](https://nhibernate.info/doc/nhibernate-reference/inheritance.html)

[[4] dotnettricks.com - Understanding Inheritance in Entity Framework](https://www.dotnettricks.com/learn/entityframework/understanding-inheritance-in-entity-framework)
