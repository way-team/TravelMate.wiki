## Comandos para la base de datos PostgreSQL:

- Crear usuario:   
`CREATE USER travelmate2 WITH password 'travelmate';`
- Listar base de datos:   
`\l`
- Borrar base de datos:   
`DROP DATABASE travelmate;`
- Borrar base de datos con sesiones activas:   
`SELECT pg_terminate_backend (pg_stat_activity.pid) FROM pg_stat_activity WHERE pg_stat_activity.datname = 'travelmate';`   
`DROP DATABASE travelmate;`
- Crear base de datos:   
`CREATE DATABASE travelmate WITH owner travelmate2;`

## Comandos para reiniciar y poblar la base de datos:

Tras haber crear la base de datos limpia (ver comandos de arriba), deberemos importar en la base de datos nuestro archivo de backup "Populate_travelmate".
Para ello tenemos distintas formas, aquí explicaré dos de ellas (comprobadas en Windows 10 y funcionando).

### 1- Utilizar PgAdmin:
Partimos de una base de datos nueva. **¡OJO! IMPORTANTE NO HABER EJECUTADO** `python .\manage.py migrate` previamente, ya que el backup tratará de construir todas las tablas, y dará fallo si se han construido previamente.
Accedemos a la base de datos dentro del gestor, y hacemos click derecho en ella.    

![image](https://user-images.githubusercontent.com/14946011/54973033-82ce0180-4f8e-11e9-9d2d-1b7631950c2c.png)   

Seleccionamos la opción "Restore".    

![image](https://user-images.githubusercontent.com/14946011/54973111-c4f74300-4f8e-11e9-85cd-56893d4a2128.png)    

Incluimos la ruta donde se encuentra el archivo de backup, y lo ejecutamos.
Si todo sale bien nos saldrá la siguiente pantalla:    

![image](https://user-images.githubusercontent.com/14946011/54973300-94fc6f80-4f8f-11e9-81b3-16dfa87943f7.png)    

### 2- Utilizar la consola de comandos:
Tal y como se ha visto en la última captura, lo que hace PgAdmin es ejecutar un comando. En nuestro caso tendremos que personalizarlo un poco.

Al igual que en el primer punto, partimos de una base de datos totalmente limpia (sin haber migrado nada).

Puesto que lo más normal es que no tengamos "pg_restore" en el path, podremos usarlo directamente desde la carpeta donde esté instalado PostgreSQL, dentro de la carpeta bin.

`pg_restore --host "localhost" --port "5432" --username "postgres" --dbname "travelmate" --verbose "[URL donde se encuentre el archivo de backup]"`

Nos pedirá una contraseña (será la que le hayamos puesto a Postgre, no a la base de datos).

![image](https://user-images.githubusercontent.com/14946011/54973544-a8f4a100-4f90-11e9-9b42-7bb6270dcaba.png)

Y tras ejecutarlo ya tendremos la base de datos lista para usarse.

## Despliegue del Backend:
1. Hacer push a master de los cambios que se quieran subir.
2. Estar logeados en la cuenta de Heroku de WayTeam
2. En el caso de no tener seleccionado el repositorio de backend de Heroku, en la carpeta raiz del proyecto hay que poner:  
`heroku git:remote -a travel-mate-server`
3. Estar en la carpeta raíz del proyecto e introducir:  
`git subtree push --prefix TravelMate-server heroku master`

Con esto, la carpeta TravelMate-server de la rama master del repositorio de Github se desplegará en la rama master de Heroku.