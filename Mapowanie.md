## NHibernate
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

NHibernate natywnie wspiera mapowanie M:N. Realizuje je w poprawny sposób, tj. tworzy tabelę pośrednią, zawierającą klucze obce do obu tabel. Sami twórcy ORM-a twierdzą jednak, że bardzo rzadko dobrym pomysłem jest stosowanie tego rozwiązania [4]. Posiada ograniczone możliwości konfiguracji, a jego największą wadą jest brak możliwości umieszczenia dodatkowych kolumn w tabeli pośredniczącej. Z tego powodu, zaleca się zrealizować mapowanie poprzez uwzględnienie tabeli pośredniej oraz wykorzystanie dwóch połączeń 1:N.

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


## Entity Framework
### Domyślne mapowanie
Entity Framework dostarcza domyślnego mapowania encji, jedynie po zdefiniowaniu ich jako DbSet w klasie kontekstu bazy danych (musi ona dziedziczyć po DbContext). Bez dostarczenia konfiguracji mapowania, Entity Framework sam domyślnie zinterpretuje relacje pomiędzy wszystkimi encjami. Wykrywa on typy relacji w encjach (1:1, 1:N, N:M) Oczywiście nie jest to zalecane, ze względu na brak kontroli w sposobie interpretacji danych przez ORM.

```csharp
public DbSet<Medicament> Medicaments { get; set; }
public DbSet<Recipe> Recipes { get; set; }
public DbSet<Doctor> Doctors { get; set; }
public DbSet<Employee> Employees { get; set; }
public DbSet<Visit> Visits { get; set; }
public DbSet<Patient> Patients { get; set; }
public DbSet<Department> Departments { get; set; }
public DbSet<TechnicalWorker> TechnicalWorkers { get; set; }
public DbSet<Nurse> Nurses { get; set; }
public DbSet<RecipeMedicament> RecipeMedicaments { get; set; }
```
_Listing 4. Zdefiniowanie encji jako DbSet._

### Fluent API
Przesłaniając metodę OnModelCreating, można zdefiniować konfigurację dla każdej tabeli zgodnie z poniższym przykładem.
```csharp
modelBuilder.Entity<RecipeMedicament>().HasKey(x => new { x.MedicamentId, x.RecipeId });
modelBuilder.Entity<RecipeMedicament>()
    .HasOne(x => x.Medicament)
    .WithMany(y => y.MedicamentRecipes)
    .HasForeignKey(x => x.MedicamentId);
modelBuilder.Entity<RecipeMedicament>()
    .HasOne(x => x.Recipe)
    .WithMany(y => y.MedicamentRecipes)
    .HasForeignKey(x => x.RecipeId);
```
_Listing 5. Konfiguracja relacji wielu do wielu._

### Adnotacje danych
Entity Framework dostarcza również DataAnnotations, za pomocą których możliwe jest zdefiniowanie w konkretnym modelu odpowiednich właściwości i dostarczenie dodatkowych informacji dla EF [3].
```csharp
public class Department
{
    [Key]
    public int Id { get; set; }
    public string Name { get; set; }
    public int PhoneNumber { get; set; }
    public ICollection<Employee> Employees { get; set; }
}
```
_Listing 6. Oznaczenie za pomocą atrybutu [Key] pola, które jest kluczem głównym w danej tabeli._

***

Referencje:

[1] [Chapter 5. Basic O/R Mapping, NHibernate docs](https://nhibernate.info/doc/nhibernate-reference/mapping.html)

[2] [Fluent NHibernate, github.com](https://github.com/nhibernate/fluent-nhibernate/wiki/Getting-started)

[3] [Entity Framework 6, Data annotations](https://docs.microsoft.com/en-us/ef/ef6/modeling/code-first/data-annotations)

[4] [NHibernate docs, Best practices](https://nhibernate.info/doc/nh/en/index.html#best-practices)