# Introducción
En primer lugar se debe tomar como referencia la última versión del componente video del proyecto. Para gestionar el trabajo, se deberá crear un fork del proyecto original, configurando su copia como un nuevo proyecto individual que deberá ser público. Además, se debe conectar este proyecto con SonarCloud mediante GitHub Actions y realizar una primera ejecución para evaluar la calidad del proyecto antes de implementar ningún cambio. Como parte del proceso, se deben resolver al menos cuatro incidencias identificadas por SonarCloud, siguiendo el proceso de desarrollo definido en la asignatura y utilizando las incidencias como referencia. Posteriormente, se debe ejecutar un nuevo análisis del proyecto con SonarCloud, asegurándose de que todas las incidencias estén resueltas, lo que permitirá visualizar la mejora en el Activity del proyecto. Finalmente, en el comentario de la entrega, se deben proporcionar las URLs públicas tanto del proyecto Git como del proyecto en SonarCloud, comprobando que desde dichas URLs sea posible acceder a toda la información necesaria.

# Vinculación con GitHub Actions y Jira
En primer lugar, se debe seleccionar el token proporcionado por SonarCloud e introducirlo en la sección de secrets and variables de Github, para permitir la vinculación a la hora de realizar los cambios:

![image](https://github.com/user-attachments/assets/32b52789-ee8d-47dc-bd28-6a7f606f8d04)

Una vez realizado esto se procede a insertar el .yml generado por SonarCloud en la sección de github Workflows debido a que este archivo contiene la configuración necesaria para automatizar el análisis de calidad de código del proyecto. GitHub Actions utilizará este archivo para ejecutar el pipeline de análisis de SonarCloud en cada evento configurado:

![image](https://github.com/user-attachments/assets/c4dbb774-6d34-4889-91a4-cbf76a9b4b6b)

Además, Jira se vinculará con el fork creado para poder realizar la creación de la rama necesaria para corregir las incidencias generadas:

![image](https://github.com/user-attachments/assets/4d65e9c1-5a89-4fe5-8af2-a132b51451be)

Una vez creada la rama se abrirá eclipse y se llevarán a cabo las correcciones de las incidencias correspondientes, antes de eso se copiará el archivo pom.xml de SonarCloud en las dependencias del proyecto de eclipse:

![image](https://github.com/user-attachments/assets/abf83ab3-2b08-477a-b549-1d1db584c80a)
