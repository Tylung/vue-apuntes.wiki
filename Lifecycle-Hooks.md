Cada instancia de componente de Vue pasa por una serie de pasos de inicialización cuando se crea; por ejemplo, necesita configurar la observación de datos, compilar la plantilla, montar la instancia en el DOM y actualizar el DOM cuando cambian los datos. En el camino, también ejecuta funciones llamadas lifecycle hooks, lo que brinda a los usuarios la oportunidad de agregar su propio código en etapas específicas.


1. beforeCreate()
    * Algo
2. created()
    * Algo
3. beforeMount()
    * Algo
4. mounted()
    * Algo
5. beforeUpdate()
    * Algo
6. updated()
    * Algo
7. activated()
    * Algo
8. deactivated()
    * Algo
9. beforeUnmount()
    * Algo
10. unmounted()
    * Algo
11. errorCaptured()
    * Algo
12. renderTracked()
    * Algo
13. renderTriggered()
    * Algo