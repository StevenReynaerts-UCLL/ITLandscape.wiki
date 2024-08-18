# Basis docker imagine maken
## # 1. Installeer Docker

Zorg ervoor dat Docker op je systeem is geïnstalleerd. Als dat nog niet het geval is, kun je Docker installeren via de officiële Docker-website of via de pakketbeheerder van je besturingssysteem.

## # 2. Maak een nieuw projectdirectory

Maak een nieuwe map aan waarin je Docker-bestanden en de benodigde configuratie plaatst. Bijvoorbeeld:

    mkdir my-docker-project
    cd my-docker-project

## # 3. Maak een Dockerfile

In de projectdirectory maak je een bestand genaamd Dockerfile. Dit bestand bevat de instructies die Docker gebruikt om het image te bouwen. Een eenvoudig voorbeeld van een Dockerfile:

    # Stap 1: Basisimage selecteren
    FROM ubuntu:latest

    # Stap 2: Informatie over de image
    LABEL maintainer="jouw-naam@example.com"

    # Stap 3: Afhankelijkheden installeren (optioneel)
    RUN apt-get update && apt-get install -y \
        curl \
        vim

    # Stap 4: Een bestand of script kopiëren naar de container (optioneel)
    COPY ./mijn-bestand.txt /app/mijn-bestand.txt

    # Stap 5: De standaard werkdirectory instellen
    WORKDIR /app

    # Stap 6: Een commando uitvoeren als de container start (optioneel)
    CMD ["bash"]

## # 4. Maak eventuele aanvullende bestanden

Voeg andere benodigde bestanden toe aan je projectdirectory, zoals scripts, configuratiebestanden, enz.

## # 5. Bouw het Docker-image

In de directory met je Dockerfile, voer het volgende commando uit om het image te bouwen:

`docker build -t mijn-eerste-image .`

Dit commando vertelt Docker om de instructies in de Dockerfile te volgen en het image te taggen als mijn-eerste-image.

## # 6. Controleer of het image is aangemaakt

Na het bouwen kun je de beschikbare Docker-images controleren met:

`docker images`

## # 7. Voer een container uit op basis van het image

Start een container op basis van het nieuw aangemaakte image:

`docker run -it mijn-eerste-image`

De -it optie zorgt ervoor dat je een interactieve terminal krijgt in de container.

## # 8. Optimaliseren en aanpassen

Pas je Dockerfile aan om het image te optimaliseren en aan te passen aan je specifieke behoeften. Je kunt bijvoorbeeld ongebruikte packages verwijderen, kleinere basisimages kiezen, enz.

## # 9. Opslaan of delen van het Docker-image (optioneel)

Je kunt het image opslaan of delen via Docker Hub, of een andere container registry door het image te taggen en te pushen:

    docker tag mijn-eerste-image mijn-dockerhub-username/mijn-eerste-image
    docker push mijn-dockerhub-username/mijn-eerste-image

Door deze stappen te volgen, kun je een basis Docker-image maken, aanpassen, en gebruiken voor je projecten.