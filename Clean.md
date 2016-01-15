Scripts que cambian el formato delo los datos muy antiguos, al formato actual intentando recuperar la mayor cantidad de 
información posible.

## Clean Error
Este script se encarga de descartar las conexiones totalmente fallidas (estas son solo las que contienen un ip y el campo error)

## NormalizeCert
Script carga los certificados desde texto plano en PEM a X509Certificate, con el fin de extraer y normalizar los 
siguientes datos al formato actual:
    - Signature Algorithm
    - Expired Time
    - Organization Name
    - Organization URL
    - Key Bits
    - PEM Cert
    
## NormalizeHTTP
Script que normaliza los siguientes datos:
    - IP
    - Header
    - Index

