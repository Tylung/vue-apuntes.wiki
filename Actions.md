Las actions son como metodos que pueden ser asíncronos, disparan un commit de una mutation

* Dispatch action
* Commit mutation

Archivo: src/store/index.js



```js
import getRandomInt from '../helpers/getRandomInt'

export default createStore({

    state: {
        count: 1,
        lastMutation: 'none'
        lastMutation: 'none',
        isLoading: false,
        lastRandomInt: 0
    },

    mutations: {
@@ -17,6 +19,18 @@ export default createStore({
        incrementBy( state, val) {
            state.count += val
            state.lastMutation = 'íncrementBy'
            state.lastRandomInt = val
        },

    },

    actions: {
        async incrementRandomInt( context ) {

            const randomInt = await getRandomInt()

            context.commit('incrementBy', randomInt )

        }
    }
})
```

