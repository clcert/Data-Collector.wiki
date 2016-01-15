Contiene los modelos de datos utilizados para almacenar la información inferida a partir de los datos recibidos

### Metadata
Modelo de datos que contitne la información del dispocitivo escaneado como los programas detectados en ejecución en dicha maquina.
Este modelo tiene el siguente formato:
```json
"metadata": {
      "description": "Information of the host",
      "type": "object",
      "properties": {
        "device": {
          "description": "Device information",
          "type": "object",
          "properties": {
            "manufacturer": {
              "description": "Device manufacturer",
              "type": "string"
            },
            "product": {
              "description": "Device product name",
              "type": "string"
            },
            "os": {
              "description": "Device operative system",
              "type": "string"
            },
            "os_version": {
              "description": "Device operative system version",
              "type": "string"
            },
            "type": {
              "description": "Device type",
              "type": "string"
            }
          }
        },
        "service": {
          "manufacturer": {
            "description": "Service manufacturer",
            "type": "string"
          },
          "product": {
            "description": "Service product name",
            "type": "string"
          },
          "version": {
            "description": "Service product version",
            "type": "string"
          }
        }
      }
    }
```