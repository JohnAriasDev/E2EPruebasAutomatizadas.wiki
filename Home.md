# Entrega Final
## Estrategia de pruebas
* [Documento](https://uniandes-my.sharepoint.com/:w:/g/personal/dc_perezc1_uniandes_edu_co/EaAec1BJ-xNOsxYgglySry4BXvM2YBcEmsOfaIrfuzjMJg?e=gLPHGo)
* [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/dc_perezc1_uniandes_edu_co/EdkcGQXMwfZArd6PozoLjp4BiVjgTNfpMR2ElwKsO1dkTw?e=Hd9M51)

## Pruebas

### Pruebas Exploratorias
* [Reporte Pruebas Exploratorias](https://uniandes-my.sharepoint.com/:x:/g/personal/dc_perezc1_uniandes_edu_co/ESmvZZPwrX5NmiDB1T3LdNMBu8CL5GVLw3PI49x6R-SKnA?e=bc70gb)

### Cypress E2E
* clone el proyecto o descargue el .zip
* las Pruebas de las dos versiones se ejecutaran al tiempo por favor tener las dos versiones 4.44 y 3.42 de ghost corriendo localmente

#### Instalar Cypress

* si se registró con otro email y contraseña, cambie los valores correspondientes en la ruta Entrega Final/Pruebas E2E-VRT-VAL/cypress/fixtures/datos.json
* si las versiones de ghost están corriendo en otro puerto, cambie los valores correspondientes en la ruta Entrega Final/Pruebas E2E-VRT-VAL/cypress/fixtures/datos.json
* instalar Cypress con el comando ```npm install cypress --save-dev```
* en la ruta Entrega Final/Pruebas E2E-VRT-VAL instalar las dependencias con el comando ```npm install```
* para correr las pruebas ir a la ruta Entrega Final/Pruebas E2E-VRT-VAL y digitar el comando ``` cypress run --headless```
* O puede abrir el entorno gráfico de cypress con el comando ```cypress open``` y desde allí abrir la carpeta Entrega Final/Pruebas E2E-VRT-VAL
* se correrán 18 escenarios, 9 con la versión 4.44 y 9 con la versión 3.42
* las imágenes se guardarán en la carpeta Entrega Final/Pruebas E2E-VRT-VALcypress/Screenshots

### Resemble JS 

* Primero se debe crear una carpeta donde se desea crear el proyecto de Resemble.
* Luego debe crear un proyecto con el comando ```npm init``` donde se va a solicitar alguna información como la siguiente:
* ![image](https://user-images.githubusercontent.com/2495279/168512508-2692567b-bf55-4f5b-a1fe-37e98d988632.png)
* Luego, en la ruta del proyecto, manualmente se deben crear 2 archivos: El primero ```index.js``` que hace referencia a la lógica que se quiere probar.
El segundo ```config.json``` que tiene toda la parametrización de las pruebas. 
* Luego debe instalar Playwright, en la carpeta del proyecto, con el comando, ```npm install playwright``` la cual se demora un poco.
* Luego debe instalar Resemble JS, en la carpeta del proyecto, con el comando, ```npm install resemblejs``` la cual instalara las dependencias necesarias para el proyecto.
* Finalmente, se ejecuta el comando ```node index.js``` para desplegar las pruebas.
Una vez realizado el proceso en el proyecto generará una carpeta "results" donde se encuentra el arhivo "reporte.html"y se podran validar las VRT.
* En el directorio del proyecto Entrega Final/Pruebas E2E-VRT-VAL/cypress/Pruebas VRT se encuentra el proyecto con el reporte de regresión visual

### Ripuppet
* Correr las pruebas con node 12.22.12
* Versión de ghost 4.48
* cambiar los valores email(ember7) y password(ember9) del archivo Final/Reconocimiento/RIPuppetCoursera-main/config.json con los datos que se registro en ghost
* Ir a la carpeta Entrega Final/Reconocimiento/RIPuppetCoursera-main
* Correr el comando ```npm install``` para instalar dependencias
* Luego de que termine el paso anterior correr comando ```node index.js```
* Luego se creara una carpeta Entrega Final/Reconocimiento/RIPuppetCoursera-main/results
* Ubicado en la carpeta result correr ```npm install -g http-server```
* Luego correr el comando ```http-server``` se puede acceder a la ruta que se muestra en consola para visualizar el reporte.

