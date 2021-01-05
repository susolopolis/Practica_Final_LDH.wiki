# **Links de interés**

**[Link de SonarCloud](https://sonarcloud.io/dashboard?id=PruebasUnitarias)**

**[Link de la Documentación](https://susolopolis.github.io/Practica_Final_LDH/)**

# **Configuración de la aplicación**
## **Doxygen**
Para proceder a la documentación del proyecto se ha escogido la herramienta Doxygen, cuya principal forma de operar es usando una sintaxis similar al conocido **JavaDoc**, comentando cada uno de los atributos, métodos, parámetros y clases que conformarán el proyecto. Un ejemplo directo de su uso:

```java
/**
* Método para mostrar por consola una cadena de texto.
*
* En este método se muestra a través de la consola una cadena de texto de prueba. En este caso
* la cadena String a mostrar se trata de "Hola, Mundo", y solo será mostrada en caso de que el 
* parámetro booleano que se indica al método sea "true".
*
* @param mostrar Un booleano. El estado que permitirá mostrar la cadena por consola en función de si es true o false.
*/
public void mostrarHolaMundo(boolean mostrar){
  if(mostrar)
    System.out.println("Hola, Mundo");
}

```