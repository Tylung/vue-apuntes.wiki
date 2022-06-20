## Para importar un componente hay que tener en cuanta 3 cosas:

### 1. Colocar el componente en el Template del `App.vue`

```html
<template>

  <Indecision />

</template>
```

### 2. Importar el archivo del componente en `App.vue`

```html
<script>
import Indecision from './components/Indecision.vue'
</script>
```

### 3. Colocar el componente en el export default de `App.vue`

```html
<script>
export default {
   name: 'App',
   components: {
    // Counter,
    Indecision,
   }
}
</script>
```

Y ya se puede trabajar con el componente! 🎉 