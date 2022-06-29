## Configuración del Vue Router

1. Se descarga el paquete de vue-router

[npm](https://router.vuejs.org/installation.html#npm)

```
npm install vue-router@4
```

[yarn](https://router.vuejs.org/installation.html#yarn)

```
yarn add vue-router@4
```

2. Se definen las rutas de mi app

Archivo: src/router/router.js

```js
import { createRouter, createWebHashHistory } from 'vue-router';

import AboutPage from '@/modules/pokemon/pages/AboutPage';
import ListPage from '@/modules/pokemon/pages/ListPage';
import PokemonPage from '@/modules/pokemon/pages/PokemonPage';

const routes = [
    { path: '/', component: ListPage },
    { path: '/about', component: AboutPage },
    { path: '/id', component: PokemonPage },
  ]

const router = createRouter({
    history: createWebHashHistory(),
    routes, 
})


export default router 
```



