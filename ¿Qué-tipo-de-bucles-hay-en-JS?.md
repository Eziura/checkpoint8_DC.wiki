# ¿Qué tipo de bucles hay en JS?

## Concepto de bucle

Un bucle, o un loop en inglés, es un bloque de código que se ejecuta repetidamente hasta que se cumpla una cierta condición dada o mientras la condición sea verdadera. Son muy útiles para poder automatizar tareas repetitivas. En 

JavaScript ofrece tres tipos principales de bucles:
- `for`
- `while` 
- `do...while`

## Bucle `for`

Los bucles for son útiles cuando se conoce la cantidad exacta de veces que se quiere repetir el bloque de código. Un uso común del bucle for es por ejemplo recorrer una lista, o también repetir una acción un número de veces especificado. 
La sintaxis del bloque for empieza con la palara for y un paréntesis. En este paréntesis, de forma general, se comienza con una inicialización que se ejecuta únicamente al empezar el bloque el loop, continúa con la condición de que queremos que se cumpla, y termina con un incremento que se ejecuta cada vez que se completa un loop. Esto va seguido de llaves donde se encuentra la tarea que se quiere repetir. Esta es la estructura básica.

### Sintaxis básica
```javascript
for (inicialización; condición; incremento) {
  // Código a repetir
}
```
### Ejemplos del bucle `for`

Vamos a ver dos ejemplos básicos. En el primero vamos a imprimir los números del 0 al 5. Para ello, se va a comenzar inicializando la variable control con un valor inicial de 0 (let i = 0). Posteriormente se indica la condición, en este caso la condición es que el valor i sea menor que 6 (i < 6). Este apartado lo que hace es repetir el bloque de código dentro de las llaves hasta que i deje de ser menor que 6, es decir, cuando llegue a 6 el bucle se para y en caso de que hubiese más código, saldría del bucle y continuaría con las líneas siguientes. El tercer apartado de dentro del paréntesis es i++. Esta expresión se ejecuta cada vez que finaliza un bucle, es decir, cada vez que se termine de hacer una vez la tarea, se ejecuta este apartado, en este caso incrementa i en una unidad. Si no tuviésemos esta expresión, el valor de i seguiría siendo 0 y el bloque de código se ejecutaría de forma infinita. En este caso, como queremos imprimir los valores del 0 al 5, la tarea seria un console.log de i, ya que i es el número que queremos mostrar:


```
for (let i = 0; i < 6; i++) {
console.log(i);
}
```
Output:
```
0
1
2
3
4
5
```
En el segundo ejemplo de uso del bucle for, vamos a recorrer una lista. En este caso primero hay que tener la lista definida, es decir, antes del bucle. Vamos a ver un ejemplo de una lista de la compra, donde queremos imprimir cada elemento de la lista.

```
const listaCompra = ["patatas", "agua", "pasta"];

for (let i = 0; i < listaCompra.length; i++) {
	console.log(listaCompra[i]);
}
```
Output:
```
patatas
agua
pasta
```

En este caso, la condición en vez de ser un número fijo (por si se desconoce la longitud de la lista o se modifica) es la longitud de la lista usando length, el cual te devuelve la longitud exacta de la lista. Es decir, el tamaño de la lista es de 3, por lo tanto, comienza desde 0 que listaCompra[0] es el índice de patatas, y termina en listaCompra[2] que en este caso es pasta, y cuando i=3 termina de ejecutarse el bucle. Así conseguimos imprimir cada uno de los elementos de la lista usando el bucle for.
Además del bucle for clásico también existen variantes más actuales: for...of, for...in. 

### Bucle `for...of`:

Este tipo de bucle se usa para recorrer objetos iterables como arrays o strings. Es interesante cuando lo que te interesa es el valor del elemento, pero no su índice. Vamos a tomar de base la lista anterior listaCompra. Para imprimir cada uno de los elementos se haría de la siguiente forma:

```
for (const compra of listaCompra) {
	console.log(compra);
}
```
Output:
```
patatas
agua
pasta
```

Dentro del paréntesis del for, const compra es una variable temporal, es decir, sólo existe en el bucle for mientras está ejecutándose, no es una variable que se pueda llamar desde el exterior del bucle. Esta es la que va a contener el valor del elemento que se itera. Of es una palabra clave, con esta defines que quieres iterar sobre los valores de la lista y no sobre los índices, como se hace con i en el bucle clásico, ni sobre claves de objetos. De esta forma evitas usar un contador e iteras hasta que se terminen los valores sin tener que definir el final, como por ejemplo length en el caso clásico.

### Bucle `for...in`: 

Este bucle, a diferencia del anterior, se usa mayoritariamente en objetos para recorrer sus propiedades. Por ejemplo, vamos a crear un objeto de coche:

```
const coche = {
color: "rojo",
marca: "toyota",
año: "2018"
};
for (const key in coche) {
console.log(key + ": " + coche[key]);
}
```
Output:
```
color: rojo
marca: toyota
año: 2018
```

Como se puede observar, se puede imprimir tanto la clave (key) como el valor de la clave (coche[key]) iterando sobre el objeto.

### Método `forEach`:

Además de estos bucles, hay un método propio de arrays llamado forEach que, a pesar de no ser un bucle como tal, cumple una función similar y es muy utilizado para recorrer los elementos de un array, ejecuntando una función callback por cada elemento. Siguiendo con la lista de la compra, se puede realizar tanto con una arrow function o function y se pueden conseguir tanto los elementos como sus índices:

```
listaCompra.forEach((compra, index) => {console.log(compra, index);})
```
Output:
```
patatas 0
agua 1
pasta 2
```

```
listaCompra.forEach(function(compra, index) {
    console.log(compra, index);
});
```
Output:
```
patatas 0
agua 1
pasta 2
```

## Bucle `while`

En un bucle while, el código se ejecuta mientras una condición siga siendo verdadera. La condición se evalúa antes de cada nueva iteración. Cuando la condición es falsa, se deja de ejecutar. A diferencia del bucle for, este se utiliza cuando no sabes cuantas veces se va a ejecutar, porque la condición va cambiando. En este caso se coloca un contador antes de comenzar con el bloque del bucle. Vamos a imprimir los números del 0 al 5:

```
let i = 0;
while (i < 6) {
	console.log(i);
	i++;
}
```
Output:
```
0
1
2
3
4
5
```
Como se puede observar, es muy similar al bloque for anterior para imprimir estos números, con la diferencia de el contador se inicia fuera y antes del bucle while y el incremento se realiza dentro del cuerpo.

## Bucle do…while:

Este bucle es muy similar al while, pero mientras en el while primero se mira la condición, en do…while siempre se ejecuta mínimo una vez porque la condición se evalua después de la primera ejecución. Es decir, en un bucle while, se podría ver una condición falsa y no recorrer ni una sola vez el bucle, pero en do…while siempre se va a hacer una primera ejecución. En este caso, la sintáxis es:

```
let i = 0;
do {
	console.log(i);
	i++;
} while (i < 6)
```
Output:
```
0
1
2
3
4
5
```