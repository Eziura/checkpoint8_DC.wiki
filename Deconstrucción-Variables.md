#¿Qué es la deconstrucción de variables?

La deconstrucción de variables es una foma de extraer arrays o propiedades de los objetos y asignarlos a variables de forma individual. Vamos a seguir con el objeto persona anterior como ejemplo y vamos a ver cómo se extraen los datos con y sin deconstrucción de objetos:
Esta sería la forma de hacerlo sin usar la deconstrucción de variables:

```
const persona = {
    nombre: "Marta",
    apellido: "Rodríguez",
};

const nombreUno = persona.nombre;
const apellidoUno= persona.apellido;

console.log(nombreUno, apellidoUno);
```
Output:
```
Marta Rodríguez
```

Y esta otra con la deconstrucción:

```
const persona = {
    nombre: "Marta",
    apellido: "Rodríguez",
};

const {nombre, apellido} = persona
console.log(nombre, apellido);
```
Output
```
Marta Rodríguez
```

De esta forma se extraen de forma más concisa tanto el nombre como el apellido. Además, no solo se pueden extraer, sino que también se les puede asignar nuevos nombres de variables
