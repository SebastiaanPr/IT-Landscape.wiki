# Wat is een Dockerfile

Een Dockerfile is een vorm van tekst document dat gebruikt maakt van Domain Specific Language (DSL). Het bevat een lijst van instructies die een Docker image maken. Belangrijk om mee te delen is dat een Dockerfile word gelezen van boven naar benden en dat alles ook achter elkaar word uitgevoerd en niet tegelijk. Dit is belangrijk omdat dit de volgorde bepaald van hoe het document er moet uitzien.  

# Voorbeeld

Voor het voorbeeld is ga word volgend dockerfile gebruikt.

![image](https://github.com/user-attachments/assets/7b47ce8d-d5eb-4ac7-a30d-36e9300178b8)

Zoals eerder aangehaald word een Dockerfile gelezen van boven naar beneden. een Dockerfile begint meestal met de FROM instructie zoals te zien is op de afbeelding bij lijn 1. De instructie FROM definieert de basis voor je Docker image in dit geval is dat dus node. De :lts erna dient voor te zeggen welke versie in dit geval de meest recente versie van node (lts staat voor latest).

Op lijn 3 ziet u dan de instructie WORKDIR, deze instructie bepaald de map waar andere instructies moeten worden gedaan zoals RUN, CMD, ENTRYPOINT of COPY.

De volgende instructie is COPY op lijn 4. COPY gaat een copy maken van alle bestanden in de projectmap waar de dockerfile zich in bevindt. dit is aangeduid door de eerste ./ dit is de source (<src>)
