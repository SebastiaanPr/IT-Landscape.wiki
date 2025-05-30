# Inleiding
Hier vind je de installatie intructie van MongoDB en Mongosh. De installatie gaat gebeuren via een dockerCompose file met 2 services namelijk de setup van de MonogoDB en dan de setup van de MongoDB shell of Mongosh.

# Stap 1
De eerste stap is het maken van de MongoDB service die ziet er als volgend uit:

![image](https://github.com/user-attachments/assets/9e90a8e9-bae2-437e-b66b-7aa05b17865c)

De Docker-Compose begint met version dit is de versie van Docker dat gebruikt wordt.

Daarna komt het sleutelwoord service om te laten weten dat het gaat gaan over services.

dan zie je de naam van de service namelijk "mongodb", gevolgd door de image in dit geval de laatste versie van mongoDB. dan heb je de container_name. dit geeft een naam aan de container voor gemakzucht. Ports gaat een poort reserveren voor de database namelijk de poort 271017 dit is de officiële poort gebruikt door MongoDB. ten sloten heb je dan nog de environment hier word een naam en wachtwoord meegeven om te conecteren met de database. (Ter informatie voor voorbeeld doeleinde is het wachtwoord zichtbaar als je dit in praktijk wilt gebruiken zet je wachtwoord in een .env file)

als je deze service dan uitvoert met de bash "docker-compose up -d" word een container gemaakt en is de database actief.



# Bronnen

[How to run mongoDB with Docker and docker-compose](https://geshan.com.np/blog/2023/03/mongodb-docker-compose/)