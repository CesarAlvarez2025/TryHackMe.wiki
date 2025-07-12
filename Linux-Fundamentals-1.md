- **Task 1- Linux Fundamentals Part 1.**

  - Realiza una introducción de la sala no se necesita responder la pregunta. 

![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.001.png)

- **Task 2 -  A Bit of Background on Linux**

  - Al preguntarnos cuando fue la primera versión de busque en Internet la primera versión de Linux

    ![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.002.png)

- **Task 3 - Interacting With Your First Linux Machine (In-Browser)**

  - Nos explica como interactuar con la maquina virtual y ejecutar la maquina virtual que en este caso es por una hora. Y no muestra información de la VM.

    ![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.003.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.004.png)

- **Task 4 - Running Your First few Commands**

  - If we wanted to output the text "TryHackMe", what would our command be? Aca nos pide desde consola ejecutar un comando para que salga la plaba Tryhackme para ellos utilizamos echo
    - Echo Tryhackme

  - What is the username of who you're logged in as on your deployed Linux machine? Nos pide saber quien esta logeado en la máquina virtual para ellos ejecutamos whoami desde consola
    - Tryhackme 

![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.005.png)

- **Task 5 -  Interacting With the Filesystem!**

  - On the Linux machine that you deploy, how many folders are there? Para contestar esto nos posicionamos en la carpeta home del usuario y ejecutamos el comando ls.
    - 4

- Which directory contains a file? Al ejecutar el comando ls nos muestra por pantalla los archivos que hay en la carpeta y para saber la cantidad de carpetas se conto lo archivos que están en color azul que son directorios
  - Folder 4

- What is the contents of this file?
  - ` `Hello World


![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.006.png)


- Use the cd command to navigate to this file and find out the new current working directory. What is the path? Para saber donde estamos parados se ejecuto el comando pwd
  - /home/tryhackme/folder4
- ![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.007.png)


- **Task 6 - Searching for Files**

- Use grep on "access.log" to find the flag that has a prefix of "THM". What is the flag? Note: The "access.log" file is located in the "/home/tryhackme/" directory.  No pide encontrar la flag para ellos usamos el comando grep para búsqueda dentro de archivos

  - THM{ACCESS}

  - ![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.008.png)




- **Task 7 -  An Introduction to Shell Operators**

- If we wanted to run a command in the background, what operator would we want to use? Poniendo al final del comando & manda el comando a segundo plano permitiendo seguir usando la terminal sin esperar a que el proceso termine
  - &

- If I wanted to replace the contents of a file named "passwords" with the word "password123", what would my command be?	Para reemplazar el contenido de un archivo desde consola ejecutamos echo y usamos el operador de redireccion de la siguiente manera
  - echo password123 > passwords

- Now if I wanted to add "tryhackme" to this file named "passwords" but also keep "passwords123", what would my command be? Si necesitamos agregar contenido a un archivo usamos el operador >> para agregar datos a un archivo existente
  - echo tryhackme >> passwords


- **Task 8 - Conclusions & Summaries**

  - Nos felicitas por los logros alcanzados en el manejo de la consola con los comandos y nos invita a seguir ya que es lo básico de los comandos. En la sala [Linux Fundamentals Part 2](https://tryhackme.com/jr/linuxfundamentalspart2/). Pero esta sala parece que hay que pagar.

- **Task 9 - Conclusions & Summaries**
  - Nos pide terminar ciertas Tasks por la sala no es gratis y nos invitar a suscribir al servicio.

![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.009.png)

**Pantalla con la finalización de la sala.**


![](https://github.com/CesarAlvarez2025/TryHackMe/tree/main/imagenes/Aspose.Words.ab104624-2c8e-4e82-9189-f227a1a931c6.010.png)





