La opción defineAsyncComponent, lo que hace es crear un componente que se va a cargar solo cuando sea necesario, básicamente lo mismo que el lazyLoad

Archivo: 

```vue
<template>
  <NavBar />
  <img alt="Vue logo" src="./assets/logo.png">
  <router-view />
</template>

<script>
import { defineAsyncComponent } from 'vue'
export default {
  name: 'App',
  components: {
    NavBar:  defineAsyncComponent(() => import(/* webpackChunkName: "NavBar"*/ '@/modules/shared/components/NavBar.vue') )
  }
}
</script>
```



