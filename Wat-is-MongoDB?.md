# Introductie
MongoDB is een open-source NoSQL database management systeem. Het is een systeem dat document georiënteerde informatie kan beheren, zoals het ophalen of bewaren van informatie. MongoDB bewaart bestanden in een JSON document in het BSON formaat dat het gemakkelijk maakt voor het ophalen en bewaren van data.

## Wat is NoSQL database
Voor dat we gaan kijken wat NoSQL databases zijn gaan we eerst kort bekijken wat SQL-based databases zijn. 
SQL-databases of rationele databases werken door een verzameling van gegevens te bewaren in een tabel met een kolom en rij structuur vergelijkbaar met een spreadsheet zoals Excel. ze worden ook gemaakt met Structured Query Language.  

wat zijn dat NoSQL-databases of niet-relationele databases? De definitie van een NoSQL database is vrij simpel het is elke database dat data bewaard op een andere manier dan traditionelen tabellen. In dit voorbeeld gaan we het hebben over 1 van de vormen van NoSQL genaamd document-orientated in de vorm van MongoDB. 

## Voordelen
Wat zijn nu de voordelen van een NoSQL database? Ten eerste zijn noSQL databases zijn enorm flexibel en kunnen ook beter overweg met plotse veranderingen van inkomende data (stel dat je klanten gegevens bijhoud en je gaat van af nu ook de leeftijd bijhouden). Bij een een traditionelen database zou ja dan een extra kolom moeten bijmaken en zullen alle bestaande klanten null krijgen omdat je voor hun de leeftijd niet weet, maar bij document-orientated kan je gewoon bij de nieuwe documenten de leeftijd toevoegen en bij de oude hoef je niks te doen. Nog een voordeel is dat je er sneller mee van start kan gaan dit komt omdat voor SQL-based databases je op voorhand een structuur moet bepalen, iets wat niet moet bij NoSQL-based databases. Ook zijn ze enorm performant. ze kunnen grote hoeveelheden data versturen in een ogenblik wat ze heel aantrekkelijk maakt voor applicaties dat enorm veel data verzameld op korte tijden. 

# Toepassingen

Een populaire toepassing van MongoDB is binnen e-commerce doordat het gemakkelijk is om uitbreiden en heel flexibel is. een van de toepassing waar MongoDB in schijnt is het bewaren van product catalogus. Product catalogus zijn gedetailleerde lijsten met de essentiële informatie over elk product, zoals, de naam, product id, het merk, de prijs, etc. Producten verschillen ook enorm van elkaar denk aan een boek en een laptop. Het zijn twee compleet verschillende items die elk unieke eigenschapen hebben. MongoDB zijn flexibiliteit staat toe om specifieke informatie te bewaren per product zonder dat de data bestanden van andere producten irrelevante velden moeten hebben. Nog een mooi voorbeeld waarom MongoDB populair is binnen de e-commerce wereld is dat het een goeie tool is voor het bewaren van shopping carts. Het eerste waar je aan moet denken is de structuur van een shopping cart. Een shopping cart behoort toe tot 1 gebruiker en die kan maar 1 winkelmandje hebben. het winkelmandje kan wel meerdere producten hebben. zoals eerder aangehaald is MongoDB flexibel elk product is anders dus hoe elk winkelmandje bewaart moet worden gaat voor duidelijkheid en efficiëntie ook anders moeten zijn.


# Bronnen
[Wat is een SQL-database](https://azure.microsoft.com/nl-nl/resources/cloud-computing-dictionary/what-is-sql-database#:~:text=Definitie%20van%20SQL-databases,met%20die%20van%20een%20spreadsheet.)

[how to use mongodb in ecommerce](https://grandnode.com/how-to-use-mongodb-in-ecommerce)

[is mongodb good for e-commerce](https://dev.to/mazharamin/is-mongodb-good-for-e-commerce-pros-cons-faqs-1mo8)


