Acerca de:

Cliente de Facebook en línea de comandos. 
# Proyecto

**Diagrama de Flujo**

![](https://cdn.discordapp.com/attachments/239132105609576458/441235090857525248/Diagrama.jpg)



**Clases y metodos**
-Main:
Contiene el menu del programa

-ControladorFacebook
Contiene los metodos:
* cargaArchivo: carga los archivos de configuracion a el programa
* configTokens: crea un token para poder usar el programa
* guardaPropiedades: guarda el token creado del metodo configTokens
* sb: Simple stringbuilder para el metodo un metodo httpost
* metodoPostJson: regresa la conexion de un metodo httpost que contiene el token para autentificar
* guardarPublicacionArchivo: guarda las publicaciones vistas
* configFacebook: configura el controlador
* printPost: imprime las publicaciones
* postEstado: publica estados
* postLink: publica links

## Guia de instalacion
**Clonar el repositorio**  

git clone https://github.com/AlanValdez/fbcmd4j.git

**Importar a Eclipse**  
1. Estando en eclipse dar click en FILE -> IMPORT -> SELECCIONA LA CARPETA DEL PROYECTO.

**Exportar .jar**  
1. Dar clic derecho al proyecto en Eclipse.
2. Dar click en Export -> Runnable JAR file.

**Ejecutar .jar**  
1. Abrir la carpeta bin situada ya en el proyecto.
2. Abrir linea de comando en la carpeta presionado `shift + click derecho` -> Open powershell o bien abrir la linea de comando y desplazarte a la carpeta con el jar en el.
3. Ejecutar el comando `java -jar fbcmd4j.jar`.
## Uso
**Configurar la cuenta de Facebook**   
1. Seleccionar la opción 0 Obtener token.
2. Escribir el codigo que se proporciona en el navegador.
3. Dar permiso a la plicacion.

**Menu**   
1. Una vez obtenido tu token podras usar el cliente.

## Créditos
Desarrollado por:
- 2711306 Alan Bledimir Valdez Chavez

## Licencia 
Copyright (c)  Alan Valdez
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted (subject to the limitations in the disclaimer below) provided that the following conditions are met:

        * Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
        * Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
        * Neither the name of Alan Valdez nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.
