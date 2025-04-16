---
title: "M2C8 JavaScript Assignment"
description: Course CheckPoint 8  FULL STACK
author: J. fernando Garrido
ms.date:  04/15/2025
---
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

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












 


# ¿Cuáles son las diferencias entre const, let y var?

# ¿Qué es una función de flecha?

# ¿Qué es la deconstrucción de variables?

# ¿Qué hace el operador de extensión en JS?

# ¿Qué es la programación orientada a objetos?

# ¿Qué es una promesa en JS?

# ¿Qué hacen async y await por nosotros?



