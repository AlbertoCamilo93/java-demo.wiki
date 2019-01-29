Welcome to the java-demo wiki!

Pasos para subir proyecto a repositorio remoto github

1. Crear un nuevo repositorio en github donde se guardarán los archivos que subamos:
* ej: https://github.com/Camilo93/java-demo
2. Crear el repositorio local:
* Entrar a la carpeta del proyecto que queremos subir.
* Dentro ejecutar el comando **git init** para crear el positorio local.
3. Añadir archivos del proyecto al área intermedia **stagin área**:
* **git add .**  --> para agregar todo.
* **git add nombre_archivo**  --> para agregar sólo un archivo específico.
4. Enviar los archivos con todos los cambios realizados al repositorio local:
* **git commit -m** "proyecto enviado al repositorio local"

Nota: Hasta este punto el proyecto esta versionado localmente, falta subirlo al repositorio remoto github.

5. Agregar el repositorio remoto:
* **git remote add origin** https://github.com/Camilo93/java-demo
6. Actualizar el repo local con lo que hay en el repositorio remoto:
* **git pull origin master**
7. Subir cambios al repositorio remoto:
* **git push --force origin master**

Nota: Es probable que pida usuario y contraseña, capturar datos y revisar en el repositorio remoto que se haya subido el proyecto.



