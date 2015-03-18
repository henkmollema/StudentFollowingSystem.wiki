De SVS applicatie maakt gebruikt van de volgende principes:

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

## In het kort
- Een repository haalt data op uit de database in de vorm van domain models.
- Een controller bevat acties die requests van gebruikers afhandelen.
- Een domain model bevat de data van een entiteit binnen de applicatie.
- Een view model lijkt op een domain model. Hierin zit alle data die nodig is om een view te laten zien en te valideren.
- Een view bevat de html en wordt dynamisch gemaakt d.m.v. een view model.

## Voorbeeld
Een concreet voorbeeld van bovenstaande principes:

**Student**
```csharp

public class Student
{
    public int Id { get; set; }

    public int StudentNr { get; set; }

    public string FirstName { get; set; }

    public string LastName { get; set; }

    public string Email { get; set; }
}
```
`Student` is het domain model wat een student representeert binnen de applicatie.

**`StudentRepository`**
```csharp
public class StudentRepository
{
   public Student GetById(int id)
   {
		using (var con = ConnectionFactory.GetOpenConnection())
		{
		    return con.Get<Student>(id);
		}
	}
}
```
De `StudentRepository` heeft de taak om gegevens van studenten uit de database op te halen en terug te geven in de vorm van het `Student` domain model.

**StudentModel**
```csharp
public class StudentModel
{
    public int Id { get; set; }

    
    [Display(Name = "Student nr")]
    [Required(ErrorMessage = "Vul uw Studentnummer in.")]
    public int? StudentNr { get; set; }


    [Display(Name = "Voornaam")]
    [Required(ErrorMessage = "Vul uw voornaam in.")]
    public string FirstName { get; set; }

    
    [Display(Name = "Achternaam")]
    [Required(ErrorMessage = "Vul uw achternaam in.")]
    public string LastName { get; set; }

    [Display(Name = "Email")]
    [Required(ErrorMessage = "Vul een e-mailadres in.")]
    [DataType(DataType.EmailAddress, ErrorMessage = "Vul een geldig e-mailadres in.")]
    [EmailAddress(ErrorMessage = "Vul een geldig e-mailadres in.")]
    public string Email { get; set; }
}
```
Het `StudentModel` is het ViewModel van `Student`. Hierin zijn ook validaties van gebruiker input verwerkt.

**StudentController**
```csharp
public class StudentController : Controller
{
	private readonly StudentRepository _studentRepository = new StudentRepository();

	public ActionResult Create()
	{
		var model = new StudentModel();
		return View();
	}

	[HttpPost] // dit attribuut geeft aan dat je alleen met een HTTP POST actie hier kan komen
	public AcionResult Create(StudentModel model)
	{
		// Bekijk of de data in het view model valid is.
		if (ModelState.IsValid)
		{
			// Maak van het student view model een student domain model met AutoMapper.
			var student = Mapper.Map<Student>(model);

			// Voeg de student toe aan de database met de repository.
			_studentRepository.Add(student);

			// Ga terug naar de home pagina.
			return RedirectToAction("Index", "Home");
		}

		// Er zitten validatie fouten in, laat die zien naan de gebruiker.
		return View(model);
	}
}
```

De controller bevat acties die een request kunnen afhandelen. Vaak in de vorm van `GET` en `POST` acties. Bovenstaande controller bevat een GET actie `Create()` en een POST actie `Create(StudentModel model)`.

De GET actie wordt aangeroepen door naar `/Student/Create` te gaan.
De POST actie wordt aangeroepen door het formulier wat op deze pagina staat de posten. De data wordt dan omgezet naar een `StudentModel`. Dit wordt vervolgens gevalideerd, omgezet naar een domain model en opgeslagen in de database.

**/Views/Student/Create.cshtml**
De view die bovenstaande controller aanroept ziet er als volgt uit:

```html
@model StudentModel

@using (Html.BeginForm())
{
	// alle inputs voor de data

	<button type="submit">Toevoegen</button>
}
```