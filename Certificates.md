Este paquete contiene los script utilizados para analizar los certificados obtenidos en los escaneos.

### Heartbeat (TODO)
Comprueba que si las IP que tienen activada la extensión de heartbeat son susceptibles también al ataque de heartbleed.
Realizando el test de heartbleed con padding mayor a 0.

### HTTPS
Recupera de los certificados almacenados los siguientes valores, para facilitar su procesamiento:
    - Certificate Authority
    - Signature Algorithm
    - Key Bits
    
### Validate
Valida los certificados obtenidos en los escaneos, utilizando como keystore los valores por defecto del sistema operativo.
Este código podría no funcionar en distribuciones distintas a ubuntu.