# ¿Qué es una promesa en JS?

En JS, promesa (promise) es un objeto que representa la finalización o fallo de una operación asíncrona. Estas permiten escribir el código asíncrono de forma estructurada y fácil de leer, evitando el anidamiento excesivo, que también se llama callback hell (infierno de callbacks).

## Asincronía
Primero, vamos a recordar qué significa la asincronía. Cuando el programa encuentra una tarea que está tardando mucho, en vez de quedarse esperando a que termine y bloquearse, el programa sigue ejecutando otras cosas mientras tanto y cuando finaliza la tarea lenta, se ejecuta una función llamada callback (llamada de vuelta) para manejar el resultado.

![image](https://github.com/user-attachments/assets/eb0f96f1-edde-4bb4-8b07-6be26527e62f)
  
## Estados de promesa

Una promesa puede tener tres estados:
1. **Pentiente (pending):** Estado inicial en el que la operación asíncrona no ha finalizado.
1. **Cumplida (fullfilled o resolved):** Aquí la operación asíncrona se ha cumplido exitosamente y la promesa devuelve un valor.
1. **Rechazada (rejected):** En este caso, la operación asíncrona ha fallado y la respuesta de la promesa es la razón del error que ha sucedido.
Cuando la promesa pasa al estado de cumplida o rechazada, se considera que ya se ha resuelto y su estado no va a volver a cambiar.

## Métodos principales

En las promesas, hay dos métodos principales:
* .then(): Se ejecuta al cumplirse la promesa. Se usa para realizar operaciones sucesivas cuando la promesa se resuelve 
* .catch(): Se ejecuta al rechazarse la promesa. Se usa para el manejo de errores. 

## Ejemplos

1.	Ejemplo básico. Vamos a imaginar que estamos haciendo un bizcocho y lo hemos metido en el horno. Estamos esperando a que se termine de hornear, pero no sabemos si va a salir bien o se va a quemar. Vamos a ver esta situación en una promesa:

```
const bizcocho = new Promise((resolve, reject) => {
    const exito = true;
    if (exito) {
        resolve("El bizcocho está perfecto.");
    } else {
        Reject("Oh no, se ha quemado el bizcocho.");
    }
});

bizcocho
    .then(resultado => {
        console.log(resultado);
    })
    .catch(error => {
        console.error(error);
    });

// Mientras sea true, output = El bizcocho está perfecto.
// Si cambia a false, output = Oh no, se ha quemado el bizcocho.
```

2.	Ahora vamos a ver un ejemplo que tenga una operación asíncrona con setTimeout. Aquí por ejemplo el setTimeout sería lo que el bizcocho tarda en hornearse. Vamos a darle una probabilidad de éxito de conseguir el bizcocho perdecto del 75%.

```
const hornearBizcocho = new Promise((resolve, reject) => {
    setTimeout(() => {
        const exito = Math.random() > 0.25; //Aquí está la probabilidad del 75%
        if (exito) {
            resolve("Después de esperar, el bizcocho está perfecto.");
        } else {
            reject("Oh no, después de esperar el bizcocho está quemado.");
        }
    }, 2000); // Le damos 2 segundos
});

console.log("El bizcocho está en el horno...");  //Este mensaje aparece primero

hornearBizcocho
    .then(resultado => {
        console.log(resultado);
    })
    .catch(error => {
        console.error(error);
    });

// Como es al azar, al esperar 2 segundos la consola puede retornar cualquiera de estas:
// Si exito = true: "¡El bizcocho salió perfecto después de esperar!"
// Si exito = false: "¡Se quemó el bizcocho tras esperar!"
```