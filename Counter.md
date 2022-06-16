# Counter.vue

Este componente tiene la funcionalidad de servir como contador, tiene 2 botones, uno para incrementar el numero y otro para decrementarlo

```vue
<button v-on:click="increase"> +1 </button>
<button @click="decrease"> -1 </button>
```

Tiene 2 propiedades reactivas el `title` y el `start`

```js
props: {
        title: String,
        start: {
            type: Number,
            default: 100,
            // required: true
            validator( value ) {
                return value >= 0
            }
        }
    },
}
```
    