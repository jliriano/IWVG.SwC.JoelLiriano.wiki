La clase **Fraction** maneja fracciones matemáticas con numerador y denominador. Una fracción está formada por dos enteros (``int``): `numerator` y `denominator`. Si se define una fracción sin especificar numerador y denominador, el constructor creará una fracción por defecto con valor de ``1`` para cada uno.  

La clase ofrece los siguientes métodos:
* ``decimal()``: devuelve el equivalente decimal de la fracción dividiendo el numerador entre el denominador. [return type *double*]
* ``getNumerator()``: devuelve el numerador de la fracción. [return type *int*]
* ``getDenominator()``: devuelve el denominador de la fracción. [return type *int*]

#### Mejoras
* ``isPropia()``: método que devuelve `true` si la fracción es propia (numerador es menor que el denominador). [return type *boolean*]
* ``invert()``: método para invertir la fracción (numerador pasa a ser denominador y vice versa). [return type *void*]
* ``multiply(Fraction other)``: devuelve una fracción producto de la multiplicación de la fracción original por una segunda fracción pasada por parámetro. [return type *Fraction*]

##### Repaso de fracciones, cortesía de J. Bernal:
> #### Conceptos  
> Las _fracciones propias_ son aquellas cuyo numerador es menor que el denominador.  
> Las _fracciones impropias_ son aquellas cuyo numerador es mayor que el denominador.  
> Dos fracciones son _equivalentes_ cuando el producto de extremos (numerador de la primera por denominador de la segunda) es igual al producto de medios (denominador de la primera por el numerador de la segunda).  
> Las _fracciones irreducibles_ son aquellas que no se pueden simplificar, esto sucede cuando el numerador y el denominador son primos entre sí.  
> _Reducir_ varias fracciones a común denominador consiste en convertirlas en otras equivalentes que tengan el mismo denominador.  
>  
> **Comparar fracciones**  
> _Suma fracciones:_ En primer lugar se reducen los denominadores a común denominador, y se suman o se restan los numeradores de las fracciones equivalentes obtenidas.  
> _Multiplicación:_ La multiplicación de dos fracciones es otra fracción que tiene: Por numerador el producto de los numeradores. Por denominador el producto de los denominadores.  
> La _división_ de dos fracciones es otra fracción que tiene: Por numerador el producto de los extremos. Por denominador el producto de los medios.  
> _Invertir fraccion:_ es cambiar el numerador por el denominador.  