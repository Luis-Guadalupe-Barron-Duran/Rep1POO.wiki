# Reporte Primer Programa y Repositorio de Git
---
## Programa de JAVA.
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
#### 5. Crear archivo gitignore  
Para evitar subir archivos que no queremos que sean visibles en nuestro repositorio crearemos un archivo `.gitignore`, en este podemos agregar los archivos que no queremos que se suban a nuestro repositorio, únicamente colocando el nombre de el archivo seguido de un diagonal `/`. Este es un ejemplo de como lo debes hacer:
```Python 
#Crear archivo con el comando vim
vim .getignore
```
> Dentro de getignore colocaremos los archivos que no queremos que se muestren:
```Python 
file.txt/
file2.txt/

```
> Una vez que agregaste los archivos, pulsa la tecla `Esc` y escribe `:wq` para guardar los cambios.    

#### 6. Agregar archivos al repositorio.  
Para agregar los archivos al repositorio puedes hacerlo con el comando de `git add` seguido del nombre del archivo, o si quieres agregarlos todos simplemente coloca el comando seguido de un punto `.`

```Python 
#git add <archivo>

git add .
```
> Los archivos que están en gitignore no se mostraran en el repositorio.  

Una vez que subiste tus archivos debes agregar un `Commit`, con esto puedes saber quien edito o realizo cambios en tu repositorio y llevar una mejor organización si tienes un equipo de trabajo. 

```Python
#La forma de escribir el comadno es git commit -m "Mensaje". Por ejemplo:
git commit -m "Creamos el archivo de JAVA"
#Recuerda de preferencia realizar siempre los commits
```
> Puedes ver el estado de tu repositorio con el comando de `git status` en cualquier momento

De esta manera creamos un repositorio local.

---
# Vincular cuenta de GitHub para subir repositorios locales (Llaves de acceso SSH).  
Para subir nuestro repositorio primero tenemos que tener una cuenta de GitHub y seguir los siguientes pasos:
#### 1. Accede a tu cuenta de GitHub.
#### 2. Crea un nuevo repositorio: Debes dar clic en la parte de tu perfil y entrar a la parte de `Your repositories`. Una vez ahí pulsa el botón de new o nuevo para crear tu repositorio.  
#### 3. Configura tu repositorio: Coloca un nombre y selecciona si quieres tener un repositorio publico o privado. Una vez que configuraste tu repositorio pulsa en crear repositorio o `Create repository`  

Ahora debemos generar una llave SSH en nuestra terminal. En este caso se uso Cmder

#### 1. Debemos generar una llave SSH con el siguiente comando:
```Python 
#Usa tu correo: ssh-keygen -t ed25519 -C "<Correo>"
ssh-keygen -t ed25519 -C "124049120@upq.edu"

```
> Se generara una llave con muchos caracteres seguido de tu correo  

#### 2. Accede a la carpeta `.ssh`.  
Con el comando de `cd` accede a la carpeta

```Python
cd .ssh
```
Ahora verifica los archivos que se crearon con el comando `ll`:
```Python
ll
```
Se mostraran dos archivos uno con terminación .pub y otro sin esta, debes de abrir el archivo `.pub` con el comando `cat` para despues copiar el texto de la llave publica:

```Python 
cat id_ed25519.pub
#Copia la llave 
```
- Ahora debes entrar a GitHub, seguido de eso entra a configuración y busca el apartado de `SSH and GPG keys`. Una vez ahí debes crear una nueva clave SSH y pegar la llave que generaste.  
- Ahora vuelve a la terminal y activa el agente SSH con el siguiente comando:  
```Python
eval "$(ssh-agent -s)"
```
Ahora agregamos la clave al agente:
```
ssh-add id_ed25519
```
> Si no funciona puedes usar el comando `ssh -T git@github.com`  
Ahora usamos el comando `git log` para ver los commits
```Python
git log
```
Después agregamos una conexión remota llamada `origin` con nuestro repositorio local para poder subir los archivos:

```Python
git remote add origin git@github.com:Luis-Guadalupe-Barron-Duran/Rep1POO.git

```

Ahora puedes subir tus archivos con el siguiente comando:
> Nota: Si es la primera vez que subes archivos usa el comando siguiente:
```Python
git push -u origin main
```
> Para volver a subir archivos solamente utiliza el comando: 
```Python
git push
```
Y si haces cambios en GitHub puedes descargarlos con:

```Python
git pull
```
> Si no realizaste cambios solo te aparecera la leyenda: `Already up to date`.  

Si todo esta bien debe aparecer tu repositorio de la siguiente manera en GitHub:  
<img src="https://github.com/user-attachments/assets/c43e7010-07f0-4f77-a73c-7ab459c2fd9c" width="400">




