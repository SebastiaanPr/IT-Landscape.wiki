# Wat is Docker Compose 

Docker Compose is een tool gebruikt voor het makkelijk definiëren en beheren van multi-container Docker applicaties. Het gebruikt een configuratie bestand gemaakt voor het maken en starten van services. Hoe is dat mogelijk? Dat is mogelijk doordat Docker Compose een YAML configuratie gebruikt. Het laat je toe om services te beschrijven en hun benodigdheden te kunnen schrijven als code natuurlijk moet did correct worden gedaan zoals het YAML-bestand het beschrijft. Het staat ook toe voor alle services te starten met 1 commando. Het docker-compose.yml bestand geeft je dus de mogelijkheid om services te definieeren. Je kan ook relaties tussen services definiëren zoals de afhankelijkheden. Ook kan je de omgevingen variabelen definiëren dit zorgt ervoor dat je gemakkelijk en consistent kan werken in de zelfde omgeving.

# Waarvoor dient Docker Compose 

Veel software tegenwoordig gebruiken meerdere services die allemaal hun eigen afhankelijkheden hebben. Stel dat we een container hebben met daarin een web-app voor een online bibliotheek. Alle boeken en de namen van de autheurs van die boeken zouden worden opgeslagen in een database die zich bevindt in een andere container. Docker Compose dient eigenlijk als een tool waardoor je deze 2 gemakkelijker samen kan gebruiken. Dit kan door zoals eerder aangehaalt doordat je wat controlen hebt over omgevings variable, opslag volumes, poorten, etc. En bovendien kan je ook alle services tegelijk starten zonder dat je aparte configuratie nodig hebt voor elke container.

# Voorbeeld

# Bronnen

[Waarvoor dient Docker Compose](https://spacelift.io/blog/docker-compose)

