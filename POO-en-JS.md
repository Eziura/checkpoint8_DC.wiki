# ¿Qué es la programación orientada a objetos?

La programación orientada a objetos, también conocida como POO, es una forma de programar pensado en el conjunto de objetos que interactúan entre sí. Es decir, el diseño del programa se crea alrededor de objetos y no de funciones ni otros tipos de lógica. Un objeto es una instancia de una clase que puede contener propiedades o atributos y métodos. 

Las clases son como unas plantillas que se usan para crear los objetos. Aquí se definen las propiedades y los métodos del objeto. 

Vamos a ver varios ejemplos de estas definiciones:

```
// Clase: El plano para crear objetos de, en este caso, Persona
class Persona {
  constructor(nombre, apellido) {
    this.nombre = nombre;
    this.apellido = apellido;
  }
  saludar() {
    console.log(`¡Hola ${this.nombre} ${this.apellido}!`);
  }
}
// Objetos: Instancias de la clase Persona
const persona1 = new Persona("Ana", "Bilbao");
const persona2 = new Persona("Pepito", "Rodríguez");

persona1.saludar(); // Esto imprime: ¡Hola Ana Bilbao!
persona2.saludar(); // Esto imprime: ¡Hola Pepito Rodríguez!
```
## Cuatro pilares de la POO

Además de las clases y los objetos, POO tiene cuatro pilares principales:

1.	**Abstracción:** Simplifica algo complejo definiendo lo que hace un objeto. Se enfoca en qué hace un objeto y no tanto en cómo lo hace.
2.	**Encapsulación:** Esto es el principio de agrupar las propiedades y funciones (métodos) dentro del mismo objeto o de la clase. Aquí se permite que se exponga solo lo que se quiere mostrar, ocultando los detalles internos y el funcionamiento complejo a quienes no necesitan verlo.
3.	**Herencia:** Esto permite que una clase herede las propiedades y métodos de otra clase, a la que se le llama clase padre (o superclase). Así se puede reutilizar código y se crean relaciones de jerarquía entre las clases (por ejemplo, "un gato es un animal").

```
class Animal {
 constructor(nombre) {
 this.nombre = nombre;
 }
 hacerSonido() {
 console.log('El animal hace un sonido');
 }
}
//Clase derivada de la clase Animal
class gato extends Animal {
    constructor(nombre, raza) {
        super(nombre);
        this.raza = raza;
    }
}
const miGato = new gato('Kiwi', 'persa');
miGato.hacerSonido();
console.log(`Mi gato se llama ${miGato.nombre} y es de raza ${miGato.raza}.`); // Mi gato se llama Kiwi y es de raza Persa.
```

4.	 **Polimorfismo.** Esto permite que objetos que pertenecen a distintas clases puedan responder a un mismo método de distintas maneras. Por ejemplo, si creásemos otra clase llamada Perro que ladrase en hacerSonido() y el Gato maullase, los dos actuarían de forma distinta ante un mismo método, esto es el polimorfismo. 

![image](https://github.com/user-attachments/assets/db0d2ce3-4f9e-4d69-99c1-54792c7760ed)
 
Fuente de la imagen: https://desarrollodesoftware.dev/c-software-para-el-desarrollo-de-aplicaciones-orientada-a-objetos
