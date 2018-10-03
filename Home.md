## Práctica de Software Colaborativo
### IWVG.SwC.JoelLiriano

Esta práctica parte de un proyecto ya desarrollado, y se pretende realizar una ampliación del mismo.

Originalmente, el proyecto constó de cuatro clases:

* **[Point](../wiki/Point):** maneja coordenadas de dos dimensiones.
* **[User](../wiki/User):** maneja información de usuarios.
* **[DecimalCollection](../wiki/DecimalCollection):** maneja una colección de valores decimales.
* **[Fraction](../wiki/Fraction):** maneja fracciones matemáticas.

El arquitecto debe organizar la información de la Wiki y los tickets para asignar a sus programadores las tareas necesarias para la ampliación del proyecto.

### Formato del Código
Emplearemos el formato ofrecido por el IDE (IntelliJ), disponible desde el menú Code > Reformat Code. Para los bloques (métodos, grupos de import, etc) utilizaremos "un espacio por el medio" (doble "Enter"). A continuación se muestra un ejemplo:

```java
package IWVG.SwC.JoelLiriano;

import java.util.ArrayList;
import java.util.List;

public class DecimalCollection {

    private List<Double> collection;

    public DecimalCollection() {
        this.collection = new ArrayList<>();
    }

    @Override
    public void add(double value) {
        this.collection.add(value);
    }

    public double higher() {
        assert collection != null;
        if (this.collection.isEmpty()) {
            throw new ArithmeticException("Empty collection");
        }
        double higher = Double.NEGATIVE_INFINITY;
        for (double item : this.collection) {
            if (item > higher) {
                higher = item;
            }
        }
        return higher;
    }

}
```
