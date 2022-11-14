## Estructura de carpetas del proyecto
A continuación, se presenta la estructura interna de la aplicación a nivel de carpetas:

![image](https://drive.google.com/uc?export=view&id=1BsKF8h35XRTPFHto0Q4WDD--5vvut5X0)


## Instalación y configuración
Para utilizar hacer uso del test de pruebas de la aplicación Ghost, se deben seguir los siguientes pasos:
- Obtenga el código fuente del repositorio: haga clic en Descargar como Zip y descomprima la carpeta en su máquina o clone el repositorio en su ambiente local.
- Kraken requiere Ruby 2.20 o superior, pero se recomienda usar la versión 2.3. 
- Se hace uso calabash-android como para su ejecucion.
, puede verificar sus requisitos previos en este enlace. La instalación y administración de una gema se realiza a través del comando gem. Para instalar la gema de Kraken, ejecute el siguiente comando.
- Instalar los módulos requeridos: Desde una terminal se ejecuta el comando `gem install kraken-mobile` en la carpeta raíz del proyecto; esto instalara los módulos de Kraken y otras dependencias necesarias para el correcto funcionamiento del proyecto, como lo es el módulo de [faker](https://www.npmjs.com/package/faker), [Cucumber](https://cucumber.io/), [Chai](https://www.chaijs.com/), [Gherkin]( https://npm.io/search/keyword:gherkin), entre otras.
- Configure las propiedades de la aplicación: La carpeta raíz del repositorio contiene el archivo `properties.json`, el cual brinda los siguientes parámetros que se pueden modificar: 
<br>* `URL:` Url de la aplicación a pruebas. Ej: `http://localhost:2368/ghost/`.
<br>* `EMAIL`: Correo electrónico de la cuenta administrador de la aplicación. Ej: `jose_2345@pruebas.com.co`.
<br>* `PASSWORD`: Contraseña de la cuenta administrador de la aplicación. Ej: `jose@2345`.
<br>* `URL_STAFF`: Url de la página de staff de la aplicación. Ej: `http://su_dominio/ghost/#/settings/staff`.
<br>* `URL_GENERAL_SETTINGS`: Url de la página de configuraciones generales de la aplicación. Ej: `http://su_dominio/ghost/#/settings/general`.

## Ejecución
- Una vez realizada la configuración del archivo `properties.json` para lanzar la ejecucón de las pruebas, a través de la terminal ejecute el siguiente comando: `./node_modules/kraken-node/bin/kraken-node run` 

## Resultados
Cuando finalice la ejecución de la prueba, se generará en la carpeta de `./reports/` se generan los reportes y screenshots tomados durante la ejecución de la prueba.