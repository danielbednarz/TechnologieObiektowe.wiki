### Metody w NHibernate
NHibernate udostępnia domyślnie dwa główne metody mapowania obiektowo-relacyjnego [1]:
* poprzez utworzenie pliku XML - stosowane domyślnie, na jego przykładzie są opisywane przykłady w dokumentacji narzędzia,
* poprzez kod - dodane w wersji NHibernate 3.2.

Poniżej przedstawiono przykładowe mapowanie z wykorzystaniem XML:

``` xml
<?xml version="1.0" encoding="utf-8" ?>  
<hibernate-mapping xmlns="urn:nhibernate-mapping-2.2"  
  namespace="QuickStart" assembly="QuickStart">  
  
  <class name="Recipe" table="Recipe">  
	<id name="Id">  
	  <generator class="identity" />  
	</id>  
	<property name="Text">  
	  <column name="Text" length="50" not-null="true" />  
	</property>  
	<property name="IssueDate">
	  <column name="IssueDate" not-null="true" />  
	</property>    
	<bag name="Medicaments">  
	  <key column="RecipeId" />  
	  <one-to-many class="Recipe" />  
	</bag>  
  </class>  

</hibernate-mapping> 
```
_Listing 1. Mapowanie poprzez XML_

### Fluent NHibernate

Użytkownicy NHibernate często preferują jednak wykorzystanie trzeciej metody. Jest to biblioteka Fluent NHibernate, która znacznie upraszcza przebieg całego procesu, a do jej głównych zalet należą [2]:
* tworzenie przejrzystych oraz prostych w modyfikacjach reguł mapowania,
* Fluent configuration API, upraszczające proces połączenia aplikacji z wybraną bazą danych.

Przykład mapowania analogicznej klasy, zrealizowanego z wykorzystaniem rozwiązania z Fluent NHibernate:

``` csharp
public class RecipeMap : ClassMap<Recipe>
{
  public RecipeMap()
  {
	Id(x => x.Id);
	Map(x => x.Text)
	  .Length(50)
	  .Not.Nullable();
	Map(x => x.IssueDate)
          .Not.Nullable();
	HasMany(x => x.Medicaments);
  }
}
```
_Listing 2. Mapowanie Fluent NHibernate_

Ten rodzaj mapowania jest bardziej przejrzysty oraz umożliwia prostszą refaktoryzację kodu w stosunku do mapowania poprzez XML. Jego główną przewagą nad mapowaniem przez kod wbudowanym w narzędzie NHibernate, na bazie dotychczasowych doświadczeń jest fakt, że posiada znacznie większe wsparcie społeczności oraz bardziej rozbudowaną dokumentację, co jest istotnym aspektem w przypadku natknięcia się na problem.

### Auto-mapowanie

W przypadku wyboru opisywanej biblioteki, użytkownik otrzymuje także opcję auto-mapowania, gdzie cały proces oparty jest na samym projekcie encji. W przypadku jej wyboru, użytkownik nie tworzy osobnych plików mapujących, co powoduje zauważalne zaoszczędzenie czasu, ale jednocześnie zmniejsza możliwości konfiguracji.

``` csharp
public static ISession OpenSession(string connectionString)
{
    StoreConfiguration cfg = new StoreConfiguration();
    var sessionFactory = Fluently.Configure()
        .Database(MsSqlConfiguration.MsSql2012.ConnectionString(connectionString).ShowSql())
        .Mappings(m => m.AutoMappings.Add(AutoMap.AssemblyOf<Visit>(cfg)))
        .ExposeConfiguration(y => new SchemaExport(y).Create(true, true))
        .BuildSessionFactory();

    return sessionFactory.OpenSession();
}
```
_Listing 3. Konfiguracja Fluent NHibernate wraz z auto-mapowaniem_





***

Referencje:

[1] [Chapter 5. Basic O/R Mapping, NHibernate docs](https://nhibernate.info/doc/nhibernate-reference/mapping.html)

[2] [Fluent NHibernate, github.com](https://github.com/nhibernate/fluent-nhibernate/wiki/Getting-started)