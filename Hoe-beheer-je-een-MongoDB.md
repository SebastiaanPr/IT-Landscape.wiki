# Basisbeheeracties

In dit hoofdstuk gaan we wat basis beheer acties zien voor MongoDB met behulp van Mongosh en de opdrachtprompt. Je zult zien hoe je back-ups en replica's kunt maken. Hoe je een gebruiker met rechten kan toevoegen. Hoe je sharding kan inschakelen en toevoegen aan clusters.

## Context
Voor dit hoofdstuk gaat er worden gewerkt in de admin database in een collection genaamd test met daarin een aantal mensen in met hun persoonlijke informatie.

# Back-ups & replica's

Voor het maken van back-ups gaan we gebruik maken van mongodump. Mongodump gaat een binaire export maken van de inhoud van een database. 

![image](https://github.com/user-attachments/assets/ab8cc9ae-d2a6-4b0c-9074-5a7d010527fb)

zoals te zien op de afbeelding worden er na het uitvoeren van het commando back-ups gemaakt van de admin database. Er zijn nu exports gemaakt of dumps, als je dan deze dumps wilt herstellen dan moet je gebruik maken van mongorestore. 

![image](https://github.com/user-attachments/assets/ea57b63f-ecb1-4e36-8b34-04f9a8d7f5bd)


