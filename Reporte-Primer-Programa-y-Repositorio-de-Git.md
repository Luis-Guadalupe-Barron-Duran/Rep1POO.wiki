# Reporte Primer Programa y Repositorio de Git
---
## Programa de JAVA: Hola Mundo! (CMDER).
1. #### Primero nos situaremos en un lugar de nuestra memoria donde podamos crear carpetas o guardar archivos. Esto lo hacemos con el comando de **cd** 
```
cd (dirección de la memoria)
```
> Por ejemplo: cd /Users/LENOVO/Desktop/Programacion\ OO/Parcial1/Proyectos
 

2. #### Debemos de crear un carpeta de trabajo para guardar nuestro programa 
```JavaScript 
mkdir Proyecto_01 
```
3. #### Crear el archivo de JAVA
Para esto usamos el comando de `vim` , seguido de el nombre de nuestro archivo y la extensión ``.java``
```JavaScript 
vim HelloWorld.java
```
Una vez que creamos el documento entraremos a `vim` automáticamente. Ahí pulsaremos la letra `i` para poder editar y colocar el siguiente código:

```Python 
public class HelloWorld{
    public static void main (String[] args){
        System.out.println("Hola mundo!!");
    }
}
```
Después de escribir el código, debes de pulsar la tecla de escape (`Esc`) y seguido de eso debes escribir lo siguiente: `:wq` (para guardar los cambios y salir).   

4. #### Compilamos el archivo    
Para compilar nuestro archivo usaremos el siguiente comando:
```Python
javac HelloWorld.java
```
Una vez que compilamos se creara el archivo HelloWorld.class. Puedes verificarlo con el comando `ll`

5. #### Ejecutamos el archivo de Java    
Una vez que compilamos el programa podremos ejecutar nuestro archivo con el siguiente comando: 
> Recuerda que no debes colocar la extensión `.java` para poder ejecutarlo
```Python
java HelloWorld
``` 
>Puedes verificar el tiempo de carga colocando el comando `time` antes de ejecutar el programa (`time java HelloWorld`)
  
Si todo esta correcto, se mostrara lo que escribiste en tu programa:
```Python
HelloWorld!!

```  
Y con esto creaste un archivo de java simple.  

--- 

# Crear Repositorio local y Subirlo a GitHub  

Para poder crear un repositorio local debemos de tener primero una cuenta de GitHub, si no la tienes debes crearla para este ejemplo. Además que debes tener una carpeta para guardar tus archivos de tu repositorio, en este caso usaremos la misma donde guardamos el Hola mundo de Java.

1. ### Enlazar cuenta 
Primero debemos de enlazar nuestra cuenta de GitHub con nuestro repositorio. Esto lo podemos hacer de la siguiente manera, con en el código de abajo, este nos permitirá utilizar configuraciones con Git.
```Python 
git config --global user.name "Luis-Guadalupe-Barron-Duran"

```
> Debes de usar tu usuario de GitHub  

Después debemos de configurar nuestro correo de la misma manera, únicamente cambiando `user.name` por `user.email`:
```Python
git config --global user.email "124049120@upq.edu"

```
> Debes usar tu correo vinculado a tu cuenta de GitHub.    

Con el comando de list puedes ver todos los registros globales que has echo.
```Python
git config --global --list

```
Debe mostrarse algo como esto (con tus datos):  
```Python
user.name=Luis-Guadalupe-Barron
user.email= 124049120@upq
```
3. Inicializar nuestro repositorio  
Para iniciar nuestro repositorio debemos de ingresar el siguiente codigo. El cual nos creara un archivo .git donde guardara la información necesaria para el control de versiones. 
```Python
git init 
```
> Deberás ver un mensaje similar a este:
```Python
Initialized empty Git repository in C:/Users/LENOVO/Desktop/Proyecto_01

``` 
Puedes ver el archivo creado con el comando `ll` , te mostrara los archivos de la carpeta de tu proyecto y el `.git`

#### 4. Estatus de nuestro repositorio 
Para poder ver la rama de la carpeta en la que estamos, además de los archivos y los commits que realicemos en el futuro podemos usar el comando de `git status`. Se mostrara algo como esto en caso de no tener archivdo

```Python
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)

    HelloWorld.java
```
En caso de tener algún archivo agregado en tu repositorio: 
```Python
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)

    new file:   HelloWorld.java
```

Nota: Si en la dirección de tu archivo aparece la leyenda `(master)` debes cambiarla para evitar algun problema a futuro, para esto debes situarte en tu carpeta principal donde tienes todos los archivos o carpetas de tu repositorio. Una vez ahí puedes agregar el siguiente comando para cambiar los permisos a main.
```
git branch -m master main
git branch -M master main
```

Puedes comprobar que cambio con el comando de `git status`  
#### 5. 


