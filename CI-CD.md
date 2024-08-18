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


# Automatisch image pushen naar package registry op github
## 1. Creëer een Dockerfile

Maak een basis Dockerfile in de root van je repository:

    # Gebruik een basis image
    FROM alpine:latest

    # Optionele metadata
    LABEL maintainer="jouwnaam@example.com"

    # Voer een standaard commando uit
    CMD ["echo", "Hello, World!"]

## 2. Maak een GitHub Personal Access Token (PAT)

* Ga naar je [GitHub instellingen](https://github.com/settings/tokens) en creëer een nieuw Personal Access Token.
* Geef het token de volgende scopes: write:packages, read:packages, repo.
* Kopieer het token, want je hebt het later nodig.

## 3. Stel GitHub Secrets in
* Ga naar je repository op GitHub.
* Navigeer naar Settings > Secrets and variables > Actions.
* Voeg de volgende secrets toe:
   * GH_TOKEN: Je zojuist aangemaakte Personal Access Token.
   * GH_USERNAME: Je GitHub-gebruikersnaam.

## 4. Creëer een GitHub Actions Workflow

Maak een nieuwe directory .github/workflows in de root van je repository als deze nog niet bestaat. Maak vervolgens een nieuwe YAML-bestand aan, bijvoorbeeld docker-publish.yml, met de volgende inhoud:

    name: Build and Push Docker Image

    on:
      push:
        branches:
          - main  # Pas dit aan naar je gewenste branch
    
    jobs:
      build:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout repository
            uses: actions/checkout@v3
     
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v3
    
          - name: Login to GitHub Container Registry
            run: echo "${{ secrets.GH_TOKEN }}" | docker login ghcr.io -u ${{ secrets.GH_USERNAME }} --password-stdin
    
          - name: Build Docker image
            run: docker build . -t ghcr.io/${{ secrets.GH_USERNAME }}/my-docker-image:latest
    
          - name: Push Docker image
            run: docker push ghcr.io/${{ secrets.GH_USERNAME }}/my-docker-image:latest

## 5. Commit en Push
Commit de Dockerfile en de workflow naar de repository en push naar de main branch (of de branch die je hebt gespecificeerd in de workflow).

    git add .
    git commit -m "Add Dockerfile and GitHub Actions workflow"
    git push origin main

## 6. Controleer de Workflow

Ga naar de "Actions" tab in je repository om de voortgang van de workflow te zien. Als alles correct is ingesteld, wordt het Docker-image gebouwd en naar de GitHub Package Registry gepusht.

## 7. Gebruik het Image

Je kunt nu het image gebruiken vanuit de GitHub Container Registry met de naam ghcr.io/your-username/my-docker-image:latest.