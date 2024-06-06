# CMS

## Inleiding

Drupal en WordPress zijn beide populaire content management systemen (CMS) die worden gebruikt om websites te bouwen en te beheren. Ze verschillen echter op verschillende manieren:

- **Gebruiksvriendelijkheid:** WordPress staat bekend om zijn gebruiksvriendelijke interface, terwijl Drupal krachtiger maar complexer is, meer geschikt voor ervaren ontwikkelaars.
- **Aanpassingsmogelijkheden:** Drupal biedt meer flexibiliteit en aanpassingsmogelijkheden, terwijl WordPress een uitgebreide verzameling van thema's en plug-ins heeft.
- **Schaalbaarheid:** Drupal is over het algemeen beter schaalbaar, terwijl WordPress meer gericht is op kleinere tot middelgrote websites.
- **Veiligheid:** Beide platforms zijn over het algemeen veilig, maar Drupal wordt vaak geprezen om zijn beveiligingsmodel.

Nu gaan we dieper in op het maken van een WordPress-website:

## Het maken van WordPress

### Stap 1: docker-compose.yml

Ga naar een directory waar je jouw docker wilt gaan zetten en daar in maken we docker-compose.yml bestand met daar in.

````
version: '3.8'
services:
  wordpress:
    image: wordpress:latest
    container_name: wordpress
    ports:
      - "8000:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress_data:/var/www/html
  db:
    image: mysql:5.7
    container_name: mysql
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_ROOT_PASSWORD: rootpass
    volumes:
      - db_data:/var/lib/mysql
volumes:
  wordpress_data:
  db_data:
````

Dit YAML-bestand specificeert de configuratie voor een Docker-container met WordPress en een MySQL-database.

Waarmee we verder gaan in stap 2.

### stap 2 docker aanmaken

`docker-compose up -d` 

Dit commando downloadt de nodige Docker-images (indien nog niet lokaal aanwezig) en start de containers voor zowel WordPress als MySQL in de achtergrond.

Je kan checken of het bestaat met:
`docker ps`

of in Dockor desktop gaan kijken.

### stap 3 account maken

1. In de webbrowser ga naar http://localhost:8000.

2. Kies een taal.

3. Voer sitegegevens 

Site Title: De naam van je website.
Username: De gebruikersnaam die je wilt gebruiken om in te loggen.
Password: Een sterk wachtwoord voor je account.
Your Email: Je e-mailadres.
Search Engine Visibility: Dit vink je alleen aan als je niet wilt dat zoekmachines je site indexeren.

4. Klik op "Install WordPress"

### stap 4 het maken van de cv

1. Met de gegevens dat je hebt gebruikt ga je inloggen http://localhost:8000/wp-login.php. 

2. Nieuwe pagina maken, aan de linker zijde ga naar **Pagina's** en klik op **Nieuwe pagina toevoegen**.

3. Geef de pagina een titel.

4. Aan de rechterkant ga je **Publiceren** zien, klik er op om de pagina zichtbaar te maken op de website.

5. Nadat de pagina is gepubliceerd, kun je deze bekijken door op de link **Pagina bekijken** te klikken die verschijnt bovenaan de pagina-editor.

### stap 5: pagina toevoegen aan het navigatiemenu

1. In het WordPress-dashboard, ga naar **Weergave** en klik vervolgens op Menus.

2. Geef je menu een naam dan klik op je de knop **Menu aanmaken**.

3. In de linkerkolom onder **Pagina's** zie je een lijst met recente pagina's, waaronder de pagina die je zojuist hebt aangemaakt. Vink het vakje naast de pagina aan en klik op **Aan menu toevoegen**.

4. Onder **Menu-instellingen** zie je opties voor de menu locatie. Vink de optie **Hoofdmenu** aan om dit menu als het hoofdmenu van je site in te stellen. Klik op **Menu opslaan** om je wijzigingen op te slaan.

5. Ga naar de homepage van je website http://localhost:8000. Je zou nu een navigatiemenu moeten zien met een link naar de pagina.