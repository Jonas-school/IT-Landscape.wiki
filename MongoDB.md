# Inleiding

MongoDB is een NoSQL-database die flexibele, schaalbare en high-performance opslag biedt voor gestructureerde en ongestructureerde data. In plaats van rijen en kolommen zoals traditionele SQL-databases, organiseert MongoDB data in flexibele JSON-achtige documenten.

## het maken van MongoDB
### stap 1 download MongoDB Compass

download de EXE en run het dat is alles dat je moet hebben

https://www.mongodb.com/try/download/compass

### stap 2 docker-compose.yml

Je ga naar de directory van keuze je gaat daar in je **docker-compose.yml** file aanmaken.

In die file ga je de code hieronder in plakken.

````
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: your_username
      MONGO_INITDB_ROOT_PASSWORD: your_password

volumes:
  mongodb_data:
````
Je kan **your_username** en **your_password** veranderen naar keuze, de poort mag ook veranderen van nummer zolang ze bijde hetzelfde zijn.


### stap 3 MongoDB opstarten met docker

In cmd ga je naar de directory waar je de **docker-compose.yml** hebt gemaakt dan ga je de command hieronder ingeven.

````docker-compose up -d````

![Schermafbeelding 2024-06-06 104349](https://github.com/Jonas-school/IT-Landscape/assets/160498334/8ce1b78a-03d9-4591-8309-aa7004fa73bd)

### stap 4 inloggen in de MongoDB

Je open **MongoDBCompass**.

Je gaat **New Connection** zien staan.

![Schermafbeelding 2024-06-06 105506](https://github.com/Jonas-school/IT-Landscape/assets/160498334/30dd81bc-b654-4ae9-9b57-b9d91bf41d87)

Daar gaat normaal al automatisch je localhost met de gekozen poort ingevuld zijn.
![Schermafbeelding 2024-06-06 105820](https://github.com/Jonas-school/IT-Landscape/assets/160498334/f2dea7b3-d92b-49cc-a4b3-83abd832f39d)

In **advanced connection options** ga je naar **Authentication** en daar ga je je username en password die jij hebt gekozen intevullen en jij gaat ook nog in **Authentication Database** `Admin` moeten invullen.

![Schermafbeelding 2024-06-06 105900](https://github.com/Jonas-school/IT-Landscape/assets/160498334/a3675eae-fd5d-465b-a57d-4cffd940aacd)

### stap 5 Maken van nieuwe database en basis gebruik

Links boven ga je de **create database** knop zien en op duwen.

![Schermafbeelding 2024-06-06 110654](https://github.com/Jonas-school/IT-Landscape/assets/160498334/1c55a160-e328-45ee-9c46-ab5f5db01d6c)

Daarin ga je een database naam in geven en een collection naam daarna ga je **Create Database** knop klikken.

![Schermafbeelding 2024-06-06 110744](https://github.com/Jonas-school/IT-Landscape/assets/160498334/e174402a-d6b7-4494-85c6-b4de8a0265e5)

Aan de rechter kant ga je de database zien dat je hebt gemaakt als dat open klikt ga je ook de collection zien dat je hebt gemaakt.
Als je op de collection klikt, ga je aan de linker kant zien **ADD DATA** daarin zie je **Insert document** klik daarop.

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/fe060b50-a80c-4e07-b9f2-90ab47a4d0d1)

Tussen brackets ga je de eerst de titel geven en daarna de value.

![Schermafbeelding 2024-06-06 111622](https://github.com/Jonas-school/IT-Landscape/assets/160498334/b1804b20-71fe-4c77-96b8-7584e14a62ae)

dan wanneer je meer data hebt.

![Schermafbeelding 2024-06-06 123712](https://github.com/Jonas-school/IT-Landscape/assets/160498334/282b4e40-5529-43e8-aa27-024ca40a0b4b)

Dan kan je boven een search intypen voor als er veel data is.

![Schermafbeelding 2024-06-06 112755](https://github.com/Jonas-school/IT-Landscape/assets/160498334/8fde9ddb-7eb5-4b9b-994d-a83799b06bb8)

### stap 6 backup

Naast **ADD DATA** staat **EXPORT DATA** als daar op klikt en dan klikt op **Export the full collection**.

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/f85bd126-c1ac-4bc0-8fde-13683e9f4352)

En zeker zijt dat je JSON is aangeklikt dan klik je op **Export** dan kan je kiezen waar in de directory dat gaat.

![image](https://github.com/Jonas-school/IT-Landscape/assets/160498334/fa864382-04ee-4560-9364-68985ce18b2b)

Als je de collection terug moet hebben dan klik je op **ADD DATA** en nu in plaats klik op **Import JSON or CSV file** dan krijg je directory in klik je de file.

