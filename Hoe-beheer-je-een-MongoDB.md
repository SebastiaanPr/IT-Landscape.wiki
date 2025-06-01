# Basisbeheeracties

In dit hoofdstuk gaan we wat basis beheer acties zien voor MongoDB met behulp van Mongosh en de opdrachtprompt. Je zult zien hoe je back-ups en replica's kunt maken. Hoe je een gebruiker met rechten kan toevoegen. Hoe je sharding kan inschakelen en toevoegen aan clusters.

## Context
Voor dit hoofdstuk gaat er worden gewerkt in de admin database in een collection genaamd test met daarin een aantal mensen in met hun persoonlijke informatie.

# Back-ups & replica's

Voor het maken van back-ups gaan we gebruik maken van mongodump. mongodump gaat een binaire export maken van de inhoud van een database. 