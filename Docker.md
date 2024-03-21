# Docker

Docker is een handig gereedschap waarmee je gemakkelijk apps kunt ontwikkelen, verzenden en laten draaien. Het gebruikt containers, waarin je alle dingen die je app nodig heeft in steekt. Het beste deel is dat deze containers overal kunnen werken.

## Belangrijke dingen om te onthouden:

- Images: Hier mee kan je containers maakt. Ze bevatten alles wat je app nodig heeft om te draaien.

- Containers: Dit zijn de draaiende versies van die images. Alles wat je app nodig heeft zit hierin.

- Docker Hub: Hier kan je je images vinden en delen met anderen.



## Voordelen van Docker

- **Portable:** Containers kunnen gemakkelijk worden verplaatst tussen verschillende omgevingen, van ontwikkeling tot productie, zonder dat er wijzigingen nodig zijn.

- **Lightweight:** Containers bevatten enkel de dependencies die ze nodig hebben. Op die manier (in tegenstelling tot een VM) kan je container images gemakkelijk verdelen.

- **Isolatie:** Elke container biedt een geïsoleerde omgeving voor het uitvoeren van applicaties, wat de consistentie en betrouwbaarheid van de applicatie verhoogt.

- **Efficiëntie:** Containers delen de onderliggende [kernel](https://nl.wikipedia.org/wiki/Kernel), waardoor ze lichtgewicht en efficiënter zijn dan traditionele virtuele machines.

## Belangrijkste concepten

- **Images:** Docker-images zijn sjablonen waarmee containers kunnen worden gemaakt. Ze bevatten de nodige bestanden en configuratie om een specifieke applicatie of service uit te voeren.

- **Containers:** Een container is een uitvoerbaar exemplaar van een Docker-image. Het bevat alle benodigde code, runtime, bibliotheken en afhankelijkheden om een applicatie in een geïsoleerde omgeving uit te voeren.

- **Dockerfile:** Dit is een tekstbestand waarin de stappen worden beschreven om een Docker-image te bouwen. Het bevat instructies voor het installeren van software, het kopiëren van bestanden en het configureren van de omgeving.

- **Docker Hub:** Dit is een cloudgebaseerd register waar Docker-images kunnen worden gedeeld en hergebruikt door ontwikkelaars over de hele wereld.

## Gebruik van Docker

1. **Installatie:** Docker kan worden geïnstalleerd op verschillende besturingssystemen, waaronder Linux, macOS en Windows. Het installatieproces verschilt per platform, maar Docker biedt uitgebreide documentatie voor elke installatiemethode.

2. **Bouwen van images:** Ontwikkelaars kunnen Docker-images bouwen met behulp van Dockerfiles en deze images kunnen vervolgens worden gedeeld via Docker Hub of intern binnen een organisatie.

3. **Uitvoeren van containers:** Met behulp van de Docker CLI kunnen containers worden gemaakt en uitgevoerd op basis van beschikbare Docker-images. Dit stelt ontwikkelaars in staat om applicaties snel en eenvoudig te starten en te beheren.

4. **Orkestratie:** Voor complexe toepassingen kan Docker worden geïntegreerd met containerorkestratieplatforms zoals Kubernetes, waardoor automatische schaalbaarheid, fouttolerantie en serviceontdekking mogelijk worden gemaakt.

## [Stappenplan Docker 101 Tutorial](https://www.docker.com/101-tutorial/)

1. **Installatie:** Installeer Docker op uw besturingssysteem volgens de documentatie van Docker.

2. **Hello World:** Voer het eerste Docker-commando uit om het "Hello World" Docker-image te downloaden en uit te voeren.

`docker run hello-world`

3. **Bouw uw eigen image:** Maak een Dockerfile aan en bouw uw eigen Docker-image met behulp van de instructies voor het maken van een eenvoudige webserver.

`docker build -t my-nginx .`

4. **Containerbeheer:** Leer de basis Docker CLI-opdrachten om containers te beheren, zoals het starten, stoppen en verwijderen van containers.

`docker run -d my-nginx`

`docker stop <container_id>`

`docker rm <container_id>`

5. **Werken met volumes:** Ontdek hoe u volumes gebruikt om gegevens tussen de host en containers te delen, en om permanente gegevensopslag te bieden voor uw applicaties.

`docker volume create my-volume`

`docker run -v my-volume:/path/in/container my-image`

6. **Netwerkconfiguratie:** Leer hoe u netwerken creëert en configureert om communicatie tussen containers mogelijk te maken.

`docker network create my-network`

`docker run --network=my-network my-image`