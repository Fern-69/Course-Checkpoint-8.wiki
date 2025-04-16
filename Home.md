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
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
 
# ¿Qué es una función de flecha?




























&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué es la deconstrucción de variables?









&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
_________________________________________________________________________________________________________________________________________________________

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# ¿Qué hace el operador de extensión en JS?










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



