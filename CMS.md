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

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/e0f6c402-6191-4ba6-b988-23868664aff0)

Je kan checken of het bestaat met:
`docker ps`

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/0200664c-1df5-42ef-8d6b-8e50ca90756a)

of in Dockor desktop gaan kijken.

### stap 3 account maken

1. In de webbrowser ga naar http://localhost:8000.
 
2. Kies een taal dan klik **continue** in deze geval ga ik verder in het Engels.

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/6d5c4136-d2d9-4f29-959b-9909ff6a2cb0)

3. Voer sitegegevens 

Site Title: De naam van je website.

Username: De gebruikersnaam die je wilt gebruiken om in te loggen.

Password: Een sterk wachtwoord voor je account.

Your Email: Je e-mailadres.

Search Engine Visibility: Dit vink je alleen aan als je niet wilt dat zoekmachines je site indexeren.

4. Klik op "Install WordPress"

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/330c82f2-92e8-44fa-b70b-d0253a4d3936)

### stap 4 het maken van de cv

1. Met de gegevens dat je hebt gebruikt ga je inloggen http://localhost:8000/wp-login.php. 

2. Nieuwe pagina maken, aan de linker zijde ga naar **Pages** en klik op **Add New Page**.

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/1f9506c0-34b6-4c3c-a3c0-48dc3aacbffd)

3. Nu kan je jouw pagina maken zoals jij wenst.

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/96f70198-ddbf-456f-bf7c-793a701cfb3d)
![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/10c28c58-9a10-4de2-b597-84359d917bc5)

4. Aan de rechterkant ga je **Publish** zien, klik er op om de pagina zichtbaar te maken op de website.

5. Als je naar de **main page** gaat dan kan je in de navbar boven de naar de cv zien.

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/994588c3-4762-4ea9-b743-5bea0ed14110)

6. als er op klikt dan kan nog boven aan de pagina **Edit Page** klikken.

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/45c4a024-3a81-46a4-941e-8218d7cbf7dc)
