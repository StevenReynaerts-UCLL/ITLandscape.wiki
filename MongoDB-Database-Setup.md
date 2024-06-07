# 1. Installatievereisten

Zorg ervoor dat je Docker en Docker Compose geïnstalleerd hebt op je systeem. Je kunt de volgende link gebruiken voor installatie-instructies:

[Docker installeren](https://docs.docker.com/engine/install/)

# 2. Projectstructuur

Maak een nieuwe directory voor je project en navigeer er naartoe:

    mkdir my-mongo-project
    cd my-mongo-project

# 3. Docker-compose.yml bestand maken

Maak een docker-compose.yml bestand in de root van je projectdirectory met de volgende inhoud:

    version: '3.8'

    services:
      mongo:
        image: mongo:latest
        container_name: mongo
        ports:
          - "27017:27017"
        volumes:
          - mongo-data:/data/db
        environment:
          MONGO_INITDB_ROOT_USERNAME: root
          MONGO_INITDB_ROOT_PASSWORD: example

    volumes:
      mongo-data:

# 4. Docker Compose starten

Start de Docker Compose-services:

`docker-compose up -d`

Deze opdracht downloadt de MongoDB Docker image (indien niet reeds aanwezig), maakt een container genaamd mongo en start deze op de achtergrond.

# 5. Verbinding maken met MongoDB

Je kunt nu verbinding maken met je MongoDB-database via een MongoDB-client. Gebruik bijvoorbeeld MongoDB Compass of een command-line tool zoals mongo:

`mongo --host localhost --port 27017 -u root -p example --authenticationDatabase admin`

![mongoDB logo](https://www.thehotskills.com/wp-content/uploads/2019/07/mongodb-logo-png.png)

# 6. Volumes beheren

In het bovenstaande docker-compose.yml bestand wordt een named volume mongo-data gebruikt om de data van MongoDB persistent te maken. Dit volume zorgt ervoor dat de data niet verloren gaat wanneer de container opnieuw wordt gestart of verwijderd.

# 7. Docker Compose stoppen

Om de Docker Compose-services te stoppen, gebruik je de volgende opdracht:

`docker-compose down`