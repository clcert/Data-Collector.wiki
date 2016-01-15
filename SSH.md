Script de parseo para el banner de bienvenida de los servidores que soportan conexiones SSH

###SSH Process
Plantilla para los distintos filtros del banner de bienvenida, los nuevos filtros deben:
  1. Heredar de esta clase.
  2. Implementar la función `process` (debe estar en el paquete Response) para ser ejecutados automáticamente en el `main`

###Juniper
Script que identifica a los equipos vulnerables al backdoor Juniper