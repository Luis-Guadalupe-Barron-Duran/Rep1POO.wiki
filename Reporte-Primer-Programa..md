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

