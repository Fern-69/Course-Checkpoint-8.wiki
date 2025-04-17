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

nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Una **función de flecha** (*arrow function*) es una forma simplificada de escribir funciones, introducida en ES6 (2015). Tiene diferencias clave con las funciones tradicionales, especialmente en su sintaxis y comportamiento con <code>this</code>.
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
![images3](https://github.com/user-attachments/assets/d4d9c13c-9019-41a7-b5a7-3709f84808d6)
 Para más información sobre las **funciones de flecha** en JavaScript:  https://www.w3schools.com/Js/js_arrow_function.asp

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué es la deconstrucción de variables?






&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

Para más información sobre la deconstrucción de variables en JavaScript:https://www.w3schools.com/Js/js_arrow_function.asp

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



