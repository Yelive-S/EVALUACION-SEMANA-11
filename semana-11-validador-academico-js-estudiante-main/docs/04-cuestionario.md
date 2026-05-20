# 04 - Cuestionario Semana 11

Responde el cuestionario en este mismo archivo. Algunas preguntas son de seleccion multiple y otras son abiertas.

## Preguntas de seleccion multiple

### 1. Que es un error de sintaxis en JavaScript?

A. Un error que ocurre cuando el codigo esta mal escrito.  
B. Un error que ocurre cuando el resultado no coincide con lo esperado, pero el programa corre.  
C. Un error de conexion a internet.  
D. Un error exclusivo de CSS.

Respuesta: A



### 2. Que herramienta del navegador permite revisar errores de JavaScript?

A. Historial.  
B. Consola.  
C. Marcadores.  
D. Descargas.

Respuesta: B



### 3. Que significa que `document.getElementById("btnEnviar")` devuelva `null`?

A. Que el boton tiene demasiados estilos.  
B. Que no existe un elemento con ese ID o no esta disponible en ese momento.  
C. Que JavaScript no permite botones.  
D. Que el navegador no soporta HTML.

Respuesta: B



### 4. Que hace `event.preventDefault()` en un formulario?

A. Evita que el formulario recargue o envie la pagina automaticamente.  
B. Borra todos los datos del navegador.  
C. Cierra la consola.  
D. Cambia el color del formulario.

Respuesta: A



### 5. Cual es una buena practica al depurar?

A. Cambiar muchas cosas al tiempo.  
B. Ignorar los mensajes de consola.  
C. Corregir una cosa, probar y documentar.  
D. Borrar todo el archivo.

Respuesta: C



### 6. Que estructura permite tomar decisiones?

A. `if`.  
B. `table`.  
C. `body`.  
D. `src`.

Respuesta: A



### 7. Que estructura permite recorrer varios registros?

A. `for`.  
B. `alert`.  
C. `placeholder`.  
D. `href`.

Respuesta: A



### 8. Que problema puede causar este codigo?

```js
let nota = document.getElementById("nota").value;
let suma = nota + 1;
```

A. Que `nota` se trate como texto y no como numero.  
B. Que el HTML se borre.  
C. Que el CSS no cargue.  
D. Ningun problema posible.

Respuesta: A



### 9. Que operador debe usarse para comparar igualdad estricta en JavaScript?

A. `=`  
B. `==`  
C. `===`  
D. `=>`

Respuesta: C



### 10. Que error hay en este fragmento?

```js
if (edad >= 18 {
  console.log("Mayor de edad");
}
```

A. Falta un parentesis de cierre.  
B. Falta una etiqueta HTML.  
C. Sobra la palabra edad.  
D. No se puede usar `if`.

Respuesta: A



## Preguntas abiertas

### 11. Explica con tus palabras que es depurar codigo.

Respuesta: Depurar codigo es revisar el programa para encontrar errores, entender por que no funciona bien y corregirlos paso a paso hasta que el resultado sea el esperado.



### 12. Cual es la diferencia entre un error de sintaxis y un error logico?

Respuesta: Un error de sintaxis ocurre cuando el codigo no sigue las reglas del lenguaje y no se puede ejecutar; un error logico ocurre cuando el codigo se ejecuta pero produce un resultado incorrecto porque la idea o la condicion es equivocada.



### 13. Por que es importante documentar los errores encontrados?

Respuesta: Es importante documentar errores para recordar que paso, como se arreglo y evitar repetir el mismo problema; tambien ayuda a explicar el proceso a otros y facilita mantener el codigo en el futuro.



### 14. Describe una prueba que realizaste para comprobar que el sistema funcionaba.

Respuesta: Probé enviar el formulario con campos vacíos o datos inválidos y verifiqué que aparecían mensajes de validación y que la página no se recargaba hasta que los datos eran correctos.



### 15. Que relacion tiene el control de flujos con la validacion de formularios?

Respuesta: El control de flujos usa estructuras como `if` para decidir si los datos son válidos, mostrar mensajes de error o continuar con el envío, por lo que es clave para aplicar validaciones en orden correcto.
