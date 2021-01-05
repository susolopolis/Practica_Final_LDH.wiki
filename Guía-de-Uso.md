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
* parámetro booleano que se indica al método sea "true". Además, se retornará la cadena correspondiente.
*
* @param mostrar Un booleano. El estado que permitirá mostrar la cadena por consola sea true o false.
* @return La cadena vacía o "Hola, Mundo" en función de si se desea mostrar o no.
*/
public String mostrarHolaMundo(boolean mostrar){
  String mostrar = "";

  if(mostrar) {
    mostrar = "Hola, Mundo";
    System.out.println("Hola, Mundo");
  }
  return mostrar;
}

```

Una vez realizada la documentación, ésta se generará utilizando la configuración del archivo **Doxyfile** que se puede encontrar en el repositorio. 

No obstante, dada la infraestructura del proyecto, se desea generar la documentación en el último elemento de la cadena, que será con la herramienta de integración continua Travis. 

## **JUnit 5**
La sección de pruebas unitarias de la aplicación se implementó por medio de **JUnit** en su versión 5, cuya documentación puede encontrarse **[aquí](https://junit.org/junit5/docs/current/user-guide/)**. Principalmente para su uso se emplearán los métodos de aserción además de las anotaciones pertenecientes a la librería.

Si se desea testar el ejemplo anterior:

```java
@Test
public void testMostrarHolaMundo(){
  ClaseEjemplo cE = new ClaseEjemplo();
  assertEquals("", cE.mostrarHolaMundo(false));
  assertEquals("Hola, Mundo", cE.mostrarHolaMundo(true));
}
```

Nuevamente, se pretende comprobar la correcta ejecución de todos los test por medio de Maven una vez se haga uso del sistema de integración continua.

## **Maven**