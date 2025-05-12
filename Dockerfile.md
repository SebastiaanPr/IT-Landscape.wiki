# Wat is een Dockerfile?

Een Dockerfile is een vorm van tekst document dat gebruikt maakt van Domain Specific Language (DSL). Het bevat een lijst van instructies die een Docker image maken. Belangrijk om mee te delen is dat een Dockerfile wordt gelezen van boven naar beneden en dat alles ook achter elkaar wordt uitgevoerd en niet tegelijk. Dit is belangrijk omdat dit de volgorde bepaald van hoe het document er moet uitzien.  

# Voorbeeld

Voor het voorbeeld wordt de volgende Dockerfile gebruikt.

![image](https://github.com/user-attachments/assets/7b47ce8d-d5eb-4ac7-a30d-36e9300178b8)

Zoals eerder aangehaald wordt een Dockerfile gelezen van boven naar beneden. een Dockerfile begint meestal met de FROM instructie zoals te zien is op de afbeelding bij lijn 1. De instructie FROM definieert de basis voor je Docker image in dit geval is dat dus node. De :lts erna dient voor te zeggen welke versie in dit geval de meest recente versie van node (lts staat voor latest).

Op lijn 3 ziet u dan de instructie WORKDIR <directory> in dit geval /app, deze instructie bepaald de map waar andere instructies moeten worden gedaan zoals RUN, CMD, ENTRYPOINT of COPY.

De volgende instructie is COPY op lijn 4. COPY gaat een copy maken van alle bestanden in de projectmap waar de Dockerfile zich in bevindt. dit is aangeduid door de eerste ./ dit is de bron (<src>). de tweede ./ bepaalt de doel-map (<dest>) van de container namelijk /app. 

EXPOSE in de volgende instructie in de Dockerfile op lijn 6. Dit gaat er voor zorgen dat de container luistert naar een bepaalde poort. 2025 in het voorbeeld.

De volgende instructie is weer een WORKDIR deze keer dient het om van map te veranderen namelijk nu gaan er geen instructies worden uitgevoerd in de map /app maar in de sub folder /server. (deze map is gekopieerd door de COPY instructie)

De voorlaatste instructie in de Dockerfile is RUN. De run instructie gaat tijdens het bouw proces commando's uitvoeren. In het geval van het voorbeeld voert het een npm i uit voor alle benodigdheden voor het project te downloaden tijdens het bouwen van de container.  
Belangrijk om mee te delen is dat de instructie enkel gebruikt wordt bij het bouwen.

De laatste instructie is ENTRYPOINT. De instructie zorgt ervoor dat elke keer als de container wordt gestart de commando's die er erin staan (node server.js: starten van de app) worden uitgevoerd. Een van de voordelen van entrypoint is dat niet toestaat om overgeschreven te worden door een ander commando.

Ook een handige instructie om te weten is CMD. zoals ENTRYPOINT wordt ook CMD uitgevoerd bij het starten van de container. Het wordt vaak gebruikt voor het uitvoeren van standaard commando's ook in tegenstelling tot ENTRYPOINT kunnen ze overschreven worden dit zorgt ervoor dat je containers wat flexibeler kan maken.

# Bronnen

[Dockerfile](https://docs.docker.com/build/concepts/dockerfile/#dockerfile)
[RUN & CMD](https://betterstack.com/community/questions/difference-between-run-and-cmd-in-dockerfile/)
[ENTRYPOINT](https://www.cloudbees.com/blog/understanding-dockers-cmd-and-entrypoint-instructions)

