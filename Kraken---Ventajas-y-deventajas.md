## Ventajas
* Permite especificar escenarios de prueba por medio de notación similar al lenguaje natural, lo que permite aun sin conocer el detalle tecnico, validar que tipo de prueba se va a ejecutar y los pasos a ejecutar.
* El modelo Given When Then permite estructurar los escenarios de prueba de forma que podamos a una accion o evento generado poder validar el oraculo de pruebas.
* Al finalizar la ejecución de prueba genera información acertada a nivel de snapshots y reportes, tiempos de ejecución y detalles.
con el patron page object permite rehusar mucha funcionalidad por lo que la implementación de nuevos escenarios de prueba reduce el tiempo de desarrollo.


## Desventajas
* Presenta errores de compatibilidad en su instalación y ejecución dependiendo el Sistema operativo desde el cual se use.
* para windows no permite ejecutar varios archivos de feature.
* no cuenta con mucha documentación tecnica, lo que al encontrar un error, no es facil de solventarlo
* los reportes son generados con un nombre random lo que al buscar la información a una prueba especifica se torna dificil su manejo.
* Se debe contar con espacio suficiente para almacenar imagenes y reportes.