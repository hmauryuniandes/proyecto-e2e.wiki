# Cypress  vs  Kraken

## Kraken 
### Pros
* Permite probar varios escenarios a la vez con múltiples usuarios.
* Permite escribir pruebas para diferentes dispositivos Android y Web.
* El uso del lenguaje natural ayuda a crear escenarios más fáciles de entender para todos los stakeholders.
* El patrón Given-When-Then simplifica la definición de pasos.
* Es fácil de ejecutar
* Es fácil para escribir escenarios, solo se necesitan conocimientos previos de patrones y Cucumber. 

### Contras:
* La documentación escasa.
* La versión que estamos usando no permite definir varios features de pruebas.
* La versión que estamos usando no permite definir diferentes archivos para los steps. 
* Ejecutar todos los escenarios al tiempo demanda muchos recursos de cómputo. 

## Cypress

### Pros: 
* Cuanta con una buena documentación y foros para resolver los posibles issues. 
* La herramienta facilita la ejecución y detección de errores. 
* Tiene un buen rendimiento y no demanda muchos recursos de máquina.
* Permite usar una interfaz gráfica para ejecutar las pruebas
* Se pueden editar las pruebas en tiempo real durante la ejecución.

### Contras: 
* Encontramos errores con las cookies durante la ejecución de las pruebas.
* En la versión free existe una limitación en el número de ejecuciones de pruebas igual a 100.
* Es más estricto con el uso de selectores para encontrar elementos de la aplicación.
* La curva de aprendizaje es mayor al ser una herramienta de uso general.
* limitaciones en la versión free como generación de reportes y guardado en la nube.

## Conclusión 
Luego del proceso de creación de las prueba usando las dos herramientas anteriormente mencionadas podemos concluir que: las API de automatización como Cypress requieren más conocimientos técnicos y experiencia en Javascript, por el contrario hemos notado que Kraken es más fácil de entender y usar, aunque es claro que Kraken es una herramienta que aún se encuentra en desarrollo y presenta unos errores en uso y rendimiento que imposibilitan la creación de varios features de pruebas en diferentes archivos. Por tanto, podemos decir que Cypress se puede usar en forma general y no solo para pruebas e2e, siendo una API poderosa que ofrece muchas herramientas como la interfaz gráfica que ayuda al usuario no solo para la ejecución de prueba sino además en la generación y gestión de los reportes. Respecto a Kraken podemos decir que vemos un potencial alto en la herramienta incluso con las limitaciones actuales y creemos que podría ser útil para un grupo con poca experiencia en automatización de pruebas de sistema.


