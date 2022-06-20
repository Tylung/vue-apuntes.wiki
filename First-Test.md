## Example test 

Los tests son pequeños programas que se escriben para probar funcionalidades en nuestras aplicaciones y se realizan para verificar que el día de mañana funcionarán como esperamos

> Los archivos de tests en jest tienen por extensión .spec.js

La orden `describe( nombre, fn )` crea un bloque que agrupa varias pruebas relacionadas.

```js
describe('Example Component', () => {

  // hacer una evaluacion pequeña
  test( 'Debe de ser mayor a 10', () => {

    // Arreglar - Arrange
    let value = 10;

    // Estimulo
    value = value + 2

    // Assert - Observar el resultado

   expect( value ).toBeGreaterThan( 10 )
  })

})
```

En esta prueba se verifica si `value` es mayor a 10

Si falla la prueba y value es menor o igual a 10 dara error :fire:

Pero si value es mayor a 10 pasara el test :heavy_check_mark: 
