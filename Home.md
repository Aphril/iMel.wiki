## Documentación

**Índice**
- [Interfaz](https://github.com/Aphril/iMel/wiki/Home/_edit#interfaz)
- [Creando Una Composición](https://github.com/Aphril/iMel/wiki/Home/_edit#creando-una-composici%C3%B3n)
- [Editor](https://github.com/Aphril/iMel/wiki/Home/_edit#editor)
- [Instanciando Un Objeto](https://github.com/Aphril/iMel/wiki/Home/_edit#instanciando-un-objeto)
- [Usando La Cámara](https://github.com/Aphril/iMel/wiki/Home/_edit#usando-la-c%C3%A1mara)
- [Editando La Transformación De Un Objeto](https://github.com/Aphril/iMel/wiki/Home/_edit#editando-la-transformaci%C3%B3n-de-un-objeto)
- [Deshaciendo y Rehaciendo transformaciones](https://github.com/Aphril/iMel/wiki/Home/_edit#deshaciendo-y-rehaciendo-transformaciones)
- [Eliminando Objetos](https://github.com/Aphril/iMel/wiki/Home/_edit#eliminado-objetos)


* ### Interfaz.

La interfaz muestra una barra de navegación en la parte inferior de de la pantalla, con tres componentes: **Home - Build - Store**.

1. **Home:** Presenta un botón en la parte superior derecha, este activa una pantalla con contenido exclusivo que es proporcionado por Aphril. El botón situado en la parte inferior de la pantalla, sobre la barra de navegación, titulada "iMel", realiza una llamada a la compra de la suscripción para la aplicación.
 
>Nota: Actualmente la suscripción solo es una manera de colaborar con el desarrollo de la aplicación.

2. **Build:** Aquí puede encontrar un acceso al editor; al seleccionarlo, activará el panel donde usted podrá visualizar las composiciones que haya creado, puede navegar en él deslizándo el dedo hacía la izquierda de la pantalla.

>Nota: Si es la primera vez que inicia la aplicación, este solo mostrará una tarjeta con un símbolo **+**.

3. **Store:** En este apartado puede encontrar recursos gratuitos o de paga. La pantalla siempre mostrará un artículo exclusivo en la parte superior, notablemente más grande que los demás artículos.

* ### Creando Una composición.

>Nota: Para crear una composición es necesario descargar un paquete de recursos antes.

**Pasos para descargar el primer paquete de recursos:**

1. Diríjase a la tienda y seleccione el primer artículo, este abrirá un panel de información en el que encontrará un botón de descarga.
2. Toque el botón y espere unos segundos _(la velocidad de descarga dependerá de su conexión, usualmente la descargas rondan los 5mb)_, al terminar la descarga, el botón cambiará de color.

**Ahora ya puede crear su primera composición!**

En **Build -> Editor**, toque el botón con el símbolo " **+** ", cuando aparezca la ventana emergente ingrese un nombre para su composición _(Esto servirá para guardar todos los cambios de su composición hechos en el editor)_. Una vez ingresado el nombre, toque el botón con el símbolo " ✓ ", al hacerlo, se guardarán los datos y entrará al editor.

* ### Editor.

**Interfaz.** La interfaz del editor se divide en tres partes: **Jerarquía- Inventario - Inspector**.

1. **Jerarquía:** Situado en el lateral izquierdo de la pantalla, nuestra tres apartados:
- Una barra de búsqueda en el que puede filtrar los objetos por coincidencia de nombres. 
- Nombre del editor actual.
- La composición actual en el que se muestran los objetos instanciados en orden de cascada.

2. **Inventario:** Situado en la parte inferior central de la pantalla.

>Nota: Por defecto, al crear o iniciar una composición guardada, el inventario mostrará casilleros con cuadros blancos dentro.

Hay dos tipos de inventario: Acceso Rápido - Inventario General.

- **Acceso Rápido:** Cinco recuadros con bordes blancos.
- **Inventario General:** Conformado por cuatro cuadrados pequeños unidos, al lado derecho. Al tocarlo, activará el inventario que mostrará todos los recursos/objetos descargados, ordenados por una cuadrícula.

>Nota: Puede cerrar el inventario tocando nuevamente los cuatro cuadrados pequeños que uso para activarlo.

3. **Inspector:** Situado en el lateral derecho de la pantalla, al iniciar una nueva composición el inspector mostrará cuatro botones delimitados:

>Nota: Puede acceder a este apartado en cualquier momento pulsando "**MelCreations**" en la jerarquía o el botón de retroceso de su dispositivo móvil.

- **Settings**, Nombre del panel actual .
- **PostProcesing**, al pulsar el botón, guardará los objetos en su composición y lo llevará a la escena de renderizado.
- **Save**, al pulsar el botón, guardará los objetos instanciados en su composición.
- **Quit**, al pulsar el botón, se abrirá una ventana emergente en el que podrá confirmar si sale del editor o continua. Si confirma salir, los objetos en su composición serán guardados.

>Nota: Es probable que deba pulsar dos veces para realizar una acción.

**Modo Ejecución Del Inspector**.

>Puede entrar en el modo de ejecución del Inspector pulsando "Composition" en la visita de jerarquía. Éste cambiará de color a un tono azul claro.

Cuándo selecciona un objeto en su composición, el inspector cambiará a modo de ejecución, donde podrá visualizar y editar la transformación de su objeto seleccionado. Al realizarlo, el inspector mostrará el siguiente contenido:
- **Nombre del objeto seleccionado:**
Puede ayudarlo a identificar el objeto que seleccionó. Junto a él, aparecerá una etiqueta llamada "**GameObject**", el cual, identifica que el objeto seleccionado es un elemento de su composición.
- **Transform:** Se usa para almacenar la **Posición**, **Rotación** y **Escala** de su objeto. Cada tipo, tendrá anidado tres ejes: **X**, **Y**, **Z**.

>Nota: Visite **Editando La Transformación De Un Objeto** para conocer más sobre los ejes.

* ### Instanciando Un Objeto.

>Nota: Para instanciar un objeto primero debe seleccionarlos en la **Barra de acceso rápido** de su inventario.

Para seleccionar un objeto en la **barra de acceso rápido**, debe abrir su inventario general pulsando los cuatro cuadrados pequeños.
Una vez activado el inventario general, observará que la **barra de acceso rápido** tiene un recuadro tintado de color **verde**, el cual representa el objeto seleccionado actualmente y puede alterar su posición entre los demás espacios. Si usted pulsa sobre algún objeto de su lista, en el inventario general, este se colocará en el recuadro seleccionado.
Para instanciarlo dentro de su composición, pulse sobre el objeto en la barra de acceso rápido, al hacerlo, el recuadro tintado de color **verde**, se colocará sobre el objeto que pulso.

>Nota: Si no observa ningún objeto en su inventario general, es porque aún no ha descargado ningún paquete de recursos. Para conocer como se realiza esta acción, diríjase a **Creando Una Composición**.

* ### Usando La Cámara.

Cuando usted inicia el editor o la escena de Post-Processing, tendrá que realizar gestos para mover la cámara:
- **Movimiento 2D**. Significa que usted podrá alternar la posición de la cámara entre los ejes **X** y **Y**. Para ello, usted debe pulsar y deslizar el dedo por la pantalla hacia el lugar donde quiera desplazarse.
- **Zoom**. Para acercarse hacía algún objeto, basta con pulsar y deslizar dos dedos desde el centro de la pantalla hacia los laterales.
- **Rotación**. Para rotar la cámara, pulse los laterales de la pantalla y realice un gesto circular.

* ### Editando La Transformación De Un Objeto.

Al instanciar un objeto dentro de su composición, este aparecerá en la escena y obtendrá una referencia en la jerarquía, justo debajo de **Composition**.

>Nota: Puede ver todos los objetos instanciados en su composición en la jerarquía, pulsando el triángulo que se encuentra a la derecha de **Composition**, este desplegará una lista en forma de cascada con todos los objetos.

Para iniciar la transformación de los objetos siga los siguientes pasos:
1. **Inicia el modo de ejecución del inspector**. Solo basta con pulsar sobre el objeto instanciado en la escena, también puede seleccionarlo pulsando la referencia del objeto en la jerarquía. En ambos casos el panel de jerarquía resaltará su objeto con un color **azul claro** y actualizará el inspector, iniciando el modo de ejecución, con los valores actuales de la transformación de su objeto.
2. **Conoce la ejecución de los Gizmos**. Los Gizmos traen tres diferentes modos: **Mover**, **Rotar** y **Escalar**.

>Nota: Al seleccionar un objeto, éste presentará el modo **Mover** por defecto.

3. **Representación de los ejes**: Cada eje está representado por un color.

- **X**: Color Rojo.
- **Y**: Color Verde.
- **Z**: Color Azul.

>Nota: Al pulsar sobre un eje en la escena cambiará su color a un tono **Amarillo** y deshabilitará el movimiento de la cámara.

4. **Alternando entre modos**: Usted puede cambiar el modo de los gizmos en cualquier momento, para ello, encontrará una lista en la parte lateral derecha de la pantalla, junto al inspector.

- **World Or Local**. Representado por un icono **Global**. Alterna la orientación de los objetos.

>Nota: **World** siempre mantendrá los ejes conforme al espacio global y **Local** mantiene los ejes conforme a la rotación de su objeto.

- **Move**. Representado por un icono con **flechas apuntando hacía afuera**.
- **Rotate**. Representado por un icono de **flechas curvas**.
- **Scale**. Representado por un icono con **flechas apuntando hacia el centro**.

>Nota: Al pulsar cualquiera de los tres modos, su estado cambiará a **ejecución** y será representado por un tinte **celeste**.

5. **Moviendo Objetos**.

>Nota: Para mover un objeto seleccione el modo **Move**.

Hay dos maneras distintas de mover un objeto:
- Usando los gizmos visibles en la escena.
- Editando los valores en el inspector.
Para usar los **gizmos visibles en la escena**, pulse sobre cualquiera de los ejes _(Flechas de color)_ y arrastre hasta la posición que desea.

>Nota: Al pulsar sobre un eje, deshabilitará los demás y solo le permitirá mover el objeto en toda la trayectoria lineal.

Existe una opción para editar la posición de un objeto entre dos ejes al mismo tiempo, para ello, observará un pequeño cuadrado justo en el vértice que une dos ejes.

Para una mayor precisión **edite los valores en el inspector**, cada eje tiene un casillero al lado derecho y es donde usted puede ingresar el valor de la posición.

>NOTA: Para representar un valor negativo, ingrese **-** antes de escribir un valor.

6. **Rotando Objetos**.

>Nota: Para rotar un objeto seleccione el modo **Rotate**.

Hay dos maneras distintas de rotar un objeto:
- Usando los gizmos visibles en la escena.
- Editando los valores en el inspector.

Para usar los **gizmos visibles en la escena**, pulse sobre cualquiera de los ejes _(circunferencias de color)_ y arrastre hasta obtener la rotación que desea.

>Nota: Al pulsar sobre un eje, deshabilitará los demás y solo le permitirá rotar el objeto en toda la trayectoria circular.

Existe una opción para editar la rotación de un objeto entre dos ejes al mismo tiempo, para ello, observará una circunferencia de color blanco, más grande que los ejes principales.

7. **Escalando Objetos**.

>Nota: Para escalar un objeto seleccione el modo **Scale**.

Hay dos maneras distintas de escalar un objeto:
- Usando los gizmos visibles en la escena.
- Editando los valores en el inspector.
Para usar los **gizmos visibles en la escena**, pulse sobre cualquiera de los ejes _(cubos de color)_ y arrastre hasta obtener la escala que desea.

>Nota: Al pulsar sobre un eje, deshabilitará los demás y solo le permitirá escalar el objeto en toda la trayectoria lineal.

Existe una opción para editar la escala global de un objeto, para ello, observará un pequeño cubo justo en el vértice que une los ejes.

Para una mayor precisión **edite los valores en el inspector**, cada eje tiene un casillero al lado derecho y es donde usted puede ingresar el valor de la escala.

* ### Deshaciendo y Rehaciendo transformaciones.

Para ello, encontrará dos botones con iconos de flechas que apuntan hacia una dirección.
- **Hacia la izquierda**: Deshace el cambio.
- **Hacia la derecha**: Rehace el cambio.

>Nota: Al seleccionar otro objeto, ya no podrá realizar esta función con el anterior.

* ### Eliminado Objetos.

Para ello, encontrará un icono con forma de papelera, en el lateral inferior de la pantalla. Al pulsarlo el objeto se eliminará y se seleccionara **Composition** por defecto.

>Nota: Esta acción no se puede revertir y si elimina un objeto, será permanente.