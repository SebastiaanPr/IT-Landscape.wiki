# De essentiële Dockercommando's

Dockerfile voor dat er werd gebruikt voor de commando's kunt u beneden vinden.

## Docker build

Het eerste commando is de Docker build. Docker build is een commando dat het volgende gaat doen.
bij het runnen van een Docker build gaat er een image worden gemaakt van een do Dockerfile in de huidige folder.

voorbeeld:

![Image](https://github.com/user-attachments/assets/8246f03e-58a7-499f-90d4-637199af3d48)

Wat er nu gaat gebeuren in dat er een image word gemaakt van de Dockerfile te zien aan de linker kant. De image gaat ook de naam krijgen RE-Quote dit komt door dat er een -t staat dat staat voor iets een tag te geven of naam.

Als we dan het commando uitvoeren krijgen we het volgende te zien: 

![Image](https://github.com/user-attachments/assets/7b6dc677-35a0-461b-955f-0c99b44e39b9)

Oei de naam van een image moet in lower-cases zijn. Als dat dan is aangepast zie je het volgende.

![Image](https://github.com/user-attachments/assets/09f8be62-e546-47a3-a45d-183861e8c6be)

De image word gemaakt.

## Docker run

als de image gebouwd is kunnen gaan we nu een container maken en starten van die image hiervoor dient het commando Docker run <image name>.

![Image](https://github.com/user-attachments/assets/2ca9259d-a9fa-4cfa-8aab-f9f962feaaaa)

zoals u hier kunt zien kunnen we de image ook terug vinden in de Docker desktop app. 

![Image](https://github.com/user-attachments/assets/096aa7df-8dbe-483a-bb8a-8cec74c886f7)

Nu ziet u dat de container een willekeurige naam heeft. Dat is niet zo handig wilt u tijdens het maken van de container ook een naam kunnen toepassen dan gaat dat door --name toevoegen.

![Image](https://github.com/user-attachments/assets/632f44a0-b60a-4f25-acb9-090ef5280101)

![Image](https://github.com/user-attachments/assets/a68d496b-d10c-49f0-ac39-123b0c5723e6)

De docker run komt een heel aantal opties 1 van deze opties is de docker run -d/--detach. DIt zorgt ervoor dat je de output niet te zien krijgt in de terminal. Word vaak gebruikt voor containers die in de achtergrond lopen.

Met -d optie:

![Image](https://github.com/user-attachments/assets/18307e0b-8754-456f-b8b3-7ff1fec32c5a)

Zonder -d optie:

![Image](https://github.com/user-attachments/assets/a4b6cf5c-f00b-4616-adef-937617f49c53)

Ook bestaat er een tegengestelde optie namelijk de optie -it dit maakt het zodat de container word gekoppeld aan een terminal zodat je interactief mee aan de slag kan gaan. 

![image](https://github.com/user-attachments/assets/619ea3d7-5c09-4da2-958b-b5dd7bd50ab8)

Het laatste stuk van de command /bin/bash is voor de container te koppelen aan een cmd en niet aan een shell (/bin/sh).

## Docker stop

Als je de container wilt stop zetten dan kan je het commando docker stop <my_contaiener> runnen om de container te stoppen.

![Image](https://github.com/user-attachments/assets/b43c5cab-f970-4d2d-9d1a-12b8a55b19fd)

De Docker stop heeft nog twee opties die je kan gebruiken bij het stoppen namelijk -s/--signal wat dient voor het sturen van een signaal naar de container.

voorbeeld met signaal SIGKILL (forceren om te sluiten).

![Image](https://github.com/user-attachments/assets/d09d8475-90fd-47a0-b736-7ca3e94215d6) 

De 2e optie voor de Docker stop is het timeout commando -t/--timeout hierbij kan je zeggen dat de container pas moet sluiten na dat de timeout is verlopen. bevoordeeld 10 seconden:

![Image](https://github.com/user-attachments/assets/1eae094f-fba8-45f4-8cfd-b1a196c792bc)

## Docker start

Natuurlijk wil je net elke keer een nieuwe container maken als je begint met werken of wil je niet overbodig Docker desktop openen voor je container te starten. Daarvoor dient het commando Docker start <my_container>. Dit commando start de container die je wilt. 

![Image](https://github.com/user-attachments/assets/0323540a-fe71-4b2b-a2dc-fab2739417cc)

Handige optie bij het starten van een container is docker start -a/--attach. Door de attach optie te gebruiken geef je mee aan docker dat je de terminals standaard input, output en errors interactief wilt kunnen zien.

De tweede handige optie is docker run -i/--interactive. Dit start de bestaande container en koppelt het aan de terminal. Dit is handig als je terug werk wilt voort doen in dezelfde omgeving, ook kan je zo gemakkelijker je terminal loggen.

## 

# Bronnen
## Dockerbuild
[Docker reference cheat sheet](https://www.coursera.org/collections/docker-cheat-sheet?utm_medium=sem&utm_source=gg&utm_campaign=b2c_emea_x_multi_ftcof_career-academy_cx_dr_bau_gg_pmax_gc_s1_en_m_hyb_23-12_x&campaignid=20858198824&adgroupid=&device=c&keyword=&matchtype=&network=x&devicemodel=&creativeid=&assetgroupid=6490027433&targetid=&extensionid=&placement=&gad_source=1&gad_campaignid=20854471652&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09rxYNJCX2ulAToe0HtPOVVAppODFpWZ3qw3aDnqGBn2fWYH5L5gYGQaAtBGEALw_wcB)

## Docker run
[Docker container run](https://docs.docker.com/reference/cli/docker/container/run/)

## Docker stop
[Docker container stop](https://docs.docker.com/reference/cli/docker/container/stop/)

## Docker start 
[docker container start](https://docs.docker.com/reference/cli/docker/container/start/)
[docker container attach](https://docs.docker.com/reference/cli/docker/container/attach/)




 


