#Con Docker
Prerequisitos:
-Maven
-Docker Desktop

1) Descargar el Repo de COVID19_Backend
2) Abrir una consola de comandos y (parado en el proyecto) compilar con maven: mvn clean install
3) Ejectuar los siguientes comandos:
* > docker build -t covid19_grupo3/api .
* > docker run -p 8080:8080 -t covid19_grupo3/api

#Desde Eclipse

1) Descargar el Repo de COVID19_Backend
2) Importarlo al eclipse
3) En el archivo RestApplication.java click derecho -> Run As -> Java Application

#Desde Consola de Comandos
Prerequisitos:
-Maven