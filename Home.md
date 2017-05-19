### Proyecto de Gramáticas Formales

Esta aplicación pretende solucionar las operaciones relacionadas con gramáticas, básicamente;

* decidir si una expresión es generada o no por una gramática
* mostrar los conjuntos (restringidos en longitud) que genera una gramática

La primera versión corresponde a un ejercicio en clases donde han aportado:
* Fabián Mariqueo
* Felipe Acuña
* Marcos Pinilla
* Matías Gutiérrez y 
* Carlos Cares (prof)

***

### Tareas pendientes clase RULE:
***
* método applicationsPoints clase Rule (Refactorizada de Regla)
public int[] applicationPoints (String expresion);

este método debe retornar un arreglo con las diferentes posiciones en que el antecedente de la regla (this)
existe en la expresión parámetro (expresion). Por ejemplo si la regla es AB->BA y la expresión es abcABBAB entonces el arreglo de salida debe ser {3,6}

***


* método application clase Rule
public String application(String expresion,int posicion)

este método debe retornar el String "expresion" modificado de manera de aplicar la regla ("this") sobre el String "expresion" en el antecedente ("ant") que comienza en la posición "posicion".

***

* método multiApplication clase Rule
public String[] multiApplication(String expresion)

este método debe retornar un arreglo de String que corresponde a todas las aplicaciones posibles de la regla ("this") sobre el string "expresion". Este método DEBE usar los métodos hasAntecedent, applicationPoints y application.

***
### Tareas pendientes clase Gramma:
***
* método de derivationTest clase Gramma
public String[] derivationTest(int limite, int maxLargo)

este método debe generar en el String de salida, la cantidad "limite" de palabras derivadas conformada **SÓLO** por símbolos terminales. De todas maneras se pide que tenga un segundo criterio de detención basado en "maxLargo", esto es, si alguna de las palabras en la generación alcanza el largo "maxLargo" o superior, el proceso debe detenerse. Este método debe usar el método multiApplication de la clase Rule  