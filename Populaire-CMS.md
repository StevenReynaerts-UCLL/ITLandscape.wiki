# Inleiding tot Drupal
![](http://logos-download.com/wp-content/uploads/2016/10/Drupal_logo.png)
## Waarom heb ik Drupal gekozen?
Drupal is een krachtig en flexibel Content Management System (CMS) dat geschikt is voor complexe en dynamische websites. Het biedt uitgebreide functionaliteiten en kan eenvoudig worden aangepast aan de behoeften van verschillende projecten. Enkele redenen waarom Drupal mijn keuze is:

* Flexibiliteit: Drupal kan worden gebruikt voor eenvoudige blogs tot complexe bedrijfswebsites.
* Gemeenschap en ondersteuning: Een grote en actieve gemeenschap biedt uitgebreide ondersteuning en gedeelde modules.
* Beveiliging: Drupal heeft robuuste beveiligingsmaatregelen en een toegewijd beveiligingsteam.
* Schaalbaarheid: Het kan gemakkelijk opschalen van kleine websites naar grote ondernemingen.

## Belangrijkste concepten van Drupal:

* Editors: Drupal maakt gebruik van CKEditor als standaard teksteditor, waarmee gebruikers content eenvoudig kunnen bewerken.
* Programmeertaal: De achterliggende programmeertaal van Drupal is PHP.
* Populaire websites: Enkele populaire websites die Drupal gebruiken zijn: The Economist, Tesla, en de officiële website van NASA.

# Opstart-instructies
## Stapsgewijze instructies voor het opstarten van Drupal via Docker:

1. Install Docker:

Zorg ervoor dat Docker is geïnstalleerd op je systeem. Je kunt Docker downloaden en installeren via de [de officiële Docker-website](https://docs.docker.com/engine/install/).

2. Docker Compose-bestand:

Maak een docker-compose.yml bestand met de volgende inhoud:

     version: '3.1'
     services:
       drupal:
         image: drupal:latest
         ports:
           - 8080:80
         volumes:
           - drupal-data:/var/www/html
         restart: always
       db:
         image: mysql:5.7
         environment:
           MYSQL_ROOT_PASSWORD: root
           MYSQL_DATABASE: drupal
           MYSQL_USER: drupal
           MYSQL_PASSWORD: drupal
         volumes:
           - db-data:/var/lib/mysql
         restart: always
     volumes:
       drupal-data:
       db-data:


3. Start Docker Compose:

Open een terminal in de map waar je het docker-compose.yml bestand hebt opgeslagen en voer het volgende commando uit:

`docker-compose up -d`

4. Toegang tot Drupal:

Nadat de containers zijn gestart, kun je de Drupal-setup bereiken via http://localhost:8080 in je webbrowser. Volg de installatie-instructies op het scherm om Drupal te configureren.

## Hulpbronnen bij problemen:

* [Drupal Community Forums](https://www.drupal.org/forum)
* [Stack Overflow Drupal Tag](https://stackoverflow.com/questions/tagged/drupal)

# Jouw CV Pagina
## Stappen om jouw CV pagina te maken:

1. Aanmelden bij Drupal:

Meld je aan bij je Drupal site via http://localhost:8080/user/login.

![image](https://github.com/StevenReynaerts-UCLL/ITLandscape/assets/113979968/059072d4-079e-4803-9351-8c803f7f7cff)

2. Content Type aanmaken:

Ga naar Structure > Content types > Add content type en creëer een nieuw content type genaamd "CV".

3. Velden toevoegen:

Voeg relevante velden toe zoals naam, e-mail, werkervaring, opleiding, enz.

4. Content toevoegen:

Ga naar Content > Add content > CV en vul de velden in met jouw gegevens.

5. Weergave aanpassen:

Pas de weergave aan zodat jouw CV er netjes uitziet. Ga naar Structure > Content types > Manage display en stel de veldweergave in.