---
title: "M2C8 JavaScript Assignment"
description: Course CheckPoint 8  FULL STACK
author: J. fernando Garrido
ms.date:  04/15/2025
---
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Logo_JS_M2C8](https://github.com/user-attachments/assets/6f30def8-e27b-41ab-977b-d16ba59eea83)



# ¿Qué tipo de bucles hay en JS?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;En JavaScript, existen varios tipos de bucles para iterar sobre datos y ejecutar código repetidamente.

### 1. <ins>Bucles tradicionales</ins>:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  - ***`for`***: &nbsp;&nbsp;&nbsp;Uso clásico con contador.

        for (let i = 0; i < 5; i++) {
          console.log(i);
        }
      ###### Salida: 1, 2, 3, 4, 5

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

  - ***`while`***:&nbsp;&nbsp;&nbsp; Se ejecuta **mientras** se cumpla una condición.

        let i = 0;
        while (i < 5) {
          console.log(i);
          i++;
        }
      ###### Salida: 1, 2, 3, 4, 5

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

  - ***`do...while`***: &nbsp;&nbsp;&nbsp;Similar a ***while***, pero siempre se ejecuta al menos una vez.

        let numero;
        do {
           numero = Math.floor(Math.random() * 10);
           console.log(`Número generado: ${numero}`);
        } while (numero !== 7);

        console.log("¡Finalmente salió un 7!");
     ###### Salida: 
     ###### Número generado: 8
     ###### Número generado: 9
     ###### Número generado: 5
     ###### Número generado: 0
     ###### Número generado: 7
     ###### ¡Finalmente salió un 7!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### 2. <ins>Bucles para iterar sobre estructuras de datos</ins>:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
- ***`for...of`***: &nbsp;&nbsp;&nbsp;Itera sobre valores de arrays, strings, etc.

        const miLista = ["a", "b", "c"];
        for (const valor of miLista) {
           console.log(valor); 
        }
     ###### Salida: a&nbsp;&nbsp;&nbsp;&nbsp; b&nbsp;&nbsp;&nbsp;&nbsp; c
  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

- ***`for...in`***:&nbsp; Diseñado específicamente para iterar sobre las propiedades enumerables de un objeto. A diferencia de otros bucles, no está pensado para arrays , sino para objetos clave-valor.

        const obj = { a: 1, b: 2 };
        for (const clave in obj) {
           console.log(clave);
        }
     ###### Salida: a&nbsp;&nbsp;&nbsp;&nbsp; b


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
- ***`Array.forEach()`***:&nbsp; Método específico para arrays.

         [1, 2, 3].forEach((valor) => {
            console.log(valor); 
         });
        }
     ###### Salida: 1, 2, 3

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![tornado_bucle](https://github.com/user-attachments/assets/06498116-548b-448e-8e8e-5a820ae750be )Para más información sobre bucles en JavaScript: 
 https://www.w3schools.com/js/js_loop_for.asp



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 
# ¿Cuáles son las diferencias entre const, let y var?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;En JavaScript, const, let y var se utilizan para declarar variables, pero tienen diferencias importantes en cuanto a alcance/scope (parte del código donde esa variable es accesible y puede ser utilizada), elevación/hoisting (las declaraciones de variables y funciones se mueven al inicio de su ámbito antes de que se ejecute el código)y mutabilidad (si el valor de una variable puede cambiar después de su declaración). 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


<div style="display: flex; align-items: flex-start; gap: 20px; margin: 20px 0;">
  <div style="flex: 1;">
    <img src="https://github.com/Fern-69/Course-Checkpoint-8/raw/main/constantes3.png" alt="Tabla comparativa" style="max-width: 100%; height: auto;">
  </div>
  
  <div style="flex: 1;">
    <table style="width: 100%; border-collapse: collapse;">
      <thead>
        <tr>
          <th style="color:orange; border: 1px solid #ddd; padding: 8px; text-align: left;"><strong>Característica</strong></th>
          <th style="color:rgb(127, 127, 249) ; border: 1px solid #ddd; padding: 8px; text-align: center;"><code><strong>var<strong></code></th>
          <th style="color:rgb(127, 127, 249); border: 1px solid #ddd; padding: 8px; text-align: center;"><code><strong>let<strong></code></th>
          <th style="color:rgb(127, 127, 249); border: 1px solid #ddd; padding: 8px; text-align: center;"><code><strong>const<strong></code></th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td style="color: #D8A460; border: 1px solid #ddd; padding: 8px;"><strong>Alcance</strong></td>
          <td style="border: 1px solid #ddd; padding: 8px;">Función: Si se declara dentro de una función, solo es accesible allí. Si se declara fuera de una función, es <stong>global</strong></td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>Bloque</strong>. Solo existe dentro de <code>{} (if, for, funciones, etc.)</code> </td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>Bloque</strong> (Igual que <code>let</code>: block-scoped)</td>
        </tr>
        <tr>
          <td style="color: #D8A460; border: 1px solid #ddd; padding: 8px;"><strong>Hoisting</strong></td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>Sí</strong> (se inicializan con <code>undefined</code>)</td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>Sí</strong> (pero no se puede usar antes de declararla)</td>
          <td style="border: 1px solid #ddd; padding: 8px;">Igual que <code>let</code> (no accesible antes de su declaración)</td>
        </tr>
        <tr>
          <td style="color: #D8A460; border: 1px solid #ddd; padding: 8px;"><strong>Redeclaración</strong></td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>Sí</strong>, permitida (Puede re-declararse en el mismo ámbito sin errores)</td>
          <td style="border: 1px solid #ddd; padding: 8px;"><stron>No</strong> permitida</td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>No</strong> permitida</td>
        </tr>
        <tr>
          <td style="color: #D8A460; border: 1px solid #ddd; padding: 8px;"><strong>Mutabilidad/Reasignación</strong></td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>Sí</strong></td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>Sí</strong> (Su valor puede cambiar)</td>
          <td style="border: 1px solid #ddd; padding: 8px;"><strong>No</strong> permitida ( pero si es un objeto o array, sus propiedades/elementos sí pueden modificarse)</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

📜 En resumen:
- Usar <code>**const**</code> por defecto (si el valor no cambiará).
- Usar <code>**let**</code> si es necesario reasignar la variable.
- Evitar, en lo posible, el uso de <code>**var**</code> 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

![cubo_rubic_variable](https://github.com/user-attachments/assets/e46c072a-fad1-4feb-bc3d-bd79ffa4d7ee) Para más información sobre variables en JavaScript:  https://www.w3schools.com/js/js_variables.asp

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 
# ¿Qué es una función de flecha?

nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Una **función de flecha** (*arrow function*) es una forma simplificada de escribir funciones. Tiene diferencias clave con las funciones tradicionales, especialmente en su sintaxis y comportamiento con <code>this</code>.
### Su sintaxis básica es:

        const suma = (a, b) => a + b;

###### Escrita como función tradicional:

        function suma(a, b) {
            return a + b;
        }

### Características principales:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

- Su sintaxis es más concisa; si tiene un solo parámetro, los paréntesis son opcionales:

        const duplicar = x => x * 2;
        console.log(duplicar(4));

        //Salida: 8

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

   ###### Escrita como función tradicional:
        function duplicado(x) {
            return x * 2;
        }   
        console.log(duplicado(4));

        //Salida: 8

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
   
- Su sintaxis es más concisa: si no tiene parámetros:

         const saludo = () => "Hola";
         console.log(saludo());

         //Salida: Hola

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

   ###### Escrita como función tradicional:
        function saludos() {
            return "Adiós";
        }
        console.log(saludos());

        //Salida: Adiós

- Retorno implícito: Permite omitir la palabra clave <code>return</code> y las llaves <code>{}</code> cuando la función consiste en una sola expresión. 

       const cubo = n => n ** 3;

   ###### Escrita como función tradicional:
        function cubos(n) {
            return n ** 3;
        }

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

- Las **arrow functions** no tienen su propio <code>this</code>. En su lugar, heredan el valor de <code>this</code> del contexto léxico (el ámbito donde fueron definidas). Esto es diferente a las funciones tradicionales, que sí tienen su propio <code>this</code>.

        const persona = {
            nombre: "Ana",
            saludar: () => {
            console.log(this.nombre); 
            }
        };
        persona.saludar();

        //Salida: undefined 

   ###### En este caso, <code>this</code> no es <code>persona</code>, sino el ámbito **global**.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

        const equipo = {
            nombre: "Los Titanes",
            miembros: ["Ana", "Luis", "Carlos"],
            listarMiembros: function() {
                this.miembros.forEach((miembro) => {
                    console.log(`${miembro} - ${this.nombre}`);
                });
            }
        };
        equipo.listarMiembros()

        //Salida:Ana - Los Titanes
                Luis - Los Titanes
                Carlos - Los Titanes

   ###### En este caso, Arrow function hereda el <code>this</code> de "listarMiembros" (que es el objeto equipo, <code>this</code> = <code>equipo</code>).
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

  En funciones tradicionales, <code>this</code> depende de cómo se llama la función. Si es un método de un objeto, <code>this</code> es el **objeto**.
  
        const persona = {
            nombre: "Ana",
            saludar: function() {
                console.log(this.nombre); 
            }
        };
        persona.saludar();
   ###### La ejcución de de este código nos da Ana, porque en este caso, <code>this</code> = <code>persona</code>.

        const equipo = {
            nombre: "Los Titanes",
            miembros: ["Ana", "Luis", "Carlos"],
            istarMiembros: function() {
                this.miembros.forEach(function(miembro) {
                    console.log(`${miembro} - ${this.nombre}`); 
                });
            }
        };
        equipo.listarMiembros()

        //Salida: Ana - undefined
                  Luis - undefined
                  Carlos - undefined

   ###### La función tradicional pierde el <code>this</code> (<code>this</code> = *undefined*) <code>this.nombre</code> = *undefined*

📜 En conclusión, usar **arrow functions** cuando haga falta que <code>this</code> sea el del contexto exterior; y funciones tradicionales para métodos o casos donde necesites controlar <code>this</code> . 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![images3](https://github.com/user-attachments/assets/d4d9c13c-9019-41a7-b5a7-3709f84808d6) Para más información sobre las **funciones de flecha** en JavaScript:  https://www.w3schools.com/Js/js_arrow_function.asp

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué es la deconstrucción de variables?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; La Desestructuración (Destructuring) es una sintaxis de JavaScript que permite extraer valores de arrays o propiedades de objetos y asignarlos a variables de manera más concisa y legible.

1. Desestructuración de Arrays: Extrae elementos de un array en orden.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ejemplo básico:

    const numeros = [1, 2, 3];

    const [a, b, c] = numeros;

    console.log(a); 
    console.log(b); 
    console.log(c); 
    //Salida: 1 / 2 / 3

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Omitir elementos (usando comas):

    const [primero, , tercero] = [1, 2, 3];
    console.log(primero); 
    console.log(tercero); 
    //Salida: 1 / 3

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Valores por defecto:

    const [x = 10, y = 20] = [5];
    console.log(x); 
    console.log(y); 
    //Salida: 5 (se asigna el valor proporcionado)
              20 (valor por defecto)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Intercambiar variables (swap):

    let a = 1;
    let b = 2;

    [a, b] = [b, a];
    console.log(a);
    console.log(b);
    //Salida: 2 / 1 (Se realiza un intercambio sin variable temporal)

2. Desestructuración de Objetos: Extrae propiedades de un objeto por nombre (no por posición).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ejemplo básico:

    const persona = { nombre: "Ana", edad: 25 };

    // Desestructuración
    const { nombre, edad } = persona;

    console.log(nombre); 
    console.log(edad);
    //Salida: Ana / 25 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Renombrar variables:

    const persona = { nombre: "Ana", edad: 25 };

    const { nombre: nombreCompleto, edad: años } = persona;
    console.log(nombreCompleto); 
    console.log(años);          
    //Salida: Ana / 25

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Valores por defecto:

    const { nombre, edad, pais = "Portugal" } = persona;
    console.log(pais); 
    //Salida: Portugal (valor por defecto)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Desestructuración anidada:

    const usuario = {
      id: 1,
      info: {
        nombre: "Ana",
        edad: 25,
      },
    };

    const { info: { nombre, edad } } = usuario;
    console.log(nombre); 
    console.log(edad); 
    //Salida: Ana / 25 

1. Desestructuración en Parámetros de Funciones: Útil para extraer propiedades de objetos pasados como argumentos.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ejemplo:

    function mostrarUsuario({ nombre, edad }) {
      console.log(`${nombre} tiene ${edad} años`);
    }

    const user = { nombre: "Luisa", edad: 28 };
    mostrarUsuario(user);
    //Salida: Luisa tiene 28 años

4. Desestructuración de datos de estructuras complejas: muy útil para organizar y extraer datos de estructuras complejas (como respuestas de APIs, JSON, props en frameworks como React, etc.), haciendo que el código sea más legible y fácil de manejar.
Cuando trabajas con información de una API (como datos de usuarios, productos, clima, etc.), normalmente recibes objetos anidados (ejemplo: { user: { name, email } }), y arrays de datos (ejemplo: [item1, item2, item3]).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;La desestructuración te permite extraer solo lo que necesitas de forma directa, evitando accesos repetitivos.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ejemplo práctico con una API:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Imaginemos que hemos recibido la siguiente JSON de una API de usuarios.
> JSON: (JavaScript Object Notation) es un formato de texto ligero y estándar para intercambiar datos entre sistemas. Está basado en la sintaxis de los objetos de JavaScript, pero es independiente del lenguaje, lo que significa que puede ser leído y generado por casi cualquier lenguaje de programación (Python, Java, PHP, C#, etc.).

    {
      "id": 1,
      "name": "Juan Pérez",
      "email": "juan@example.com",
      "address": {
        "city": "Madrid",
        "country": "España"
      },
      "posts": ["Post 1", "Post 2"]
    }

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sin desestructuración, nos produce un código verboso (*código que es innecesariamente largo, repetitivo o detallado, haciendo que sea más difícil de leer, mantener y entender de lo que debería ser)*:

    fetch('https://api.example.com/user/1')
      .then(response => response.json())
      .then(data => {
        const name = data.name;
        const email = data.email;
        const city = data.address.city;
        console.log(`${name} vive en ${city}`); 
      });
      //Salida: Juan Pérez vive en Madrid

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Con desestructuración (código limpio):

    fetch('https://api.example.com/user/1')
      .then(response => response.json())
      .then(({ name, email, address: { city }, posts }) => {
        console.log(`${name} vive en ${city}`); 
        console.log(posts); // ["Post 1", "Post 2"]
      });
      //Salida: Juan Pérez vive en Madrid

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;###### Se extrae *name*, *email*, *city* y *posts* en una sola línea, evitando repetir <code>data.address.city.</code>, haciendo que el código sea más claro y mantenible.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

📜 En definitiva, la desestructuración hace el código más limpio y evita repetir accesos como objeto.propiedad. Es una técnica esencial en JavaScript moderno. 




&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


![desustructuración2](https://github.com/user-attachments/assets/d3207c5b-49fb-4c19-9bfc-12d956d275fc)


Para más información sobre la desestructuración de variables en JavaScript: https://www.w3schools.com/js/js_destructuring.asp

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué hace el operador de extensión en JS?









https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 
# ¿Qué es la programación orientada a objetos?






&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué es una promesa en JS?




















&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 
# ¿Qué hacen async y await por nosotros?



