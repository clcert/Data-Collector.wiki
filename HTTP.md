Script de parseo de la información obtenida de los servicios HTTP, permiten identificar los sistemas operativos, web server,
modelos de los equipos a partir de los campos del header y del index

###HTTP Process
Plantilla para los distintos filtros tanto del header como del index, los nuevos filtros deben:
   1. Heredar de esta clase.
   2. Implementar la función `process (debe estar en el paquete Header)` para ser ejecutados automáticamente en el `main`. 

Además filtra la información del header para obtener 
los campos relevantes de estos y facilitar así su acceso y procesamiento, esto campos son los siguientes:
    - Server
    - Response code
    - Content-type
    - WWW-Authenticate