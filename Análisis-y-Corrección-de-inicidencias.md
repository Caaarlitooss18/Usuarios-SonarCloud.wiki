# Introducción
Una vez vinculadas todas las plataformas necesarias para realizar la práctica, se llevará a cabo un ánalisis del proyecto en SonarCloud y se explicarán y corregirán las incidencias especificadas por esta aplicación, una vez corregido se volverá a realizar el análisis y se interpretarán los cambios tras las correcciones necesarias.

# Primer Análisis

Existe una incidencia abierta en la categoría de seguridad. Esto significa que el análisis ha detectado un problema que puede suponer un riesgo para la seguridad el sistema. 

Además, hay 1 incidencia abierta relacionada con la fiabilidad. Esto indica que existe un problema en el código que podría causar fallos inesperados o errores en tiempo de ejecución

En la sección de mantenibilidad hay 244 incidencias abiertas. Esto refleja problemas de calidad en el código que afectan a la facilidad de comprenderlo, modificarlo y extenderlo (código duplicado, metodos largos o alta complejidad). Suelen ser menos críticas que las de seguridad o fiabilidad.

Por último, el código tiene un 6.0% de duplicación en 3.9k líneas. Signifca que partes del código están repetidas en diferentes lugares, lo que reduce la mantenibilidad y puede dificultar la evolución del proyecto.

![image](https://github.com/user-attachments/assets/a98e2a66-76b5-4ae9-ba90-e81e0a54fd53)


# Incidencias

El proceso que se va a seguir consistirá en la elección de al menos 4 incidencias y resolverlas adecuadamente en el IDE utilizado, una vez resueltas se realizará un commit para almacenar los cambios en la rama fix/ y por consiguiente un merge con la rama main.

## Elecciones

**Incidencia 1: Rename this package name to match the regular expression '^[a-z_]+(\.[a-z_][a-z0-9_]*)*$'.**

![image](https://github.com/user-attachments/assets/58ea4456-075f-44a3-87bc-db7bbb42a7cb)

El nombre del paquete org.ASEE.DBAccess no sigue las convenciones de nomenclatura estándar definidas en la guía de estilo de Java. Según la regla (representada aquí por la expresión regular ^[a-z_]+(\.[a-z0-9_]+)*$), los nombres de los paquetes deben estar en letras minúsculas, y las palabras deben separarse por puntos (.). Esto asegura la consistencia y evita posibles conflictos en nombres de paquetes cuando el código se integra con otros proyectos.







## Correcciones

**Resolución incidencia 1:**
Se cambiará el nombre del paquete de org.ASEE.DBAccess a un formato que siga las convenciones estándar: package org.asee.dbaccess; 

![image](https://github.com/user-attachments/assets/1acda708-eac8-4105-8361-07527a0ded54)

**Resolución incidencia 2:**

**Resolución incidencia 3:**

**Resolución incidencia 4:**






# Análisis final