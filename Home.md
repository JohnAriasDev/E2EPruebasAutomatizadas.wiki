# Entrega Final
## Estrategia de pruebas
[Documento](https://uniandes-my.sharepoint.com/:w:/g/personal/dc_perezc1_uniandes_edu_co/EaAec1BJ-xNOsxYgglySry4BXvM2YBcEmsOfaIrfuzjMJg?e=gLPHGo)

## Pruebas

### Pruebas Exploratorias
[Reporte Pruebas Exploratorias](https://uniandes-my.sharepoint.com/:x:/g/personal/dc_perezc1_uniandes_edu_co/ESmvZZPwrX5NmiDB1T3LdNMBu8CL5GVLw3PI49x6R-SKnA?e=bc70gb)

### Cypress E2E
* clone el proyecto o decarque el .zip
* las Pruebas de las dos versiones se ejecutaran al tiempo por favor tener las dos versiones 4.44 y 3.42 de ghost corriendo loacalmente
#### Instalar Ghost con docker compose
* siguiendo la documentacion de https://docs.docker.com/compose/install/ instale docker y docker compose
* sitúese en la carpeta principal del proyecto y corra el comando ```docker-compose up```
* esto desplegara ghost 4.44 en el puerto 3004 y ghost 3.42 en el puerto 3003
* en las dos versiones entre a la ruta /ghost y registrese con
* email: miso@gmail.com
* contraseña: miso123456
* porfavor seguir el proceso de registro hasta que este en la ventana del dashboard en las dos versiones

#### Instalar Cypress

* si se registro con otro email y contraseña cambie los valores correspondientes en la ruta EntregaFinal/Pruebas-E2E-VRT-VAL/cypress/fixtures/datos.json
* si las versiones de ghost estan corriendo en otro puerto cambie los valores correspondientes en la ruta EntregaFinal/Pruebas-E2E-VRT-VAL/cypress/fixtures/datos.json
* instalar Cypress con el comando ```npm install cypress --save-dev```
* en la ruta EntregaFinal/Pruebas-E2E-VRT-VAL instalar las dependencias con el comando ```npm install```
* para correr las pruebas  ir a la ruta EntregaFinal/Pruebas-E2E-VRT-VAL y digitar el comando ``` cypress run --headless```
* o puedo abrir el entorno grafico de cypress con el comando ```cypress open``` y desde alli abrir la carpeta EntregaFinal/Pruebas-E2E-VRT-VAL
* se correran 18 escenarios 9 con la version 4.44 y 9 con la version 3.42
* las imagenes se guardaran en la carpeta EntregaFinal/Pruebas-E2E-VRT-VALcypress/Screenshots

### Resemble JS 

* Primero se debe crear una carpeta donde se desea crear el proyecto de Resemble.
* Luego debe crear un proyecto con el comando ```npm init``` donde se va a solicitar alguna informacion como la siguiente:
* ![image](https://user-images.githubusercontent.com/2495279/168512508-2692567b-bf55-4f5b-a1fe-37e98d988632.png)
* Luego, en la ruta del proyecto, manualmente se deben crear 2 archivos: El primero ```index.js``` que hace referencia a la lógica que se quiere probar.
El segundo ```config.json``` que tiene toda la parametrización de las pruebas. 
* Luego debe instalar Playwright, en la carpeta del proyecto, con el comando ```npm install playwright``` la cual se demora un poco.
* Luego debe instalar Resemble JS, en la carpeta del proyecto, con el comando ```npm install resemblejs``` la cual instala las dependecias necesarias para el proyecto.
* Finalmente se ejecuta el comando ```node index.js``` para desplegar las pruebas.
Una vez realizado el proceso en el proyecto creará una carpeta "results" donde se encuentra el arhivo "reporte.html"y se podran validar las VRT.
* En el directorio del proyecto EntregaFinal/Pruebas-E2E-VRT-VAL/cypress/Pruebas VRT se ecnuentra el proyecto con el reporte de regresion visual
