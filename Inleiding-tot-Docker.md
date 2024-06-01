# Inleiding tot Docker

## Wat is Docker?
Docker is een open-source platform dat het voor ontwikkelaars eenvoudig maakt om applicaties te ontwikkelen, verzenden en uitvoeren in geïsoleerde omgevingen genaamd containers. Containers zijn lichtgewicht, draagbare eenheden die alles bevatten wat een applicatie nodig heeft om te draaien: code, runtime, tools, bibliotheken en instellingen. Hierdoor kan software consistent werken ongeacht de omgeving waarin deze wordt uitgevoerd.

![Docker Logo](https://logos-world.net/wp-content/uploads/2021/02/Docker-Emblem.png)

## Waarom Docker gebruiken?
Portabiliteit: Applicaties verpakt in containers kunnen naadloos worden verplaatst tussen verschillende omgevingen, zoals ontwikkel-, test- en productieomgevingen.

Isolatie: Containers bieden een geïsoleerde runtime-omgeving, wat betekent dat applicaties en hun afhankelijkheden gescheiden zijn van andere systemen.

Efficiëntie: Containers delen de kernel van het host-besturingssysteem, waardoor ze minder middelen verbruiken dan traditionele virtuele machines.

Schaalbaarheid: Containers kunnen eenvoudig worden opgeschaald en geïntegreerd met containerorkestratie-tools zoals Kubernetes.

## Belangrijkste concepten van Docker
Containers: Lichtgewicht, geïsoleerde omgevingen waarin applicaties draaien.

Images: Onveranderlijke blauwdrukken van een container die alle benodigde onderdelen bevatten om een applicatie uit te voeren.

Dockerfile: Een tekstbestand met instructies om een Docker-image te bouwen.

Docker Hub: Een openbare register voor het delen en distribueren van Docker-images.


# Installatie-instructies

## Windows
1. Download Docker Desktop van de [officiële Docker website](https://docs.docker.com/engine/install/).
2. Voer het installatieprogramma uit en volg de instructies.
3. Start Docker Desktop en zorg ervoor dat het correct is geïnstalleerd door het volgende commando in PowerShell of Command Prompt uit te voeren:

`docker --version`

## macOS
1. Download Docker Desktop voor Mac van de [officiële Docker website](https://docs.docker.com/engine/install/).
2. Open het gedownloade .dmg bestand en sleep het Docker icoon naar de Applications map.
3. Start Docker Desktop vanuit de Applications map.
4. Controleer de installatie door het volgende commando in Terminal uit te voeren:

`docker --version`

## Linux (Ubuntu)
1. Update je pakketlijst en installeer vereiste pakketten:

`sudo apt update`

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`

2. Voeg de officiële Docker GPG sleutel toe:

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

3. Voeg de Docker APT repository toe:

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

4. Installeer Docker:

`sudo apt update`

`sudo apt install docker-ce`

5. Controleer de installatie:

`docker --version`

## Hulpbronnen voor installatieproblemen
* [Docker Docs - Install Docker](https://docs.docker.com/desktop/install/windows-install/)

* [Docker Community Forums](https://www.docker.com/community/)

* [Stack Overflow](https://stackoverflow.com/questions/tagged/docker)

# Basiscommando's
## docker run
Start een nieuwe container vanuit een image.

`docker run [OPTIONS] IMAGE [COMMAND] [ARG...]`

Voorbeeld:

`docker run -d -p 80:80 nginx`

## docker build
Bouwt een Docker-image vanuit een Dockerfile.

`docker build [OPTIONS] PATH | URL | -`

Voorbeeld:

`docker build -t myimage:latest .`

## docker ps
Toont een lijst van actieve containers.

`docker ps [OPTIONS]`

Voorbeeld:

`docker ps`

## docker images
Toont een lijst van alle lokaal opgeslagen Docker-images.

`docker images [OPTIONS] [REPOSITORY[:TAG]]`

Voorbeeld:

`docker images`

# Dockerfile
Een Dockerfile is een tekstbestand dat de instructies bevat om een Docker-image te bouwen. Het definieert de basis image, de benodigde afhankelijkheden en hoe de applicatie moet worden geconfigureerd en uitgevoerd.

## Voorbeeld Dockerfile
Hier is een eenvoudige Dockerfile voor het bouwen van een image met een webserver:

    # Gebruik een officiële image als basis
    FROM nginx:latest

    # Kopieer de inhoud van de huidige directory naar de container
    COPY . /usr/share/nginx/html

    # Stel de standaard werkdirectory in
    WORKDIR /usr/share/nginx/html

    # Exposeer poort 80
    EXPOSE 80

    # Start Nginx wanneer de container wordt gestart
    CMD ["nginx", "-g", "daemon off;"]


# Docker Compose
## Wat is Docker Compose?
Docker Compose is een tool voor het definiëren en beheren van multi-container Docker applicaties. Met een enkele YAML-bestand kun je de services, netwerken en volumes specificeren die nodig zijn voor je applicatie.

## Voorbeeld docker-compose.yml
Hier is een voorbeeld van een eenvoudig docker-compose.yml bestand om een omgeving met meerdere services op te zetten:

    version: '3'
    services:
      web:
        image: nginx:latest
        ports:
          - "80:80"
        volumes:
          - ./html:/usr/share/nginx/html
      app:
        build: ./app
        ports:
          - "5000:5000"
        depends_on:
          - db
      db:
        image: postgres:latest
        environment:
          POSTGRES_USER: user
          POSTGRES_PASSWORD: password


In dit voorbeeld:

* De web service draait een Nginx webserver en koppelt een lokale map aan de HTML directory van de container.
* De app service bouwt een image vanuit de ./app directory en luistert op poort 5000.
* De db service draait een PostgreSQL database en stelt enkele omgevingsvariabelen in voor gebruikersauthenticatie.

# Conclusie
Met deze documentatie heb je een basisoverzicht van Docker, inclusief installatie-instructies, basiscommando's en voorbeelden van Dockerfiles en Docker Compose bestanden. Voor meer gedetailleerde informatie en geavanceerde onderwerpen kun je terecht bij de officiële [Docker documentatie](https://docs.docker.com/).