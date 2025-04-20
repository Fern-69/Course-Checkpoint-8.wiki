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

## 1. <ins>Bucles tradicionales</ins>:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  - ***`for`***: &nbsp;&nbsp;&nbsp;Uso clásico con contador.

        for (let i = 0; i < 5; i++) {
          console.log(i);
        }
        // Salida: 1, 2, 3, 4, 5

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

  - ***`while`***:&nbsp;&nbsp;&nbsp; Se ejecuta **mientras** se cumpla una condición.

        let i = 0;
        while (i < 5) {
          console.log(i);
          i++;
        }
        // Salida: 1, 2, 3, 4, 5

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

  - ***`do...while`***: &nbsp;&nbsp;&nbsp;Similar a ***while***, pero siempre se ejecuta al menos una vez.

        let numero;
        do {
           numero = Math.floor(Math.random() * 10);
           console.log(`Número generado: ${numero}`);
        } while (numero !== 7);

        console.log("¡Finalmente salió un 7!");
        // Salida: 
           Número generado: 8
           Número generado: 9
           Número generado: 5
           Número generado: 0
           Número generado: 7
          ¡Finalmente salió un 7!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## 2. <ins>Bucles para iterar sobre estructuras de datos</ins>:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
- ***`for...of`***: &nbsp;&nbsp;&nbsp;Itera sobre valores de arrays, strings, etc.

        const miLista = ["a", "b", "c"];
        for (const valor of miLista) {
           console.log(valor); 
        }
        // Salida: a&nbsp;&nbsp;&nbsp;&nbsp; b&nbsp;&nbsp;&nbsp;&nbsp; c
  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

- ***`for...in`***:&nbsp; Diseñado específicamente para iterar sobre las propiedades enumerables de un objeto. A diferencia de otros bucles, no está pensado para arrays , sino para objetos clave-valor.

        const obj = { a: 1, b: 2 };
        for (const clave in obj) {
           console.log(clave);
        }
        // Salida: a&nbsp;&nbsp;&nbsp;&nbsp; b


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
- ***`Array.forEach()`***:&nbsp; Método específico para arrays.

         [1, 2, 3].forEach((valor) => {
            console.log(valor); 
         });
        }
        // Salida: 1, 2, 3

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

![constantes3](https://github.com/user-attachments/assets/85565a45-447c-4625-94f5-86c3bcdc9edf)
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

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Una **función de flecha** <code>**=>**</code> (**arrow function**) es una forma simplificada de escribir funciones. Tiene diferencias clave con las funciones tradicionales, especialmente en su sintaxis y comportamiento con <code>this.</code>.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## <ins>Su sintaxis básica es</ins>:

      const suma = (a, b) => a + b;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Escrita como función tradicional:

       function suma(a, b) {
           return a + b;
       }
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## <ins>Características principales</ins>:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

- Su sintaxis es más concisa; si tiene un solo parámetro, los paréntesis son opcionales:

       const duplicar = x => x * 2;
       console.log(duplicar(4));

       //Salida: 8

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Escrita como función tradicional:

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

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Escrita como función tradicional:

        function saludos() {
            return "Adiós";
        }
        console.log(saludos());

        //Salida: Adiós

- Retorno implícito: Permite omitir la palabra clave <code>return</code> y las llaves <code>{}</code> cuando la función consiste en una sola expresión. 

       const cubo = n => n ** 3;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Escrita como función tradicional:

        function cubos(n) {
            return n ** 3;
        }

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

- Las **arrow functions** no tienen su propio <code>this.</code>. En su lugar, heredan el valor de <code>this.</code> del contexto léxico (el ámbito donde fueron definidas). Esto es diferente a las funciones tradicionales, que sí tienen su propio <code>this.</code>.

   * En este caso, <code>this.</code> no es <code>persona</code>, sino el ámbito **global**.

         const persona = {
             nombre: "Ana",
             saludar: () => {
             console.log(this.nombre); 
             }
         };
         persona.saludar();

         //Salida: undefined 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

   * En este caso, Arrow function hereda el <code>this.</code> de "listarMiembros" (que es el objeto equipo, <code>this.</code> = <code>equipo</code>)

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

         //Salida: Ana - Los Titanes
                   Luis - Los Titanes
                   Carlos - Los Titanes

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

   * En funciones tradicionales, <code>this.</code> depende de cómo se llama la función. Si es un método de un objeto, <code>this.</code> es el **objeto**.
  
         const persona = {
             nombre: "Ana",
             saludar: function() {
                 console.log(this.nombre); 
             }
         };
         persona.saludar();
          
   &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;La ejecución de de este código nos da Ana, porque en este caso, <code>this.</code> = <code>persona</code>.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;La función tradicional pierde el <code>this.</code> (<code>this.</code> = *undefined*) <code>this.nombre</code> = *undefined*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

📜 En conclusión, usar **arrow functions** cuando haga falta que <code>this.</code> sea el del contexto exterior; y funciones tradicionales para métodos o casos donde necesites controlar <code>this.</code> . 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![images3](https://github.com/user-attachments/assets/d4d9c13c-9019-41a7-b5a7-3709f84808d6) Para más información sobre las **funciones de flecha** en JavaScript:  https://www.w3schools.com/Js/js_arrow_function.asp

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué es la deconstrucción (desestructuración) de variables?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; La desestructuración (Destructuring) es una sintaxis de JavaScript que permite extraer valores de arrays o propiedades de objetos y asignarlos a variables de manera más concisa y legible.
>"Desestructuración" frente a "Deconstrucción" en JavaScript: el término correcto y oficial en JavaScript es <ins>"desestructuración"</ins> (En inglés se usa destructuring, y la traducción directa es desestructuración)."Desestructuración" es el término estándar en la documentación de JavaScript (MDN, ECMAScript)."Deconstrucción" es una traducción poco común y puede generar confusión, ya que en programación no se usa formalmente.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## 1. <ins>Desestructuración de Arrays</ins>: 
Extrae elementos de un array en orden.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Ejemplo básico:

    const numeros = [1, 2, 3];

    const [a, b, c] = numeros;

    console.log(a); 
    console.log(b); 
    console.log(c); 
    //Salida: 1 / 2 / 3

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Omitir elementos (usando comas):

    const [primero, , tercero] = [1, 2, 3];
    console.log(primero); 
    console.log(tercero); 
    //Salida: 1 / 3

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Valores por defecto:

    const [x = 10, y = 20] = [5];
    console.log(x); 
    console.log(y); 
    //Salida: 5 (se asigna el valor proporcionado)
              20 (valor por defecto)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Intercambiar variables (swap):

    let a = 1;
    let b = 2;

    [a, b] = [b, a];
    console.log(a);
    console.log(b);
    //Salida: 2 / 1 (Se realiza un intercambio sin variable temporal)

## 2. <ins>Desestructuración de Objetos</ins>: 
Extrae propiedades de un objeto por nombre (no por posición).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Ejemplo básico:

    const persona = { nombre: "Ana", edad: 25 };

    // Desestructuración
    const { nombre, edad } = persona;

    console.log(nombre); 
    console.log(edad);
    //Salida: Ana / 25 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Renombrar variables:

    const persona = { nombre: "Ana", edad: 25 };

    const { nombre: nombreCompleto, edad: años } = persona;
    console.log(nombreCompleto); 
    console.log(años);          
    //Salida: Ana / 25

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Valores por defecto:

    const { nombre, edad, pais = "Portugal" } = persona;
    console.log(pais); 
    //Salida: Portugal (valor por defecto)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Desestructuración anidada:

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

## 3. <ins>Desestructuración en Parámetros de Funciones</ins>: 
Útil para extraer propiedades de objetos pasados como argumentos.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Ejemplo:

    function mostrarUsuario({ nombre, edad }) {
      console.log(`${nombre} tiene ${edad} años`);
    }

    const user = { nombre: "Luisa", edad: 28 };
    mostrarUsuario(user);
    //Salida: Luisa tiene 28 años

## 4. <ins>Desestructuración de datos de estructuras complejas</ins>: 
mMy útil para organizar y extraer datos de estructuras complejas (como respuestas de APIs, JSON, props en frameworks como React, etc.), haciendo que el código sea más legible y fácil de manejar.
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

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Sin desestructuración, nos produce un código verboso (*código que es innecesariamente largo, repetitivo o detallado, haciendo que sea más difícil de leer, mantener y entender de lo que debería ser)*:

    fetch('https://api.example.com/user/1')
      .then(response => response.json())
      .then(data => {
        const name = data.name;
        const email = data.email;
        const city = data.address.city;
        console.log(`${name} vive en ${city}`); 
      });
      //Salida: Juan Pérez vive en Madrid

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Con desestructuración (código limpio):

    fetch('https://api.example.com/user/1')
      .then(response => response.json())
      .then(({ name, email, address: { city }, posts }) => {
        console.log(`${name} vive en ${city}`); 
        console.log(posts); // ["Post 1", "Post 2"]
      });
      //Salida: Juan Pérez vive en Madrid
     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Se extrae *name*, *email*, *city* y *posts* en una sola línea, evitando repetir <code>data.address.city.</code>, haciendo que el código sea más claro y mantenible.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

📜 En definitiva, la desestructuración hace el código más limpio y evita repetir accesos como objeto.propiedad. Es una técnica esencial en JavaScript moderno. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

![desustructuración2](https://github.com/user-attachments/assets/d3207c5b-49fb-4c19-9bfc-12d956d275fc)

Para más información sobre la desestructuración de variables en JavaScript: https://www.w3schools.com/js/js_destructuring.asp

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué hace el operador de extensión en JS?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;El **operador de extensión** (*spread operator*), representado por tres puntos <code>(...)</code>, es una sintaxis de JavaScript que permite "expandir" o "descomponer" elementos iterables (como *arrays*, *objetos*, *strings*, etc.) en situaciones donde se esperan múltiples elementos individuales.

El **operador de extensión**, copia *arrays/objetos* sin modificar el original (evita mutaciones), combina estructuras de datos de forma limpia, pasa elementos iterables como argumentos en funciones, convierte *strings* en *arrays* de caracteres.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## 1. <ins>Copia de un array</ins>

        const original = [1, 2, 3];
        const copia = [...original];

        console.log(copia); 
        original.push(4);   
        console.log(original);
        //Salida *copia*: [1, 2, 3]
        //Salida *original*: [1, 2, 3, 4]

   Con <code>[...original]</code> se crea un nuevo array idéntico que no afecta a <code>original</code>. 
   <code>.push(4)</code> añade un nuevo elemnto (4) al original. En la salida vemos que <code>copia</code> es una copia de <code>original</code>, y 
   una vez que añadimos un nuevo elemento a <code>original</code>, este sí varía.

## 2. <ins>Concatenar arrays</ins>

        const arr1 = [1, 2];
        const arr2 = [3, 4];
        const combinado = [...arr1, ...arr2];
        //Salida: [1, 2, 3, 4]

## 3. <ins>Pasar elementos como argumentos a una función</ins>

        function sumar(a, b, c) {
          return a + b + c;
        }

        const numeros = [5, 10, 15];
        console.log(sumar(...numeros)); // 
        //Salida: 30 

   Con <code>sumar(...numeros)</code> la función suma todos los elementos como argumentos.

## 4. <ins>Copiar y combinar objetos</ins>

        const usuario = { nombre: "Ana", edad: 25 };
        const detalles = { pais: "México", ...usuario };

        console.log(detalles); 
        //Salida: { pais: "México", nombre: "Ana", edad: 25 }

  Combina los elementos de <code>detalles</code> con los de <code>usuario</code> y los añade a <code>detalles</code>.

## 5. <ins>Convertir un string en array</ins>

        const saludo = "Hola";
        const letras = [...saludo];
        console.log(letras); 
        //Salida: ["H", "o", "l", "a"]

   Itera sobre <code>saludo</code

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


|**Caso de Uso** | **Descripción** | **Ejemplo**|
|----------- |-------------|--------|
|Copiar arrays | Crea una copia superficial de un array. | const copia = [...original];|
|Concatenar arrays | Combina múltiples arrays en uno nuevo. | const combinado = [...arr1, ...arr2];|
|Pasar argumentos | Convierte un array en argumentos individuales de una función. | funcion(...arrayArgs);|
|Copiar objetos | Crea una copia superficial de un objeto (desde ES2018). | const copiaObj = {...original};|
|Fusionar objetos | Combina propiedades de múltiples objetos (propiedades repetidas se sobrescriben). | const merged = {...obj1, ...obj2};|
|Strings a arrays | Convierte un string en un array de caracteres. | const chars = [...'Hola']; → ['H', 'o', 'l', 'a']|
|NodeList a array | Transforma una NodeList (como document.querySelectorAll) en un array. | const nodesArray = [...document.querySelectorAll('div')];|
|Valores iterables | Funciona con cualquier iterable (Map, Set, etc.). | const arrayFromSet = [...new Set([1, 2, 2])]; → [1, 2]|

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

📜 El **operador de extensión** (...) es una herramienta poderosa y concisa para manipular datos en JavaScript, mejorando la legibilidad y evitando código repetitivo. Podemos utilizarlo para clonar arrays/objetos sin mutar el original, unir múltiples arrays/objetos en uno solo, pasar arrays como argumentos en funciones.Convertir iterables a arrays.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

![operador_extensión2](https://github.com/user-attachments/assets/3472e6d5-fc42-457b-bcc7-683fc3831f33)

Para más información sobre el operador de extensión en JavaScript:  https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 
# ¿Qué es la programación orientada a objetos?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;La **Programación Orientada a Objetos** **(POO)** es un estilo de programación que organiza el código en "objetos" que representan cosas del mundo real. Cada objeto tiene: ***Propiedades*** (datos y atributos, como nombre o color), y ***métodos*** (acciones y comportamientos , como caminar o guardar datos).Su objetivo es organizar el código de manera más modular, reutilizable y escalable.
Un gato puede ser un objeto con propiedades (nombre: "Félix", color: "blanco", edad: 2), y con métodos: maullar(), dormir(), comer().

    // Objeto "gato"
    const gato = {
          // Propiedades (datos)
          nombre: "Félix",
          color: "blanco",
          edad: 2,

    // Métodos (acciones)
      maullar() {
          console.log("¡Miau!");
      },
      comer(comida) {
          console.log(`${this.nombre} está comiendo ${comida}`);
      }
    };

    // Usamos el objeto:
    console.log(gato.nombre); 
    gato.maullar(); 
    gato.comer("pescado"); 
    //Salida: Félix
              ¡Miau!
              Félix está comiendo pescado
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Las clases en JavaScript: 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Las clases en JavaScript son ***plantillas*** para crear objetos con propiedades y métodos similares. Son una forma más clara y organizada de trabajar con la **programación orientada a objetos (POO)**.
Por ejemplo, si queremos crear muchos perro (objetos), usamos una <code>class</code> (plantilla):

     class Perro {
     // Constructor (inicializa el objeto con unas propiedades que serán iguales para todos)
       constructor(nombre, color, edad) {
           this.nombre = nombre;
           this.color = color;
           this.edad = edad;
       }

     // Métodos (Se les otorga unos métodos a los objetos creados que comparten entre ellos)
       ladrar() {
           console.log("¡Guau!");
       }
     }

     // Creamos instancias (objetos) de la clase "Perro"
     const perro1 = new Perro("Thor", "marrón", 2);
     const perro2 = new Perro("Max", "blanco", 1);
     const perro3 = new Perro("Rocky", "negro", 3);

     perro1.ladrar(); // "¡Guau!"
     console.log(perro1); 
     console.log(perro2); 
     console.log(perro3); 
     //Salida: { nombre: 'Thor', color: 'marrón', edad: 2 }
               { nombre: 'Max', color: 'blanco', edad: 1 }
               { nombre: 'Rocky', color: 'negro', edad: 3 }


 Partes de la **Clase** ***Perro*** del ejemplo:
  - <code>Constructor()</code>: Función especial que se ejecuta al crear un objeto, e inicializa las propiedades.
  - Propiedades: Variables asociadas a los objetos (por ejemplo, <code>this.nombre</code>).
  - Métodos: Funciones del objeto (ej: <code>saludar()</code>).
  - Instancias (objetos) de la clase (Perro):  <code>const perro1 = new Perro("Thor", "marrón", 2);</code> 
    - <code>new Perro(...)</code> Crea un nuevo objeto vacío {}.
    - Ejecuta el constructor con los argumentos que se le han pasado ("Thor", "marrón", etc.).
    - Retorna el objeto creado (que se guarda en <code>perro1</code>, <code>perro2</code>, etc.).
Como resultado, cada instancia (<code>perro1</code>, <code>perro2</code>...) es un objeto independiente con sus propias propiedades y métodos compartidos:

>Instanciar = Crear un objeto a partir de una clase.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Características de las Clases en JavaScript
  ### 1. <ins>**Encapsulación**</ins>: 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Es la agrupación de datos y funciones en un componente, como una clase, y el control de su acceso. Esto permite ocultar los detalles internos de un objeto y exponer solo lo que es necesario para el resto del sistema.
  JavaScript Usa <code>#</code> para propiedades/métodos privados.

    class CuentaBancaria {
        #saldo;  // Propiedad privada (declarada aquí)

        constructor(saldoInicial) {
            this.#saldo = saldoInicial; //Inicialización en el constructor
        }

        // Método público para leer el saldo
        getSaldo() {
            return this.#saldo;
        }
    }

    const cuenta = new CuentaBancaria(100);
    console.log(cuenta.getSaldo()); // 100. Vía método puúblico
    // console.log(cuenta.#saldo);

 **\*SyntaxError: Private field '#saldo' must be declared in an enclosing class*\**. ¡Error! No se puede acceder directamente.

 Basta con declarar <code>#saldo</code> al inicio de la clase (sin asignarle valor todavía), para indicarle a JavaScript que "Esta propiedad es privada y 
 solo se puede acceder desde dentro de la clase".
 Para leer o modificar <code>#saldo</code> desde fuera, necesitas métodos públicos como getSaldo().
 La **encapsulación** previene el acceso no autorizado, evitando errores inadvertidos al manipular datos. Controla cómo se accede y se modifica la 
 información.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

  ### 2. <ins>**Herencia**</ins>: 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Es un mecanismo que permite reutilizar código al transmitir características de una clase a otra. Esto facilita la creación de clases más organizadas y jerárquicas; Es como pasar características de padres (Clase Padre o Base) a hijos (Clase Hija o Heredera).
   Se usa <code>extends</code> para heredar y <code>super()</code> para llamar al constructor padre.

    class Vehiculo {
      constructor(marca, modelo, color) {
          this.marca = marca;
          this.modelo = modelo;
          this.color = color;
      }
      arrancar() {
          console.log("Motor en marcha");
      }
    }

  // Se define una clase ***<code>Vehiculo</code>*** que tiene tres atributos (<code>marca, modelo, color</code>), y un método (<code>arrancar()</code>)

    class Coche extends Vehiculo {  // Hereda de Vehiculo
      constructor (marca, modelo, color, km) {
          super(marca, modelo, color);  // Llama al constructor del padre (Vehiculo)
          this.km = km;
      }
      puertas() {
          console.log("Puertas abiertas");
      }
    }

 // Se define una clase ***Coche*** que tiene tres atributos **heredados** de la clase padre ***<code>Vehiculo</code>***; con un atributo propio (km), y un método propio (<code>puertas()</code>)

    const miCoche = new Coche("Seat", "Ibiza", "Rojo", 50000);

//Se instancia, se crea, un objeto (<code>miCoche</code>) con unos atributos y unos métodos (heredados y propios); y se le pasan unos valores a esos atributos.

    miCoche.arrancar();        // "Puertas abiertas" (método heredado de Vehículo)
    miCoche.puertas();         // "Motor en marcha" (método propio de Coche)
    console.log(miCoche);      // "Coche { marca: 'Seat', modelo: 'Ibiza', color: 'Rojo', km: 50000 }" (Atributos completos, heredados y propio)
    console.log(miCoche.km);   // 50000 (atributo propio de Coche)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

 ### 3. <ins>Polimorfismo</ins>: 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Significa "muchas formas") Es la capacidad de un objeto de comportarse de manera diferente según el contexto, es decir, según cómo se le use. Esto se logra mediante la sobrescritura de métodos (Una clase hija redefine un método de la clase padre), y con interfaces comunes (Distintas clases implementan métodos con el mismo nombre pero diferente comportamiento.
 🦆 ***"Duck Typing", "Si camina como un pato, nada como un pato y hace 'cuac' como un pato, entonces es un pato"***: No importa el tipo de objeto, sino que tenga los métodos o propiedades que necesitamos.

          class Pajaro {
            hacerSonido() {
              return "¡Pío pío!";
            }
          }

          class Telefono {
            hacerSonido() {
              return "¡Ring ring!";
            }
          }
          // Función que aplica Duck Typing
          function reproducirSonido(objeto) {
            if (objeto.hacerSonido && typeof objeto.hacerSonido === 'function') {
              console.log(objeto.hacerSonido());
            } else {
              console.log("Este objeto no hace sonidos.");
            }
          }
          // Instancias de las clases
          const miPajaro = new Pajaro();
          const miTelefono = new Telefono();
          // ¡Todas funcionan!
          reproducirSonido(miPajaro);    // "¡Pío pío!"
          reproducirSonido(miTelefono);  // "¡Ring ring!"
          reproducirSonido({});          // "Este objeto no hace sonidos."

   Mismo método, diferentes implementaciones. Cada clase (<code>Pajaro</code>, <code>Telefono</code>) tiene su propia implementación de 
   <code>.hacerSonido()</code>. Un mismo nombre de método (<code>hacerSonido</code>) produce resultados distintos según la clase.
   La función <code>reproducirSonido</code> es <ins>polimórfica</ins>. Acepta cualquier objeto que tenga el método <code>.hacerSonido()</code>, sin 
   importar su tipo.

El polimorfismo en este ejemplo de ***Duck Typing*** está presente en el hecho de que diferentes clases (objetos) responden al mismo método <code>hacerSonido()</code> de manera distinta, sin necesidad de herencia compartida. Es un polimorfismo basado en comportamiento en lugar de herencia clásica. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

 ### 4. <ins>Abstracción</ins>:
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Simplificar objetos complejos ocultando detalles innecesarios. Es un mecanismo que permite simplificar la interacción con objetos y clases, ocultando detalles complejos de implementación. Esto ayuda a reducir la complejidad del código y a aumentar la eficiencia del programa. 

        class Reproductor {
          #formato; // Declaración de propiedad privada (oculta detalles internos)

          constructor(formato) {
            this.#formato = formato; // Asignación interna del valor
          }

          reproducir() { // Método público (interfaz simplificada)
            this.#cargarArchivo();
            console.log(`Reproduciendo ${this.#formato}...`);
          }
          #cargarArchivo() { // Método privado (implementación oculta)
          console.log("Cargando archivo...");
          }
         }
         const mp3 = new Reproductor("MP3");
         mp3.reproducir(); 
         / "Cargando archivo..." → "Reproduciendo MP3..."
         // mp3.#formato; // Error: propiedad privada.
   
    **Abstracción**: El <code>#formato</code> es privado. Desde fuera, otros códigos no saben ni necesitan saber qué formato usa internamente el reproductor.
    **Abstracción**: El constructor recibe el <code>formato</code>, pero no expone cómo se almacena. El usuario de la clase solo proporciona el dato, no ve la implementación.
    **Abstracción**: El método <code>reproducir()</code> es la interfaz pública. Quien use la clase solo ve esto. Oculta los pasos internos (como <code>#cargarArchivo()</code>) y muestra un mensaje simple ("Reproduciendo...").
    **Abstracción**: El usuario no sabe que <code>#cargarArchivo()</code> existe. Es un detalle técnico interno. Si luego se cambia cómo se carga el archivo, el código que usa <code>reproducir()</code> no se entera.
    **Abstracción**: Solo vemos <code>reproducir()</code>. No necesitamos saber que internamente se llama a <code>#cargarArchivo()</code> o que el formato se guarda en <code>#formato</code>.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

📜 En conclusión, JavaScript organiza el código en objetos (con propiedades y métodos) para modelar entidades del mundo real. Aunque JavaScript usa prototipos (no clases tradicionales), desde (actualización ES6) 2015 tiene sintaxis similar a otros lenguajes (como class, extends). Es esencial entender prototipos, class, herencia y encapsulación para escribir código limpio y escalable.

![objetos](https://github.com/user-attachments/assets/da9bc3d3-7c4c-4a61-9d49-a88f92896935) Para más información sobre la programación orientada a objetos (POO) en JavaScript: https://www.w3schools.com/js/js_objects.asp

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué es una promesa en JS?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Una **Promesa** (*Promise*) en JavaScript es un objeto que representa la finalización (éxito o fracaso) de una operación asíncrona y su resultado. Es la forma moderna de manejar <ins>operaciones asíncronas</ins> (como llamadas a APIs, lectura de archivos, etc.) de manera más limpia y legible que los callbacks tradicionales.

Una Promesa puede tener 3 estados posibles:
- **pending** (pendiente): Estado inicial (la operación no ha terminado).
- **fulfilled** (cumplida): La operación se completó con éxito.
- **rejected** (rechazada): La operación falló.

## La Sintaxis Básica de una **Promesa**:

    const miPromesa = new Promise((resolve, reject) => {
      // Lógica asíncrona (ej: llamada a API, setTimeout, etc.)
      const exito = true; // Simulamos si la operación tuvo éxito

      if (exito) {
        resolve("¡Operación exitosa!"); // La promesa se cumple
      } else {
        reject("Algo salió mal"); // La promesa se rechaza
      }
    });

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
## Métodos <code>.then()</code> y <code>.catch()</code> en una **Promesa**
las Promesas se procesan sus resultados usando los métodos <code>.then()</code> y <code>.catch()</code>. Estos métodos permiten manejar el éxito (*resolve*) o el fracaso (*reject*) de una operación asíncrona.

    miPromesa
      .then((resultado) => {
        console.log(resultado); // "¡Operación exitosa!"
      })
      .catch((error) => {
        console.error(error); // "Algo salió mal" (si reject fue llamado)
      });

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

Como ejemplo práctico simulamos una llamada a API:

    function fetchData() {
      return new Promise((resolve, reject) => {
        setTimeout(() => {
          const datos = { id: 1, nombre: "Ejemplo" };
          resolve(datos); // Simula una respuesta exitosa después de 2 segundos
          // reject("Error 404"); // Para simular un error
        }, 2000);
      });
    }

    fetchData()
      .then((datos) => console.log("Datos recibidos:", datos))
      .catch((error) => console.log("Error:", error));

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

Con el método <code>.then()</code>. se pueden concatenar múltiples operaciones:

           / Primero define la función procesarDatos
        function procesarDatos(datos) {
          //Aquí va tu lógica para procesar los datos
          console.log("Procesando datos..."); //Salida: Procesando datos...
          return datos; // Devuelve los datos procesados
        }

        function fetchData() {
          // Simulación de una función que obtiene datos
          return Promise.resolve({id: 4, nombre: "Operario"});
        }
  
        function guardarDatos(datos) {
          // Lógica para guardar los datos
          console.log("Guardando datos:", datos); // Salida: Guardando datos: { id: 4, nombre: 'Operario' }
          return Promise.resolve(); 
        }

        fetchData()
       .then((datos) => procesarDatos(datos))
       .then((datosProcesados) => guardarDatos(datosProcesados))
       .catch((error) => console.error(error));

Manejo centralizado de errores: Un solo <code>.catch()</code> para múltiples <code>.then()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Palabras clave ***async/await*** alternativas a la promesa:
Se pueden usar ***async/await*** para trabajar con promesas de forma más secuencial:

    async function obtenerDatos() {
      try {
        const datos = await fetchData(); // Espera a que la promesa se resuelva
        console.log("Datos:", datos);
      } catch (error) {
        console.error("Error:", error);
      }
    }

    obtenerDatos();

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Métodos Útiles de Promesas: <code>Promise.all()</code> y <code>Promise.race()</code>

<code>Promise.all()</code> ejecuta múltiples promesas en paralelo y espera a que todas se resuelvan.

    Promise.all([promesa1, promesa2, promesa3]).then((resultados) => {
      console.log(resultados); // Array con los resultados
    });

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

<code>Promise.race()</code> es una función que recibe un array de promesas y devuelve una nueva promesa que se resuelve o rechaza tan pronto como la primera promesa del array se resuelva o rechace. Es útil para escenarios donde quieres responder a la primera tarea asíncrona que termine, sin importar si fue exitosa o fallida.

    // Promesa 1: Resuelve después de 1 segundo
    const promesa1 = new Promise((resolve) => {
      setTimeout(() => resolve("¡Promesa 1 ganó!"), 1000);
    });

    // Promesa 2: Resuelve después de 2 segundos
    const promesa2 = new Promise((resolve) => {
      setTimeout(() => resolve("¡Promesa 2 ganó!"), 2000);
    });

    // Promesa 3: Rechaza después de 0.5 segundos
    const promesa3 = new Promise((_, reject) => {
      setTimeout(() => reject("¡Promesa 3 falló!"), 500);
    });

    // Carrera: Gana la que termine primero (en este caso, promesa3)
    Promise.race([promesa1, promesa2, promesa3])
      .then((resultado) => {
        console.log("Ganador:", resultado); // Nunca se ejecuta (porque promesa3 rechaza)
      })
      .catch((error) => {
        console.error("Error:", error); // "Error: ¡Promesa 3 falló!" (la más rápida)
      });

    // Salida: Error: ¡Promesa 3 falló!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

📜 Como conclusión, una Promesa en JavaScript es un objeto utilizado para manejar operaciones asíncronas, siendo una alternativa moderna a los callbacks. También es la base para su alternativa con ***async/await***.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;



![promesa](https://github.com/user-attachments/assets/9f205734-882c-44a7-be94-8c4f7e76554a) Para más información sobre la programación orientada a objetos (POO) en JavaScript: https://www.w3schools.com/js/js_promise.asp

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 
# ¿Qué hacen async y await por nosotros?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

***async y await*** son características clave para manejar operaciones asíncronas (como llamadas a APIs, lectura de archivos, tiempos de espera, etc.) de manera más clara y legible, simplificando el uso de promesas (*Promise*).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## 1. ***async***: Declara una función asíncrona.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Convierte una función en una función asíncrona, que siempre devuelve una *Promise*. Permite usar ***await*** dentro de ella.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## 2. await: Pausa la ejecución hasta que una promesa se resuelva.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Detiene la ejecución de la función <code>async</code>< hasta que la *Promise* se cumpla (o falle). Solo funciona dentro de funciones <code>async</code>. Evita el anidamiento excesivo de <code>.then()</code> y <ode>.catch()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

      async function cargarUsuario() {
        const respuesta = await fetch("https://api.ejemplo.com/usuario"); // await espera a que fetch termine
        const usuario = await respuesta.json(); // await Espera a convertir la respuesta en JSON
        console.log(usuario);
        return usuario;
      }

**<code>await>/code>** no bloquea el hilo principal, solo pausa la función <code>async</code>, no toda la aplicación.
**<code>await>/code>** no se puede usar en funciones normales, requiere una función <code>async>/code>
**<code>await>/code>** solo funciona con promesas. Si la usamos con algo que no sea una *Promise*, lo convertirá en una promesa resuelta.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

Comparación de uso con Promesas:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

<ins>Con <code>.then()</code></ins>:

      function cargarDatos() {
        fetch("https://api.ejemplo.com/datos")
          .then(respuesta => respuesta.json())
          .then(datos => console.log(datos))
          .catch(error => console.error(error));
      }

<insCon <code>async</code>/<code>await</code></ins>:

      async function cargarDatos() {
        try {
          const respuesta = await fetch("https://api.ejemplo.com/datos");
          const datos = await respuesta.json();
          console.log(datos);
         } catch (error) {
           console.error(error);
          }
      }
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

📜 ***async y await*** hacen más sencillo y legible el código. declara funciones asíncronas (que retornan promesas); combinados se escribe código  asíncrono como si fuera síncrono, evitando callbacks anidados.
<code>await</code> pausa la ejecución hasta que una promesa se resuelva (éxito o error), por lo que no es necesario especificar un tiempo de espera manualmente.
Se pueden usa siempre que trabajemos con operaciones asíncronas: APIs, bases de datos, archivos, timers.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

![esperar](https://github.com/user-attachments/assets/a6bcb02d-62e5-4765-a0ef-5537ed89b494)


Para más información sobre async y await en JavaScript: https://www.w3schools.com/js/js_async.asp

