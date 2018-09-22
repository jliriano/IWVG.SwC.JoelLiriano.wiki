La clase **User** almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones.  

Un usuario está compuesto por un entero ``number``, y dos cadenas (``String``): ``Name`` y ``familyName`` respectivamente.  
``User (int number, String name, String familyName)``  
La clase utiliza un método privado automáticamente, para formatear el nombre y apellido del usuario. El método es ``format(String string)`` y lo que hace es poner la primera letra del string que se le pasa por parámetro en mayúscula, y luego lo retorna como tipo *String*.   

La clase ``User`` ofrece los siguientes métodos:
* ``fullName()``: devuelve el apellido del usuario. [return type *String*]
* ``initials()``: devuelve la inicial del nombre del usuario. [return type *String*]
* ``getNumber()``: devuelve el número asignado al usuario. [return type *int*]
* ``getName()``: devuelve el nombre del usuario. [return type *String*]
* ``getFamilyName()``: devuelve el nombre completo del usuario. [return type *String*]

#### Mejoras
* ``sourceFormat()``: método para formatear el nombre del usuario tipo fuente y devuelve un *String*. Ejemplo: si con el usuario ``Juan Fernández`` se ejecuta ``sourceFormat()``, el método deberá retornar un *String* tipo ``FERNÁNDEZ, J.`` 