# ¿Qué es el operador de extensión?

El operador de extensión (…), como su nombre indica, permite expandir elementos iterables (arrays, strings, objetos) en lugares donde se esperan cero o más argumentos, o elementos (para literales de array) o pares clave-valor (para literales de objeto). Facilita mucho la manipulación y combinación tanto de arrays como de objetos, sin usar otros métodos como por ejemplo concat().

## Ejemplos de uso en arrays:

* **Para copiar arrays sin modificar el original:**
```
const arrayOriginal = [1,2,3];
const arrayCopia = [...arrayOriginal];
console.log(arrayCopia);  // [1,2,3]
```

* **Para combinar arrays en una nueva:**

```
const array1= [1,2,3];
const array2= [4,5,6];
const arrayCombinado = [...array1,...array2];
console.log(arrayCombinado); // [1,2,3,4,5,6]
```

* **Para añadir elementos a un array existente:**

```
const array1 = [1, 2, 3];
const array2 = [0, ...array1, 4];
console.log(array2); // [0, 1, 2, 3, 4]
```

## Ejemplos de uso en objetos:

* **Copiar objetos:**

```
const objetoOriginal = { a: 1, b: 2 };
const objetoCopia = { ...objetoOriginal };
console.log(objetoCopia);  // { a: 1, b: 2 }
```

* **Combinar objetos:**

```
const objeto1 = { a: 1, b: 2 };
const objeto2 = { b: 3, c: 4 };
const objetoCombinado = { ...objeto1, ...objeto2 };
console.log(objetoCombinado); // { a: 1, b: 3, c: 4 }
```