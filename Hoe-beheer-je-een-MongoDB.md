# Basisbeheeracties

In dit hoofdstuk gaan we wat basis beheer acties zien voor MongoDB met behulp van Mongosh en de opdrachtprompt. Je zult zien hoe je back-ups en replica's kunt maken.

## Context
Voor dit hoofdstuk gaat er worden gewerkt in de admin database in een collection genaamd test met daarin een aantal mensen in met hun persoonlijke informatie.

# Back-ups & replica's

Voor het maken van back-ups gaan we gebruik maken van mongodump. Mongodump gaat een binaire export maken van de inhoud van een database. 

![image](https://github.com/user-attachments/assets/ab8cc9ae-d2a6-4b0c-9074-5a7d010527fb)

zoals te zien op de afbeelding worden er na het uitvoeren van het commando back-ups gemaakt van de admin database. Er zijn nu exports gemaakt of dumps, als je dan deze dumps wilt herstellen dan moet je gebruik maken van mongorestore. 

![image](https://github.com/user-attachments/assets/ea57b63f-ecb1-4e36-8b34-04f9a8d7f5bd)

## Replica's

Voor het maken van replica's gaan we over naar mongosh. Replica's zijn kopieën van je database die automatisch worden gesynkroniseerd met een andere server. Binnen MongoDB worden replica's gebruikt om samen te werken met andere MongoDB-instanties. Ook word het gedaan voor wat veilig stel dat wanneer een server crashed en je hebt geen replica dan kan je niet meer verder werken. Als je wel een replica hebt verander je gewoon naar de replica op een andere server en kan je verder werken zonder verlies van data of tijd. Om met replica's te werken moet je ook meerdere actieve mongoDB containers actief hebben zodat de Mongo server weet dat de sets bestaan. 

voor het initializeren van de replica's gebruik je het commando rs.initiate(). Hier in ga je tegen de server zeggen welke instanties gaan dienen als replica's. 

![image](https://github.com/user-attachments/assets/38c42d66-8722-42fd-babe-75769c357d54)

Als het succesvol is uitgevoerd kan je gaan kijken naar de status om zeker te zijn dat de replica's in orden zijn. 

![image](https://github.com/user-attachments/assets/d74b89ca-36d6-45eb-b29e-88d60007b56f)

Je hoort dit te zien.







# Bronnen
[Back-ups](https://www.mongodb.com/docs/database-tools/mongodump/)

[herstellen van backups](https://www.mongodb.com/docs/database-tools/mongorestore/)

[Replica's](https://www.mongodb.com/resources/products/capabilities/replication)


