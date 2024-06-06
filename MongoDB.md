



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

### stap 5 Maken van nieuwe database





