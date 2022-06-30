Archivo: src/store/index.js

Creamos el store 

```js
import { createStore } from 'vuex'

export default createStore({
    state: {
        count: 1
    }
})
```

Archivo: src/main.js

Se importa el store y se le indica a la app que lo use

```js
import { createApp } from 'vue'
import store from './store';
import App from './App.vue'

import router from './router/router';

createApp(App)
    .use( router )
    .use( store )
    .mount('#app')
```

### mapState

[Leer el State - mapState](https://github.com/Tylung/vue-apuntes/wiki/Leer-el-State)

### Mutations

[Mutations](https://github.com/Tylung/vue-apuntes/wiki/Mutations)

### Actions

[Actions](https://github.com/Tylung/vue-apuntes/wiki/Actions)