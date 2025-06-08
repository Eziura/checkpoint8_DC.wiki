# Diferencias entre `const`, `let` y `var`

const, let y var son palabras clave que se usan para declarar variables. A pesar de que todas cumplen esta misma función, tienen algunas diferencias que vamos a ver a continuación.

## `var`

var es la forma más antigua de declarar una variable.

El uso de var da alcance de función a la variable. Esto significa que, en una función, al crear una variable con var, hace que sea accesible desde cualquier parte de la función sin tener en cuenta otros bloques como por ejemplo los bucles o condicionales. Es decir, aunque se declare dentro de uno de estos bloques, al salir del bloque (dentro de la función) sigue siendo accesible. Por ejemplo:

```
function nombreVar() {
    if (true) {
        var nombre = "Pepito";    //Dentro del bloque if
        console.log(nombre);     //Imprime Pepito
    }
    console.log(nombre);    //Fuera del bloque if, también imprime Pepito
}

nombreVar();

console.log(nombre);    // ReferenceError poque está fuera de la función
```

Cuando una variable se declara fuera de una función, es decir, en un ámbito global, la variable está disponible en todos los lados.
Además, estas declaraciones tienen hoisting, lo que significa que puedes usar la variable antes de declararla sin que muestre un error. Otra característica que tiene es que se puede cambiar su valor fácilmente sin causar errores:

```
console.log(nombre); //Es indefinido, pero no muestra error por hoisting
var nombre = "Pepito";
console.log(nombre);
var nombre = "Antonio";
console.log(nombre);
```
Output:
```
undefined
Pepito
Antonio
```

El mayor problema con el uso de la declaración con var es que al ser tan sencillo redefinir su valor, se puede hacer sin darte cuenta en otro punto del script, lo que puede generar muchos errores. Eso hace que let y cost sean necesarios.

## `let`

A diferencia de var, let tiene alcance de bloque. Al declarar una función con let, la variable sólo es accesible desde el bloque en el que se encuentra, dentro de las llaves donde se ha creado. Es decir, si declaro la variable dentro de un bloque condicional e intento imprimirla una vez finalizado ese bloque, aunque esté en la misma función la variable no va a existir, ya que solo existe en el bloque declarado.

```
function ejemploLet() {
    if (true) {
        let nombre = "Pepito"; 
        console.log(nombre);    //  Imprime Pepito
    }
    console.log(nombre); //  ReferenceError: nombre is not defined
}
```

A diferencia de let, a pesar de que se elevan a la parte superior, no puede ser llamada antes de declararla debido a que mostraría un error de referencia en vez de retornarnos un undefined.

Otra diferencia es que, aunque sí se muede modificar, no puedes redeclarar la variable en el mismo ámbito. Esta función hace que let sea una opción recomendable para poder evitar posibles nuevas declaraciones de la misma variable. Pero si se le puede reasignar un valor. Para explicar esto, vamos a poner un ejemplo:

```
Esto sí que se puede hacer:
let nombre = “Pepito”;
nombre = “Juan”;
```

Pero esto va a retornar SyntaxError: Identifier 'nombre' has already been declared.

```
let nombre = "Pepito";
let nombre = "Juan";
```

A pesar de ello, en diferentes ámbitos sí que se puede definir sin tener errores, como por ejemplo:

```
let nombre = "Pepito";
if (true) {
    let nombre = "Juan";
    console.log(nombre); //  Imprime Juan
}
console.log(nombre);  //  Imprime Pepito
```

## `const`
La declaración de variable usando const es muy similar a let. Esta forma también es exclusiva de bloque y además no puede ser llamada antes de ser declarada. Es decir, al igual que con let, con const solo se pueden acceder a las declaraciones dentro del bloque donde se encuentra declarado.
La diferencia es que en este caso no se pueden ni reasignar su valor ni volver a declararla. Lo que significa que no se puede realizar ninguna actualización, por ejemplo, no se puede hacer ninguna de estas dos:

```
const nombre = "Pepito";
nombre = "Juan";

console.log(nombre)  //  TypeError: Assignment to constant variable.
```

```
const nombre = "Pepito";
let nombre = "Juan";

console.log(nombre) // SyntaxError: Identifier 'nombre' has already been declared
```

A pesar de ello, cuando se trata de objetos, las propiedades de éstos sí se pueden actualizar:

```
const persona = {
    nombre: "Pepito",
    apellido: "Martinez",
}

//Esto no se puede hacer
persona = {
    nombre: "Marta",
    apellido: "Rodriguez",
}

//Esto sí se puede hacer para actualizar el valor de nombre sin error
persona.nombre = "Marta";
```

Respecto al hoisting, como let, se elevan pero no se inicializan, es decir, tampoco se pueden llamar antes de ser declaradas.
