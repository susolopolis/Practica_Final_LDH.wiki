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

### Nota importante
Cabe destacar que en este proyecto en particular, al tratar de someter a casos de prueba todo el código posible, al disponer esta aplicación de una interfaz gráfica de usuario también se probaron los elementos de ésta. Los test corren de manera satisfactoria de forma local en una máquina estándar con un sistema operativo y software estándar (en este caso se desarrolló empleando el IDE de JetBrains, IntelliJ IDEA bajo Windows 10). 

Surgirán problemas no obstante en el momento de correr esta sección de test de la IGU a la hora de correrlos bajo Travis CI, por lo que es importante tener en cuenta el sistema operativo bajo el que correrá la máquina remota y tener en cuenta aspectos como la propiedad _headless_ de Java a la hora de emplear este tipo de pruebas unitarias.

Más información en: **[Using xvfb to Run Tests That Require a GUI](https://docs.travis-ci.com/user/gui-and-headless-browsers/#using-xvfb-to-run-tests-that-require-a-gui)** así como **[Using Headless Mode in the Java SE Platform](https://www.oracle.com/technical-resources/articles/javase/headless.html)**

## **Maven**
