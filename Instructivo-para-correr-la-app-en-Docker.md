El siguiente instructivo es para correr la aplicación COVID19 (Backend + Frontend) con Docker Compose:

1) Estructura del proyecto: Se debe tener un directorio con ambos proyectos y el archivo docker-compose.yml

-Directorio Raiz

-   |-docker-compose.yml

-   |-/COVID19_Backend

-  |-/COVID19_Frontend

2) Se debe compilar el proyecto Backend con Maven: mvn clean install
3) Correr el docker compose:
 > $ docker-compose build

 > $ docker-compose up

