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

**Incidencia 2: This block of commented-out lines of code should be removed.**

![image](https://github.com/user-attachments/assets/e1323856-681b-497e-a28a-612970f95801)

Se detecta que hay un bloque de código comentado que debería ser eliminado. Este mensaje puede generar confusión para otros desarrolladores sobre si ese código debería ser utilizado o si es obsoleto, además, aumenta la complejidad visual del archivo, haciendo que el código sea menos legible, y como el control de versiones (como Git) ya almacena el historial de cambios, por lo que no es necesario mantener el código comentado dentro del archivo.

**Incidencia 3: Replace this use of System.out by a logger.**

![image](https://github.com/user-attachments/assets/5a49b3c2-1740-4cb6-8eb4-570846d94532)

Se indica que el uso de System.out.println en el método dbConectar() de la clase UsersAccess.java es una mala práctica. En aplicaciones reales, especialmente en entornos de producción, no se debe utilizar System.out.println para registrar mensajes de depuración o eventos, ya que:

-No ofrece flexibilidad para configurar niveles de registro (info, debug, warn, error, etc.).

-No permite redirigir los registros a archivos o sistemas centralizados de gestión de logs.

-Puede causar problemas de rendimiento si se abusa de su uso.

**Incidencia 4: Use indentation to denote the code conditionally executed by this "if".**

![image](https://github.com/user-attachments/assets/75f50b48-2f6b-416e-bc01-8c6e7b65bd3a)

Se detecta que el código posterior al if no está claramente delimitado por llaves {} y, además, la indentación no refleja adecuadamente las intenciones del código. Esto puede llevar a confusión y errores, ya que parece que líneas como user.setWatchedVideos(...) no dependen del bloque condicional if.

## Correcciones

**Resolución incidencia 1:**
Se cambiará el nombre del paquete de org.ASEE.DBAccess a un formato que siga las convenciones estándar: package org.asee.dbaccess; 

![image](https://github.com/user-attachments/assets/1acda708-eac8-4105-8361-07527a0ded54)

**Resolución incidencia 2:**
En este incidencia, el bloque comentado que se encuentra entre las líneas 156 y 163 de la clase UsersAccess.java deberá ser eliminado para resolver dicha incidencia.

![image](https://github.com/user-attachments/assets/b6a7d345-5eb3-4509-9d97-987aed963fe5)


**Resolución incidencia 3:**
Se usará una librería de registro estándar como java.util.logging y se utilizará el método LOGGER.info:

![image](https://github.com/user-attachments/assets/660552da-9389-4bd3-a8a4-823ddc789f96)



**Resolución incidencia 4:**
Se encapsulará el código condicional con las llaves {} para segurar que todas las líneas que deben ser ejecutadas incondicionalmente queden correctamente incluidas dentro del bloque if:

![image](https://github.com/user-attachments/assets/b9551411-5a1b-4d33-86eb-bda32c009ffc)


# Análisis final

Estado del Análisis:

El análisis muestra un estado Failed (fallido). Esto significa que el proyecto no cumple con alguna(s) de las condiciones de calidad definidas en el perfil de calidad configurado en SonarCloud. Estas condiciones pueden incluir umbrales para duplicación de código, cobertura de pruebas, o el número de nuevas incidencias.

Cambios en las Incidencias:

**19 Fixed Issues:** Se han corregido 19 incidencias previas, lo cual es un avance positivo.

**+25 New Issues:** Sin embargo, han aparecido 25 nuevas incidencias tras los cambios realizados. Esto indica que los ajustes introdujeron problemas adicionales que deben ser revisados.

Líneas de Código:

Se eliminaron 2 líneas de código, pero esto no parece haber sido suficiente para mejorar el análisis global del proyecto.

![image](https://github.com/user-attachments/assets/f17ebe5a-18c8-4653-9abc-0feab05358e9)

![image](https://github.com/user-attachments/assets/f33b148a-2181-42c0-8444-4e81579da1b4)

El análisis resulta fallido debido a que no cumple las condiciones de Sonar de Quality Gate. 

En el resumen del ánalisis se especifican una serie de parámetros: 

![image](https://github.com/user-attachments/assets/8157b350-ec69-4a2e-88fc-b44bbe0021cf)

El análisis del código muestra 1 incidencia de seguridad y 24 incidencias de fiabilidad, lo que representa problemas críticos que deben ser atendidos. En cuanto a mantenibilidad, hay 227 incidencias, aunque esta métrica está calificada como aceptable ("A"). La cobertura de código es 0%, lo que significa que no hay pruebas unitarias configuradas para validar el comportamiento del proyecto en 1.2k líneas. La duplicación de código alcanza un 6.7%, distribuidas en 3.5k líneas, lo que puede afectar la calidad y la mantenibilidad a largo plazo.
