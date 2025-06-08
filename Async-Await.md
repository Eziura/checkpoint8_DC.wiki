# ¿Qué hacen async y await por nosotros?

Las palabras clave async y await se usan para escribir el código asíncrono de forma en la que parezca síncrona para que el código sea más fácil de leer y se simplifique el manejo de las promesas. Vamos a ver lo que significa cada una:

* **async:** Se usa antes de una función para decir que se va a devolver una promesa y esto permite poder usar la palabra await dentro de la función.
* **await:** Se usa dentro de las funciones async para pausar la ejecución mientras la promesa se está resolviendo (tanto resuelta como rechazada).

Gracias a estas palabras, no hace falta usar múltiples encadenamientos con .then() y .catch(). Esto permite que el código sea más limpio y comprensible para el mantenimiento y manejo de errores. Mientras el código esté en espera en una operación asíncrona de async/await, se pueden ir ejecutando otras tareas.

Vamos a continuar con el mismo ejemplo del bizcocho en el horno para ver el uso de async y await. En este caso, en lugar de usar .then() y .catch(), se usan try y catch. 

* Ejemplo anterior con .then() y .catch():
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

* Ejemplo con async y await:

```
function hornearBizcocho() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const exito = Math.random() > 0.3; // 70% de éxito
            if (exito) {
                resolve("Después de esperar, el bizcocho está perfecto.");
            } else {
                reject("Oh no, después de esperar el bizcocho está quemado.");
            }
        }, 2000);
    });
}

//Se comienza con async al principio de la función
async function prepararBizcocho() {
    console.log("El bizcocho está en el horno.");
    try {
        const resultado = await hornearBizcocho();
        console.log(resultado);
    } catch (error) {
        console.error(error);
    }
}

prepararBizcocho();
```

En este código, al haber comenzado la función de prepararBizcocho declarando la función con async, se permite usar await. Cuando se menciona await hornearBizcocho(), el código lo mantiene en espera hasta resolver o rechazar la promesa, pero no se bloquea el código. Al igual que anteriormente, primero se imprime “El bizcocho está en el horno.”. Si se cumple la promesa, al de dos segundos nos devolvería “Después de esperar, el bizcocho está perfecto.”, pero si se rechaza, obtendríamos “Oh no, después de esperar el bizcocho está quemado.”
