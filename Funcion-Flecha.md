# ¿Qué es una función flecha?

## Definición

Una función es un bloque de códigos que realiza una tarea específica. Son instrucciones reutilizables que se ejecutan al llamar o invocar la función. Es decir, cuando se va a hacer una tarea de forma repetitiva en el código, en vez de repetir todo el rato las instrucciones, se reutilizan las creadas dentro de la función.

Las funciones flechas son una forma de declarar funciones que se han vuelto populares en el JS moderno debido a su sintaxis más simple. Son una forma concisa de escribir expresiones de función. A diferencia de las declaraciones de función más tradicionales, las funciones flecha son no tienen un nombre identificador en su propia declaración, se nombran al asignarlas a una variable. Al igual que las expresiones de función tradicionales, no tienen hoisting, es decir, no se pueden llamar antes de definirlas en el código. A diferencia de las declaraciones o expresiones de función regulares que usan la palabra clave function, las funciones de flecha usan el operador de flecha “=>”. Estas funciones siempre se almacenan en variables o se pasan directamente como argumento y su estructura base es la siguiente: 

```
let nombreVariable = (parametros de la función) => {
	//cuerpo de la función a ejecutar
};
```

## Ejemplos

Por ejemplo, si queremos una función que diga buenos días:

```
let buenosDias = () => {
    console.log("¡Buenos días!");
};

buenosDias();

```
Output:
```
¡Buenos días!
```

En este caso, como la función no toma argumentos, el paréntesis se queda en blanco.

Para ver un ejemplo de una función de flecha con argumentos, vamos a crear una función de saludo que tome de argumento el nombre y el apellido de la persona que va a saludar:

```
let saludo = (nombre, apellido) => {
    console.log(`¡Hola ${nombre} ${apellido}!`);
};

saludo("Marta", "Rodríguez"); 
```
Output:
```
¡Hola Marta Rodríguez!
```

Además de la sintaxis, una diferencia muy importante de estas funciones en comparación con las funciones tradicionales es el manejo de `this`.
En las funciones tradicionales, el valor de this no se define cuando se escribe la función se define al ejecutarla. Esto hace que this sea dinámico y va a depender de la forma en la que se llama la función.

En el siguiente ejemplo se ve una función normal que va a ser llamada como un método de un objeto. Vamos a hacer otra función de saludo. En esta situación, this se refiere al objeto:

```
const persona = {
    nombre: "Marta",
    apellido: "Rodríguez",
    saludo: function() {
        console.log(`¡Hola ${this.nombre} ${this.apellido}!`);
    }
};

persona.saludo();
```
Output:
```
¡Hola Marta Rodríguez! 
```

En cambio, en las funciones flecha el valor de this se mantiene fijo y es el mismo que el del entorno de donde se ha creado la función. Si por ejemplo intentásemos realizar la misma función anterior, pero esta vez con una función flecha:

```
const persona = {
    nombre: "Marta",
    apellido: "Rodríguez",
    saludo: () => {
        console.log(`¡Hola ${this.nombre} ${this.apellido}!`);
    }
};

persona.saludo();
```
Output:
```
¡Hola undefined undefined!
```

Como se puede observar, this no se comporta de la misma manera. Como no está apuntando al objeto de persona, sino al contexto global de donde se ha creado persona, aparece como undefined (no definido).

El uso común de this en las funciones flecha es cuando actúan como calbacks o con métodos que ya tienen this definido y se quiere conservar. 

```
const persona = {
    nombre: "Marta",
    apellido: "Rodríguez",
    saludo: function()  {
        console.log(`¡Hola ${this.nombre} ${this.apellido}!`);
        setTimeout(() => {
            console.log(`¡Adiós ${this.nombre} ${this.apellido}!`);
        }, 1000);
    }
};

persona.saludo();
```
Output:
```
¡Hola Marta Rodríguez! 
// 1 segundo después….
¡Adiós Marta Rodríguez!
```

En este caso tenemos un añadido a la función anterior. Como ejemplo la primera función muestra el ejemplo anterior de this en una función simple y posteriormente, en un timeout se muestra el uso de this en una función flecha. Esta función lo que hace es que posteriormente a imprimir el primer apartado del saludo, espera 1 segundo e imprime la despedida fijada dentro de la función flecha de setTimeout. Al estar dentro del contexto global, el uso de this se hereda del this de persona, por lo que aquí no nos saldría indefinido.
