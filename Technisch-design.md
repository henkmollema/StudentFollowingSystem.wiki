De SVS applicatie maakt gebruikt van de volgende principes

### Repositories
Een repository is een abstractie laag bovenop de database laag in een applicatie. Hierin worden SQL queries gemaakt, uitgevoerd en 'gemapped' naar objecten ((domain) models). Door de code die database aanspreekt te verzamelen in een repository voorkom je dat door de hele applicatie heel dubbele code voorkomt die entiteiten uit de database ophaalt. 

Voorbeeld: je wilt een student ophalen o.b.v. zijn ID. Dit kun je in de controller doen, maar dat betekent dat je in elke controller en een aantal acties deze code moet schrijven:
```csharp
Student student;
using (var con = ConnectionFactory.GetOpenConnection())
{
   student = con.GetById<Student>(id);
}
```

Als we een repository gebruiken hoeven we slechts eenmalig een veld aan te maken in de controller:
```csharp
private readonly StudentRepository _studentRepository = new StudentRepository();
```
En kunnen we vervolgens onderstaande code gebruiken om een student op te halen:
```csharp
var student = _studentRepository.GetById(id);
```

Hierdoor is geen kennis meer nodig van de onderliggende tool die de gegevens uit database haalt.

### Controller
Een controller is een onderdeel van het **M**(odel) **V**(iew) **C**(ontroller) design pattern. Een controller handelt een request van een user af. De controller zorgt er voor dat alle data die nodig is om een view te tonen wordt opgehaald door bijvoorbeeld repositories en roept vervolgens de view aan met deze data. De data die hoort bij een view wordt meestal in een ViewModel opgeslagen.

![](http://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/500px-MVC-Process.svg.png)

### (Domain) Model
Een (domain) model bevat de data van een entiteit binnen de applicatie. Bijvoorbeeld een student -> `Student` class. Deze komt overeen met de data zoals deze in de database staat. Een repository geeft instanties van models terug. Bijvoorbeeld: de `StudentRepository` geeft een `Student` instantie terug bij de methode `GetById`.

### View
Een view bevat de html van de pagina. Een view wordt aangeroepen door de controller en krijgt van de controller een view model mee waarin alle dynamische data staat om de view te laten zien.

### View model
Een view model lijkt op een model. Alleen is deze geoptimaliseerd voor de gebruikersinterface. Alle data die nodig is om een view te laten zien zit in een view model. Een view model bevat ook validatie regels die gebruikt kunnen worden in de view om de ingevoerde data van een gebruiker te kunnen valideren, daarin verschilt een view model ten opzichte van een domain model.