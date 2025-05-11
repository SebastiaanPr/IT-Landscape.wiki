# Wat is een Dockerfile

Een dockerfile is een vorm van text document dat gebruikt maakt van Domain Specific Language (DSL). Het bevat een lijst van instructies die een Docker image maken. Belangrijk om mee te delen is dat een dockerfile word gelezen van boven naar benden en dat alles ook achter elkaar word uitgevoerd en niet tegelijk. Dit is belangrijk omdat dit de volgorde bepaald van hoe het document er moet uitzien.  

# Voorbeeld

Voor het voorbeeld is ga word volgend dockerfile gebruikt.

![image](https://github.com/user-attachments/assets/7b47ce8d-d5eb-4ac7-a30d-36e9300178b8)

Zoals eerder aangehaald word een dockerfile gelezen van boven naar beneden. een dockerfile begint meestal met de from instructie zoals tezien is op de afbeelding bij lijn 1. De instructie FROM defenieert de basis voor je docker image in dit geval is dat dus node. De :lts erna dient voor te zeggen welke versie in dit geval de meest recente versie (lts staat voor latest).

Op lijn 3 ziet u dan 